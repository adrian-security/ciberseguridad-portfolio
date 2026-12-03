# Direccionamiento IP

## 1. ¿Qué es una dirección IP?

Una dirección IP (*Internet Protocol address*) es una dirección lógica utilizada para identificar una interfaz de red y permitir la comunicación entre dispositivos mediante el protocolo IP.

Permite identificar el origen y el destino de los paquetes que circulan por una red.

![direcciones-ip](imagenes/direcciones-ip.jpg)

## 2. IPv4

IPv4 es la versión tradicional del protocolo IP.

Está formada por **32 bits**, divididos en cuatro octetos de 8 bits.

Se representa mediante cuatro números decimales separados por puntos.

![IPv4](imagenes/IPv4.jpg)

Ejemplo:

`192.168.1.25`

| Característica | Valor |
|---|---|
| Tamaño | 32 bits |
| Número de octetos | 4 |
| Rango de cada octeto | 0–255 |
| Formato | Decimal |
| Separador | Punto |

Cada octeto puede representar 256 valores diferentes, ya que utiliza 8 bits.

## 3. IPv6

IPv6 se desarrolló para disponer de un espacio de direcciones mucho mayor que IPv4.

Está formada por **128 bits** y se representa mediante ocho grupos hexadecimales separados por dos puntos.

![IPv6](imagenes/IPv6.jpg)

Ejemplo:

`2001:db8:85a3::8a2e:370:7334`

| Característica | IPv4 | IPv6 |
|---|---|---|
| Tamaño | 32 bits | 128 bits |
| Formato | Decimal | Hexadecimal |
| Separador | Punto | Dos puntos |
| Direcciones | Limitadas | Muchísimo más numerosas |

## 4. IP privada e IP pública

### IP privada

Se utiliza dentro de redes privadas, como hogares, empresas o laboratorios.

Rangos IPv4 privados:

| Rango | Direcciones |
|---|---|
| 10.0.0.0/8 | 10.0.0.0 – 10.255.255.255 |
| 172.16.0.0/12 | 172.16.0.0 – 172.31.255.255 |
| 192.168.0.0/16 | 192.168.0.0 – 192.168.255.255 |

### IP pública

Es una dirección utilizada para identificar una conexión o interfaz en el espacio público de Internet, según la configuración de red.

Una red doméstica normalmente utiliza IP privadas para los dispositivos y una dirección externa para su conexión a Internet.

![IP-publica](imagenes/IP-publica.jpg)

## 5. NAT

NAT (*Network Address Translation*) es un mecanismo que permite traducir direcciones IP entre redes.

En redes domésticas, permite que varios dispositivos con IP privadas compartan una conexión externa.

NAT no es un firewall por sí mismo.

![NAT](imagenes/NAT.jpg)


## 6. IP estática e IP dinámica

### IP estática

Dirección configurada para mantenerse fija, salvo cambios de configuración.

Se suele utilizar en servidores, impresoras o dispositivos de infraestructura.

![IP estatica](imagenes/IP-estatica.jpg)

### IP dinámica

Dirección asignada automáticamente, normalmente mediante DHCP.

Puede cambiar con el tiempo o cuando se renueva la asignación.

![IP dinamica](imagenes/IP-dinamica.jpg)

## 7. Direcciones especiales

| Dirección | Función |
|---|---|
| 127.0.0.1 | Loopback: comunicación con el propio equipo |
| 169.254.0.0/16 | IPv4 link-local / autoconfiguración |
| 0.0.0.0 | Dirección no especificada, con significado especial según el contexto |
| 255.255.255.255 | Broadcast limitado |

## 8. Comandos de Linux

| Comando | Función |
|---|---|
| `ip addr` | Mostrar IP y las interfaces |
| `ip link` | Mostrar interfaces y MAC |
| `ip route` | Mostrar rutas y puerta de enlace |
| `ip addr show lo` | Mostrar interfaz loopback |
| `ping -c 4 127.0.0.1` | Comprobar comunicación local |
| `ping -c 4 1.1.1.1` | Comprobar conectividad IP |
| `curl -4 https://ifconfig.me` | Consultar la IPv4 externa observada |

## 9. Relación con la ciberseguridad

El conocimiento de las direcciones IP permite:

- Identificar dispositivos y conexiones.
- Diferenciar direcciones privadas y públicas.
- Analizar tráfico de origen y destino.
- Investigar conexiones sospechosas.
- Comprender NAT y las redes internas.
- Interpretar alertas y registros de seguridad.

Una dirección IP por sí sola no demuestra que exista una amenaza. Es necesario analizar el contexto y correlacionar otros datos.