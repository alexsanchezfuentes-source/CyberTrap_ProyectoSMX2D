# 🛡️ CyberTrap

<p align="center">
  <strong>Infraestructura informática virtual, servicios de red y ciberseguridad</strong><br>
  Proyecto de síntesis · CFGM de Sistemas Microinformáticos y Redes (SMX)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/estado-en%20desarrollo-yellow" alt="Estado: en desarrollo">
  <img src="https://img.shields.io/badge/entorno-IsardVDI-blue" alt="Entorno: IsardVDI">
  <img src="https://img.shields.io/badge/diseño-Cisco%20Packet%20Tracer-informational" alt="Diseño: Cisco Packet Tracer">
</p>

## 📌 ¿Qué es CyberTrap?

**CyberTrap** es un proyecto de síntesis de SMX en el que diseñaremos y montaremos una pequeña infraestructura informática que simula el entorno tecnológico de una empresa. El proyecto combina equipos cliente, servidores, servicios de red, una página web corporativa y herramientas de monitorización y ciberseguridad.

El objetivo es construir un entorno virtual funcional, documentar su configuración y comprobar mediante pruebas que los servicios funcionan correctamente y que los equipos están protegidos mediante una separación adecuada de la red.

El proyecto tendrá dos partes principales:

- **Diseño:** utilizaremos Cisco Packet Tracer para representar la red y planificar cómo se conectarán los diferentes equipos y servicios.
- **Implementación:** desplegaremos las máquinas virtuales y configuraremos los servicios reales en **IsardVDI**.

> **Importante:** este repositorio se actualizará durante el desarrollo. La arquitectura y la distribución definitiva de algunos servicios se podrán ajustar según las pruebas, los recursos disponibles y las indicaciones del profesor.

## 🎯 Objetivos

- Diseñar una red para una empresa virtual y representar su estructura.
- Crear y configurar máquinas virtuales para los diferentes puestos y servidores.
- Proporcionar configuración de red a los equipos mediante DHCP.
- Facilitar la resolución de nombres dentro de la red mediante DNS.
- Montar una página web corporativa con WordPress y su base de datos MariaDB/MySQL.
- Desplegar un honeypot con Cowrie para registrar interacciones que simulen intentos de acceso no autorizado.
- Supervisar el estado de los equipos y servidores con Uptime Kuma.
- Configurar avisos por correo electrónico cuando un servicio o equipo deje de estar disponible.
- Separar el honeypot de la red habitual de empleados y limitar quién puede acceder a él.
- Realizar pruebas, guardar evidencias y documentar los resultados.

## 🧩 Componentes del proyecto

### 1. Red interna y equipos cliente

Diseñaremos una red para conectar los equipos de los empleados y los servidores que necesiten utilizar. Los ordenadores cliente servirán para comprobar que los usuarios pueden acceder a los recursos autorizados y que reciben correctamente la configuración de red.

### 2. Servicios de red: DHCP y DNS

Configuraremos los servicios básicos para facilitar la administración de la red:

- **DHCP:** asignará automáticamente la configuración IP a los equipos que estén configurados para obtenerla de forma dinámica.
- **DNS:** permitirá resolver nombres de equipos y servicios internos sin tener que recordar sus direcciones IP.

La distribución de estos servicios entre las máquinas virtuales se terminará de concretar durante el diseño. Se valorará agrupar servicios en un mismo servidor cuando sea razonable y no comprometa la organización ni la seguridad del proyecto.

### 3. Página web corporativa: WordPress

Prepararemos una página web para la empresa utilizando **WordPress**. La web contará con las páginas y apartados definidos en el diseño del proyecto. Para almacenar la información se utilizará una base de datos **MariaDB o MySQL**.

Se comprobará que la web carga correctamente desde los equipos autorizados y que puede comunicarse con su base de datos.

### 4. Honeypot: Cowrie

Instalaremos **Cowrie** en una máquina virtual destinada a funcionar como honeypot. Su función será simular un servicio de acceso remoto y registrar las interacciones que reciba, permitiendo observar cómo se comportan las conexiones dirigidas a un servicio expuesto.

El honeypot estará separado de la red normal de los empleados. Los ordenadores de los usuarios no tendrán acceso directo a él. El acceso desde el equipo o servicio encargado de la monitorización y administración estará limitado a lo estrictamente necesario.

### 5. Monitorización: Uptime Kuma

Utilizaremos **Uptime Kuma** para supervisar la disponibilidad de los equipos y servicios seleccionados. Así podremos detectar cuándo una máquina o un servicio deja de responder.

También configuraremos avisos por correo electrónico para comunicar las incidencias al responsable correspondiente. Las comprobaciones se elegirán teniendo en cuenta el funcionamiento del honeypot.

**Para evitar llenar los registros de Cowrie:** las comprobaciones periódicas de disponibilidad del honeypot se realizarán preferentemente mediante ping (ICMP), en lugar de abrir continuamente conexiones SSH al puerto 22. De esta manera, Uptime Kuma podrá comprobar si la máquina está activa sin generar repetidas interacciones SSH en los registros de Cowrie. La comprobación específica del servicio SSH, si finalmente se necesita, se tratará por separado.

## 🏗️ Esquema general

El siguiente dibujo representa la idea general del proyecto. No es todavía el esquema técnico definitivo: las conexiones, segmentos y máquinas virtuales se detallarán en la documentación de diseño.

```mermaid
flowchart LR
    EMP[Equipos de empleados] --> LAN[Red interna]
    LAN --> RED[Servicios de red<br/>DHCP y DNS]
    LAN --> WEB[Servidor web<br/>WordPress y MariaDB/MySQL]
    SOP[Equipo de soporte y monitorización<br/>Uptime Kuma] -->|Comprobación controlada| HONEY[Servidor honeypot<br/>Cowrie]
    EMP -.->|Sin acceso directo| HONEY
```

