# Smart Water – Sistema de monitoreo inteligente de contenedores de agua

## 1. Descripción del proyecto

Smart Water es un sistema IoT especializado para monitorear el nivel de agua de un contenedor por medio del uso de un sensor ultrasónico HC-SR04 y un microcontrolador ESP8266. Los datos son enviados a una base de datos en Supabase a traves de una API REST desarrollada con Node.js y Express.

El sistema permite conocer el estado del nivel de agua, el porcentaje de llenado y posibles alertas por fugas utilizando un dashboard web.

## 2. Requisitos

Lo que se requiere para ejecutar el codigo es: 

- Node.js y npm.
- Arduino IDE.
- Placa ESP8266 NodeMCU.
- Sensor ultrasónico HC-SR04.
- LEDs indicadores y resistencias.
- Conexión a internet en el microcontrolador y el dispositivo donde se ejecuta la API y el codigo en arduino.
- Base de datos en supabase.
- Navegador web para visualizar el dashboard.

## 3. Estructura del proyecto

```text
Microcontrolador -> Sensor ultrasonico -> API -> Supabase -> Dashboard

```

## 4. Creacion de la base de datos

1. Hacer un proyecto en Supabase.
2. Abrir el SQL editor.
3. Ejecutar el script `Creacion de tabla.sql`.
4. Revisar que se haya creado la tabla `public.mediciones_agua`.
5. Verificar que las columnas de la tabla sean iguales a las que hay en la API.

La tabla almacena el id del dispositivo, distancia medida, nivel de agua, porcentaje, velocidad de cambio, estado, posible fuga y fecha de medición.

## 5. Creacion de la API de la API REST

1. Abrir una terminal dentro de la carpeta `API`.
2. Instalar los paquetes:

```bash
npm install
```

3. Configurar el archivo `.env` con los datos correspondientes:

```env
SUPABASE_URL=URL_DEL_PROYECTO
SUPABASE_SECRET_KEY=CLAVE_SECRETA
DEVICE_TOKEN=TOKEN_DEL_DISPOSITIVO
PORT=3000
```

4. Iniciar el servidor:

```bash
node server.js
```

5. Verificar que la API esté funcionando desde el navegador:

```text
http://localhost:3000/
```

Los principales servicios REST son:

| Método | Endpoint | Función |
|---|---|---|
| POST | `/api/readings` | recibe y guarda las mediciones del microcontrolador. |
| GET | `/api/readings?limit=5` | Consultar las últimas cinco mediciones. |

## 6. Configuración y ejecución del Arduino

1. Abrir `programa_principal.ino` desde Arduino IDE.
2. Instalar las siguientes bibliotecas:
   - ESP8266WiFi.
   - ESP8266HTTPClient.
   - ArduinoJson.
3. Colocar el nombre y contraseña de la red Wi-Fi.
4. Configurar la dirección IP del equipo donde se ejecuta la API y el puerto 3000.
5. Introducir el mismo `DEVICE_TOKEN` configurado en el archivo `.env`.
6. Conectar el ESP8266 al circuito con el sensor ultrasónico y los LEDs indicadores.
7. Seleccionar la placa ESP8266 NodeMCU y el puerto correspondiente.
8. Compilar y cargar el programa.

El dispositivo realiza lecturas del nivel de agua y envía las mediciones a la API REST cada 30 segundos.

## 8. Verificacion antes de ejecucion

Se debe realizar esto antes de correr el programa:

1. **Supabase:** crear y verificar la tabla `mediciones_agua`.
2. **API REST:** configurar las credenciales e iniciar el servidor Node.js.
3. **Circuito IoT:** conectar el ESP8266, el sensor y los LEDs.
4. **Arduino:** cargar el programa y verificar la conexión Wi-Fi.
5. **Dashboard:** abrir la interfaz web y comprobar la recepción de información.

## 9. Verificación del funcionamiento

El sistema se esta ejecutando de forma correcta si:

- El ESP8266 establece conexión con la red Wi-Fi.
- El sensor ultrasónico obtiene mediciones válidas.
- La API recibe las solicitudes POST.
- Supabase almacena las mediciones en `mediciones_agua`.
- El servicio GET permite consultar los registros.
- El dashboard muestra la información recibida.

## 10. Consideraciones

- El microcontrolador y la computadora que ejecuta la API deben estar conectados a una red que permita la comunicación entre ambos.
- Si cambia la dirección IP del equipo servidor, debe actualizarse en el código Arduino y en el dashboard.
- Las credenciales y claves secretas deben mantenerse privadas y no publicarse en GitHub.
- La altura y distancia de referencia del contenedor deben corresponder con la calibración física del prototipo.
- La detección de posibles fugas depende de la variación del nivel de agua registrada por el sistema.
