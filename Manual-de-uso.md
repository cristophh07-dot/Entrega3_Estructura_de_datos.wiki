# Manual de uso

Este manual explica cada pantalla de la aplicación. Las capturas usan datos de ejemplo.

## 1. Abrir la aplicación

Desde la carpeta del proyecto, con el entorno virtual activado:

```powershell
py main.py --cargar-ejemplo
```

Esto abre la aplicación con un portafolio de ejemplo ya cargado, ideal para explorar. Para empezar desde cero usa `py main.py`. Las instrucciones de instalación están en el [README](https://github.com/cristophh07-dot/Entrega3_Estructura_de_datos#readme).

La ventana tiene un **menú lateral** con cinco secciones: Dashboard, Acciones, Activos, Operaciones y Flujos.

## 2. Orden recomendado para registrar datos

1. **Activos:** primero crea los activos que vas a usar (una acción, un CDT, un bono o un TES).
2. **Operaciones:** registra las compras y ventas de cada activo.
3. **Flujos:** registra los dividendos, intereses y pagos de capital que fuiste recibiendo.
4. **Dashboard** y **Acciones:** mira el resultado.

No se puede registrar una operación ni un flujo de un activo que no existe: el formulario avisa que primero hay que crearlo en **Activos**.

## 3. Dashboard

![Dashboard](images/dashboard.png)

Arriba hay cinco indicadores:

| Indicador | Qué significa |
|---|---|
| Total invertido | Todo el dinero que has puesto en compras (incluidas las comisiones) |
| Valor actual | Lo que valen hoy los activos que todavía tienes |
| Ganancia | Cuánto has ganado en total (verde si es positiva, rojo si es negativa) |
| Rentabilidad acumulada | La ganancia como porcentaje de lo invertido, sin importar el tiempo |
| Rentabilidad E.A. | La misma rentabilidad como tasa efectiva anual, que sí tiene en cuenta cuándo pusiste y recibiste el dinero |

Debajo hay varios paneles:

- **¿De dónde sale la ganancia?:** una cascada que suma la ganancia total en tres partes. *Valorización* es lo que ganaron los activos que aún tienes; *Ventas*, lo que ganaste en lo que ya vendiste; *Dividendos e intereses*, lo que te han pagado. Cada barra dice qué porcentaje de la ganancia representa.
- **Lo que aporta cada activo a la ganancia:** lo mismo, pero por activo. Cada barra tiene los tres colores y el rombo blanco marca la ganancia neta del activo.
- **Cómo está repartido el portafolio:** qué parte del valor actual está en renta fija y qué parte en renta variable.
- **Valor del portafolio:** cómo ha cambiado el valor día a día desde tu primera operación.
- **Ingresos recibidos** y **Dividendos por acción:** qué parte de lo recibido son dividendos y cuál son intereses, y cuánto ha pagado cada acción.
- **Rentabilidad por activo:** cuánto ha ganado o perdido cada activo, en porcentaje.
- **Próximos pagos:** los cupones, intereses y capital que vas a recibir en los próximos 90 días.
- **Posiciones:** la tabla completa, con la columna **Peso** (qué porcentaje del portafolio es cada activo).

### Ver todo en dólares

El selector **COP | USD** de la esquina superior derecha cambia todos los valores a dólares. Cada movimiento se convierte con la TRM del día en que ocurrió.

![Dashboard en dólares](images/dashboard_usd.png)

### Actualizar precios

El botón **Actualizar precios** vuelve a consultar los precios de mercado y recalcula todo. Con internet puede tardar unos segundos. Si no hay conexión, la aplicación usa el último precio guardado.

## 4. Acciones

![Acciones](images/acciones.png)

Esta pantalla muestra cómo ha subido o bajado cada acción, con una **gráfica de velas japonesas**.

1. Elige la **acción** en el menú de arriba a la izquierda.
2. Elige el **período**: 1M (un mes), 3M, 6M, 1A (un año) o *Desde la compra*.
3. Elige la **moneda** (USD o COP) con el selector de la derecha.

Cómo leer la gráfica:

- Cada vela es un día (o una semana si el período es largo). El **cuerpo** va de la apertura al cierre: **verde** si cerró más alto de lo que abrió y **rojo** si cerró más bajo. La **línea fina** va del mínimo al máximo.
- Los triángulos marcan **tus compras** (▲) y **tus ventas** (▼) en la fecha y al precio en que las hiciste.
- La línea punteada amarilla es **tu costo promedio**: sirve para comparar a qué precio compraste con lo que vale hoy.
- Pasa el mouse sobre una vela para ver su detalle.

Arriba de la gráfica hay cinco indicadores: último cierre, variación en el período, máximo, mínimo y tu costo promedio. Abajo está el **extracto de movimientos** de la acción, fila por fila, con las mismas columnas del Excel de referencia del proyecto (fecha, movimiento, cantidad, acciones, valor en US$, TRM, valor en COP, dividendos, comisión y saldo).

## 5. Activos

![Activos](images/activos.png)

Para crear un activo:

1. Elige el **tipo** con el selector de arriba (Acción, CDT, Bono o TES). Los campos cambian según el tipo.
2. Llena los campos.
3. Pulsa **Guardar activo** (o `Enter`).

| Tipo | Campos |
|---|---|
| Acción | Nombre, ticker (como en Yahoo Finance, por ejemplo `AAPL`) y moneda en que cotiza (COP o USD) |
| CDT, Bono y TES | Nombre, valor nominal por título (COP), tasa E.A. (%), fecha de emisión, fecha de vencimiento, pago de intereses y tasa de mercado E.A. (%) opcional |

Cómo escribir los datos:

- **Números:** `5000000`, `5.000.000` o `5.000.000,50`. Para las tasas: `10,5` o `10.5`.
- **Fechas:** se escriben como `AAAA-MM-DD` (por ejemplo `2026-02-02`) o se eligen en el calendario.
- **Pago de intereses:** *Al vencimiento* (típico de un CDT), mensual, trimestral, semestral o anual.
- **Tasa de mercado:** déjala vacía si no la conoces; el sistema usará la tasa del título.

Debajo del formulario está la tabla con todos los activos registrados.

## 6. Operaciones

![Operaciones](images/operaciones.png)

1. Elige **Compra** o **Venta**.
2. Elige el **activo** y la **fecha**. La fecha se escoge en un **calendario desplegable**: haz clic en el campo, usa las flechas ‹ › para cambiar de mes y « » para cambiar de año, y elige el día. El botón *Hoy* vuelve a la fecha actual.
3. Escribe la **cantidad** (acciones o, en renta fija, número de títulos).
4. Revisa el **precio** y la **comisión**, que se llenan solos. Pulsa **Registrar operación**.

![Calendario de la fecha](images/operaciones_calendario.png)

Detalles útiles:

- **Precio automático:** al elegir el activo y la fecha, el precio se llena con el de mercado de ese día. Debajo del formulario dice de dónde salió. Si no hay precio para esa fecha, el campo queda vacío y el mensaje te pide escribirlo a mano. Puedes cambiarlo por el que te dio tu bróker.
- **Comisión automática:** al escribir la cantidad se calcula la comisión estándar (0,2 % del valor de la operación, igual al comprar y al vender). También se puede cambiar. Si cambias el precio o la comisión a mano, el programa respeta tu valor.
- **Acciones en dólares:** el precio siempre va en pesos. Debajo del formulario aparece la equivalencia en dólares con la TRM de esa fecha, por ejemplo `≈ US$ 254,88 por acción (TRM 4.100,00)`.
- **Ventas:** al vender se muestra cuántas acciones tienes en esa fecha, y el sistema no deja vender más de lo que tienes. Si la venta dejaría el saldo negativo en alguna fecha, muestra el error y marca el campo de cantidad.

![Error al vender de más](images/operaciones_error.png)

- **Eliminar:** selecciona una fila en el historial y pulsa **Eliminar seleccionada**. Pide confirmación.

## 7. Flujos

![Flujos](images/flujos.png)

Aquí se registra el dinero que recibes de tus activos además de las ventas: dividendos, intereses y pagos de capital.

1. Elige el **activo**. El menú **Tipo de flujo** solo ofrece lo que aplica a ese activo.
2. Elige el **tipo de flujo**, la **fecha de pago** (en el calendario), el **valor bruto** (COP) y la **retención en la fuente** en porcentaje (vacía = 0).
3. Pulsa **Registrar flujo**.

| Si el activo es... | Los tipos de flujo disponibles son |
|---|---|
| Una acción | Solo **Dividendo** |
| Un CDT, bono o TES | **Interés**, **Capital** y **Otro** |

El capital, por ejemplo, solo se puede elegir en renta fija. El valor neto es el valor bruto menos la retención. Para eliminar un flujo, selecciónalo en la tabla y pulsa **Eliminar seleccionado**.

## 8. Mensajes de error frecuentes

| Mensaje | Qué hacer |
|---|---|
| "El nombre es obligatorio" o "este campo es obligatorio" | Llena el campo marcado en rojo |
| "escribe un número, por ejemplo..." | Revisa que no haya letras ni símbolos raros en el número |
| "usa el formato AAAA-MM-DD" o "elige una fecha en el calendario" | Elige la fecha en el calendario |
| "Ya existe una acción con ese ticker" | Esa acción ya está registrada; úsala en Operaciones |
| "El vencimiento debe ser posterior a la emisión" | Revisa las dos fechas del título |
| "No puedes vender tanto: ... el saldo quedaría negativo" | Baja la cantidad o revisa la fecha de la venta |
| "En una acción solo se registran dividendos" | Cambia el activo o elige Dividendo |
| "No se encontró precio para esa fecha" | Escribe tú el precio que te dio el bróker |
| "Primero registra un activo en la sección Activos" | Crea el activo antes de registrar operaciones o flujos |
| "No se encontraron precios para este período (¿hay conexión a internet?)" (en Acciones) | Revisa tu conexión y pulsa *Actualizar precios* en el Dashboard |
