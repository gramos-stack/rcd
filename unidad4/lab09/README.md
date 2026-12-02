# PROYECTO FINAL: SECURE ACCESS LAB

## SSH - TELEPORT - CERTIFICADOS DE SESIÓN

**Universidad La Salle - Arequipa**

**Carrera:** Ingeniería de Software  
**Curso:** Redes y Comunicación de Datos  
**Grupo:** 06  
**Entrega:** Primer avance del proyecto final  
**Año:** 2026

### Integrantes

- Jherson Martin Diaz Junco
- Geraldine Ramos Zegarra
- Gian Piero Nau Morales Tisnado

---

# 1. Descripción del proyecto

El presente proyecto tiene como finalidad implementar una infraestructura de red virtualizada que permita administrar servidores de manera remota y segura mediante el protocolo SSH y el software Teleport.

La idea es simular el entorno de una empresa donde diferentes usuarios necesitan acceder a servidores para realizar actividades de administración y mantenimiento, pero con determinados permisos y restricciones.

Teleport será nuestra herramienta principal, ya que permite centralizar los accesos, utilizar certificados digitales temporales, administrar usuarios y registrar las sesiones realizadas dentro de los servidores.

Durante el desarrollo del proyecto también utilizaremos herramientas de virtualización, contenedorización y análisis de redes para complementar nuestra infraestructura.

## 1.1. Problemática

En una configuración tradicional de SSH, la administración de usuarios, contraseñas y claves puede complicarse cuando existen varios servidores.

Además, resulta necesario contar con mecanismos que permitan controlar quién accede a los equipos, qué permisos tiene y qué actividades realiza durante una sesión.

## 1.2. Propuesta de solución

Implementar un laboratorio utilizando Teleport como plataforma central de acceso remoto, incorporando certificados temporales, autenticación de usuarios, control de permisos y grabación de sesiones SSH.

## 1.3. Alcance del proyecto

El proyecto se desarrollará dentro de un entorno virtualizado con fines académicos y comprenderá las siguientes actividades:

- Configuración de una infraestructura de red privada.
- Implementación de conexiones SSH.
- Instalación y configuración de Teleport.
- Administración de usuarios y permisos.
- Utilización de certificados digitales temporales.
- Grabación y reproducción de sesiones.
- Implementación de servicios mediante Docker.
- Monitoreo y análisis del tráfico de red.
- Pruebas de funcionamiento y seguridad.

---

# 2. Objetivos

## 2.1. Objetivo general

Implementar una infraestructura de red virtualizada que permita administrar servidores de manera remota y segura mediante SSH y Teleport, utilizando certificados digitales temporales y mecanismos de control de acceso.

## 2.2. Objetivos específicos

- Diseñar una topología de red utilizando máquinas virtuales.
- Configurar la comunicación entre los equipos del laboratorio.
- Implementar conexiones remotas mediante OpenSSH.
- Instalar y configurar Teleport.
- Administrar usuarios y diferentes niveles de acceso.
- Implementar certificados digitales de corta duración.
- Demostrar la grabación y reproducción de sesiones SSH.
- Administrar servicios mediante Docker.
- Realizar pruebas de conectividad y análisis del tráfico de red.
- Documentar el funcionamiento de la infraestructura.

---

# 3. Herramientas y tecnologías

| Herramienta | Aplicación en el proyecto |
|---|---|
| VirtualBox | Creación y administración de máquinas virtuales. |
| Ubuntu Server | Sistema operativo de los servidores. |
| Windows | Equipo cliente para la administración remota. |
| OpenSSH | Implementación de conexiones remotas tradicionales. |
| Teleport Community Edition | Administración centralizada de accesos y sesiones. |
| Docker | Implementación de servicios mediante contenedores. |
| Docker Compose | Configuración y administración de contenedores. |
| Nginx | Implementación de un servidor web. |
| Node.js | Desarrollo de una aplicación web sencilla. |
| Uptime Kuma | Monitoreo de la disponibilidad de los servicios. |
| Wireshark | Captura y análisis del tráfico de red. |
| Nmap | Identificación de equipos y puertos abiertos. |
| GitHub | Documentación y control de versiones del proyecto. |

## 3.1. Conceptos principales

