# JetBrains

**Q1 Identificar la dirección IP del atacante ayuda a localizar el origen y a impedir nuevos ataques. ¿Cuál es la dirección IP del atacante?**
Se utiliza el filtro **http.request.method == POST** para buscar paquetes que hayan podido subir una webshell al servidor y se encuentra que el equipo con IP 23.158.56.196 a realizado una petición a **admin/pluginUpload.html** lo que sugiere que se ha sudido un archivo malicioso como si fuera un plugin al servidor<br>
<img width="1185" height="511" alt="Captura de pantalla 2026-12-13 123625" src="https://github.com/user-attachments/assets/2af5c968-cb60-4dbf-bbe8-f979209bd24c" /><br>

