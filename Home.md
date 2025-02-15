# Laboratorio de Redes: Wiki


## Introduccion

Este laboratorio tiene como objetivo la configuración y simulación de una red SOHO (Small Office, Home Office) para permitir la conexión de múltiples dispositivos a la plataforma de streaming Netflix a través de Cisco Packet Tracer. La red incluirá tanto conexiones cableadas como inalámbricas, con dispositivos de gestión de red como routers y switches.

## Objetivos

- Diseñar e implementar una red SOHO que cumpla con las necesidades del cliente.
- Utilizar de manera adecuada los dispositivos de getion de red.
- Verificar la conexión entre el servicio web y el dispositivo del cliente.
- Conectar con el medio apropiada los diferentes dispositivos.
- Reflexionar las ventajas y desventajas de la solucion propuesta.

## Diseño y Configuracion de la Red

Para la primera parte de este laboratorio, se nos encarga la elaboración de una red SOHO para la clienta Anita Perez y su familia. Una red SOHO se caracteriza por ser una red de area local (LAN) la cual se implementa para que los dispositivos de los consumidores tengan una interconexion funcional entre ellos, y tambien darle acceso a todos estos dispositivos a un Gateway que los permita conectarse a internet. Esta red es la que permite, por ejemplo, la conexion a una impresora de manera inalambrica desde tu computador personal. Conecta pocos dispositivos y no muestra una estructura tan estricta como una red empresarial que requiere cableado estructurado para su manutencion y seguridad.

Estas redes normalmente son compuestas por un router, el cual funciona como el enlace de la red LAN a una red de area amplia (WAN) por medio de una direccion IP que se denomina "default gateway" ya que es el punto unico de acceso a la red LAN y el lugar por donde se transmite o recibe informacion del internet. Este router se conecta a un switch que pueda gestionar el flujo de comunicacion entre dispositivos conectados de forma cableada. El switch nos ofrece ya el primer punto de interconexion de nuestros dispositivos, que por medio de cables UTP pueden conectarse directamente al switch y acceder a internet, esto suele ser muy util para conectar computadores de torre o impresoras a la red local. Para el resto de dispositivos, que utilizan medios inalambricos para la conexion a la red, se agrega un access-point que transmita la informacion por WiFi. Un ejemplo concreto podria ser un laptop o un celular.

## Topología de la Red

