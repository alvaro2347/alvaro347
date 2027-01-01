# Laboratorio de Operaciones SOC

## Introducción

Este proyecto consiste en el diseño e implementación de un laboratorio de ciberseguridad orientado a la simulación de un entorno de trabajo de un SOC (Security Operations Center), con el objetivo de poner en práctica los procesos de detección, análisis, investigación y respuesta ante incidentes de seguridad.

A diferencia de un laboratorio centrado exclusivamente en la protección de infraestructuras y redes, este entorno estará enfocado en el trabajo operativo de un analista SOC, reproduciendo situaciones en las que es necesario identificar comportamientos sospechosos, analizar evidencias, determinar el alcance de una amenaza y aplicar medidas de respuesta.

Para ello, se desplegará un entorno virtualizado compuesto por diferentes máquinas que desempeñarán funciones específicas:

SIEM – Splunk Enterprise: centralización y análisis de eventos, creación de reglas de detección mediante SPL, correlación de actividad sospechosa y generación de alertas.

Monitorización de Endpoints – Sysmon: recopilación de telemetría detallada de sistemas Windows, incluyendo creación de procesos, conexiones de red y otras actividades relevantes para la investigación.

EDR – LimaCharlie: monitorización de endpoints, investigación de comportamientos sospechosos y aplicación de acciones de respuesta.

SOAR – Shuffle: automatización de tareas de análisis, enriquecimiento de indicadores y ejecución de flujos de trabajo.

Gestión de incidentes – TheHive: gestión de incidentes, registro de evidencias, documentación de investigaciones y seguimiento de las tareas de respuesta.

Simulación de ataque – Kali Linux: generación controlada de actividad potencialmente maliciosa para comprobar la capacidad de detección y respuesta del laboratorio.

El laboratorio seguirá un flujo de trabajo basado en situaciones reales de un SOC:

Simulación de actividad sospechosa sobre los sistemas monitorizados.

Recopilación y centralización de eventos.

Detección de comportamientos anómalos mediante reglas y consultas SIEM.

Investigación y análisis de las alertas generadas.

Clasificación del incidente y determinación de su criticidad.

Automatización de tareas de enriquecimiento y gestión.

Aplicación de medidas de contención y respuesta cuando corresponda.

Documentación de evidencias, conclusiones y medidas correctivas.

Asimismo, las detecciones desarrolladas se relacionarán con el framework MITRE ATT&CK, permitiendo identificar las técnicas y tácticas utilizadas en cada escenario. También se trabajará en la identificación de falsos positivos y en el ajuste de las reglas para mejorar la calidad de las alertas.

## Objetivos del proyecto

Los principales objetivos de este laboratorio son:

Adquirir experiencia práctica en el funcionamiento de un SOC.

Desarrollar habilidades de detección y análisis mediante un SIEM.

Investigar actividad sospechosa en endpoints Windows.

Comprender los procesos de triaje, clasificación y gestión de incidentes.

Desarrollar automatizaciones mediante herramientas SOAR.

Practicar procedimientos de contención y respuesta ante amenazas.

Documentar investigaciones siguiendo una metodología estructurada.

Construir un conjunto de detecciones propias y relacionarlas con MITRE ATT&CK.

El resultado final será un entorno de laboratorio integrado, acompañado de reglas de detección, dashboards, playbooks de automatización e informes de incidentes investigados y resueltos, que permita demostrar competencias técnicas relacionadas con los puestos de SOC Analyst L1/L2.

## Infraestructura del laboratorio

El laboratorio estará compuesto por cuatro máquinas virtuales, desplegadas mediante VirtualBox. Cada una tendrá una función específica dentro del entorno SOC.

La primera será una máquina Ubuntu Server que alojará el SIEM Splunk Enterprise, esta se llamará SOC-SIEM. La segunda será un equipo Windows 10, cuyos eventos y actividad se monitorizarán mediante Sysmon y LimaCharlie, esta se llamará SOC-ENDPOINT. La tercera será otra máquina Ubuntu Server, que alojará las herramientas Shuffle y TheHive para la automatización y gestión de incidentes, esta se llamará SOC-SOAR. Finalmente, la cuarta máquina utilizará Kali Linux y se empleará para realizar simulaciones controladas de ataques y validar las capacidades de detección y respuesta del laboratorio, esta se llamará SOC-ATTACKER.

Se crea una red interna en VirtualBox para permitir la comunicación entre las distintas máquinas virtuales que componen la infraestructura del laboratorio. Posteriormente, se configura el adaptador de red de cada máquina virtual para conectarlo a dicha red interna.<br>
<img width="539" height="259" alt="image" src="https://github.com/user-attachments/assets/96af1376-1d84-4c7a-b8ec-a8a4c320ae92" /><br>

Adicionalmente, se incorpora un segundo adaptador de red en modo NAT a cada máquina virtual, con el objetivo de proporcionarles acceso a Internet cuando sea necesario. De esta manera, la red interna se reserva para las comunicaciones entre los distintos componentes del laboratorio, mientras que el adaptador NAT permite la conexión con redes externas.<br>
<img width="537" height="242" alt="image" src="https://github.com/user-attachments/assets/b3e802b7-6240-4d54-bbc1-d14530aa723a" /><br>