### SSH (Secure Shell)

SSH es un protocolo que permite acceder y administrar equipos de manera remota mediante una conexión cifrada.

En nuestro proyecto se utilizará para establecer comunicación entre el equipo cliente y los servidores Ubuntu.

### Teleport

Teleport es una plataforma que permite administrar el acceso a diferentes recursos informáticos de manera centralizada.

Entre sus principales características se encuentran los certificados temporales, la administración de usuarios, el control de permisos y la grabación de sesiones.

### Certificados digitales de sesión

Son credenciales digitales que permiten respaldar la identidad de un usuario durante un periodo determinado.

Una vez vencido el certificado, el usuario deberá renovar sus credenciales para establecer una nueva conexión.

### Autenticación multifactor (MFA)

Es un mecanismo de seguridad que permite verificar la identidad de un usuario mediante más de un factor de autenticación.

Se utilizará como una medida adicional de seguridad para acceder a Teleport.

### Control de acceso por roles (RBAC)

Permite asignar diferentes permisos a los usuarios de acuerdo con sus funciones dentro de una organización.

En nuestro laboratorio tendremos administradores, operadores y auditores.

### Auditoría de sesiones

Permite registrar información relacionada con los accesos y las sesiones realizadas por los usuarios.

Teleport será utilizado para consultar estos registros y reproducir las sesiones SSH grabadas.

### Contenedorización

Es una tecnología que permite ejecutar aplicaciones y servicios en entornos aislados.

Utilizaremos Docker para implementar servicios que posteriormente serán administrados mediante conexiones remotas.

---

# 4. Diseño de la infraestructura

## 4.1. Descripción del escenario

Se propone utilizar una computadora con Windows y dos máquinas virtuales con Ubuntu Server.

La primera máquina virtual estará destinada a la instalación de Teleport, mientras que la segunda funcionará como servidor de recursos y aplicaciones.

Windows será utilizado como equipo cliente para acceder a los servidores y realizar las pruebas correspondientes.

## 4.2. Topología de red propuesta

```mermaid
flowchart TD
    A["Windows - Equipo cliente"]
    B["Red privada Host-only"]
    C["VM 01 - Ubuntu Server - Teleport"]
    D["VM 02 - Ubuntu Server - SSH y Docker"]

    A --> B
    B --> C
    B --> D

    D -->|Túnel seguro| C

    D --> E["Nginx"]
    D --> F["Node.js"]
    D --> G["Uptime Kuma"]
```

La topología presentada corresponde al diseño propuesto para el proyecto. Su funcionamiento será verificado durante la implementación.

## 4.3. Configuración de las máquinas virtuales

| Recurso | Servidor Teleport | Servidor de servicios |
|---|---|---|
| Sistema operativo | Ubuntu Server 24.04 LTS | Ubuntu Server 24.04 LTS |
| Procesadores | 2 vCPU | 2 vCPU |
| Memoria RAM | 2 GB | 2 GB |
| Almacenamiento | 25 GB | 25 GB |
| Adaptadores | NAT y Host-only | NAT y Host-only |

Los recursos podrán ajustarse de acuerdo con las características de la computadora anfitriona.

## 4.4. Configuración de red

Utilizaremos dos adaptadores de red para cada máquina virtual.

### Adaptador NAT

Permitirá que las máquinas virtuales tengan acceso a Internet para instalar programas, descargar paquetes y realizar actualizaciones.

### Adaptador Host-only

Permitirá establecer una comunicación privada entre Windows y las máquinas virtuales sin necesidad de exponer directamente los servidores a Internet.

Esta red será utilizada para las conexiones SSH y el acceso a Teleport.

## 4.5. Direccionamiento IP propuesto

| Dispositivo | Dirección IP |
|---|---|
| Windows | 192.168.56.1 |
| Servidor Teleport | 192.168.56.10 |
| Servidor de servicios | 192.168.56.20 |
| Máscara de subred | 255.255.255.0 |
| Dirección de red | 192.168.56.0/24 |

Las máquinas virtuales utilizarán direcciones IP estáticas en la red privada para facilitar su identificación y administración.

## 4.6. Protocolos y puertos

