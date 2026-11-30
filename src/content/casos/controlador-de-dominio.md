---
titulo: Montar un controlador de dominio
descripcion: "Infraestructura base de las prácticas: máquina virtual con Windows Server 2022, IP fija, promoción a DC, estructura de OU, grupos y usuarios, y servidor DHCP."
tipo: caso
asignaturas: [bastionado]
extras: [comandos, windows]
etiquetas: [controlador de dominio, Windows Server 2022, AD DS, sconfig, DHCP, unidades organizativas, grupos, VirtualBox, red interna, Install-ADDSForest]
actualizado: 2026-11-30
---

## Contexto

Las prácticas de Windows de la asignatura necesitan un dominio: un controlador de dominio
(DC) con usuarios, grupos y equipos organizados por departamento, y un DHCP que dé IP a los
clientes. Teoría en [Active Directory](../../conceptos/active-directory/). Todos los
nombres, IP y contraseñas son de ejemplo.

## Entorno

| Elemento | Valor |
| --- | --- |
| Máquina virtual | 2 núcleos, 2 GiB de RAM, disco dinámico de 100 GiB |
| Sistema | Windows Server 2022 Standard (Experiencia de escritorio) |
| Red | Red interna de VirtualBox, sin salida a Internet |
| Nombre / IP del DC | `DC01` / `10.0.0.10/24` |
| Dominio | `empresa.local` (bosque nuevo) |
| DHCP | `10.0.0.110` – `10.0.0.150`, puerta de enlace `10.0.0.1` |

## Desarrollo

### 1. Preparar el servidor

Desde `sconfig` (o el Administrador del servidor → Servidor local):

1. **Actualizaciones** → manuales, para que no reinicie en mitad de la práctica.
2. **Nombre del equipo** → `DC01`.
3. **IP fija** `10.0.0.10`, máscara `255.255.255.0`, DNS `127.0.0.1` (el propio servidor
   será el DNS).
4. Instalar las *Guest Additions* y reiniciar.

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.0.10 -PrefixLength 24 -DefaultGateway 10.0.0.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
Rename-Computer -NewName DC01 -Restart
```

> [!WARNING]
> Cambia el nombre **antes** de promoverlo a DC. Renombrar un DC después es mucho más
> delicado.

### 2. Promover a controlador de dominio

Administrador del servidor → Administrar → **Agregar roles y características** → Servicios
de dominio de Active Directory. Al terminar, la bandera de avisos ofrece **Promover este
servidor a controlador de dominio** → Agregar un nuevo bosque → `empresa.local` →
contraseña del modo de restauración (DSRM). Reinicia solo.

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "empresa.local" -InstallDns `
  -SafeModeAdministratorPassword (Read-Host "Contraseña DSRM" -AsSecureString)
```

La contraseña DSRM es la de la cuenta de emergencia del DC: guárdala aparte, no es la de
Administrador.

### 3. Estructura de OU, grupos y usuarios

Una OU para usuarios y otra para equipos, cada una con una OU por departamento. En cada OU
de usuarios, su grupo global y sus usuarios:

```text
empresa.local
├── Usuarios
│   ├── Almacén        G-Almacen       us-alm01
│   ├── Comercial      G-Comercial     us-com01
│   ├── Contabilidad   G-Contabilidad  us-con01, us-con02
│   └── Informática    G-Informatica   us-inf01
└── Equipos
    ├── Almacén        eq-alm01
    ├── Comercial      eq-com01
    ├── Contabilidad   eq-con01, eq-con02
    └── Informática    eq-inf01
```

Se crea con *Usuarios y equipos de Active Directory* (`dsa.msc`) o con un script del
[módulo ActiveDirectory](../../herramientas/powershell-activedirectory/).

### 4. Servidor DHCP

Agregar roles → **Servidor DHCP**. Al terminar hay que **autorizarlo en AD**: un DHCP de
dominio no reparte direcciones hasta que está autorizado.

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerInDC -DnsName dc01.empresa.local -IPAddress 10.0.0.10
Add-DhcpServerv4Scope -Name "Clientes" -StartRange 10.0.0.110 -EndRange 10.0.0.150 `
  -SubnetMask 255.255.255.0 -State Active
Set-DhcpServerv4OptionValue -ScopeId 10.0.0.0 -Router 10.0.0.1 `
  -DnsServer 10.0.0.10 -DnsDomain empresa.local
```

Las opciones de **puerta de enlace** (003) y **DNS** (006) son las que hacen que los
clientes encuentren el dominio.

### 5. Comprobación

| Prueba | Resultado esperado |
| --- | --- |
| `Get-ADDomain` | Dominio `empresa.local` |
| `nslookup empresa.local` en el DC | Responde `10.0.0.10` |
| Cliente en la red interna: `ipconfig /all` | IP entre .110 y .150, DNS `10.0.0.10` |
| Cliente: unirse al dominio | Pide credenciales del dominio y reinicia |

## Conclusiones

- El DC es también el DNS. Si un cliente no se une al dominio, lo primero es mirar su DNS.
- El DHCP de dominio necesita autorización en AD.
- Los equipos unidos caen en `Computers`: hay que moverlos a su OU para que les lleguen las
  GPO ([Directivas de grupo](../../conceptos/directivas-de-grupo/)).
