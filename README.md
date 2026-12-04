# Laboratorio de Seguridad, Monitoreo y Administración de Redes
## SNMPv3 | Zabbix | Syslog | NTP | FortiGate | Cisco

**Autor:** Amaurys Daniel De La Cruz Duval  
**Matrícula:** 20231323  
**Institución:** Instituto Tecnológico de Las Américas (ITLA)  
**Asignatura:** Seguridad de Redes

---

## 🎥 Video de demostración

**Enlace del video:** [AGREGAR ENLACE DE YOUTUBE]

---

## 1. Descripción del laboratorio

Este laboratorio tiene como propósito implementar una infraestructura de red administrable, monitoreada y segura, integrando tecnologías de Cisco, FortiGate y Linux para centralizar la supervisión de los dispositivos y fortalecer la administración de la infraestructura.

Se implementan mecanismos de monitoreo mediante Zabbix, gestión de eventos mediante Syslog, supervisión de dispositivos mediante SNMPv3 y sincronización horaria mediante NTP.

La infraestructura utiliza una red IPv4 diseñada a partir de la matrícula del estudiante, permitiendo la comunicación entre los dispositivos de red y el servidor central de monitoreo.

### Objetivos

- Establecer direccionamiento IP y conectividad entre los dispositivos.
- Implementar SNMPv3 con autenticación y cifrado.
- Integrar router, switch y firewall en Zabbix.
- Configurar alertas ante eventos de disponibilidad.
- Centralizar los registros de eventos mediante Syslog.
- Implementar sincronización horaria mediante NTP autenticado.
- Documentar configuraciones y evidencias técnicas en GitHub.

---

## 2. Topología de red

La infraestructura está compuesta por:

- **R1:** Router Cisco IOSv.
- **SW1:** Switch Cisco IOSvL2.
- **FortiGate:** Firewall FortiOS.
- **SERVER-DB:** Servidor Ubuntu Linux con Zabbix, Chrony y servicios de administración.

### Diagrama lógico

```mermaid
flowchart TB
    INTERNET((Internet))
    R1["R1<br/>Cisco IOSv<br/>10.23.13.1"]
    SW1["SW1<br/>Cisco IOSvL2<br/>10.23.13.2"]
    FGT["FortiGate<br/>FortiOS 7.0.9<br/>10.23.13.5"]
    SERVER["SERVER-DB<br/>Ubuntu 26.04 LTS<br/>10.23.13.4"]
    
    INTERNET --- R1
    R1 --- SW1
    SW1 --- SERVER
    SW1 --- FGT
```

> El diagrama representa la distribución lógica de los dispositivos. Se debe contrastar con la topología física implementada en GNS3 antes de entregar.

### Imagen de la topología

![Topología del laboratorio](imagenes/topologia.png)

---

## 3. Tabla de direccionamiento IP

La infraestructura utiliza la red `10.23.13.0/24`, definida tomando como referencia el identificador de matrícula 23.

| Dispositivo | Hostname | Dirección IP | Función |
|---|---|---|---|
| Router | R1 | 10.23.13.1/24 | Enrutamiento |
| Switch | SW1 | 10.23.13.2/24 | Conmutación |
| Servidor | SERVER-DB | 10.23.13.4/24 | Monitoreo y servicios |
| Firewall | FortiGate | 10.23.13.5/24 | Seguridad perimetral |

**Red:** 10.23.13.0/24  
**Máscara:** 255.255.255.0  
**Gateway de la LAN:** 10.23.13.1

---

## 4. Direccionamiento y conectividad base

Se estableció un esquema de direccionamiento IPv4 para los dispositivos que conforman la infraestructura.

Se configuraron los nombres de los dispositivos de red y las direcciones IP correspondientes, permitiendo su identificación y administración dentro de la infraestructura.

### Configuraciones realizadas

- Asignación de hostname.
- Configuración de interfaces.
- Asignación de direcciones IPv4.
- Configuración de conectividad entre dispositivos.
- Verificación mediante ICMP.

### Evidencias
(1 pt) Direccionamiento y conectividad base
<img width="1073" height="398" alt="image" src="https://github.com/user-attachments/assets/a8337df1-4901-4bb2-b224-6a2633632fac" />
(2 pts) SNMPv3. Configure SNMPv3 con autenticación y cifrado
<img width="1218" height="664" alt="image" src="https://github.com/user-attachments/assets/867447e0-4fc3-49f6-908a-e26c67d90168" />
(2 pts) Zabbix. Agregue router, switch y FortiGate a Zabbix con datos reales. Cree una alerta por caída de interfaz
<img width="1302" height="235" alt="image" src="https://github.com/user-attachments/assets/73b20148-9ab9-42b5-95db-f614dbd22229" />
Alerta: 
<img width="1366" height="533" alt="image" src="https://github.com/user-attachments/assets/6a4db118-7b2c-4f83-8634-dac5613feafd" />
(2 pts) Syslog. Envíe los logs de los tres equipos al servidor syslog. Demuestre un evento de cada uno.
<img width="1202" height="340" alt="image" src="https://github.com/user-attachments/assets/7695d6bd-0db9-44b2-bd7e-d88d6546b381" />
(2 pts) NTP. Sincronice la hora de los tres equipos con NTP autenticado en los equipos Cisco y marcas de tiempo en los logs. Demuestre la sincronización.
<img width="656" height="96" alt="image" src="https://github.com/user-attachments/assets/7ad3f7ec-0358-4671-80d0-a112bd0f488c" />