| Servicio | Puerto propuesto | Protocolo |
|---|---|---|
| OpenSSH | 22 | TCP |
| Teleport Proxy | 443 | HTTPS/TCP |
| Nginx | 8080 | HTTP/TCP |
| Node.js | 3000 | HTTP/TCP |
| Uptime Kuma | 3001 | HTTP/TCP |
| DNS | 53 | TCP/UDP |

Las direcciones IP y los puertos serán verificados durante la implementación.

---

# 5. ESCENARIO 1: IMPLEMENTACIÓN DE SSH TRADICIONAL

## 5.1. Descripción del escenario

Se implementará OpenSSH en un servidor Ubuntu para establecer conexiones remotas desde Windows.

Este escenario nos permitirá comprender el funcionamiento básico de SSH antes de utilizar Teleport.

## 5.2. Actividades previstas

1. Instalación de OpenSSH.
2. Configuración del servidor SSH.
3. Creación de usuarios Linux.
4. Conexión remota desde Windows.
5. Autenticación mediante contraseñas y claves.
6. Ejecución de comandos remotos.
7. Verificación del funcionamiento.

## 5.3. Resultado esperado

Establecer una conexión remota segura entre Windows y Ubuntu, permitiendo administrar el servidor mediante una terminal.

## 5.4. Implementación y evidencias

Pendiente de desarrollo.

---

# 6. ESCENARIO 2: IMPLEMENTACIÓN DE TELEPORT

## 6.1. Descripción del escenario

Se instalará Teleport Community Edition en una máquina virtual Ubuntu, la cual funcionará como plataforma central de administración de accesos.

El segundo servidor Ubuntu será incorporado a Teleport como recurso administrado.

## 6.2. Componentes principales

| Componente | Función |
|---|---|
| Auth Service | Administrar usuarios, identidades y certificados. |
| Proxy Service | Gestionar las conexiones hacia los recursos. |
| SSH Service | Permitir el acceso remoto a los servidores registrados. |
| Audit Logs | Registrar eventos de autenticación y acceso. |
| Session Recording | Registrar las sesiones SSH. |

## 6.3. Funcionamiento propuesto

```mermaid
flowchart LR
    A["Usuario Windows"] --> B["Teleport Proxy"]
    B <--> C["Auth Service"]
    D["Servidor Ubuntu"] -->|Túnel seguro| B
    C --> E["Certificados y permisos"]
    C --> F["Auditoría"]
```

El usuario accederá a Teleport desde Windows. La plataforma verificará su identidad y permisos antes de permitir la conexión hacia el servidor Ubuntu.

## 6.4. Actividades previstas

1. Instalación de Teleport.
2. Configuración inicial del servidor.
3. Configuración del Auth Service y Proxy Service.
4. Configuración de certificados TLS.
5. Incorporación del servidor Ubuntu.
6. Acceso mediante el panel web.
7. Conexión mediante el cliente tsh.
8. Verificación de los recursos disponibles.

## 6.5. Resultado esperado

Administrar el acceso remoto al servidor Ubuntu mediante Teleport, utilizando una plataforma centralizada.

## 6.6. Implementación y evidencias

Pendiente de desarrollo.

---

# 7. ESCENARIO 3: CERTIFICADOS DIGITALES Y CONTROL DE ACCESO

## 7.1. Descripción del escenario

Se utilizarán los mecanismos de autenticación y autorización de Teleport para administrar el acceso de los usuarios mediante certificados temporales.

También se establecerán diferentes roles para restringir el acceso según las responsabilidades de cada usuario.

## 7.2. Funcionamiento de los certificados

```mermaid
flowchart LR
    A["Autenticación"] --> B["Certificado temporal"]
    B --> C["Acceso autorizado"]
    C --> D["Expiración"]
    D --> E["Nueva autenticación"]
```

El usuario deberá autenticarse para obtener un certificado digital con un periodo de vigencia determinado.

Una vez vencido el certificado, deberá renovar sus credenciales para establecer una nueva conexión.

## 7.3. Usuarios y roles propuestos

| Rol | Función |
|---|---|
| Administrador | Administrar servidores, usuarios y configuraciones. |
| Operador | Acceder a determinados recursos y consultar servicios. |
| Auditor | Consultar registros y grabaciones autorizadas. |

