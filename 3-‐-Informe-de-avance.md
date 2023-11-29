# Objetivo
Crear una máquina expendedora usando prácticas de IOT. En este caso será una máquina expendedora de latas, con control de stock utilizando una base de datos basada en MongoDB. Mostrar el stock mediante una matriz led, y permitir al usuario suscribirse mediante MQTT y hacer peticiones a la máquina. 

## Tareas principales

Crear una instancia de amazon (completado)

- Configurar el acceso a la instancia para conectarnos a ella mediante SSH (completado)
- Instalar un broker MQTT usando Mosquitto en la instancia (completado)
- Crear segunda instancia (completado)
- Configurar acceso (completado)
- Instalar MongoDB en la segunda instancia (completado).
- Probamos el script de Node que se suscribe a los tópicos y los guarda en la base de datos (completado)
- Generar una clave para la CA falsa y un certificado raíz para que actúe como entidad de confianza. (incompleto, estimado para el 25)
- Generar una clave privada y un Certificado de Solicitud de Firma (CSR) para el servidor Mosquitto. (incompleto, estimado para el 25)
- Configurar y Certificar el Servidor y Cliente (incompleto, estimado para el 25)
- Configurar el proyecto usando platformIO para generar un tópico de suscripción a la máquina expendedora, y otro tópico para manejo de stock. (incompleto, estimado para  1 Noviembre)
- Configurar programa para guardar mensajes de manejo de stock en la base de datos (en la segunda instancia). Incompleto (estimado 8 Noviembre). 
- Hacer un programa para mostrar el stock en la matriz de led (estimado 8 Noviembre)
- Hacer un dispositivo para almacenar latas y soltarlas de a una. Por ahora pensamos en utilizar una compuerta que abre y cierra para dejar pasar una lata cuando alguien manda un mensaje de expender al broker (estimado 15 noviembre)

## Problemas e interrogantes

- Se presentaron problemas con la versión de Node y debido a paquetes productos se creó una nueva instancia de cero. 
- Problemas instalando la base de datos, mediante docker, se optó por dejar de utilizar esta herramienta
- Dudas respecto al mecanismo para soltar latas
- Dudas a la hora de pensar cómo implementar la escritura automática en la base de datos al recibir/enviar mensajes a través del broker. 
- ¿Cómo se escalará el proyecto si se desean agregar más máquinas expendedoras o si el tráfico aumenta significativamente?
- ¿Cómo se integrará la compuerta de dispensación de latas con el sistema de control? ¿Qué protocolos o tecnologías se utilizarán?
- ¿Utilizar interfaz de usuario?