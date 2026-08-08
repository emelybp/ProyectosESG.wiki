# Manual de usuario final

Dirigido a: **Directivo**, **Jefe de Departamento** e **Ingeniero de Proyecto**.

## 1. Iniciar sesión

1. Entra a la dirección del sistema (`http://localhost:5000` en desarrollo, o la
   dirección del servidor en producción).
2. Captura tu correo y contraseña.
3. Clic en **Entrar**.

Tu menú superior mostrará únicamente los módulos a los que tu rol tiene acceso.
Por ejemplo, un Ingeniero de Proyecto no verá el enlace de Reportes ni el de
Administración, porque no le corresponden.

![Pantalla de inicio de sesión](images/login.png)

## 2. Consultar y registrar proyectos

1. En el menú, clic en **Proyectos** — verás el listado general de todos los
   proyectos, con su cliente, tipo de sistema, fecha de inicio y estatus.
2. Para dar de alta uno nuevo, clic en **Nuevo proyecto**, llena el formulario
   (nombre, cliente, tipo de sistema, fechas) y clic en **Guardar proyecto**.
   Si el cliente todavía no existe, créalo primero desde el enlace **Clientes**
   del menú.
3. Para entrar al detalle de un proyecto, dale clic a su nombre en el listado.

![Listado de proyectos](images/listado-proyectos.png)

## 3. La pantalla de detalle: tu punto de partida

Al entrar a un proyecto verás sus datos generales y, debajo, un panel con botones
hacia cada módulo del proyecto. Solo aparecen los módulos a los que tu rol tiene
acceso:

- 📄 **Documentos**
- 💲 **Costos e ingresos**
- ✅ **Plan de trabajo**
- 📊 **Reporte de avance** y 📋 **Documentación faltante** (solo Directivo y Jefe
  de Departamento)

Desde cualquiera de esos módulos hay un enlace **"← Volver al proyecto"** para
regresar aquí.

![Detalle de proyecto](images/detalle-proyecto.png)

## 4. Documentos

1. Desde el detalle del proyecto, clic en **Documentos**.
2. Puedes **filtrar por tipo** (contrato, permiso, plano, fianza, orden de compra,
   fotografía, ficha técnica, manual o cotización) con el desplegable de arriba —
   útil cuando hay varios documentos del mismo tipo, como varias cotizaciones.
3. Para cargar uno nuevo, clic en **Cargar documento**, selecciona el tipo, el
   archivo (PDF, imagen, Word o Excel, máximo 10 MB) y, si aplica, la fecha de
   vigencia (para permisos y fianzas).
4. Los documentos vencidos se marcan en rojo; los que están por vencer (dentro de
   30 días), en amarillo.

![Documentos filtrados por tipo](images/documentos-filtro.png)

## 5. Costos e ingresos

1. Desde el detalle del proyecto, clic en **Costos e ingresos**.
2. Verás el costo total, el ingreso total y el margen del proyecto arriba de la
   tabla.
3. Clic en **Registrar costo** o **Registrar ingreso** según corresponda. Los
   ingresos piden el folio fiscal (CFDI) de la factura.

![Costos e ingresos con totales](images/costos-ingresos.png)

## 6. Plan de trabajo

1. Desde el detalle del proyecto, clic en **Plan de trabajo**.
2. Clic en **Nueva tarea** para registrar una tarea o un hito (marca la casilla
   "¿Es un hito?" si aplica).
3. Para actualizar el avance de una tarea existente, usa el desplegable de
   estatus en su fila y clic en **Actualizar**. Las tareas vencidas (pasada su
   fecha de fin sin completarse) se marcan en rojo.

![Plan de trabajo con tarea vencida](images/plan-trabajo.png)

## 7. Reportes (Directivo y Jefe de Departamento)

- **Reporte de avance**: muestra el porcentaje de tareas completadas del
  proyecto y la lista de tareas vencidas.
- **Documentación faltante**: compara los tipos de documento esperados contra
  los ya cargados, y lista los que faltan.

![Reporte de avance](images/reporte-avance.png)

## 8. Cerrar sesión

Clic en **Salir**, arriba a la derecha, junto a tu nombre y rol.