## 5. Implementación de SNMPv3

Se implementa SNMP versión 3 para la supervisión segura de los dispositivos de red.

A diferencia de SNMPv1 y SNMPv2c, SNMPv3 permite implementar mecanismos de autenticación y privacidad, evitando transmitir información de administración en texto claro.

### Características de seguridad

- Autenticación mediante SHA.
- Cifrado mediante AES.
- Nivel de seguridad `authPriv`.
- Acceso de solo lectura.
- Restricción mediante ACL para permitir consultas únicamente desde el servidor de monitoreo.

### Parámetros de implementación

| Parámetro | Configuración |
|---|---|
| Protocolo | SNMPv3 |
| Usuario | zabbixv3 |
| Nivel de seguridad | authPriv |
| Autenticación | SHA |
| Privacidad | AES |
| Permisos | Solo lectura |
| Servidor autorizado | 10.23.13.4 |
| Puerto | UDP 161 |

**Nota:** Las contraseñas y claves de autenticación no se publican en este repositorio.

### Validación desde Ubuntu

Se utiliza `snmpwalk` para verificar la comunicación SNMPv3 con los dispositivos.

Ejemplo de consulta:

```bash
snmpwalk -v3 -l authPriv \
-u zabbixv3 \
-a SHA \
-x AES \
10.23.13.1 \
1.3.6.1.2.1.1
```

La consulta permite recuperar información del grupo System de SNMP.

### Evidencias

![Configuración SNMPv3 en R1](imagenes/04-snmpv3-r1.png)

![Configuración SNMPv3 en SW1](imagenes/05-snmpv3-sw1.png)

![Captura SNMPv3 con Wireshark](imagenes/06-snmpv3-cifrado.png)

![Consulta SNMPv3 desde SERVER-DB](imagenes/07-snmpwalk.png)

---

## 6. Implementación de Zabbix

Se utiliza Zabbix como plataforma centralizada para supervisar el estado y rendimiento de los dispositivos de red.

El servidor de monitoreo se encuentra instalado en Ubuntu Server y permite recopilar información de los equipos mediante SNMP.

### Dispositivos supervisados

| Dispositivo | Dirección IP | Plataforma |
|---|---|---|
| R1 | 10.23.13.1 | Cisco IOSv |
| SW1 | 10.23.13.2 | Cisco IOSvL2 |
| FortiGate | 10.23.13.5 | FortiOS |

### Funcionalidades implementadas

- Incorporación de dispositivos a Zabbix.
- Supervisión de disponibilidad.
- Recopilación de información de interfaces.
- Monitoreo de tráfico y estado de interfaces.
- Visualización de métricas mediante gráficos.
- Configuración de alertas ante eventos de indisponibilidad.

### Alerta por caída de interfaz

Se plantea utilizar un trigger que detecte cuando una interfaz de red cambia a estado operativo DOWN.

La validación consiste en desconectar o deshabilitar una interfaz controlada del laboratorio, comprobar que Zabbix detecta el evento y verificar la generación de la alerta.

### Evidencias

![Dashboard de Zabbix](imagenes/08-zabbix-dashboard.png)

![Dispositivos registrados en Zabbix](imagenes/09-zabbix-hosts.png)

![Métricas de interfaces](imagenes/10-zabbix-interfaces.png)

![Alerta por caída de interfaz](imagenes/11-zabbix-alerta.png)

---

## 7. Centralización de registros mediante Syslog

Se utiliza el servicio Rsyslog en Ubuntu Server para centralizar los registros generados por los dispositivos de red.

El objetivo es disponer de un punto centralizado donde consultar eventos relacionados con la operación, conectividad y seguridad de la infraestructura.

### Componentes

| Dispositivo | Función |
|---|---|
| R1 | Envío de eventos del router |
| SW1 | Envío de eventos del switch |
| FortiGate | Envío de eventos del firewall |
| SERVER-DB | Recepción y almacenamiento de registros |

### Configuración y funcionamiento

Se habilita la recepción de registros Syslog en el servidor Linux y se configura el envío de mensajes desde los dispositivos de red.

Los registros permiten identificar eventos como:

- Cambios de estado de interfaces.
- Eventos de conectividad.
- Cambios de configuración.
- Eventos de administración.
- Alertas y eventos relacionados con el firewall.

### Evidencias

