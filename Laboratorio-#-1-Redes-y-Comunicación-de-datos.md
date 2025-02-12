# Laboratorio Redes y Comunicación de Datos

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
4. [Conclusión](#conclusión)
   - [Retos y Problemáticas](#retos-y-problemáticas)
   - [Soluciones](#soluciones)
   - [Reflexión](#reflexión)
5. [Referencias](#referencias)

---

## 📌 Introducción
### Contexto/Problemática
Aquí se describe el contexto del laboratorio y la problemática abordada.

### Objetivo
Establecer una red que permita la conexión de distintos dispositivos personales, mediante una minuciosa investigación de los elementos necesarios, tipos de red, tipologías , arquitecturas, servicios, modelos y protocolos, con el fin de brindar un servicio de conexión a Netflix.com.

### Herramientas

Para efectos del desarrollo del laboratorio, se utilizo el software de **Cisco Packet Tracer**.

---

## ⚙ Metodología
### Elementos de Red
Elementos principales de la red:
* **Cable Modem**

Esta para proporcionar la conexión de internet desde el proveedor de servicios de internet. Básicamente es el punto que tenemos de entrada de la red domestica  hacia la red externa (Se conecta directamente al router inalámbrico para el tema de la distribución de la conexión a la red local que tenemos)

* **Router Inalámbrico (WRT300N)**

Es nuestro punto principal en la red domestica. Ofrece la conectividad tanto cableada como inalámbrica a los dispositivos en la casa de Anita. Por otro lado también funciona como servidor DHCP para poder asignar las direcciones IP automáticamente


### Tipos de Red
Clasificación de redes según su alcance y estructura.

### Topología de Red
Análisis de las diferentes configuraciones de red.

### Arquitecturas y Servicios
Explicación de las arquitecturas de red y los servicios asociados.

### Protocolos y Modelos
Descripción de los protocolos de comunicación y modelos de referencia.

---

## 💻 Simulación
Detalles sobre las simulaciones realizadas y los resultados obtenidos.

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

1. Ingresar a la sección propia del Cloud-PT.
- La pestaña **Physical** está por defecto, verificar que este encendido el dispositivo en la ventana física del apartado.
2. Dirigirse a **Config** 
- Entrar en **FastEthernet6** y activar la opción de **Cable** en el Proveedor de Internet **(Provider Network)**.
- Seleccionar **Cable** (debe aparecer Coaxial7 <-> FastEthernet6) y hacer click en *Add*, para añadir la configuración entre los puertos **Coaxial7** y **FastEthernet6**.
3. Cerrar la pestaña del Cloud-PT.

### Paso 6: Configuración del Server-PT:

1. Entrar a la pestaña del Servidor y dirigirse a **Services**
2. Ingresar al apartado de **DHCP**.
- Cambiar el nombre del **Pool Name** a **DHCPpool**
- Modificar el **Default Gateway** a **208.67.220.220** .
- Configurar el **DNS Server** con la dirección **208.67.220.220** .
- Mudar la **Start IP Address** a **208.67.220.1**.
- Colocar una **Subnet Mask** de **255.255.255.0**
- Ingresar un máximo de usuarios de 10
- Hacer click en **Add**.
3. Dirigirse a la sección **DNS**.
- Activar el **DNS Service**.
- Colocar en **Name** el sitio que se va a crear **Netflix.com**.
- Ingresar la dirección **DNS** del servidor en **Address**.
- Hacer click en **Add**.
4. Seleccionar en las pestañas principales **Config** > **Global Settings**
- Configurar la dirección estática del **Gateway** en **208.67.220.1**.
- Insertar la dirección estática del **DNS** en **208.67.220.220**.
5. Hacer click en **FastEthernet0**.
- Ingresar una IP estática de **208.67.220.220**
- Colocar una subnet mask de **255.255.255.0**
6. Cerrar la ventana del Server-PT.

### Paso 7: Renovar la IP del PC

1. Ingresar al **PC** > **Desktop** > **Command Prompt**
2. Digitar ´ipconfig /release´ y ´ipconfig /renew´.
3. Cerrar **PC**


---

## 🧠 Conclusión
### Retos y Problemáticas
Principales desafíos encontrados durante el laboratorio.

### Soluciones
Soluciones implementadas para superar los desafíos.

### Reflexión
Reflexión final sobre el aprendizaje y los resultados obtenidos.

---

## 📚 Referencias
Listado de fuentes bibliográficas y recursos utilizados.