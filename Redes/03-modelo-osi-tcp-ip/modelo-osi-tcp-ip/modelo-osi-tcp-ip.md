# Modelo OSI y modelo TCP/IP

## 1. ¿Qué son los modelos OSI y TCP/IP?

Imagina que estás en tu ordenador y quieres enviar un mensaje a otro ordenador que está en otro país.

¿Cómo sabe la infotmación por dónde tiene que viajar? ¿Cómo se organiza? ¿Cómo llega al dispositivo correcto?

Para entenderlo, se utilizan modelos que dividen la comunicación en diferentes capas.

Estos modelos permiten organizar y comprender las funciones que intervienen en diferentes capas.

Estos modelos permiten organizar y comprender las funciones que intervienen en la comunicación de red.

Tenemos dos modelos fundamentales:

- **Modelo OSI:** divide la comunicación en siete capas.
- **Modelo TCP/IP:** organiza la comunicación en cuatro capas y representa de forma más práctica cómo funcionan las redes actuales.

![M.OSI-M.TCP-IP](imagenes/modelos-OSI-y-TCP-IP.jpg)

Cada capa tiene una función específica y trabaja junto con las demás para permitir la transmisión de información.

> 🔒 **Una idea importante:** no son dos redes diferentes. Son dos formas de organizar y explicar cómo se comunican los dispositivos.

## 2. Modelo OSI: sus siete capas

El modelo OSI (Open Systems Interconnection) es un modelo de referencia que divide la comunicación de red en siete capas.

Cada capa tiene una función específica y trabaja junto con las demás para que la información pueda llegar a su destino.

![M. OSI](imagenes/M-OSI.jpg)

### Función de cada capa

**Capa 7. Aplicación**

Permite que las aplicaciones utilicen servicios de red
para comunicarse.

Ejemplos:
- HTTP / HTTPS.
- DNS.
- SMTP.
- SSH.

**Capa 6. Presentación**

Se encarga del formato, codificación, compresión y cifrado
de los datos.

Ejemplo: tecnologías de cifrado como TLS.

**Capa 5. Sesión**

Permite establecer, mantener y finalizar sesiones
de comunicación entre aplicaciones.

**Capa 4. Transporte**

Gestiona la comunicación entre aplicaciones mediante
protocolos como TCP y UDP.

También utiliza puertos para identificar los servicios.

**Capa 3. Red**

Permite direccionar y enviar paquetes entre diferentes redes.

Su principal protocolo es IP.

**Capa 2. Enlace de datos**

Permite la comunicación dentro de un enlace de red.

Trabaja con direcciones MAC y tramas.

Ejemplos: Ethernet y Wi-Fi.

**Capa 1. Física**

Se encarga de transmitir los bits mediante señales
eléctricas, ópticas o de radio.

Ejemplos: cables Ethernet, fibra óptica y ondas de radio.

### Resumen de las siete capas OSI

| Capa | Nombre | Función principal | Ejemplo |
|---|---|---|---|
| **7** | Aplicación | Servicios de red para aplicaciones | HTTP, DNS |
| **6** | Presentación | Formato, codificación y cifrado | TLS |
| **5** | Sesión | Gestiona sesiones de comunicación | Gestión de sesiones |
| **4** | Transporte | Comunicación entre aplicaciones | TCP, UDP |
| **3** | Red | Direccionamiento y enrutamiento | IP, router |
| **2** | Enlace de datos | Comunicación dentro del enlace local | Ethernet, MAC, switch |
| **1** | Física | Transmisión de bits | Cable, fibra, radio |


## 3. Modelo TCP/IP

El modelo TCP/IP organiza la comunicación en cuatro capas.

Es el modelo que utilizamos para comprender la arquitectura de las comunicaciones en Internet y las redes actuales.

![m.TCP-IP](imagenes/M-TCP-IP.jpg)

### Sus cuatro capas son:

**1. Acceso a la red**

Agrupa las funciones de las capas física y enlace de datos del modelo OSI.

Se encarga de transmitir información por el medio de comunicación y de la entrega dentro del enlace local.

Ejemplos:
- Ethernet.
- Wi-Fi.
- Direcciones MAC.

**2. Internet**

Se encarga del direccionamiento y del envío de paquetes entre redes.