## 🔐 Seguridad y aislamiento

La seguridad será una parte importante del proyecto. No todos los equipos tendrán que poder comunicarse con todos los servidores.

- El honeypot Cowrie se mantendrá separado de la red habitual de los empleados.
- Los equipos de empleados no tendrán acceso directo al honeypot.
- El equipo encargado de la monitorización podrá comprobar su disponibilidad mediante el acceso limitado que se defina en la arquitectura.
- Se evitarán las comprobaciones SSH periódicas de Uptime Kuma contra el puerto 22 de Cowrie para no generar registros innecesarios.
- Se documentarán las conexiones permitidas y las restricciones aplicadas.
- No se publicarán contraseñas, claves privadas, tokens ni otros datos de acceso en este repositorio.

## 🧪 Pruebas y validación

Cuando los servicios estén configurados, realizaremos pruebas para verificar su funcionamiento. Entre otras, se comprobará lo siguiente:

| Elemento | Qué comprobaremos |
|---|---|
| DHCP | Que los clientes reciben automáticamente la configuración de red prevista. |
| DNS | Que los nombres internos se resuelven correctamente. |
| WordPress | Que la página web se puede abrir desde los equipos autorizados. |
| Base de datos | Que WordPress puede conectarse a MariaDB/MySQL. |
| Cowrie | Que el honeypot recibe y registra las interacciones de prueba. |
| Aislamiento | Que los equipos de empleados no pueden acceder directamente al honeypot. |
| Uptime Kuma | Que detecta cuándo los equipos o servicios supervisados están disponibles o dejan de responder. |
| Notificaciones | Que se recibe el aviso por correo cuando se produce una incidencia configurada. |

Guardaremos capturas y resultados para justificar las pruebas realizadas y detectar posibles errores.

## 🛠️ Tecnologías y herramientas

| Tecnología o herramienta | Uso en el proyecto |
|---|---|
| IsardVDI | Entorno donde desplegaremos las máquinas virtuales. |
| Cisco Packet Tracer | Diseño y representación de la red. |
| DHCP | Asignación automática de configuración de red. |
| DNS | Resolución de nombres de equipos y servicios. |
| WordPress | Desarrollo de la página web corporativa. |
| MariaDB / MySQL | Base de datos de WordPress. |
| Cowrie | Honeypot para registrar interacciones con el servicio simulado. |
| Uptime Kuma | Monitorización de disponibilidad y avisos. |

## 📂 Organización del repositorio

La idea es mantener los archivos ordenados para que sea fácil encontrar la documentación, las configuraciones y las evidencias del proyecto. La estructura se irá ampliando a medida que avancemos.

```text
CyberTrap/
├── README.md
├── documentacion/
│   ├── PDP/
│   ├── diseno-red/
│   └── wireframes/
├── packet-tracer/
├── configuraciones/
├── pruebas/
│   ├── capturas/
│   └── resultados/
└── seguimiento/
    ├── semana-01.md
    ├── semana-02.md
    └── ...
```

## 📅 Plan de trabajo

El proyecto se desarrollará por fases. El orden podrá adaptarse según las necesidades y las correcciones que recibamos.

1. **Análisis y documentación:** definir las necesidades, los servicios y los requisitos del proyecto.
2. **Diseño de red:** preparar el esquema en Packet Tracer, identificar los equipos y definir las comunicaciones necesarias.
3. **Preparación del entorno:** crear las máquinas virtuales en IsardVDI y organizar sus funciones.
4. **Configuración de red:** poner en marcha DHCP, DNS y la conectividad entre los equipos autorizados.
5. **Servicios corporativos:** instalar y configurar WordPress y su base de datos.
6. **Ciberseguridad:** desplegar Cowrie y aplicar el aislamiento previsto para el honeypot.
7. **Monitorización:** configurar Uptime Kuma, las comprobaciones y las notificaciones por correo.
8. **Pruebas y correcciones:** verificar cada requisito, solucionar errores y guardar evidencias.
9. **Documentación final:** actualizar la memoria del proyecto y preparar los resultados y la presentación.

## 🔄 Seguimiento semanal

Este repositorio se actualizará semana a semana para dejar constancia del trabajo realizado. En la carpeta `seguimiento/` se añadirá un archivo por cada semana con:

- Tareas realizadas.
- Cambios en el diseño o en la infraestructura.
- Servicios configurados y pruebas efectuadas.
- Problemas encontrados y cómo se han solucionado.
- Tareas pendientes para la siguiente semana.

Los cambios también quedarán reflejados en el historial de GitHub mediante mensajes de confirmación (*commits*) claros, por ejemplo: `Semana 1: documentación inicial y diseño de red`.

## 📍 Estado actual

**Proyecto en desarrollo.** La documentación y el diseño inicial están en preparación. Ya se han trabajado los wireframes de las páginas previstas y se continúa concretando la arquitectura, la distribución de servicios y el aislamiento del honeypot. La implementación de las máquinas virtuales y las pruebas se irán incorporando a este repositorio conforme se completen.

## ⚠️ Aviso

CyberTrap es un proyecto educativo realizado en un entorno virtual y controlado. Las pruebas de ciberseguridad se harán únicamente sobre las máquinas y servicios preparados para el proyecto, no sobre sistemas ajenos.

---

<p align="center"><strong>CyberTrap · Proyecto de síntesis SMX</strong><br>Documentando cada paso, desde el diseño hasta las pruebas finales. 🚀</p>