## 7.4. Permisos propuestos

| Permiso | Administrador | Operador | Auditor |
|---|---|---|---|
| Acceso SSH | Sí | Sí | No |
| Administrar usuarios | Sí | No | No |
| Administrar servicios | Sí | Limitado | No |
| Consultar auditoría | Sí | No | Sí |
| Reproducir sesiones | Sí | No | Sí |

Los permisos serán complementados mediante la configuración de las cuentas Linux.

## 7.5. Vigencia de los certificados

Se propone establecer certificados con diferentes periodos de duración para demostrar su funcionamiento.

| Usuario | Duración propuesta |
|---|---|
| Administrador | 30 minutos |
| Operador | 5 minutos |
| Auditor | 15 minutos |

Los tiempos podrán modificarse de acuerdo con la configuración y versión de Teleport utilizada.

## 7.6. Actividades previstas

1. Creación de usuarios.
2. Configuración de autenticación multifactor.
3. Creación de roles.
4. Configuración de certificados temporales.
5. Verificación del tiempo de vigencia.
6. Prueba de expiración de certificados.
7. Prueba de accesos autorizados y no autorizados.
8. Configuración de restricciones mediante el firewall de Ubuntu.

## 7.7. Resultado esperado

Demostrar que los usuarios únicamente pueden acceder a los recursos autorizados mediante credenciales válidas.

## 7.8. Implementación y evidencias

Pendiente de desarrollo.

---

# 8. ESCENARIO 4: GRABACIÓN Y AUDITORÍA DE SESIONES

## 8.1. Descripción del escenario

Se utilizará la funcionalidad de grabación de sesiones de Teleport para registrar las actividades realizadas durante una conexión SSH.

Posteriormente, un usuario auditor podrá consultar y reproducir una sesión grabada.

## 8.2. Información que se espera registrar

- Usuario que inició la sesión.
- Servidor al que accedió.
- Fecha y hora de inicio.
- Duración de la sesión.
- Actividad registrada en la terminal.
- Finalización de la conexión.

## 8.3. Actividades previstas

1. Acceder al servidor mediante Teleport.
2. Ejecutar actividades de administración.
3. Finalizar la conexión SSH.
4. Consultar los registros de acceso.
5. Identificar al usuario que realizó la sesión.
6. Reproducir la grabación correspondiente.

## 8.4. Resultado esperado

Demostrar que es posible identificar los accesos realizados y revisar la actividad registrada durante una sesión SSH.

## 8.5. Implementación y evidencias

Pendiente de desarrollo.

---

# 9. ESCENARIO 5: ADMINISTRACIÓN REMOTA DE SERVICIOS CON DOCKER

## 9.1. Descripción del escenario

Como complemento del proyecto, implementaremos servicios utilizando Docker y Docker Compose en el segundo servidor Ubuntu.

Estos servicios serán administrados remotamente mediante conexiones autorizadas a través de Teleport.

La finalidad es simular actividades de administración y mantenimiento dentro de una infraestructura empresarial.

## 9.2. Servicios propuestos

| Servicio | Tecnología | Función |
|---|---|---|
| Servidor web | Nginx | Publicar una página web del proyecto. |
| Aplicación web | Node.js | Implementar una aplicación demostrativa. |
| Monitoreo | Uptime Kuma | Supervisar la disponibilidad de los servicios. |

## 9.3. Arquitectura de servicios

```mermaid
flowchart TD
    A["Administrador Windows"]
    A --> B["Teleport"]
    B -->|Conexión SSH| C["Ubuntu Server"]
    C --> D["Docker Compose"]
    D --> E["Nginx"]
    D --> F["Node.js"]
    D --> G["Uptime Kuma"]
```

## 9.4. Actividades previstas

1. Instalación de Docker y Docker Compose.
2. Creación de los contenedores.
3. Configuración de puertos y redes Docker.
4. Implementación de los tres servicios.
5. Verificación del acceso desde Windows.
6. Administración de contenedores mediante Teleport.
7. Monitoreo de la disponibilidad de los servicios.

## 9.5. Demostración propuesta

Se accederá remotamente al servidor mediante Teleport para consultar el estado de los contenedores, detener temporalmente un servicio y posteriormente iniciarlo nuevamente.

