# Dispositivos de red

## 1. ¿Qué dispositivos encontramos en una red?
En una red domestica, existen multitud de dispositivos conectados a la red, como por ejemplo un ordenador, un móvil, una TV o una consola. Estos pueden estar conectados mediante Wi-Fi o cable.

## 2. Los principales dispositivos de red

### 2.1. Tarjeta de red (NIC)

![tarjeta de red](images/tarjeta-de-red.png)

NIC significa  *_Netwok Interface Card_*

La tarjeta de red es el encargado de permitir que un dispositivo se conecte a una red.

Puede ser:
- Ethernet: conexión mediante cable.
- Wi-Fi: conexión inálambrica.

**Ejemplo:** un ordenador tiene una tarjeta de red que le permite conectarse al router mediante Wi-Fi o Ethernet.

**Relación con la ciberseguridad:** permite identificar interfaces de red, direcciones MAC y direciones IP.

### 2.2.  Switch (conmutador)

![switch](images/Switch.jpg)

Un switch permite conectar varios dispositivos dentro de una misma red local (LAN).

Por ejemplo, en una oficina se puede conectar:
- 10 ordenadores.
- 2 impresoras.
- Varios servidores.
- Otros dispositivos de red.

El switch recibe los datos y los envía al dispositivo correspondiente utilizando las direcciones MAC.

**Ejemplo:** imagina una oficina con 10 ordenadores. En lugar de conectarse todos directamente al router, podemos conectarnos a un switch.

**Relación con la ciberseguridad:** un switch mal configurado puede facilitar accesos no autorizados o ataques dentro de la red local. Más adelante veremos VLAN y segmentación de redes.

### 2.3. Router (enrutador)

![Router](<images/Router (1).jpg>)

El router conecta diferentes redes y dirige los paquetes de datos hacia su destino.

Por ejemplo:
- Conecta tu red doméstica con Internet.
- Permite que tus dispositivos se comuniquen con redes externas.
- Utiliza direcciones IP para decidir por dónde enviar los datos.

**Ejemplo:** cuando tu ordenador visita Google, el router permite que la comunicación salga de tu red doméstica hacia Internet.

**Relación con la ciberseguridad:** un router mal configurado puede permitir accesos externos no autorizados. Es importante proteger su administración y actualizar su firmware.

### 2.4. Punto de acceso (Access Point o AP)

![Punto de acceso](images/Punto-de-acceso.jpg)

Un punto de acceso permiote conectar dispositivos inalámbricos a una red mediante Wi-Fi.

Por ejemplo, una empresa puede instalar varios puntos de acceso para proporcionar cobertura Wi-Fi en diferentes plantas de un eidificio.

#### Diferencia importante:

- El router conecta redes.
- El punto de acceso proporciona conectavilidad inalámbrica a una red existente.

**Relación con la cioberseguridad:** es importante proteger las redes Wi-Fi mediante contraseñas seguras y protocolos de seguridad como WPA2 o WPA3.

### 2.5. Módem

![modem](images/Modem.jpg)

El módem es un dispositivo que permite adaptar la señal de comunicación utilizada por el proveedor de Internet para que pueda utilizarse en su conexión.

Dependiendo de la tecnología, podemos encontrar:
- Módem de cable.
- Módem DLS.
- Equipos de fibra óptica, como una ONT.

**Ejemplo:** el equipo de fibra óptica instalado por tu compañía telefónica permite conectar tu vivienda a su infraestructura.

Ojo: muchos equipos domésticos integran módem u ONT, router y Wi-Fi en un mismo aparato, aunque sus funciones sean diferentes.

### 2.6. Firewall (cortafuegos)

![cortafuegos](<images/Cortafuegos (1).jpg>)

Un firewall es un sistema de seguridad que controla el tráfico de red según unas reglas establecidas.

Puede permitir o bloquear comunicaciones dependiendo de criterios como:
- Dirección IP de origen y destino.
- Puerto.
- Protocolo.
- Reglas de seguridad.

**Ejemplo:** una empresa puede configurar un firewall para impedir que usuarios externos accedan a determinados servidores internos.

**Relación con la ciberseguridad:** es una de las herramientas fundamentales para proteger redes y controlar las comunicaciones.

### 2.7. Servidor

![servidor](<images/Servidor (1).jpg>)

Un servidor es un equipo o sistema que proporciona servicios a otros dispositivos.

Puede ofrecer:
- Páginas web.
- Archivos.
- Correo electrónico.
- Autenticación.
- Bases de datos.

**Ejemplo:** cuando visitas una página web, tu navegador solicita información al servidor que la aloja.

## 3. Diferencias entre los principales dispositivos

La siguiente tabla resume los principales dispositivos de red, indicando de forma sencilla su función principal y un ejemplo práctico de cada uno.

| Dispositivo | Función principal | Ejemplo |
|---|---|---|
| **NIC** | Permite conectar un equipo a una red | Tarjeta Ethernet |
| **Switch** | Conecta dispositivos dentro de una LAN | Red de oficina |
| **Router** | Conecta diferentes redes | Router doméstico |
| **Access Point** | Proporciona conexión Wi-Fi | Wi-Fi de una empresa |
| **Módem / ONT** | Adapta la conexión del proveedor | Equipo de fibra |
| **Firewall** | Controla y filtra el tráfico de red | Cortafuegos empresarial |
| **Servidor** | Proporciona servicios a otros equipos | Servidor web |


## 4. ¿Cómo trabajan juntos estos dispositivos?

Vamos a utilizar un ejemplo de una empresa.

![empresa ej](images/Ejmeplo-empresa.jpg)

Imagina que una empresa tiene:
1. Una conexión de fibra óptica proporcionada por su operador.
2. Un router que conecta la red empresarial con Internet.
3. Un firewall que controla las comunicaciones.
4. Un switch que conecta los ordenadores.
5. Varios puntos de acceso que proporcionan Wi-Fi.
6. Servidores que almacenan información y ofrecen servicios.

Cuando un trabajador abre una página web, su ordenador utiliza la tarjeta de red para comunicarse. Los datos pasan por los dispositivos de red correspondientes hasta llegar a su destino.

No siempre todos los dispositivos intervienen en cada comunicación: depende de cómo esté diseñada y configurada la red.

## 5. Relación con la ciberseguridad

¿Por qué es importante conocer estos dispositivos si queremos trabajar en un SOC o Blue Team?

Porque cada uno puede convertirse en un punto de entrada o en un elemento importante para detectar amenazas.

| Dispositivo | Posible riesgo |
| :--- | :--- |
| **Router** | Configuración insegura o acceso no autorizado |
| **Switch** | Acceso indebido a la red local |
| **Access Point** | Ataques contra redes Wi-Fi |
| **Firewall** | Reglas mal configuradas |
| **Servidor** | Vulnerabilidades o accesos no autorizados |
| **NIC** | Suplantación de direcciones MAC |

Un analista SOC necesita comprender cómo se comunican estos dispositivos para investigar incidentes, analizar conexiones y detectar comportamientos sospechosos.

## 6. Resumen: conceptos que importantes

- **NIC:** permite conectar un dispositivo a una red.
- **Switch:** conecta dispositivos dentro de una red local.
- **Router:** conecta diferentes redes.
- **Access Point:** proporciona conexión inalámbrica.
- **Módem/ONT:** permite adaptar la conexión del proveedor.
- **Firewall:** controla el tráfico de red.
- **Servidor:** proporciona servicios a otros dispositivos.

