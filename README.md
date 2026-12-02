# README – Base de datos Smart Water

## Descripción
Esta carpeta contiene los scripts SQL utilizados para crear, configurar y consultar la base de datos del sistema Smart Water, desarrollado en Supabase.

## Requisitos
- Tener una cuenta y un proyecto creado en [Supabase](https://supabase.com/).
- Tener acceso al apartado **SQL Editor** del proyecto.
- Contar con los archivos `.sql` incluidos en esta carpeta.

## Instrucciones de ejecución

1. Ingresar al proyecto de Supabase.
2. Abrir la sección **SQL Editor**.
3. Crear una nueva consulta (*New Query*).
4. Abrir el archivo `01_crear_tabla.sql` y copiar su contenido.
5. Pegar el código en el editor SQL y presionar **Run** para ejecutarlo.
6. Repetir el procedimiento con los demás scripts, respetando el orden establecido:
   - `02_consultas.sql`
   - `03_datos_prueba.sql`
   - `04_permisos.sql` (si corresponde).

## Consideraciones
- Ejecutar primero el script de creación de la tabla `public.mediciones_agua`.
- Verificar que cada consulta termine correctamente antes de continuar.
- Los scripts de datos de prueba son opcionales.
- No compartir claves secretas, contraseñas ni credenciales de conexión dentro de estos archivos.

## Resultado esperado
Contar con la tabla `mediciones_agua` configurada en Supabase y las consultas SQL necesarias para almacenar y recuperar las mediciones del sistema Smart Water.