Ejemplos:
- IP.
- ICMP.

**3. Transporte**

Permite la comunicación entre aplicaciones mediante puertos.

Ejemplos:
- TCP.
- UDP.

**4. Aplicación**

Agrupa las funciones que en el modelo OSI corresponden a aplicación, presentación y sesión.

Ejemplos:
- HTTP.
- HTTPS.
- DNS.
- SMTP.
- SSH.

| Capa | Función principal | Ejemplos |
|---|---|---|
| Aplicación | Servicios de red para aplicaciones | HTTP, DNS, SMTP, SSH |
| Transporte | Comunicación entre aplicaciones | TCP, UDP |
| Internet | Direccionamiento y envío de paquetes | IP, ICMP |
| Acceso a la red | Transmisión de datos por el enlace local | Ethernet, Wi-Fi |

## 4. Diferencias entre OSI y TCP/IP

| Característica | Modelo OSI | Modelo TCP/IP |
|---|---|---|
| Número de capas | 7 | 4 |
| Tipo | Modelo de referencia | Modelo de arquitectura de red |
| Finalidad | Explicar las funciones de la comunicación | Organizar los protocolos de Internet |
| Uso | Estudio y análisis de redes | Comunicaciones actuales |

## 5. Correspondencia entre ambos modelos

| Modelo OSI | Modelo TCP/IP |
|---|---|
| 7. Aplicación | Aplicación |
| 6. Presentación | Aplicación |
| 5. Sesión | Aplicación |
| 4. Transporte | Transporte |
| 3. Red | Internet |
| 2. Enlace de datos | Acceso a la red |
| 1. Física | Acceso a la red |

TCP/IP agrupa algunas funciones que OSI separa
en diferentes capas.

## 6. ¿Cómo viaja la información por una red?

Cuando visitamos una página web, la información
pasa por diferentes capas para llegar a su destino.

1. La aplicación realiza una solicitud.
2. La capa de transporte gestiona la comunicación.
3. La capa de red direcciona los paquetes.
4. La capa de enlace prepara las tramas.
5. La capa física transmite los bits.

En el destino se realiza el proceso inverso.

### Encapsulación

Es el proceso mediante el cual cada capa añade
información de control a los datos para permitir
su transmisión.

| Capa | Unidad de datos |
|---|---|
| Aplicación | Datos |
| Transporte | Segmento / datagrama |
| Red | Paquete |
| Enlace | Trama |
| Física | Bits |

## 7. Relación con la ciberseguridad

Conocer las capas OSI permite comprender dónde se
producen las comunicaciones y qué amenazas pueden existir.

| Capa OSI | Posible amenaza |
|---|---|
| Aplicación | Ataques web, DNS malicioso |
| Presentación | Configuración de cifrado insegura |
| Sesión | Secuestro de sesiones |
| Transporte | Escaneo de puertos, DoS |
| Red | IP Spoofing |
| Enlace de datos | ARP Spoofing, MAC Spoofing |
| Física | Acceso físico no autorizado |

Un analista SOC utiliza estos conocimientos para analizar
conexiones, investigar alertas y detectar comportamientos
sospechosos en una red.

## 8. Comandos de Linux relacionados

| Comando | Función | Relación principal |
|---|---|---|
| `ip link` | Muestra interfaces y direcciones MAC | Capa 2 |
| `ip addr` | Muestra direcciones IP | Capa 3 |
| `ip route` | Muestra rutas de red | Capa 3 |
| `getent hosts google.com` | Consulta resolución de nombres | Capa 7 |
| `ping -c 4 1.1.1.1` | Comprueba conectividad mediante ICMP | Capa 3 |
| `ss -tuna` | Muestra sockets TCP y UDP | Capa 4 |

## 9. Conceptos clave

- **OSI:** modelo de referencia de siete capas.
- **TCP/IP:** modelo de cuatro capas.
- **Encapsulación:** proceso de añadir información
  de control a los datos.
- **TCP:** protocolo de transporte orientado a conexión.
- **UDP:** protocolo de transporte sin conexión previa.
- **IP:** protocolo de direccionamiento y comunicación
  entre redes.
- **MAC:** dirección utilizada en las comunicaciones
  de enlace local.