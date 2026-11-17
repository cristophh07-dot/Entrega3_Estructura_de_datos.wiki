# Cálculos financieros

Esta página explica cómo se calcula cada número de la aplicación. Las fórmulas son las del código del motor (`motor/`), con ejemplos que se pueden comprobar a mano.

**Convenciones:** el dinero se guarda en pesos colombianos (COP). Las tasas son **efectivas anuales (E.A.)** y la base de tiempo es de **365 días**. En las fórmulas, una tasa del 12 % se escribe `0,12`. El sistema **no aplica retención en la fuente**: los dividendos, intereses y pagos de capital se toman por el valor que se recibe, igual que en el Excel de referencia del proyecto.

## 1. Costo promedio ponderado

*(`Posicion`)* Para cada activo se lleva su cantidad, su costo total y su ganancia realizada con el método del **costo promedio ponderado**:

- **Compra:** el costo total sube en `cantidad × precio + comisión`. La comisión de compra es parte de lo que costó el activo.
- **Venta:** del costo total sale la parte proporcional a lo vendido, `costo promedio × cantidad vendida`. El costo promedio **no cambia** al vender.
- **Ganancia realizada** de una venta = lo recibido (`cantidad × precio − comisión`) menos el costo de lo vendido.

**Ejemplo.**

| Paso | Cálculo | Resultado |
|---|---|---|
| Compra 10 acciones a 100, comisión 20 | `10 × 100 + 20` | Costo total 1.020; costo promedio 102 |
| Venta 4 acciones a 130, comisión 10 | recibe `4 × 130 − 10` | Recibe 510 |
| Costo de lo vendido | `102 × 4` | 408 |
| Ganancia realizada | `510 − 408` | 102 |
| Lo que queda | 6 acciones | Costo 1.020 − 408 = 612 |

La **ganancia no realizada** (ganancia "en papel") es el valor de mercado de lo que aún se tiene menos su costo.

## 2. Valor de las acciones

*(`ValoradorRentaVariable`)*

```text
valor = cantidad que se tiene × precio de mercado (en COP)
```

El precio lo entrega `ServicioPrecios`, que ya convierte a pesos las acciones que cotizan en USD. Si no hay internet, usa el último precio guardado o el que se escribió a mano. Si no hay ningún precio, la acción se valora a su costo.

## 3. Valor de la renta fija

*(`ValoradorRentaFija`)* Valores por **un** título; el valor de la posición se multiplica por la cantidad de títulos.

### CDT: por causación

El interés se va acumulando día a día:

```text
valor = VN × (1 + tasa) ^ (días desde el último pago / 365)
```

*VN* es el valor nominal. **Ejemplo:** un CDT de 5.000.000 al 10,5 % E.A. vale, a los 182 días, `5.000.000 × 1,105^(182/365)` ≈ **5.255.230**.

### Bono y TES: a precio de mercado

Su valor es el valor presente de todo lo que falta por cobrar:

```text
precio = Σ  F / (1 + r) ^ (días hasta el pago / 365)
```

- *F* es cada cupón y el capital futuro (los entrega el generador de flujos).
- *r* es la **tasa de mercado** del título. Si no tiene, se usa su propia tasa.
- Si la tasa de mercado **sube**, el precio **baja** (y al revés).

Después del vencimiento el título vale 0.

## 4. Calendario de pagos

*(`GeneradorFlujos`)*

**Sin cupones (`periodicidad_meses = 0`, típico de un CDT):** un único pago al vencimiento.

```text
interés = VN × ((1 + tasa) ^ (días del plazo / 365) − 1)
capital = VN
```

**Con cupones (1, 3, 6 o 12 meses; bonos y TES):** se paga un cupón cada cierto número de meses, **contando hacia atrás desde el vencimiento**, y el capital al final.

```text
cupón = VN × ((1 + tasa) ^ (meses / 12) − 1)
```

**Ejemplos:**

- TES de VN 1.000.000, tasa 7 %, pago anual: cupón de `1.000.000 × (1,07 − 1)` = **70.000** cada año y 1.000.000 de capital al vencimiento.
- Bono de VN 10.000.000, tasa 11 %, pago semestral: cupón de `10.000.000 × (1,11^(6/12) − 1)` ≈ **535.654** cada seis meses.

Si el día de pago no existe en el mes (por ejemplo, 31 de abril), se usa el último día de ese mes.

## 5. Rentabilidad acumulada

*(`CalculadoraRentabilidad`)* Cuánto se ganó sobre lo invertido, sin importar el tiempo.

```text
ganancia = valor actual + ventas + ingresos − total invertido
rentabilidad acumulada = ganancia / total invertido
```

- **Total invertido:** todas las compras, incluida la comisión.
- **Ventas:** lo recibido en las ventas, ya descontada la comisión.
- **Ingresos:** dividendos, intereses y capital recibidos.

**Ejemplo** (el mismo de la sección 1, con un dividendo recibido de 30 y un precio actual de 150 por acción):

| Dato | Valor |
|---|---|
| Total invertido | 1.020 |
| Ventas | 510 |
| Valor actual (6 acciones × 150) | 900 |
| Ingresos (dividendo recibido) | 30 |
| **Ganancia** | `900 + 510 + 30 − 1.020` = **420** |
| **Rentabilidad acumulada** | `420 / 1.020` = **41,18 %** |