Mediante Uptime Kuma se comprobará la interrupción y recuperación del servicio.

Finalmente, se revisará la grabación de la sesión realizada mediante Teleport.

## 9.6. Resultado esperado

Contar con servicios funcionales que puedan ser administrados y supervisados remotamente mediante Teleport.

## 9.7. Implementación y evidencias

Pendiente de desarrollo.

---

# 10. Comparación entre SSH tradicional y Teleport

| Característica | SSH convencional | Teleport |
|---|---|---|
| Comunicación cifrada | Sí | Sí |
| Administración remota | Sí | Sí |
| Certificados temporales | Configuración adicional | Integrado |
| Autenticación multifactor | Configuración adicional | Integrado |
| Administración centralizada | No por defecto | Sí |
| Control de acceso por roles | Configuración adicional | Integrado |
| Interfaz web | No por defecto | Sí |
| Grabación de sesiones | Herramientas adicionales | Integrado |

Mediante las pruebas prácticas buscamos identificar las diferencias entre una configuración básica de SSH y una infraestructura administrada mediante Teleport.

Teleport no reemplaza al protocolo SSH, sino que facilita la administración centralizada de accesos e incorpora mecanismos adicionales de autenticación, autorización y auditoría.

---

# 11. Actividades complementarias de redes

| Tema | Actividad propuesta |
|---|---|
| Direccionamiento IP | Configuración de una subred privada. |
| NAT | Verificación del acceso a Internet. |
| DNS | Resolución de nombres de los servidores. |
| Firewall | Restricción de conexiones y puertos. |
| SSH | Administración remota de servidores. |
| HTTPS | Acceso seguro al panel de Teleport. |
| Wireshark | Captura y análisis del tráfico SSH y TLS. |
| Nmap | Identificación de puertos disponibles. |
| Docker | Administración de servicios. |
| Monitoreo | Supervisión mediante Uptime Kuma. |

## 11.1. Análisis del tráfico de red

Se utilizará Wireshark para identificar las direcciones IP, los protocolos y los puertos utilizados durante las conexiones remotas.

También se analizará el tráfico SSH y HTTPS para observar las características de una comunicación cifrada.

## 11.2. Verificación de puertos

Se utilizará Nmap para identificar los puertos disponibles en los servidores del laboratorio y comprobar que correspondan a los servicios implementados.

Las pruebas serán realizadas únicamente sobre los equipos de nuestra infraestructura.

---

# 12. Pruebas y validación

Las siguientes pruebas serán realizadas durante la implementación del proyecto.

| N.º | Prueba | Resultado esperado | Estado |
|---|---|---|---|
| 01 | Conectividad entre equipos | Comunicación correcta | Pendiente |
| 02 | Acceso a Internet | Conexión mediante NAT | Pendiente |
| 03 | Conexión SSH | Acceso remoto correcto | Pendiente |
| 04 | Acceso a Teleport | Plataforma operativa | Pendiente |
| 05 | Registro del servidor | Recurso disponible | Pendiente |
| 06 | Autenticación multifactor | Identidad verificada | Pendiente |
| 07 | Certificado temporal | Credencial emitida | Pendiente |
| 08 | Expiración del certificado | Nueva conexión rechazada | Pendiente |
| 09 | Control de roles | Permisos aplicados | Pendiente |
| 10 | Acceso no autorizado | Conexión rechazada | Pendiente |
| 11 | Grabación de sesiones | Sesión registrada | Pendiente |
| 12 | Reproducción de sesiones | Grabación disponible | Pendiente |
| 13 | Servicios Docker | Contenedores operativos | Pendiente |
| 14 | Monitoreo | Servicios supervisados | Pendiente |
| 15 | Wireshark | Análisis del tráfico cifrado | Pendiente |
| 16 | Nmap | Identificación de puertos | Pendiente |

Los resultados obtenidos y las evidencias correspondientes serán incorporados después de ejecutar las pruebas.

---

# 13. Entregables del proyecto

## 13.1. Repositorio GitHub

Se utilizará GitHub para almacenar la documentación, los archivos de configuración, los scripts y las evidencias correspondientes.

