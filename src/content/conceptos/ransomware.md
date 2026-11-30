---
titulo: Ransomware
descripcion: "Malware que cifra los archivos y pide un rescate: cómo entra, cómo funciona (doble extorsión, RaaS), cómo se previene y qué hacer si te ataca."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [ransomware, malware, cifrado, rescate, criptomonedas, doble extorsión, RaaS, WannaCry, EternalBlue, copias de seguridad, No More Ransom]
tema: incidentes/introduccion
orden: 3
actualizado: 2026-11-30
---

## Concepto

El **ransomware** es un [malware](../tipos-de-malware/) que **cifra los archivos** de un
equipo o de toda una red y pide un **rescate**, normalmente en criptomonedas, a cambio de
la clave para descifrarlos. Ataca sobre todo la **disponibilidad**: la información sigue
ahí, pero no se puede usar.

## Cómo funciona

```text
entrada → se instala → se extiende por la red → borra las copias → cifra → pide el rescate
```

| Fase | Cómo |
| --- | --- |
| **Entrada** | Adjunto o enlace de [phishing](../phishing/), escritorio remoto (RDP) expuesto con contraseña débil, fallo sin parchear, USB |
| **Extensión** | Usa credenciales robadas o vulnerabilidades para llegar a servidores y otros equipos |
| **Preparación** | Busca y **borra las copias de seguridad** y las instantáneas de Windows |
| **Cifrado** | Cifra documentos, bases de datos, máquinas virtuales |
| **Extorsión** | Deja una nota con las instrucciones de pago |

Variantes actuales:

- **Doble extorsión**: antes de cifrar, **roban** los datos. Si no pagas, los publican.
  Las copias de seguridad ya no bastan.
- **RaaS** (*Ransomware as a Service*): unos desarrollan el ransomware y otros lo alquilan
  para atacar, repartiéndose el rescate. Por eso hay tantos ataques.

> [!NOTE] Un caso famoso
> **WannaCry** (2017) se propagó solo, como un gusano, aprovechando un fallo de SMB de
> Windows (EternalBlue, MS17-010) que tenía parche desde hacía dos meses. Afectó a
> hospitales, empresas y organismos de todo el mundo.

## Prevención

| Medida | Por qué |
| --- | --- |
| **[Copias de seguridad](../copias-de-seguridad/) desconectadas** y probadas | Es lo único que permite recuperarse sin pagar. Si están conectadas, también se cifran |
| **Actualizar** sistemas y programas | Muchos entran por fallos conocidos |
| **No exponer RDP** a Internet, o con VPN y MFA | Es una de las entradas más usadas |
| **Mínimo privilegio** | Un usuario sin permisos de administrador cifra menos |
| **Segmentar la red** | Que no salte de un equipo a todos |
| **Antivirus/EDR** y filtrado de correo | Detectan y bloquean muchos antes de ejecutarse |
| **Concienciación** | Para que no se abra el adjunto |

## Si ocurre

1. **Aislar** los equipos afectados de la red (cable y Wi-Fi), sin apagarlos si es posible
   (la memoria puede contener la clave; ver [Volcado de memoria](../volcado-de-memoria/)).
2. **Avisar** al responsable y notificar a INCIBE-CERT. Si hay datos personales, a la AEPD
   en 72 horas.
3. **No pagar**: no garantiza recuperar nada y financia más ataques.
4. Buscar un descifrador gratuito en **No More Ransom** (nomoreransom.org).
5. **Restaurar** desde copias limpias tras eliminar la causa de entrada.

## Resumen

Cifra y pide rescate; hoy además roba los datos. La defensa clave son copias de seguridad
desconectadas y probadas, junto con parches, RDP cerrado, mínimo privilegio y formación.
Si pasa: aislar, notificar, no pagar.
