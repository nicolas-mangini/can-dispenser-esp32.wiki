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
