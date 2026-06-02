# Ataque-DHCP Spoofing-Gns3

**Estudiante:**  Juan Francisco Burgos Hiciano

**Matrícula:**  2023-1981

**Asignatura:**  Seguridad en Redes

**Fecha:**  01 Junio 2026

**Link del video**: https://youtu.be/KufHSaH6Ce8


---

Descripción y Topología del Escenario

El laboratorio fue implementado en GNS3 con el propósito de simular una red corporativa básica y analizar el comportamiento de los protocolos de comunicación dentro de una infraestructura Cisco. La topología está compuesta por un router Cisco (R1) que funciona como gateway de la red, un switch Ethernet que interconecta los dispositivos y un host VPCS (PC1) que representa un usuario final. Además, se incorporó un Cloud VMnet8 para proporcionar conectividad con la red del host físico.


### Detalles de la Topología
* **Segmentación de Red:** Se ha configurado la **VLAN 1**
* **Direccionamiento IP:** Subred `192.168.140.0/24`.
* **Infraestructura:**
    * **Router Cisco c7200**
    * **Switch Cisco IOU L2**
* **Actores:**
    * **Atacante:** Kali Linux (IP `192.168.140.132`).
    * **Víctima:** PC1 / VPCS (IP `192.168.140.120`).

<img width="888" height="650" alt="Image" src="https://github.com/jburgoshiciano-source/DoS-mediante-el-protocolo-CDP-gns3/blob/4bd6302c763df840d1c6a647a1580aacc459e6ab/1111111.png" />

### Tabla de Direccionamiento

| Dispositivo | Dirección IP | Máscara de Subred | Gateway Predeterminado |
| :--- | :--- | :--- | :--- |
| **Router Gateway** | 192.168.140.1 | 255.255.255.0 (/24) | N/A |
| **Kali Linux (Atacante)** | 192.168.140.132 | 255.255.255.0 (/24) | 192.168.140.132 |
| **PC1 (Víctima)** | 192.168.140.120 | 255.255.255.0 (/24) | 192.168.140.1 |
---

 Requisitos Previos y Herramientas

Para la ejecución exitosa de estos scripts, se requiere el siguiente entorno:

* **Sistema Operativo:** Kali Linux o cualquier distribución Linux .
* **Lenguaje:** Python 3.x.
* **Librerías:** `Scapy` (Instalación: `sudo apt install python3-scapy`).

---

 Ataque : DHCP spoofing 

 ### Objetivo del Script
El script implementa un ataque de DHCP Spoofing simulando un servidor DHCP malicioso dentro de la red. Su objetivo es responder a las solicitudes DHCP de los clientes antes que el servidor legítimo, asignando parámetros de red falsos como direcciones IP, puerta de enlace y servidores DNS. De esta forma, se demuestra cómo un atacante puede redirigir el tráfico, interceptar comunicaciones y facilitar ataques de tipo Man-in-the-Middle (MitM) en un entorno de laboratorio controlado.

### Parámetros Usados
* **Interfaz:** `eth0`
* **Dirección Destino:** Multicast Cisco 
    * *Capabilities:* Generadas de forma aleatoria para simular distintos tipos de dispositivos de red

---

Medidas de Mitigación
Estas medidas ayudan a garantizar que únicamente el servidor DHCP legítimo pueda asignar configuraciones de red a los clientes, mitigando eficazmente ataques de DHCP Spoofing.
```bash
Switch(config)# ip dhcp snooping
Switch(config)# ip dhcp snooping vlan 1

Switch(config)# interface FastEthernet0/1
Switch(config-if)# ip dhcp snooping trust
```
