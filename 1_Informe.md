![image](https://github.com/nicolas-mangini/can-dispenser-esp32/assets/72108522/aef8727b-4124-465a-ac90-f73c4564ef78)

# Dispensador de Latas
## Definición y especificación de requerimientos
Los requisitos de nuestro proyecto describen los servicios y elementos que el mismo ofrece y las restricciones asociadas a su funcionamiento, es decir, las propiedades o restricciones que se deben satisfacer han sido determinadas de forma precisa. Entre estos requisitos enumeramos por secciones a cada uno

### Hardware
- Dispenser: Un dispenser físico impreso en 3D que dispensa latas. 
- Microcontrolador: ESP32 para interfaz con sensores, actuadores y gestión de la comunicación. 
- Actuadores: Servo para dispensar productos, indicadores LED. 
- Conectividad: Módulo ESP32 con Wi-Fi para conectar el microcontrolador a la nube. Sistema de broker en la Nube: 
- Broker MQTT: Configuración de un broker de mosquitto para facilitar la comunicación entre la máquina expendedora y la plataforma en la nube. 
- Temas: Definición de temas (topics) MQTT para diversos tipos de intercambio de datos, como actualizar la existencia de productos y el dispensado de la máquina. 

### Plataforma en la Nube
- Servicio en la Nube: Uso de plataforma en la nube, AWS puntualmente, para el almacenamiento, procesamiento y gestión de datos.

### Panel de Control para los Usuarios
- Determinación de categorías de usuarios: Cualquier usuario anónimo suscrito al broker accede a la máquina expendedora. 
- Interfaz Web: Disponemos de un panel de control basado en la web accesible desde navegadores y dispositivos móviles. 
- Monitoreo en Tiempo Real: Se muestra el estado en tiempo real de la máquina y la disponibilidad de los productos. 
- Funciones de Control: Permitimos a los usuarios activar la dispensación de productos de forma remota. Mientras que otro tipo de usuarios es capaz de verificar la existencia de stock y ajustar la configuración de la máquina expendedora. 

### Seguridad y Privacidad
- Comunicación Segura: Implementación de cifrado TLS para la comunicación segura entre la máquina expendedora y la nube. 
- Cifrado de Datos: Cifrar datos sensibles en reposo y durante la transmisión. 3. Consideraciones de Privacidad: Garantizar que los datos del usuario sean anónimos y se manejen con consideraciones de privacidad. 

## Hitos del Proyecto y tareas completadas: 
- Creación de instancias en Amazon. 
- Configuración de acceso a las instancias mediante SSH. 
- Instalación de un broker MQTT (Mosquitto) en la instancia principal.
- Creación y configuración de una segunda instancia. 
- Instalación de MongoDB en la segunda instancia. 
- Desarrollo y prueba exitosa de un script Node que suscribe tópicos y guarda datos en la base de datos. 
- Generación de clave y certificado para la CA falsa, así como para el servidor Mosquitto. ● Configuración y certificación del servidor y cliente MQTT. 
- Configuración del proyecto con platform.IO para generar tópicos de suscripción y manejo de stock. 
- Configuración del programa para guardar mensajes de manejo de stock en la base de datos. 
- Programa para mostrar el stock en la matriz LED. 
- Desarrollo de dispositivo para dispensar latas mediante una compuerta.

## Definición general del Proyecto
Crear una máquina expendedora utilizando prácticas de IoT, específicamente una máquina de latas con control de stock mediante una base de datos MongoDB. Además, mostrar el stock en una matriz LED y permitir a los usuarios suscribirse mediante MQTT para realizar peticiones a la máquina. 

## Problemas y Desafíos Superados: 
- Problemas con la versión de Node y paquetes defectuosos: Creación de una nueva instancia. Esto involucró una reinstalación limpia de Node y la replicación de configuraciones, asegurando así un entorno estable para el desarrollo y la ejecución del proyecto. 
- Dificultades con la instalación de la base de datos mediante Docker: Se optó por otra solución. 
- Interrogantes sobre el mecanismo para soltar latas: Impresión de materiales y elementos para el dispensador en una impresora 3D. 
- Implementación de escritura automática en la base de datos: Una implementación e integración de back y front mediante un script de python para el registro de datos. ● Escala del proyecto para agregar más máquinas expendedoras o manejar un aumento significativo en el tráfico: Concluimos que esto puede lograrse mediante la implementación de una arquitectura distribuida, implicando a la replicación y coordinación de instancias, así como el uso de servicios en la nube para manejar el aumento de tráfico y la adición de nuevas máquinas expendedoras. 
- Integración de compuerta de dispensación de latas con el sistema de control: La integración de la compuerta con el sistema de control se logra mediante protocolos de comunicación estándar a través del MQTT. La compuerta es controlada por publicaciones y suscripciones desde la interfaz de usuario. 
- Protocolos o tecnologías utilizadas: En el proyecto utilizamos varios protocolos y tecnologías para garantizar la conectividad, comunicación y funcionalidad del sistema. Entre ellas MQTT, cifrado TLS, AWS IoT, MongoDB y PlatformIO. Colaborando de manera sinérgica para crear un sistema integral que garantice la conectividad segura, la comunicación eficiente y el manejo de datos en tiempo real. 
- Uso de interfaz de usuario: La implementación de una interfaz de usuario nos resultó altamente beneficiosa. Los usuarios tienen una experiencia intuitiva para monitorear el estado de la máquina, verificar el stock, realizar pedidos y recibir notificaciones. Esta misma está implementada en una interfaz web. 

