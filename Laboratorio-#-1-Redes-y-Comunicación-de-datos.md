# Laboratorio Redes y Comunicación de Datos
## Integrantes y Roles:
- Joel Felipe Alba Acosta (Experto en Seguridad de Red, Líder)
- Anthony Nope (Diseñador de Red)
## 📋 Tabla de Contenido
1. [Introducción](#introducción)
   - [Contexto/Problemática](#contexto-problemática)
   - [Objetivo](#objetivo)
   - [Herramientas](#herramientas)
2. [Metodología](#metodología)
   - [Elementos de Red](#elementos-de-red)
   - [Tipos de Red](#tipos-de-red)
   - [Topología de Red](#topología-de-red)
   - [Arquitecturas y Servicios](#arquitecturas-y-servicios)
   - [Protocolos y Modelos](#protocolos-y-modelos)
3. [Simulación](#simulación)
   - [Paso 1: Añadir elementos y conexiones](#paso-1-añadir-elementos-y-conexiones-físicas)
   - [Paso 2: Configuración del WRT300N](#paso-2-configuración-del-wrt300n)
   - [Paso 3: Configuración de la laptop](#paso-3-configuración-de-la-laptop)
   - [Paso 4: Configuración del PC](#paso-4-configuración_del-pc)
   - [Paso 5: Configuración de la Cloud-PT](#paso-5-configuración-de-la-cloud---pt)
   - [Paso 6: Configuración del Server-PT](#paso-6-configuración-del-server---pt)
   - [Paso 7: Renovar la IP del PC](#paso-7-renovar-la-ip-del-pc)
   - [Paso 8: Medidas de Seguridad en el Wireless Router](#paso-8-medidas-de-seguridad-en-el-wireless-router)
4. [Conclusión](#conclusión)
   - [Retos y Problemáticas](#retos-y-problemáticas)
   - [Soluciones](#soluciones)
   - [Reflexión](#reflexión)
5. [Referencias](#referencias)

---

## 📌 Introducción
### Contexto/Problemática

Se encuentra el personaje de Anita, que junto a su familia desean conectarse al sitio web de Netflix.com, por medio de distintos dispositivos personales, como lo son computadores y celulares. En este sentido, se necesita una red que permita el acceso de dicho servicio.

### Objetivo
Establecer una red que permita la conexión de distintos dispositivos personales, mediante la indagación y simulación en Cisco Packet Tracer de los elementos necesarios, tipos de red, tipologías , arquitecturas, servicios, modelos y protocolos, con el fin de brindar un servicio de conexión a Netflix.com.

### Herramientas

Para efectos del desarrollo del laboratorio, se utilizo el software de **Cisco Packet Tracer**.

---

## ⚙ Metodología

![Red Establecida](https://github.com/Joel-109/Laboratorio_1_Redes/blob/main/Lab1_Redes.png?raw=true)

### Elementos de Red
Elementos principales de la red:
* **Cable Modem**

Esta para proporcionar la conexión de internet desde el proveedor de servicios de internet. Básicamente es el punto que tenemos de entrada de la red domestica  hacia la red externa (Se conecta directamente al router inalámbrico para el tema de la distribución de la conexión a la red local que tenemos)

* **Router Inalámbrico (WRT300N)**

Es nuestro punto principal en la red domestica. Ofrece la conectividad tanto cableada como inalámbrica a los dispositivos en la casa de Anita. Por otro lado también funciona como servidor DHCP para poder asignar las direcciones IP automáticamente

* **Pc0 - Laptop - Smartphone**

Son los dispositivos en la Casa de Anita que se utilizan para acceder a Netflix.com. Estos dispositivos están configurados mediante DHCP para poder obtener una dirección IP automáticamente.

* **Cloud**

Es el componente principal que usamos para poder conectar la red local con el servidor remoto. Representa la red del proveedor de servicios de internet.

* **Servidor de Netflix**

Simula el servidor de Netflix para procesar las solicitudes y entregar el contenido multimedia a los dispositivos en la casa de Anita.

### Tipos de Red

La solución propuesta presenta los siguientes tipos de redes:

* **LAN (Local Area Network)**

Para la red de área local que utilizamos dentro de la casa de Anita para poder conectar todos los dispositivos. Nos va a permitir comunicarnos directamente entre los dispositivos como los PC, laptops y Smartphones que se encuentren en casa.

* **WLAN (Wireless Local Area Network)**

Para la conexión inalámbrica entre la laptop y smartphone (brinda el acceso a internet a estos dispositivos sin necesidad de cables)

* **WAN(Wide Area Network)**

Para nuestra conexión desde el cable módem hacia el servidor de Netflix por medio de la nube. Es una red de área amplia que permite comunicar la red domestica y los servidores externos con internet.

### Topología de Red

Nuestra red esta planificada y configurada como una topología de estrella, donde el router en el dispositivo central al que se conectan todos los dispositivos de la red. Elegimos esta topología por 3 pilares principales:

1. Simplicidad en la configuración --> Hace que la red sea fácil de mantener y arreglar.
2. Escalabilidad --> Vamos a poder agregar nuevos dispositivos a la red en cualquier momento sin afectar toda la configuración y conexión existente.
3. Rendimiento --> Cada dispositivo que exista en la red tiene su propio medio de comunicación con el Router (Lo cual hace que no exista gran congestión).


### Arquitecturas y Servicios
Implementamos los siguientes servicios en la simulación para facilitar la navegación:

* **DNS (Domain Name System)**

Convierte las solicitudes de nombres en direcciones IP, lo cual permite controlar a que servidor se dirige el usuario cuando reciba un nombre de dominio en su navegador. En este sentido, la generación del sitio web se relaciona a la pertenencia, pero la generación númerica está vinculada al encontrar el dispositivo físico en la red [2].   En este caso convierte el nombre de dominio Netflix.com en una dirección IP, para que los dispositivos puedan encontrar y conectarse al servidor de Netflix (Gracias a esto la familia de Anita no va a tener que ingresar una dirección IP directamente para poder ver contenido en Netflix).

* **DHCP (Dynamic Host Configuration Protocol)**

El protocolo DHCP permite brindar direcciones cambiantes IP a distintos dispositivos e información necesaria para conexión con otros dispositivos de red, como la **subnet mask** o el **default gateway** de la red. De este modo, el protocolo se realiza a manera de conversación entre el cliente y servidor, donde el servidor asignará una dirección al cliente, disminuyendo así, la configuración manual de direcciones estáticas por dispositivo[3]. De este modo, los dispositivos de Anita y su familia tendrán una dirección IP dinámica asignada por el router.

### Protocolos y Modelos
1. Modelo OSI (Open Systems Interconnection)

El modelo OSI significa **Open Systems Interconection**, que se relaciona con la transferencia de información entre sistemas abiertos. Dicho modelo consta de 7 capas que cumplen con 5 características fundamentales [1]:
- La creación de una capa es producto de una escala distinta de abstracción.
- Las capas necesitan tener un rol determinado.
- Las capas deben ser adaptadas a los protocolos estandarizados a nivel internacional.
- Deben existir delimitaciones en las capas, que permitan disminuyan la cantidad de comunicación entre las interfaces.
- La magnitud de capas debe ser capaz de abordar distintas capacidades sin necesidad de volverse extremadamente compleja.

* Capa 1 - Física

Incluye el cableado, señales inalámbricas, puertos y dispositivos como el cable módem y el router. En este caso, la capa física garantiza que las señales se transmitan desde los dispositivos de la familia hasta el servidor de Netflix a través de la red.

* Capa 2 - Enlace de datos

Gestiona la transmisión de datos entre dos dispositivos conectados directamente. En el router inalámbrico, esta capa asegura que los datos lleguen al dispositivo correcto dentro de la red doméstica.

* Capa 3 - Red

Se encarga del enrutamiento y direccionamiento de paquetes mediante direcciones IP. Nos permite que los paquetes de datos viajen desde la red local hasta el servidor de Netflix en Internet.

* Capa 4 - Transporte

Garantiza una comunicación confiable entre el dispositivo de la familia de Anita y el servidor de Netflix (Se fragmentan los datos en segmentos).

* Capa 5 - Sesión

En este caso, la capa de sesión mantiene la conexión activa mientras el usuario ve contenido en Netflix.

* Capa 6 - Presentación

Transforma los datos enviados por el servidor de Netflix en un formato que los dispositivos de la familia puedan entender y reproducir (Audios y videos).

* Capa 7 - Aplicación

Es la capa más cercana al usuario y maneja la interacción directa con las aplicaciones (Http para que exista una navegación en la web). Básicamente le permite a Anita y su familia enviar solicitudes al servidor de Netflix y recibe las respuestas.

2. Protocolo TCP/IP

Es el conjunto de protocolos estándar para la comunicación en Internet. TCP se encarga de dividir los datos en paquetes y asegurarse de que lleguen correctamente, mientras que IP los enruta a su destino.

---

## 💻 Simulación

En lo referente a la simulación, se llevaron a cabo distintos pasos, desde las conexiones en el tablero lógico del Cisco Packet Tracer, como la configuración individual de cada elemento de la red e incluso configuraciones que brindarán una mayor protección contra ataques cibernéticos. De este modo, a continuación se explica detalladamente el paso a paso de la creación de la red [4][5][6].

### 🛠 Paso 1: Añadir elementos y conexiones físicas

En esta etapa, se arrastraron los elementos requeridos del Workspace hacia el tablero lógico.

- **PC**: End Devices > End Devices > PC
- **Laptop**: End Devices > End Devices > Laptop
- **Smartphone**: End Devices > End Devices > Smartphone
- **Server-PT**: End Devices > End Devices > Server-PT
- **Cable Mode**: Network Devices > WAN Simulation > Cable Modem
- **PT-Cloud**: Network Devices > WAN Simulation > PT-Cloud
- **WRT300N**: Network Devices > Wireless Devices > WRT300N

Luego, se realizaron las siguientes conexiones físicas, mediante el apartado de **Connections**:
- PC <-> WRT300N, conectando con un **Cooper Straigth-Through Cable** el puerto **FastEthernet0** del PC con el **Ethernet1** del WRT300N.
- WRT300N <-> Server-PT, relacionando con un **Cooper Straigth-Through Cable** la interfaz de internet del **WRT300N** con el **Port1** del Cable Modem.
- Cable Modem <-> Cloud-PT, vínculando con un **Coaxial Cable** el **Port0** del Cable Modem al **Coaxial7** del Cloud-PT.
- Cloud-PT <-> Server-PT, conectando con un **Cooper Straigth-Through Cable** el **Ethernet6** del Cloud-PT con el **FastEthernet0** del Server-PT.

Es importante aclarar, que las conexiones con Smartphone <-> WRT300N y Laptop <-> WRT300N no se describen en este apartado, debido a que tendrán una configuración inálambrica, que se tomará en una sección posterior.

### Paso 2: Configuración del WRT300N

![Configuración Router](https://github.com/Joel-109/Laboratorio_1_Redes/blob/main/Imagen_GUI.png?raw=true)

1. Dirigirse al WRT300N > **GUI** (Guided User Interface)
2. En la **GUI**, seleccionar la pestaña **Setup** 
- Verificar que **DHCP Server** este activado, aumentar el máximo número de usuarios a 10.
- Verificar que este una subnetmask de **255.255.255.0**.
- Configurar la **Static DNS 1** con la dirección **208.67.220.220** .
- Guardar cambios en **Save settings**.
2. En la GUI, hacer click en **Wireless**
- Cambiar el **Network Name (SSID)** a HomeNetwork.
- Guardar cambios en **Save settings**.


### Paso 3: Configuración de la Laptop

![Configuración Laptop](https://github.com/Joel-109/Laboratorio_1_Redes/blob/main/Imagen_Laptop.png?raw=true)

1. Hacer click en la Laptop 
2. Ingresar al apartado de **Physical**
- Dirigirse a la vista física del servicio **(Physical Device View)**.
- Retirar el modulo predeterminado de la computadora, arrastrandolo a la lista de modulos.
- Ingresar el modulo **WPC300N* en el espacio donde antes estaba el predeterminado.
- Prender la computadora.
3. Dirigirse a **Desktop** > **PC Wireless** > **Connect**
- Seleccionar **Home Network**
- Hacer click en **Connect**
- Cerrar la pestaña de **Desktop**
4. Abrir **Command Prompt**
- Ingresar el comando ´ipconfig /all´
- Verificar que en **Wireless0 Connection0** tenga una **IP Address**, **Subnet Mask** y un **DNS Server** asignado por el router.
- Cerrar la pestaña de la laptop.

### Paso 4: Configuración del PC

1. Ingresar al apartado del PC > Desktop
2. Oprimir en **IP Configuration** 
-Activar la configuración del **DHCP Server** para recibir los parámetros de IP, Subnet Mask, default gateway y DNS Server del router.
3. Abrir **Command Prompt**
- Ingresar el comando ´ipconfig /all´
- Verificar que en **Wireless0 Connection0** tenga una **IP Address**, **Subnet Mask** y un **DNS Server** asignado por el router.
4. Cerrar la pestaña del PC.

### Paso 5: Configuración de la Cloud-PT

![Configuración Cloud](https://github.com/Joel-109/Laboratorio_1_Redes/blob/main/Cloud_Pt.png?raw=true)

1. Ingresar a la sección propia del Cloud-PT.
- La pestaña **Physical** está por defecto, verificar que este encendido el dispositivo en la ventana física del apartado.
2. Dirigirse a **Config** 
- Entrar en **FastEthernet6** y activar la opción de **Cable** en el Proveedor de Internet **(Provider Network)**.
- Seleccionar **Cable** (debe aparecer Coaxial7 <-> FastEthernet6) y hacer click en *Add*, para añadir la configuración entre los puertos **Coaxial7** y **FastEthernet6**.
3. Cerrar la pestaña del Cloud-PT.

### Paso 6: Configuración del Server-PT:

![Configuración Servidor](https://github.com/Joel-109/Laboratorio_1_Redes/blob/main/Imagen_Servidor.png?raw=true)

1. Entrar a la pestaña del Servidor y dirigirse a **Services**
2. Seleccionar **HTTP**
- Oprimir **edit** en el registro donde aparece **index.html**
- Generar un código que simule la interfaz de netflix. Luego, guardar y oprimir sí en el cuadro de dialogo.
3. Ingresar al apartado de **DHCP**.
- Cambiar el nombre del **Pool Name** a **DHCPpool**
- Modificar el **Default Gateway** a **208.67.220.220** .
- Configurar el **DNS Server** con la dirección **208.67.220.220** .
- Mudar la **Start IP Address** a **208.67.220.1**.
- Colocar una **Subnet Mask** de **255.255.255.0**
- Ingresar un máximo de usuarios de 10
- Hacer click en **Add**.
4. Dirigirse a la sección **DNS**.
- Activar el **DNS Service**.
- Colocar en **Name** el sitio que se va a crear **Netflix.com**.
- Ingresar la dirección **DNS** del servidor en **Address**.
- Hacer click en **Add**.
5. Seleccionar en las pestañas principales **Config** > **Global Settings**
- Configurar la dirección estática del **Gateway** en **208.67.220.1**.
- Insertar la dirección estática del **DNS** en **208.67.220.220**.
6. Hacer click en **FastEthernet0**.
- Ingresar una IP estática de **208.67.220.220**
- Colocar una subnet mask de **255.255.255.0**
7. Cerrar la ventana del Server-PT.

### Paso 7: Renovar la IP del PC

En este apartado, se renueva la direcciones lógicas del computador, para lograr que se establezca de forma automática la dirección **DNS**, para su correcta conexión al Servidor.

1. Ingresar al **PC** > **Desktop** > **Command Prompt**
2. Digitar ´ipconfig /release´ y ´ipconfig /renew´.
3. Cerrar **PC**

### Paso 8: Medidas de Seguridad en el Wireless Router [7]

![Configuración Servidor](https://github.com/Joel-109/Laboratorio_1_Redes/blob/main/Seguridad_GUI.png?raw=true)

En esta sección, se intenta quitar configuraciones por defecto que suelen tener los routers, que pueden llegar a terminar en problemas de ciberseguridad, tal como la contraseña predeterminada o el acceso remoto en la **Guided User Interface**. Finalmente, se añadió un filtro de direcciones MAC, que permitirá que solo los usuarios cuya dirección Mac se encuentre en la lista, puedan tener acceso a los beneficios del router inalámbrico . 

1. Ingresar a la **GUI**
- Acceder al **PC** > **Web Browser**
- Ingresar con username: **admin** y password: **admin**
- Ingresar la dirección IP del **Wireless Router**, en este caso **192.168.0.1**. 
2. Cambiar contraseña del Router
- Dirigirse a **Administration**. En esta sección hay que verificar que el **Remote Managment** este deshabilitado.}
- Ingresar la nueva contraseña en **Router Password** y rectificarla en **Re-enter-to-confirm**. En este caso se colocó : **lab0rat0ri01**.
- Hacer click en **save settings**.
- Ingresar el usuario de nuevo, junto con la nueva contraseña (username: **admin**, password: **lab0rat0ri01**. Luego, oprimir en **continue**.
3. Permitir el acceso inalámbrico a partir de solo las direcciones **MAC**
- Dirigirse a la pestaña **Wireless** > **Wireless MAC Filter**.
- Habilitar la opción de **Access Resolution** y **Permit PCs listed below to access wireless network**.
- En el tablero lógico, hacer click en el smartpohe o tablet.
- Dirigirse a **Desktop** > **Command Prompt**.
- Digitar la instrucción `ipconfig /all`. 
- Anotar la dirección física de la conexión **Wireless0**.
- Digitarla en el formato XX:XX:XX:XX:XX:XX en la lista de **MAC Address filter list**, que se encuentra debajo del **Access Resolution** en la **GUI**.
- Hacer click en **Save settings**

---

## 🧠 Conclusión
### Retos y Problemáticas
Durante el desarrollo del primer laboratorio de Redes y comunicación de datos, se nos presentaron algunos desafíos relacionados al diseño y configuración de la red:

* Configurar y asignar correctamente las IP y el servicio DHCP
* Que se tradujera el dominio de Netflix.com a la dirección IP correspondiente con el tema de DNS.
* Asegurarnos que la conectividad de los dispositivos estuviera bien configurada para el correcto flujo de los datos.

### Soluciones
Soluciones implementadas para superar los desafíos:

* Se configuro adecuadamente el servicio de DHCP en los dispositivos necesarios para la asignación automática de direcciones IP, de esta forma no tuvimos que hacerlo manualmente.
* Mediante comandos como ping logramos probar la conectividad, verificando la quela comunicación entre los dispositivos y el servidor de Netflix funcionaran correctamente.
* Se renovaron las direcciones de los nodos terminales, para que presentaran los datos actualizados.

### Reflexión
Este laboratorio fue una oportunidad valiosa para aplicar conceptos teóricos a un entorno práctico, permitiendo:

* Comprender la importancia de los servicios de red como DHCP y DNS para garantizar la conectividad y facilitar la navegación.
* Aplicar medidas preventivas de ciberseguridad, que mitigen la exposición a ataques cibernéticos.
*Identificar y resolver problemas relacionados con la configuración de red, mejorando nuestras habilidades de solución de problemas y en Cisco Packet Tracer.
*Aprender a trabajar en equipo y documentar el desarrollo de la solución de manera efectiva.

---

## 📚 Referencias
1. Tanenbaum, A. S., & Wetherall, D. J. (2012). Redes de computadoras (5ª ed.). Pearson.
2. Cisco. (n.d.). Domain Name System (DNS) Overview. https://www.cisco.com/c/es_mx/support/docs/ip/domain-name-system-dns/12683-dns-descript.pdf
3. Allied Telesis. (n.d.). DHCP feature overview guide. https://www.alliedtelesis.com/sites/default/files/documents/feature-guides/dhcp_feature_overview_guide.pdf
4. Cisco (n.d.). Create a Simple Network. https://www.netacad.com/launch?id=ec0847b7-e6fc-4597-bc31-38ddd6b07a2f&tab=curriculum&view=e5513c71-2ff1-5010-a76c-06dc56d5ede6
5. Boada Artigas, M. (2020, abril 19). Packet Tracer - Creación de una red simple [Video]. YouTube. https://www.youtube.com/watch?v=1LhbvbPcdQE
6. Flores Hilazaca, C. A. (2019, abril 19). 1125 - CREAR UNA RED SIMPLE CON PACKET TRACER [Video]. YouTube. https://www.youtube.com/watch?v=FA0D6bQjPg4
7. Cisco (2022). Packet Tracer - Configure Wireless Security. https://www.netacad.com/launch?id=fbde9f0a-4c38-4bf9-a0bf-22d0f902f3fd&tab=curriculum&view=cf44f77e-f731-5f1d-b419-c507647623d8