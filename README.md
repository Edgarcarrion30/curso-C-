# Administrador de redes 
## Detección de dispositivos con CDP(Cisco Discorey Protocol)
* Protocolo de la capa 2
* Enviar mensajes CDP periódicos
* Ayuda a crear la topología lógica 
* Utilizar como herramienta de análisis de redes y conocer información de equipos vecinos
* Habilitado de manera predeterminada
* Verificar el estado de CDP `show cdp`
* Deshabilitar cdp en todas las interfaces `no dcp run`
* Habilitar solo en una interfaz en especifico
  ```
  Switch(config)# interface gigabitethernet 0/0/1
  Switch(config-if)# cdp enable
  ```
* Mostrar la información de los vecinos `show cdp neighbors`
  ```
  R1# show cdp neighbors
  Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone,
                  D - Remote, C - CVTA, M - Two-port Mac Relay
  Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
  S1               Gig 0/0/1           179         S I      WS-C3560- Fas 0/5
  ```
* Para descubrir la dirección Ip del vecino y otras informaciones como IOS y otros
  ```
  R1# show cdp neighbors detail
  -------------------------
  Device ID: S1
  Entry address(es):
  IP address: 192.168.1.2
  Platform: cisco WS-C3560-24TS,  Capabilities: Switch IGMP
  Interface: GigabitEthernet0/0/1,  Port ID (outgoing port): FastEthernet0/5
  Holdtime : 136 sec
  Version :
  Cisco IOS Software, C3560 Software (C3560-LANBASEK9-M), Version 15.0(2)SE7, R
  ```
* Mostrar las interfaces que estan habilitadas el cdp `show cdp interface `

## Deteccion de dispositivos con protocolo LLDP (Link Layer Discovery Protocol)
* Protocolo de capa 2
* No se viene habilitado de forma predeterminada
* Verificar LLDP habilitado en el dispositivo ``show lldp`
* No depende del proveedor para la detección de vecinos
* Habilitar lldp `lldp run` y deshabilitar `no lldp run`
* Habilitar LLDP en una interfaz se necesita configura de manera individual para transmitir y recibir paquetes
  ```
  interface gigabitethernet 0/1
  lldp transmit
  lldp receive
  end
  ```
* Verificar los equipos vecinos `show lldp neighbors`
* Mayor información de los equipos vecinos `show lldp neighbors detail`
    * Version de IOS del vecino
    * Direccion IP
    * Capacidad del dispositivo
* En otras marcas
  HUAWEI
  ```
  display lldp neighbor
  display lldp neighbor verbose
  ```
  Fortigate   `get system lldp neighbors`
  