![Configuración Syslog en R1](imagenes/12-syslog-r1.png)

![Configuración Syslog en SW1](imagenes/13-syslog-sw1.png)

![Configuración Syslog en FortiGate](imagenes/14-syslog-fortigate.png)

![Recepción de eventos en Ubuntu](imagenes/15-syslog-servidor.png)

---

## 8. Sincronización horaria mediante NTP autenticado

La sincronización horaria es fundamental para mantener la consistencia temporal de los eventos registrados en los dispositivos de red.

Se utiliza Chrony en Ubuntu Server como servicio de sincronización horaria y servidor NTP para la infraestructura.

### Arquitectura

- SERVER-DB actúa como servidor NTP.
- Chrony obtiene la referencia horaria de fuentes externas.
- R1 y SW1 utilizan el servidor interno como referencia horaria.
- Se implementa autenticación mediante claves en los dispositivos Cisco.

### Parámetros

| Parámetro | Valor |
|---|---|
| Servidor NTP | 10.23.13.4 |
| Servicio | Chrony |
| Puerto | UDP 123 |
| Autenticación Cisco | MD5 |
| Key ID | 1 |
| Red autorizada | 10.23.13.0/24 |

### Verificación en Ubuntu

```bash
sudo chronyc tracking
sudo chronyc sources -v
```

### Verificación en Cisco

```cisco
show ntp status
show ntp associations detail
```

La validación debe demostrar que los dispositivos Cisco mantienen una asociación NTP autenticada y que sus relojes se encuentran sincronizados.

**Estado de validación:** SERVER-DB se encuentra sincronizado con fuentes externas. La sincronización autenticada de R1 todavía está pendiente de resolución y comprobación. No se declara este objetivo como completado hasta obtener una asociación válida.

### Evidencias

![Estado NTP de Chrony](imagenes/16-ntp-chrony.png)

![Asociación NTP en R1](imagenes/17-ntp-r1.png)

![Asociación NTP en SW1](imagenes/18-ntp-sw1.png)

![Marcas de tiempo en Syslog](imagenes/19-ntp-syslog.png)

---

## 9. Seguridad y buenas prácticas

Durante la implementación se consideran los siguientes principios:

- Utilización de SNMPv3 en lugar de versiones antiguas.
- Restricción de consultas mediante ACL.
- Privilegios de solo lectura para el monitoreo.
- Uso de autenticación y cifrado.
- Centralización de eventos.
- Sincronización horaria de los dispositivos.
- Protección de credenciales y claves.
- Separación de funciones de administración y monitoreo.

---

## 10. Estructura del repositorio

La organización del repositorio permite identificar las configuraciones de cada dispositivo, las evidencias y los archivos utilizados durante la implementación.

```text
Seguridad_Redes_Zabbix_SNMP/
│
├── README.md
│
├── configuraciones/
│   ├── R1-running-config.txt
│   ├── SW1-running-config.txt
│   ├── FortiGate-config.txt
│   └── SERVER-DB-config.txt
│
├── imagenes/
│   ├── topologia.png
│   ├── 01-direccionamiento-r1.png
│   ├── 02-direccionamiento-sw1.png
│   ├── 03-conectividad.png
│   ├── 04-snmpv3-r1.png
│   ├── 05-snmpv3-sw1.png
│   ├── 06-snmpv3-cifrado.png
│   ├── 07-snmpwalk.png
│   ├── 08-zabbix-dashboard.png
│   ├── 09-zabbix-hosts.png
│   ├── 10-zabbix-interfaces.png
│   ├── 11-zabbix-alerta.png
│   ├── 12-syslog-r1.png
│   ├── 13-syslog-sw1.png
│   ├── 14-syslog-fortigate.png
│   ├── 15-syslog-servidor.png
│   ├── 16-ntp-chrony.png
│   ├── 17-ntp-r1.png
│   ├── 18-ntp-sw1.png
│   └── 19-ntp-syslog.png
│
└── scripts/
    └── (Scripts utilizados, si corresponde)
```

---

## 11. Conclusión

La implementación de este laboratorio permite integrar diferentes tecnologías de administración, monitoreo y seguridad dentro de una infraestructura de red.

Mediante SNMPv3 se busca garantizar la supervisión segura de los dispositivos; Zabbix centraliza la información y permite detectar eventos de disponibilidad; Syslog proporciona un mecanismo de centralización de registros y NTP permite mantener la coherencia temporal de los eventos.

La integración de Cisco IOS, Cisco IOSvL2, FortiGate y Ubuntu Server proporciona un entorno práctico para comprender la administración de infraestructuras, la supervisión de dispositivos y la aplicación de controles de seguridad.

Este proyecto documenta las configuraciones, pruebas y evidencias obtenidas durante el desarrollo del laboratorio.

---

**Autor:** Amaurys Daniel De La Cruz Duval  
**Matrícula:** 20231323  
**Institución:** Instituto Tecnológico de Las Américas (ITLA)
