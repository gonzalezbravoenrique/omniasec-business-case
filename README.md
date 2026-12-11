# OMNIASEC · Triaje de una alerta de fuerza bruta

En esta prueba técnica llegan dos avisos sobre el servidor principal de bases de datos. Ambos piden bloquear el puerto `3389` y uno ha perdido casi todas las vocales. ¿Qué conviene comprobar antes de interrumpir un servicio?

<picture>
  <source media="(max-width: 640px)" srcset="docs/img/lectura-de-alertas-movil.svg">
  <img src="docs/img/lectura-de-alertas.svg" alt="El aviso legible y el abreviado citan la misma IP y el mismo puerto. La identidad del equipo y el servicio de destino siguen pendientes de validación." width="880">
</picture>

[Leer el análisis original y las medidas propuestas](analysis.md)

## Los dos mensajes del ejercicio

**Mensaje legible**

> Alerta CRÍTICA: Hemos detectado un ataque de fuerza bruta contra el servidor de base de datos principal. La IP atacante es 192.168.1.45. Por favor, bloqueen el puerto 3389 inmediatamente.

**Mensaje abreviado**

> lrt CRTC: Hms dtctd n tq d frz brt cntr l srvdr d bs d dts prncpl. L P tcnc s 192.168.1.45. Pr flr, blckn l prt 3389 mdtmnt.

## Qué se puede deducir

| Pista del aviso | Qué sabemos | Qué comprobaría |
|---|---|---|
| `192.168.1.45` | Ambos mensajes la presentan como origen. Es una dirección de uso privado. | Con las marcas de tiempo, contrastaría las asignaciones DHCP o el inventario para identificar el equipo. |
| Puerto `3389` | Ambos solicitan bloquearlo. Es el puerto predeterminado de RDP en Windows. | Revisaría el destino, el servicio que escucha y los registros de conexión y autenticación para saber qué ocurrió. |
| Texto casi idéntico | Coinciden la dirección, el puerto y la petición. El segundo contiene `flr` donde cabría esperar `fvr` al quitar las vocales de «favor». | Compararía identificadores, horas y canales de entrega para distinguir una alerta duplicada de dos eventos. |

El análisis plantea un equipo interno comprometido, posible movimiento lateral y una explicación alternativa por intentos legítimos fallidos. Los mensajes por sí solos dejan esas hipótesis abiertas. [Direccionamiento privado, RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) · [Puerto de escucha RDP en Windows](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remotepc/change-listening-port)

## Cómo decidir la respuesta

1. **Preservar los avisos originales** y recuperar del sistema emisor la hora, la zona horaria, la regla y el destino.
2. **Correlacionar la actividad** con los registros del servidor y del posible equipo de origen. Buscar intentos fallidos, posibles accesos posteriores y acciones sobre la base de datos.
3. **Acotar la contención** si se confirma actividad sospechosa. Documentar la evidencia, acordar con el responsable del servicio qué origen o acceso restringir y fijar un criterio para revertir la medida.

El material del caso contiene el enunciado y una propuesta de respuesta. Los registros de autenticación y el resultado de una posible contención quedan fuera de la documentación disponible.