Estructura propuesta:

```text
unidad04/
└── avance-trabajo-final/
    ├── README.md
    ├── documentacion/
    ├── teleport/
    ├── docker/
    │   └── compose.yaml
    ├── scripts/
    ├── evidencias/
    └── conclusiones.md
```

Las carpetas y archivos serán incorporados conforme avance la implementación.

## 13.2. Informe técnico

El informe final estará conformado por:

1. Portada.
2. Introducción.
3. Objetivos.
4. Herramientas y tecnologías.
5. Diseño de la infraestructura.
6. Configuración de red.
7. Implementación de SSH.
8. Implementación de Teleport.
9. Certificados digitales y usuarios.
10. Auditoría de sesiones.
11. Implementación de servicios Docker.
12. Pruebas y resultados.
13. Conclusiones.
14. Referencias bibliográficas.

## 13.3. Demostración práctica

Durante la presentación final se demostrará:

- La comunicación entre los equipos.
- El funcionamiento de SSH.
- El acceso remoto mediante Teleport.
- La utilización de certificados temporales.
- El control de usuarios y permisos.
- La grabación y reproducción de sesiones.
- La administración de servicios Docker.
- El monitoreo y análisis del tráfico de red.

---

# 14. Organización del equipo

La siguiente distribución de responsabilidades corresponde a una propuesta inicial de trabajo.

| Integrante | Responsabilidad propuesta |
|---|---|
| Jherson Martin Diaz Junco | Infraestructura virtual, redes y SSH. |
| Geraldine Ramos Zegarra | Teleport, certificados y seguridad. |
| Gian Piero Nau Morales Tisnado | Servicios Docker, auditoría y monitoreo. |

Todos los integrantes participarán en la implementación, documentación, pruebas y sustentación del proyecto.

---

# 15. Plan de trabajo

## Primera etapa: Planificación

- [x] Definición del tema.
- [x] Selección de herramientas.
- [x] Definición de objetivos.
- [x] Diseño conceptual de la topología.
- [x] Definición de los escenarios.
- [x] Elaboración del primer avance.

## Segunda etapa: Implementación

- [ ] Configuración de máquinas virtuales.
- [ ] Configuración de red.
- [ ] Instalación de OpenSSH.
- [ ] Instalación de Teleport.
- [ ] Configuración de usuarios y certificados.
- [ ] Implementación de auditoría.
- [ ] Configuración de servicios Docker.

## Tercera etapa: Validación y entrega

- [ ] Pruebas de conectividad.
- [ ] Pruebas de seguridad.
- [ ] Análisis del tráfico de red.
- [ ] Incorporación de evidencias.
- [ ] Elaboración del informe final.
- [ ] Demostración y sustentación.

Actualmente nos encontramos en la primera etapa del proyecto, correspondiente a la planificación y diseño de la infraestructura.

---

# 16. Resultados esperados

Esperamos obtener una infraestructura de red funcional que permita administrar servidores de manera remota utilizando SSH y Teleport.

El laboratorio deberá permitir gestionar usuarios, emitir certificados temporales, controlar los accesos, registrar sesiones y administrar servicios dentro de un entorno virtualizado.

Asimismo, esperamos comprender cómo se relacionan los protocolos de comunicación, la autenticación, el cifrado y la administración de recursos dentro de una infraestructura de red.

Los resultados definitivos serán registrados después de realizar las pruebas correspondientes.

---

# 17. Referencias bibliográficas

- Teleport. Documentación oficial. https://goteleport.com/docs/

- OpenSSH. Documentación oficial. https://www.openssh.com/

- Ubuntu Server. Documentación oficial. https://documentation.ubuntu.com/server/

- Oracle VirtualBox. Manual de usuario. https://www.virtualbox.org/manual/

- Docker. Documentación oficial. https://docs.docker.com/

- Wireshark. Documentación oficial. https://www.wireshark.org/docs/

- Nmap. Guía de referencia. https://nmap.org/book/man.html

- Uptime Kuma. Repositorio oficial. https://github.com/louislam/uptime-kuma

---

**Grupo 06 - Redes y Comunicación de Datos**

**Universidad La Salle - Arequipa, Perú**

Primer avance del proyecto final - 2026.
