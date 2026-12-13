# JetBrains

### Introducción

Durante un incidente de seguridad reciente, un atacante aprovechó con éxito una vulnerabilidad en nuestro servidor web, lo que le permitió subir webshells y obtener el control total del sistema. El atacante utilizó el servidor web comprometido como punto de partida para llevar a cabo otras actividades maliciosas, incluida la manipulación de datos.

Como parte de la investigación, se te proporciona una captura de paquetes (PCAP) del tráfico de red durante el ataque para reconstruir la cronología del mismo e identificar los métodos utilizados por el atacante. El objetivo es determinar el punto de entrada inicial, las herramientas y técnicas del atacante, y el alcance de la intrusión.<br>

---

**Q1 Identificar la dirección IP del atacante ayuda a localizar el origen y a impedir nuevos ataques. ¿Cuál es la dirección IP del atacante?**<br><br>
Se utiliza el filtro **http.request.method == POST** para buscar paquetes que hayan podido subir una webshell al servidor y se encuentra que el equipo con IP 23.158.56.196 ha realizado una petición a **admin/pluginUpload.html** lo que sugiere que se ha subido un archivo malicioso como si fuera un plugin al servidor, por ello, se identifica esta dirección IP como origen de la actividad sospechosa.<br>
<img width="1185" height="511" alt="Captura de pantalla 2026-12-13 123625" src="https://github.com/user-attachments/assets/2af5c968-cb60-4dbf-bbe8-f979209bd24c" /><br>

**Q2 Para detectar posibles aprovechamientos de vulnerabilidades, ¿qué versión de nuestro servicio de servidor web se está ejecutando?**<br><br>
Con el filtro **http && ip.addr==172.31.25.119 && ip.addr==23.158.56.196** se busca el tráfico http relacionado con el servidor y el atacante, al realizar un seguimiento del flujo HTTP (Follow HTTP Stream), se observa que la versión del servidor es la **2023.11.3**<br>
<img width="1361" height="443" alt="image" src="https://github.com/user-attachments/assets/d1c6c153-9d1b-444a-97e2-b681671d05af" /><br>


**Q3 Una vez identificada la versión de nuestro servicio de servidor web, ¿qué número CVE corresponde a la vulnerabilidad que aprovechó el atacante?**<br><br>
Tras realizar una búsqueda sobre subidas de webshell relacionadas con la versión del servidor afectado, se encuentra que el CVE que corresponde a este ataque es el **CVE-2024-27198**<br>
<img width="1542" height="832" alt="image" src="https://github.com/user-attachments/assets/a20d384f-45d4-472c-9eb6-07b5ae46a659" /><br>

**Q4 ¿Qué nombre de usuario y contraseña utilizó el atacante para autenticarse correctamente en el servidor de TeamCity mediante la autenticación básica HTTP?**<br><br>
En la primera búsqueda, con **http.request.method == POST** también se había localizado una petición sospechosa hacia **/hax?jsp=/app/rest/users;.jsp** lo que podría indicar un intento de inicio de sesión, por lo que utilizando el mismo filtro se realiza seguimiento del flujo del paquete sospechoso y se observa que el atacante utilizó las credenciales **"username": "c91oyemw", "password": "CL5vzdwLuK"** para autenticarse<br>
<img width="793" height="554" alt="Captura de pantalla 2026-12-13 130339" src="https://github.com/user-attachments/assets/7c28bbf6-c636-44e4-ab2a-1e547db5343c" /><br>

**Q5 El atacante subió un webshell para asegurarse el acceso al sistema. ¿Cómo se llama el archivo que subió el atacante?**<br><br>
Analizando el primer paquete encontrado en la primera pregunta, ya que sabemos que este se utilizó para subir un archivo, se encuentra que el nombre de este archivo es **NSt8bHTg.zip**<br>
<img width="1253" height="531" alt="Captura de pantalla 2026-12-13 130909" src="https://github.com/user-attachments/assets/a0d22a23-3c38-4736-8671-10e0d725a992" /><br>

**Q6 ¿Cuándo ejecutó el atacante su primer comando a través del webshell?**<br><br>
Buscando entre los paquetes siguientes después de la subida del webshell, se observa que se realizó una petición http a la webshell subida, lo que indica una posible ejecución de comando, confirmamos esto, al observar, como se ve en la imagen que se ejecutó el comando **cmd=ls**, con esto confirmamos que este paquete fue el primero que ejecutó un comando a través de la webshell, el cual fue realizado en la fecha **2024-06-30 08:03**<br>
<img width="1821" height="726" alt="image" src="https://github.com/user-attachments/assets/630987a7-399a-4579-98fb-6940d2b48fe0" /><br>

**Q7 El atacante manipuló un archivo de texto que contenía las credenciales del usuario administrador del servidor web. ¿Qué nombre de usuario y contraseña nuevos introdujo el atacante en el archivo?**<br><br>
Aprovechando el filtro **http.request.uri contains "NSt8bHTg"** se realiza un seguimiento de los paquetes que incluyen peticiones realizadas a la webshell, con ello se observa que gracias a **ls** el atacante encuentra el archivo **creds.txt** que contiene las credenciales y con un **cat** observa su contenido, para posteriormente a través de un **echo** añadir las credenciales **a1l4m:youarecompromised** al archivo<br>
<img width="771" height="62" alt="Captura de pantalla 2026-12-13 132338" src="https://github.com/user-attachments/assets/f6ae8393-c90b-4738-949e-1730479cd12e" /><br>


**Q8 La pregunta 7 mostraba al atacante escribiendo credenciales falsas en el archivo Creds.txt. ¿Qué subtécnica de MITRE ATT&CK (familia «Manipulación de datos») describe esa acción específica de escritura en un archivo?**<br><br>
El atacante ha manipulado un archivo almacenado en el servidor, buscando en MITRE ATT&CK se encuentra que la subtécnica que corresponde a esta acción es la **T1565.001** llamada **Stored data manipulation**<br>
<img width="396" height="287" alt="image" src="https://github.com/user-attachments/assets/60bba9de-63e3-434b-8296-bd3dd2998917" /><br>

**Q9 Inmediatamente después de obtener un shell, el atacante ejecutó un comando de Docker que montó el sistema de archivos del host y se conectó a él mediante chroot, lo que le proporcionó acceso completo al host. ¿Cuál fue ese comando exacto? (NO incluyas el prefijo «cmd=» que aparece en el cuerpo de la solicitud HTTP).**<br><br>
Usando el mismo comando utilizado anteriormente,**http.request.uri contains "NSt8bHTg"**, se observan los siguientes comandos que ejecutó el atacante, entre ellos utilizó **docker run --rm -it -v /:/host ubuntu chroot /host** para montar el sistema de archivos del host y conectarse a él<br>
<img width="562" height="66" alt="Captura de pantalla 2026-12-13 133542" src="https://github.com/user-attachments/assets/8de563ac-2158-443e-8890-22fea31b33e3" />
