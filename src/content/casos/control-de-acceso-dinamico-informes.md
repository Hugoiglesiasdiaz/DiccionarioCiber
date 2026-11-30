---
titulo: Control de acceso dinámico por tipo de informe
descripcion: "Restringir con Dynamic Access Control una carpeta de informes: los técnicos solo para Informática y los financieros solo para Contabilidad, clasificando cada archivo."
tipo: caso
asignaturas: [bastionado]
extras: [comandos, windows]
etiquetas: [Dynamic Access Control, DAC, control de acceso dinámico, propiedad de recurso, regla de acceso central, directiva de acceso central, FSRM, clasificación, acceso efectivo, GPO, ADAC]
actualizado: 2026-11-30
---

## Contexto

En la carpeta compartida `Informes` hay informes técnicos y financieros. Cada archivo se
etiqueta con su tipo y una directiva central decide quién lo abre:

| Tipo de informe | Acceso |
| --- | --- |
| Técnico | G-Informatica |
| Financiero | G-Contabilidad |

Teoría en [Control de acceso dinámico](../../conceptos/control-de-acceso-dinamico/).

## Entorno

- Dominio `empresa.local` con nivel funcional 2012 o superior
  ([Montar un controlador de dominio](../controlador-de-dominio/)).
- Servidor de archivos `DC01` (el propio DC vale para la práctica) con FSRM:

```powershell
Install-WindowsFeature FS-Resource-Manager -IncludeManagementTools
```

- Usuarios de prueba: `us-inf01` (G-Informatica), `us-con01` (G-Contabilidad),
  `us-com01` (G-Comercial).
- Un cliente Windows unido al dominio.

## Desarrollo

Todo lo de los pasos 1 a 4 en el **Centro de administración de Active Directory**
(`dsac.exe`) → Control de acceso dinámico.

### 1. Propiedad de recurso

Resource Properties → Nuevo → Propiedad de recurso:

- Nombre: `TipoDeInforme`, tipo **Opción única**.
- Valores sugeridos: `Tecnico` y `Financiero`.

### 2. Lista de propiedades

Resource Property Lists → **Global Resource Property List** → Agregar `TipoDeInforme`.
Sin esto, el servidor de archivos no la muestra en la pestaña Clasificación.

### 3. Reglas de acceso central

Central Access Rules → Nuevo:

| Regla | Recursos de destino | Permisos |
| --- | --- | --- |
| `CAR-Informes-Tecnicos` | Recurso · TipoDeInforme · Igual a · `Tecnico` | G-Informatica: Control total |
| `CAR-Informes-Financieros` | Recurso · TipoDeInforme · Igual a · `Financiero` | G-Contabilidad: Control total |

En Permisos, marcar **Usar los siguientes permisos como permisos actuales** y quitar las
entradas que vienen por defecto.

> [!TIP]
> Si también quitas a Administradores, después no podrás reclasificar los archivos.
> Déjalos mientras montas la práctica.

### 4. Directiva de acceso central

Central Access Policies → Nuevo → `CAP-Informes` → Reglas miembro: las dos anteriores.

### 5. Publicarla con una GPO

En `gpmc.msc`, GPO nueva `GPO-DAC-Informes` vinculada a donde esté el servidor de archivos
(la OU *Domain Controllers* si es el DC) → `Configuración del equipo → Directivas →
Configuración de Windows → Configuración de seguridad → Sistema de archivos → Directiva de
acceso central` → Administrar → añadir `CAP-Informes`.

Recomendado: en la *Default Domain Controllers Policy*, `Plantillas administrativas →
Sistema → KDC → Compatibilidad del KDC con notificaciones, autenticación compuesta y
protección de Kerberos` → Habilitada.

```powershell
gpupdate /force
gpresult /r /scope computer      # debe aparecer GPO-DAC-Informes
```

### 6. Carpeta y archivos

1. Crear `C:\Informes` y compartirla como `Informes`.
2. Recurso compartido **y** NTFS: Usuarios autentificados → Control total. La restricción la
   pone la CAP ([Permisos NTFS y de recurso compartido](../../conceptos/permisos-ntfs-y-compartidos/)).
3. Seguridad → Opciones avanzadas → **Directiva central** → `CAP-Informes`.
4. Crear `InformeTecnico.txt` e `InformeFinanciero.txt` y, en la pestaña
   **Clasificación** de cada uno, poner `TipoDeInforme` = `Tecnico` o `Financiero`.

Si la propiedad no aparece en Clasificación:

```powershell
Update-FsrmClassificationPropertyDefinition
```

### 7. Comprobación

Primero en el servidor: archivo → Seguridad → Opciones avanzadas → **Acceso efectivo** →
elegir un usuario. Donde no tiene acceso, la columna *Acceso limitado por* dice **Directiva
central**.

Después, desde el cliente, con cada usuario en `\\DC01\Informes`:

| Usuario | InformeTecnico | InformeFinanciero |
| --- | --- | --- |
| us-inf01 | Abre | Acceso denegado |
| us-con01 | Acceso denegado | Abre |
| us-com01 | Acceso denegado | Acceso denegado |

Todos **ven** los dos archivos porque la enumeración basada en acceso está desactivada;
solo pueden abrir los suyos.

### Problemas habituales

| Síntoma | Causa y solución |
| --- | --- |
| No hay pestaña Clasificación | Falta FSRM: instalarlo y reiniciar el Explorador |
| La CAP no sale en Directiva central | La GPO no ha llegado al servidor: `gpupdate /force` |
| Un usuario añadido a un grupo sigue sin acceso | Debe cerrar sesión y volver a entrar |
| La carpeta aparece vacía desde el cliente | Se entró por `\\empresa.local\Informes` en lugar de `\\DC01\Informes`: usar el nombre del servidor |

## Conclusiones

- El acceso final es la intersección de recurso compartido, NTFS y CAP: se dejan abiertos
  los dos primeros y restringe la CAP.
- Una sola regla sirve para todos los servidores y carpetas con esa CAP: basta con
  clasificar bien cada archivo.
- Acceso efectivo, en el servidor, comprueba la configuración sin necesidad de un cliente.