## 6. Rentabilidad efectiva anual (E.A.)

La rentabilidad acumulada no distingue entre ganar 40 % en un mes o en cinco años. La **rentabilidad E.A.** sí: es la **TIR por fechas (XIRR)**, la tasa anual `r` que hace cero el valor presente de todos los flujos de dinero:

```text
Σ  flujo / (1 + r) ^ (días desde el primer flujo / 365) = 0
```

Los flujos, cada uno con su fecha, son:

| Flujo | Signo |
|---|---|
| Compras: `−(cantidad × precio + comisión)` | Sale dinero (negativo) |
| Ventas: `cantidad × precio − comisión` | Entra dinero (positivo) |
| Dividendos, intereses y capital recibidos | Entra dinero (positivo) |
| Valor actual del portafolio | Se toma como si entrara **hoy** (positivo) |

**Ejemplo sencillo:** se invierten 1.000.000 y 365 días después el portafolio vale 1.100.000. Se resuelve `−1.000.000 + 1.100.000 / (1 + r) = 0`, y la rentabilidad E.A. es **10 %**.

La tasa no tiene fórmula cerrada, así que se busca numéricamente con SciPy. Si no se puede calcular (por ejemplo, sin flujos de entrada), el resultado es 0.

## 7. Valores en dólares

*(`ConversorMoneda`)* Todo el sistema guarda el dinero en COP. Para verlo en USD, **cada movimiento se convierte con la TRM del día en que ocurrió**:

```text
valor en USD = valor en COP / TRM de esa fecha
```

- La TRM sale del historial del ticker `COP=X` (pesos por dólar).
- Si una fecha no tiene TRM (fin de semana o festivo), se usa la del **último día hábil anterior**.
- Si no hay historial (sin internet), se usa la TRM actual para todo.
- El valor actual del portafolio "entra hoy", así que se convierte con la TRM de hoy.

Por eso la rentabilidad en dólares puede ser distinta a la rentabilidad en pesos: incluye el efecto de cómo cambió la TRM entre cada movimiento y hoy.

## 8. ¿De dónde sale la ganancia?

El Dashboard descompone la ganancia total en tres partes que **suman exacto**:

```text
ganancia = ganancia no realizada + ganancia realizada + ingresos
```

| Parte | Qué es |
|---|---|
| Valorización (ganancia no realizada) | Valor de mercado de lo que aún tienes menos su costo |
| Ventas (ganancia realizada) | Lo que ganaste en lo que ya vendiste |
| Dividendos e intereses (ingresos) | Lo que te han pagado |

**Ejemplo** (el mismo de las secciones 1 y 5):

| Parte | Cálculo | Valor |
|---|---|---|
| Valorización | `900 − 612` | 288 |
| Ventas | `510 − 408` | 102 |
| Dividendos e intereses | dividendo recibido | 30 |
| **Total** | `288 + 102 + 30` | **420** |

Coincide con la ganancia calculada en la sección 5.

**Por activo.** El panel *Lo que aporta cada activo a la ganancia* hace la misma separación para cada activo, y la suma de todos los activos da la ganancia total.

## 9. Distribución, peso e ingresos por tipo

- **Distribución:** el valor actual de la renta fija (CDT, bonos y TES) y el de la renta variable (acciones), cada uno como porcentaje del valor actual total.
- **Peso de un activo:** `valor actual del activo / valor actual de todo el portafolio`.
- **Ingresos recibidos:** los *dividendos* son los ingresos de las acciones y los *intereses*, los ingresos de la renta fija.

## 10. Precio sugerido al registrar una operación

Al elegir el activo y la fecha en **Operaciones**, el portafolio propone un precio por unidad en COP (`precio_sugerido`):

- **Acción:** el último cierre en o antes de esa fecha (si la fecha es hoy, el precio actual).
- **CDT, bono o TES:** su valor por título en esa fecha, por causación o por descuento (secciones 3 y 4).
- Si no hay dato (sin internet, título vencido o fecha sin precios), no propone nada y el usuario escribe el precio.

En todos los casos el usuario puede cambiarlo por el que le dio su bróker. Para acciones en dólares el precio se escribe en pesos y la pantalla muestra al lado la equivalencia `precio / TRM de la fecha`.

## 11. Comisión del bróker

*(`ComisionBroker`)* Al registrar una compra o una venta, la comisión se sugiere con la misma regla del Excel de referencia del proyecto:

```text
comisión = 0,2 % × valor de la operación        (cantidad × precio, en COP)
```

Se cobra igual al comprar y al vender, y no incluye IVA. **Ejemplo:** una compra de 5 acciones a 1.045.000 mueve 5.225.000, y la comisión sugerida es `5.225.000 × 0,002` = **10.450**. Es solo una sugerencia: el usuario la cambia por la que realmente le cobró su bróker.

## 12. Velas en pesos o en dólares

*(`HistorialAccion`)* La gráfica de velas toma los precios en la moneda original del ticker y los pasa a la moneda pedida con la TRM **de cada día**:

```text
acción en USD vista en COP:  precio × TRM de ese día
acción en COP vista en USD:  precio / TRM de ese día
```

Cuando el período es largo, las velas diarias se agrupan por **semana**: apertura del lunes, cierre del viernes, y máximo y mínimo de toda la semana. El **costo promedio** que se dibuja es el de lo que se tiene hoy, con comisiones (sección 1).
