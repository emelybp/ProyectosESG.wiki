# Manual de administrador

Dirigido a: **Administrador de TI**.

A diferencia de los demás roles, el Administrador de TI no opera proyectos — al
iniciar sesión, el sistema lo lleva directo al módulo de **Administración**, y su
menú superior solo muestra los enlaces de **Clientes** y **Administración**.

## 1. Iniciar sesión

Entra con tu correo (`ti@esgsa.com.mx` en el ambiente de pruebas) y contraseña. El
sistema te redirige automáticamente a **Administración → Usuarios**.

![Pantalla de usuarios al iniciar sesión como TI](images/admin-usuarios.png)

## 2. Usuarios: consulta y alta

1. En **Administración**, la pestaña **Usuarios** muestra a todos los usuarios del
   sistema con su nombre, correo y rol.
2. Para dar de alta uno nuevo, clic en **Nuevo usuario**: captura nombre completo,
   correo, una contraseña (mínimo 8 caracteres) y selecciona su rol (Directivo,
   Jefe de Departamento, Ingeniero de Proyecto o Administrador de TI). La
   contraseña nunca se guarda en texto plano — el sistema la protege con hash
   antes de almacenarla.

![Formulario de alta de usuario](images/admin-nuevo-usuario.png)

## 3. Bitácora de auditoría

1. En **Administración**, pestaña **Bitácora de auditoría**.
2. Es una pantalla de solo consulta: muestra qué usuario hizo qué acción, sobre
   qué tipo de información, y en qué fecha y hora — por ejemplo, inicios de
   sesión, altas de proyectos o altas de usuarios.
3. Se ordena del movimiento más reciente al más antiguo.

![Bitácora de auditoría](images/admin-bitacora.png)

## 4. Mantenimiento de documentos

1. En **Administración**, pestaña **Documentos (todos los proyectos)**.
2. A diferencia de la vista de documentos por proyecto que usan los demás roles,
   esta pantalla junta los documentos de **todos** los proyectos en un solo
   listado, con el nombre del proyecto al que pertenece cada uno.
3. Desde aquí puedes eliminar un documento (por ejemplo, uno cargado por error o
   ya obsoleto) con el botón **Eliminar** — el sistema pide confirmación antes de
   borrarlo, porque la acción no se puede deshacer.

![Documentos de todos los proyectos](images/admin-documentos.png)

## 5. Clientes

Aunque no forma parte del módulo de Administración, TI también tiene acceso a
**Clientes** desde el menú superior, para poder dar de alta un cliente nuevo
cuando algún proyecto lo necesite.

## 6. Respaldo de la base de datos y del servidor

Estas tareas se realizan directamente en el servidor, no desde la interfaz web:

- **Base de datos:** respaldo periódico de la base `ProyectosESG` en SQL Server
  (por ejemplo, con un plan de mantenimiento o `BACKUP DATABASE`).
- **Documentos:** respaldo de la carpeta `wwwroot/uploads` del servidor, donde se
  guardan físicamente los archivos cargados.
- **Código fuente:** ya respaldado de forma continua en GitHub
  ([repositorio](https://github.com/emelybp/ProyectosESG)).

## 7. Diagnóstico ante una falla

Si el sistema deja de responder o un usuario reporta un error:

1. Revisar en el Administrador de IIS que el sitio y el Application Pool estén
   en estado "Iniciado".
2. Revisar el visor de eventos de Windows (Event Viewer → Application) para
   errores de la aplicación.
3. Si el problema es de conexión a la base de datos, confirmar que el servicio de
   SQL Server esté corriendo y que la identidad del Application Pool tenga
   permisos sobre la base `ProyectosESG` (ver la sección de instalación del
   [README](https://github.com/emelybp/ProyectosESG#readme)).
