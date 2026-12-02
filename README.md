# Smart Water – Sistema de monitoreo inteligente de contenedores de agua

## 1. Descripción del proyecto

Smart Water es un sistema IoT diseñado para monitorear el nivel de agua de un contenedor mediante un sensor ultrasónico HC-SR04 y una placa ESP8266. Las mediciones se envían a una API REST desarrollada con Node.js y Express, que las almacena en una base de datos Supabase.

El sistema permite visualizar el nivel de agua, su porcentaje, el estado del contenedor y las alertas por posibles fugas mediante un dashboard web.

## 2. Requisitos

Antes de ejecutar el proyecto, se necesita:

- Node.js y npm.
- Arduino IDE.
- Placa ESP8266 NodeMCU.
- Sensor ultrasónico HC-SR04.
- LEDs indicadores y resistencias.
- Conexión Wi-Fi compartida entre el ESP8266 y el equipo que ejecuta la API.
- Cuenta y proyecto configurado en Supabase.
- Navegador web para visualizar el dashboard.

## 3. Estructura del proyecto

```text
Smart-Water/
│
├── Arduino/
│   └── Smart_Water.ino
│
├── API/
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── Dashboard/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── Database/
│   ├── 01_crear_tabla.sql
│   ├── 02_consultas.sql
│   └── 03_datos_prueba.sql
│
└── README.md
```

*Los nombres de archivos pueden variar de acuerdo con la organización final del repositorio.*

## 4. Configuración de la base de datos

1. Crear un proyecto en Supabase.
2. Abrir el apartado SQL Editor.
3. Ejecutar el script `01_crear_tabla.sql`.
4. Verificar que se haya creado la tabla `public.mediciones_agua`.
5. Comprobar que sus columnas correspondan con las utilizadas por la API.

La tabla almacena el identificador del dispositivo, distancia medida, nivel de agua, porcentaje, velocidad de cambio, estado, posible fuga y fecha de medición.

## 5. Configuración y ejecución de la API REST

1. Abrir una terminal dentro de la carpeta `API`.
2. Instalar las dependencias:

```bash
npm install
```

3. Configurar el archivo `.env` con las credenciales correspondientes:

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
| POST | `/api/readings` | Recibir y almacenar mediciones del ESP8266. |
| GET | `/api/readings?limit=5` | Consultar las últimas cinco mediciones. |

## 6. Configuración y ejecución del Arduino

1. Abrir `Smart_Water.ino` desde Arduino IDE.
2. Instalar las bibliotecas necesarias:
   - ESP8266WiFi.
   - ESP8266HTTPClient.
   - ArduinoJson.
3. Configurar el nombre y contraseña de la red Wi-Fi.
4. Configurar la dirección IP del equipo donde se ejecuta la API y el puerto 3000.
5. Introducir el mismo `DEVICE_TOKEN` configurado en el archivo `.env`.
6. Conectar el ESP8266 al circuito con el sensor ultrasónico y los LEDs indicadores.
7. Seleccionar la placa ESP8266 NodeMCU y el puerto correspondiente.
8. Compilar y cargar el programa.

El dispositivo realiza lecturas del nivel de agua y envía las mediciones a la API REST cada 30 segundos.

## 7. Ejecución del dashboard

1. Abrir la carpeta `Dashboard`.
2. Ejecutar el archivo `index.html` en un navegador o mediante un servidor local.
3. Verificar que la dirección de la API configurada en el dashboard corresponda con la dirección IP del equipo que ejecuta el servidor.
4. Comprobar que las mediciones se actualicen y se visualicen correctamente.

El dashboard presenta los indicadores del nivel de agua, porcentaje, estado del contenedor e información histórica disponible.

## 8. Orden general de ejecución

Para que el sistema funcione correctamente, seguir este orden:

1. **Supabase:** crear y verificar la tabla `mediciones_agua`.
2. **API REST:** configurar las credenciales e iniciar el servidor Node.js.
3. **Circuito IoT:** conectar el ESP8266, el sensor y los LEDs.
4. **Arduino:** cargar el programa y verificar la conexión Wi-Fi.
5. **Dashboard:** abrir la interfaz web y comprobar la recepción de información.

## 9. Verificación del funcionamiento

Se considera que el sistema está funcionando correctamente cuando:

- El ESP8266 establece conexión con la red Wi-Fi.
- El sensor ultrasónico obtiene mediciones válidas.
- La API recibe las solicitudes POST.
- Supabase almacena las mediciones en `mediciones_agua`.
- El servicio GET permite consultar los registros.
- El dashboard muestra la información recibida.

## 10. Consideraciones

- El ESP8266 y el equipo que ejecuta la API deben estar conectados a una red que permita la comunicación entre ambos.
- Si cambia la dirección IP del equipo servidor, debe actualizarse en el código Arduino y en el dashboard.
- Las credenciales y claves secretas deben mantenerse privadas y no publicarse en GitHub.
- La altura y distancia de referencia del contenedor deben corresponder con la calibración física del prototipo.
- La detección de posibles fugas depende de la variación del nivel de agua registrada por el sistema.