![image](https://github.com/user-attachments/assets/3d4d8625-b065-4e04-8d19-a51b2ebbab2d)


La red utiliza una topología de estrella, donde todos los dispositivos están conectados a un switch central, que a su vez está vinculado al router. Esta configuración facilita la administración, mejora la seguridad y optimiza la comunicación entre dispositivos. Como se puede ver en la imagen, la topologia logica generada al conectar los componentes se asimila a una red de topologia estrella, donde todos los nodos terminales estan conectados a un nodo intermedio que en este caso es el switch, el cual separa los dominios de colision de la red, Este switch va a su vez conectado a un router, lo cual encapsula la red SOHO como un dominio de multidifusion y le da un gateway hacia el internet.

![image](https://github.com/user-attachments/assets/88d8491e-da63-4d47-9d15-f74a6b8c7249)

Y para el servidor se emplea una red local muy simplificada con un servicio web que provee la informacion en la pagina y un servidor DNS que asocia las direcciones logicas de algo en internet con las direcciones url ingresadas.

## Configuracion de los dispositivos de gestion de red

### Router (SOHO)

La configuracion del router tiene dos partes, la conexion serial nos permite conectar la red LAN a una red WAN, mientras que la FastEthernet nos deja conectar nuestros dispositivos cableados a la red.

* Serial0/3/0: - direccion IPv4 40.40.40.1 - subnet mask 255.0.0.0
* FastEthernet0/0: - direccion IPv4 10.10.10.0 - subnet mask 255.0.0.0

### Switch

El switch utilizado en esta red SOHO permite la interconexión entre múltiples dispositivos cableados dentro de la LAN.

* Habilitación de puertos: Todos los puertos FastEthernet están habilitados para la conexión de dispositivos.

### Access Point

El punto de acceso inalámbrico permitirá la conexión de dispositivos como laptops, teléfonos móviles y tablets a la red SOHO. La configuración se basa en:

* Puerto 0: Conecta a un puerto FastEthernet del Switch.
* Puerto 1: Puerto en el que se reciben y transmiten infromacion inalambrica.

** SSID: "Default"

### Servidor DHCP

El servidor DHCP asignará direcciones IP dinámicamente a los dispositivos conectados a la red. Su configuración incluye:

* Dirección IP: 10.10.10.2 - Subnet mask 255.0.0.0
* Rango de asignación: 10.10.10.10 - 10.10.10.100
* Default Gateway: 10.10.10.1

## Configuración del Servidor

### Router (Netflix)

* Serial0/3/0: - direccion IPv4 40.40.40.2 - subnet mask 255.0.0.0
* FastEthernet0/0: - direccion IPv4 20.20.20.0 - subnet mask 255.0.0.0

### Servidor Web

El servidor web simulado en Packet Tracer proporcionará acceso a la plataforma de streaming. Su configuración incluye:

* Direccion IPv4 20.20.20.1 - subnet mask 255.0.0.0
* DNS Server: 20.20.20.2
* Default Gateway: 20.20.20.0

* Puerto de servicio: 80 (HTTP)

Contenido web alojado: Página principal de Netflix simulada.

### Servidor DNS

El servidor DNS traduce las direcciones URL en direcciones IP. Su configuración incluye:

* Dirección IPv4: 20.20.20.2 - Subnet mask 255.0.0.0

* Entradas DNS:

** netflix.com → 20.20.20.1

## Protocolos Utilizados

En esta configuración de red, se emplean varios protocolos fundamentales para garantizar la conectividad y seguridad:

* TCP/IP: Protocolo principal de comunicación en redes.

* DHCP: Asignación dinámica de direcciones IP a dispositivos.

* DNS: Traducción de nombres de dominio a direcciones IP.

* HTTP: Protocolo de comunicación para el acceso al servidor web.

* HTTPS: Para conexiones seguras al servidor web.

* STP (Spanning Tree Protocol): Para evitar bucles en la red conmutada.

## Pruebas y Verificación

Para garantizar el correcto funcionamiento de la red, se realizarán las siguientes pruebas:

* Prueba de conectividad: Se utilizará el comando ping desde los dispositivos de la red hacia el servidor web y el router.

* Prueba de acceso a la web: Se abrirá un navegador en un PC cliente y se ingresará la URL netflix.com para verificar la resolución DNS y el acceso al servidor.

* Prueba de conexión WiFi: Se conectará un dispositivo inalámbrico al SSID configurado y se verificará su conectividad con la red.

## Reflexión sobre la Solución

### Ventajas

* Simplicidad y facilidad de implementación: La red SOHO diseñada es sencilla y fácil de configurar.
* Conectividad tanto cableada como inalámbrica: Permite la conexión de diferentes tipos de dispositivos.


### Desventajas

* Limitaciones en escalabilidad: Al ser una red SOHO, no está diseñada para manejar un gran número de dispositivos simultáneamente.
* Dependencia del hardware: La falla del router o switch puede afectar toda la conectividad de la red.

## Conclusión

Este laboratorio permitió diseñar, configurar y simular una red SOHO funcional para la clienta Anita Pérez, asegurando la interconexión de los dispositivos y el acceso a servicios en Internet. Además, permitió a los participantes familiarizarse con el uso de Cisco Packet Tracer y aplicar conceptos fundamentales de redes, como la configuración de dispositivos de gestión de red y la implementación de protocolos de comunicación.

## Referencias

* [Creación de una red sencilla con Packet Tracer, Cisco] Obtenido de
(https://contenthub.netacad.com/legacy/I2IoT/2.0/es/course/files/1.1.2.5%20Packet%20Tracer%20-%20Create%20a%20Simple%20%20Network%20Using%20Packet%20Tracer.pdf)
* [¿Qué es una LAN?, Cloudflare] Obtenido de
(https://www.cloudflare.com/es-es/learning/network-layer/what-is-a-lan/)

# Actas de Reunion

## Acta de Reunion Inicial
* Fecha: 30 de agosto de 2025
* Hora: 6:00 PM – 7:00 PM
* Lugar: Sala de Reuniones / Teams
* Asistentes:
•	Simon Montoya
•	Juan Felipe Cepeda
•	Santiago Prieto
### Orden del Día:
1.	Introducción del proyecto
2.	Distribución de tareas
### Desarrollo de la Reunión:
•	Se discutió la introducción del proyecto y se asignaron tareas a los miembros del equipo.
•	Felipe Cepeda se encargara de las investigaciones sobre el proyecto en Cisco Packet Tracer
•	Santiago Prieto coordinara las reuniones de seguimiento e investigaciones del proyecto (redes, topologias y solcuion)
•	Simon Montoya  coordinara todo lo pertienente con Github
### Conclusiónes de la Reunion:
•	Completar todas las investigaciones previas a la proxima reunion programada
•	Próxima reunión programada para el 2 de febrero de 2025.
________________________________________
##Acta de Reunion de Seguimiento
* Fecha: 2 de febrero de 2025
* Hora: 2:00 PM - 4:00 PM
* Lugar: Sala de Reuniones / Teams
* Asistentes:
•	Simon Montoya
•	Juan Felipe Cepeda
•	Santiago Prieto
### Orden del Día:
1.	Revisión del progreso desde la última reunión
2.	Actualización de tareas y asignación de nuevas tareas
3.	Discusión sobre desafíos y problemas encontrados
4.	Planificación de la próxima reunión
### Revisión del Progreso
•	Felipe Cepeda presentó el estado actual del desarrollo de la red en Cisco Packet Tracer.
•	Simon Montoya expuso sobre las redes y topologias de red elegidas para la efectividad de la solucion.
•	Santiago Prieto reportó sobre el avance en la documentación del proyecto y los detalles del informe.
### Actualización de Tareas
•	Felipe Cepeda: Continuar con la configuración de los dispositivos de red y preparar una demostración para la próxima reunión.
•	Simon Montoya: Crear un html interactivo para Netflix.
•	Santiago Prieto: Completar la secciones del informe y agregar mejoras visuales.
### Desafíos y Problemas Encontrados
•	Problema con la Conectividad: Se identificó un problema con la conectividad entre el PC y el servidor. Felipe Cepeda investigará la causa y propondrá una solución.
•	Documentación Incompleta: Se observó que la documentación del informe necesita más detalles sobre los protocolos de red. Santiago Prieto trabajará en ello.
### Planificación de la Próxima Reunión
•	Fecha: 10 de Febrero de 2025
•	Hora: 7:00 PM
•	Lugar: Sala de Reuniones / Teams
### Temas a Tratar en la Próxima Reunión:
•	Revisión de las soluciones propuestas para los problemas técnicos.
•	Presentación de la versión final del informe.
•	Preparación para la presentación final del proyecto.
### Conclusiones:
•	Cada miembro del equipo debe cumplir con las tareas asignadas antes de la próxima reunión.
________________________________________
## Acta de Reunion de Cierre
* Fecha: 14 de agosto de 2025
* Hora: 6:00 PM – 7:00 PM
* Lugar: Sala de Reuniones / Teams
* Asistentes:
•	Simon Montoya
•	Juan Felipe Cepeda
•	Santiago Prieto
### Orden del Día:
1.	Revisión de los objetivos del proyecto
2.	Evaluación de resultados y entregables
3.	Cierre del Proyecto
### Revisión de los Objetivos del Proyecto
•	Objetivo Principal: Implementar una red que permita a Fernando Pérez y su familia navegar por el sitio web de Netflix sin problemas.
•	Estado Actual: El proyecto ha cumplido con los objetivos establecidos. El sitio web es accesible desde todos los dispositivos de la red.
### Evaluación de Resultados y Entregables
•	Configuración de la Red: Se completó la configuración de la red en Cisco Packet Tracer y se probó con éxito.
•	Documentación: El informe del reto y las actas de reuniones están completas y publicadas en el Wiki.
•	Presentación Final: El video de presentación se realizó en los tiempos asignados.
### Entregables Aprobados:
•	Documento final del informe
•	Actas de reuniones
•	Video de presentación
### Cierre del Proyecto y Siguientes Pasos
•	Cierre Formal: El proyecto se considera completado con éxito. Todos los objetivos se han alcanzado y entregables se han realizado.
•	Siguientes Pasos:
o	Entregar toda la documentacion del proyecto.
o	Esperar una revisión final del profesor para obtener feedback.
### Conclusiones:
•	El equipo ha demostrado una efectiva colaboración y resolución de problemas durante el proyecto.

