# REvil - GOLD SOUTHFIELD

### Introducción

Eres un Threat Hunter que trabaja para una consultora de ciberseguridad. Uno de tus clientes se ha visto afectado recientemente por un ataque de ransomware que ha provocado el cifrado de varios ordenadores de sus empleados. 
Los usuarios afectados han informado de que han encontrado una nota de rescate en su escritorio y de que el fondo de pantalla ha cambiado. 
Se te ha encomendado la tarea de utilizar Splunk SIEM, que contiene los registros de eventos de Sysmon de uno de los ordenadores cifrados, para extraer toda la información posible.<br>

---

**Q1 Para empezar con tu investigación, ¿puedes identificar el nombre del archivo de la nota que dejó el ransomware?**<br><br>
Para localizar el archivo, se filtra por el ID de evento 11 de Sysmon, que registra la creación de archivos y se utiliza el comando **stats count** para agrupar los eventos por el campo **winlog.event_data.TargetFilename**, pudiendo así observar cuántas veces se ha creado un archivo y en qué ruta, así se observa que se ha creado el archivo **5uizv5660t-readme.txt** en múltiples rutas, por lo que se llega a la conclusión de que es el archivo que dejó el ransomware<br>
<img width="752" height="909" alt="Captura de pantalla 2026-12-17 123307" src="https://github.com/user-attachments/assets/b87a27ff-15a3-4a1e-a685-e5f059820bca" /><br>

**Q2 Una vez identificada la nota de rescate, el siguiente paso es localizar su origen. ¿Cuál es el ID de proceso del ransomware que probablemente esté implicado?**<br><br>
Se filtran los eventos para mostrar únicamente aquellos cuya ruta contiene el archivo **5uizv5660t-readme.txt**. A continuación, se agrupan por el identificador del proceso (ProcessId) que realizó la creación del archivo. De esta forma, se observa que el PID asociado es **5348**<br>
<img width="1828" height="291" alt="Captura de pantalla 2026-12-17 124330" src="https://github.com/user-attachments/assets/2c43de84-b92a-4ff8-8ac8-25669c6b4be6" /><br>

**Q3 Una vez determinado el ID del proceso del ransomware, el siguiente paso lógico es localizar su origen. ¿Dónde podemos encontrar el archivo ejecutable del ransomware?**<br><br>
Partiendo de la consulta utilizada anteriormente, además de agrupar por ID de proceso, se agrupan por la ruta del ejecutable (Image) que ha generado el proceso, de esta forma, se identifica que la ruta del ejecutable es **C:\Users\Administrator\Downloads\facebook assistant.exe**<br>
<img width="1249" height="297" alt="Captura de pantalla 2026-12-17 124439" src="https://github.com/user-attachments/assets/b99431f3-ffd8-4558-862e-16fa817769b7" /><br>

**Q4 Ahora que ya has localizado la ubicación del archivo ejecutable del ransomware, profundicemos un poco más. Es una táctica habitual que el ransomware interfiera en los métodos de recuperación del sistema. ¿Puedes identificar el comando que se utilizó con este fin?**<br><br>
Se filtra por el ID de evento 1 de Sysmon, que registra la creación de procesos. En Windows, este tipo de actividad puede llevarse a cabo mediante **PowerShell**, por lo que se filtran los eventos cuya línea de comandos contiene la palabra **PowerShell**. A continuación, se agrupan los resultados por el campo **winlog.event_data.CommandLine** para visualizar de forma más sencilla los comandos ejecutados y cuántas veces se ha ejecutado cada uno.
De esta forma, se identifica la ejecución de un comando de **PowerShell** cuyo contenido está codificado en Base64.<br>
<img width="1325" height="292" alt="Captura de pantalla 2026-12-17 124808" src="https://github.com/user-attachments/assets/dfcd924c-0bd4-4656-8ca1-bc6105473dc9" /><br>
Se utiliza la herramienta en línea **CyberChef** para decodificar el comando encontrado, con esto se descubre que el comando utilizado es **Get-WmiObject Win32_Shadowcopy | ForEach-Object { $_.Delete(); }**<br>
<img width="2049" height="721" alt="Captura de pantalla 2026-12-17 124843" src="https://github.com/user-attachments/assets/efc08623-2061-49fa-811f-cc9750dfcfce" /><br>

**Q5 A medida que seguimos el rastro del ransomware, es necesario realizar una verificación más exhaustiva. ¿Podrías facilitarnos el hash SHA-256 del archivo ejecutable del ransomware para compararlo con las firmas maliciosas conocidas?**<br><br>
Se filtran los eventos cuya ruta de ejecutable (Image) contiene el nombre del ejecutable del ransomware. A continuación, se agrupan los resultados por el campo **winlog.event_data.Hashes** para visualizar fácilmente los hashes asociados al archivo ejecutable. De esta forma, se identifica que el hash SHA-256 correspondiente es **B8D7FB4488C0556385498271AB9FFFDF0EB38BB2A330265D9852E3A6288092AA**.<br>
<img width="1441" height="290" alt="Captura de pantalla 2026-12-17 130729" src="https://github.com/user-attachments/assets/25fab759-25fb-4e2e-8a75-5aa092714db3" /><br>

**Q6 Queda un aspecto fundamental: identificar el canal de comunicación del atacante. ¿Puedes aprovechar la inteligencia sobre amenazas y los indicadores de compromiso (IoC) conocidos para localizar el dominio «onion» del autor del ransomware?**<br><br>
Se sube el Hash encontrado al Sandbox **Any.Run**, descubriendo así que el dominio del autor del ransomware es **aplebzu47wgazapdqks6vrcv6zcnjppkbxbr6wketf56nf6aq2nmyoyd.onion**
