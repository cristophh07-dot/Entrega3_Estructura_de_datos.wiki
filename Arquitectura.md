# Arquitectura

La aplicación está dividida en **cuatro capas**. Cada capa solo usa a las que están debajo de ella, y por eso se puede cambiar una sin romper las demás (por ejemplo, la interfaz funciona igual con el motor real o con los mocks).

```mermaid
flowchart TD
    I["interfaz/<br/>pantallas"] --> M["motor/<br/>cálculos"]
    I --> D["datos/<br/>SQLite y precios"]
    M --> D
    M --> O["modelos/<br/>activos, operaciones, flujos"]
    D --> O
```

| Capa | Responsabilidad | Quién la mantiene |
|---|---|---|
| `modelos/` | Define qué es un activo, una operación y un flujo de caja, y valida sus datos | Josué |
| `datos/` | Guarda y lee los objetos (SQLite) y consulta precios y TRM (yfinance) | Josué |
| `motor/` | Valora, genera calendarios de pagos y calcula la rentabilidad | Cristopher |
| `interfaz/` | Muestra los resultados y recibe los datos del usuario | Johan |

`main.py` (Cristopher) es el único punto de entrada: crea el repositorio, el servicio de precios y el portafolio, y abre la ventana.

## Modelos

Todo objeto valida sus datos al crearse y lanza `ValueError` con un mensaje claro si algo está mal. Así, ninguna capa de arriba puede guardar datos inválidos.

```mermaid
classDiagram
    class Activo {
        <<abstracta>>
        id
        nombre
        tipo
        es_renta_fija()*
    }
    class Accion {
        ticker
        moneda
    }
    class RentaFija {
        <<abstracta>>
        valor_nominal
        tasa
        fecha_emision
        fecha_vencimiento
        periodicidad_meses
        tasa_mercado
        tasa_de_valoracion()
    }
    class CDT
    class Bono
    class TES
    class Operacion {
        activo_id
        tipo
        fecha
        cantidad
        precio
        comision
        valor_bruto
        flujo_neto
    }
    class FlujoCaja {
        activo_id
        tipo
        fecha
        valor_bruto
        retencion
        valor_neto
    }
    Activo <|-- Accion
    Activo <|-- RentaFija
    RentaFija <|-- CDT
    RentaFija <|-- Bono
    Bono <|-- TES
    Operacion ..> Activo : activo_id
    FlujoCaja ..> Activo : activo_id
```

- `tipo` de un activo: `ACCION`, `CDT`, `BONO` o `TES`.
- `tipo` de una operación: `COMPRA` o `VENTA`. `tipo` de un flujo: `DIVIDENDO`, `INTERES`, `CAPITAL` u `OTRO`.
- `periodicidad_meses` es 0 (todo se paga al vencimiento, típico de un CDT), 1, 3, 6 o 12.
- `valor_bruto` y `flujo_neto` de una operación, y `valor_neto` de un flujo, son propiedades calculadas.

## Datos

- **`Repositorio`** guarda activos, operaciones, flujos y precios en una base SQLite (`portafolio.db`). Las fechas se guardan como texto ISO (`AAAA-MM-DD`) y las consultas usan parámetros.
- **`ServicioPrecios`** pide a Yahoo Finance el precio actual, el historial, los dividendos y la TRM (ticker `COP=X`). Las acciones que cotizan en USD se convierten a COP. Si no hay internet, devuelve el último precio guardado o el que se escribió a mano.
- **`ServicioVelas`** descarga de Yahoo Finance las velas diarias (apertura, máximo, mínimo y cierre) de cada acción, en la moneda original del ticker, y las guarda en memoria hasta que se actualizan los precios.

## Motor

| Clase | Qué hace |
|---|---|
| `Posicion` | Estado de la tenencia de un activo con el método de costo promedio ponderado |
| `ValoradorRentaVariable` | Valor de las acciones: cantidad por precio de mercado |
| `ValoradorRentaFija` | Valor de un CDT (por causación) o de un bono o TES (descontando flujos) |
| `GeneradorFlujos` | Calendario de pagos de un título de renta fija: cupones y capital |
| `CalculadoraRentabilidad` | Totales, rentabilidad acumulada y rentabilidad E.A. (TIR por fechas) |
| `ConversorMoneda` | Pasa de COP a USD con la TRM de cada fecha |
| `ComisionBroker` | Comisión sugerida de una compra o venta (0,2 % del valor de la operación) |
| `ExtractoMovimientos` | Movimientos de un activo fila por fila, con su saldo acumulado |
| `HistorialAccion` | Datos de la gráfica de velas: velas en COP o USD, compras y ventas del usuario, costo promedio y resumen del período |
| `CargadorEjemplo` | Llena la base con un portafolio de ejemplo |
| `Portafolio` | Fachada que consolida todo y es lo único que conoce la interfaz |

La interfaz solo habla con `Portafolio`:

| Método | Devuelve |
|---|---|
| `actualizar()` | Recalcula todo (se llama después de guardar algo) |
| `resumen(moneda)` | Diccionario con `total_invertido`, `ventas`, `ingresos`, `comisiones`, `valor_actual`, `ganancia`, `ganancia_no_realizada`, `ganancia_realizada`, `rentabilidad_acumulada` y `rentabilidad_ea` |
| `distribucion(moneda)` | Valor y porcentaje de renta fija y de renta variable |
| `posiciones(moneda)` | Tabla con una fila por activo: cantidad, costo, valor actual, ingresos, ganancia y rentabilidad |
| `serie_valor(desde, moneda)` | Valor del portafolio día por día |
| `proximos_flujos(dias, moneda)` | Pagos esperados en los próximos días |
| `precio_sugerido(activo, fecha)` | Precio de mercado de ese día, o `None` si no hay |
| `trm_en(fecha)` | TRM (pesos por dólar) de esa fecha |
| `comision_sugerida(valor_operacion)` | Comisión estándar en COP y la frase que explica la regla |
| `cantidad_disponible(activo_id, fecha)` | Acciones o títulos que se tienen en esa fecha (sirve para saber cuánto se puede vender) |
| `grafica_accion(activo_id, desde, moneda)` | Velas, compras y ventas, costo promedio y resumen de una acción |
| `extracto(activo_id)` | Movimientos del activo con las columnas del Excel de referencia |

El parámetro `moneda` es `"COP"` o `"USD"`.

## Interfaz

Hecha con CustomTkinter (ventana y formularios) y matplotlib (gráficas incrustadas).

```mermaid
classDiagram
    class VentanaPrincipal {
        menú lateral
        mostrar_vista()
    }
    class VistaBase {
        <<abstracta>>
        _guardar()
        _validar()*
        _crear_objeto()*
        _guardar_objeto()*
        _mensaje_exito()*
        refrescar()*
    }
    class VistaDashboard {
        selector COP/USD
        refrescar()
    }
    class VistaAcciones {
        velas japonesas
        extracto
        refrescar()
    }
    class VistaActivos
    class VistaOperaciones {
        precio sugerido
        comisión sugerida
        control de saldo
    }
    class VistaFlujos {
        tipos según el activo
    }
    class SelectorFecha {
        calendario desplegable
        get()
        establecer()
    }
    class TablaDatos {
        cargar()
        seleccionado()
    }
    class Tema {
        colores
        fuentes
        pesos()
        dolares()
        porcentaje()
    }
    VistaBase <|-- VistaActivos
    VistaBase <|-- VistaOperaciones
    VistaBase <|-- VistaFlujos
    VentanaPrincipal o-- VistaDashboard
    VentanaPrincipal o-- VistaAcciones
    VentanaPrincipal o-- VistaBase
    VistaBase ..> SelectorFecha
    VistaBase ..> TablaDatos
    VistaDashboard ..> TablaDatos
    VistaAcciones ..> TablaDatos
    VistaBase ..> Tema
    VistaDashboard ..> Tema
    VistaAcciones ..> Tema
```

Decisiones de diseño:

- **`VentanaPrincipal`** tiene el menú lateral y crea cada vista la primera vez que se abre. Cada vez que se muestra una vista, llama a su `refrescar()` para que tenga los datos al día.
- **`VistaBase` (clase abstracta)** reúne lo que las tres vistas con formulario hacen igual. Su método `_guardar()` es un **método plantilla** (patrón Template Method): fija los pasos (validar, crear el objeto, guardarlo, limpiar, recargar y actualizar el portafolio) y cada vista solo completa lo propio.
- **`Tema`** concentra los colores, las fuentes y el formato de números (pesos, dólares y porcentajes). Para cambiar el aspecto de toda la aplicación basta con editar ese archivo.
- **`TablaDatos`** envuelve un `ttk.Treeview` con el estilo del tema, y la reutilizan todas las vistas.
- **`SelectorFecha`** es un campo de fecha con un calendario desplegable (cambio de mes y de año, día de hoy resaltado y días no permitidos apagados). Se comporta como una entrada de texto: `get()` devuelve `AAAA-MM-DD`, así que las vistas lo usan igual que antes.
- **`VistaAcciones`** dibuja la gráfica de velas japonesas con matplotlib y el extracto de movimientos; los datos salen de `portafolio.grafica_accion()` y `portafolio.extracto()`.
- **`VistaFlujos`** ofrece en el menú de tipos solo los que aplican al activo elegido: una acción solo admite dividendo, y la renta fija admite interés, capital u otro.
- Las vistas **no calculan nada**: piden los datos a `Portafolio` y los muestran.
- Los porcentajes se escriben en `%` en pantalla y se pasan en decimal a los modelos.

### Qué pasa al registrar una operación

```mermaid
sequenceDiagram
    actor U as Usuario
    participant V as VistaOperaciones
    participant M as Operacion
    participant R as Repositorio
    participant P as Portafolio
    U->>V: Registrar operación
    V->>V: _validar() (campos y saldo)
    V->>M: Operacion(...) valida de nuevo
    V->>R: guardar_operacion()
    V->>P: actualizar()
    V->>V: refrescar() recarga la tabla
```

## Mocks

La carpeta `mocks/` tiene versiones falsas de `Repositorio`, `ServicioPrecios`, `ServicioVelas` y `Portafolio`, con los mismos métodos que las reales. Permitieron que cada integrante trabajara sin esperar al resto, y con `py main.py --mock` se puede probar la interfaz sin base de datos ni internet.

## Diagrama UML

Los diagramas UML oficiales del proyecto los hizo Josué a partir del código y están en la carpeta [`docs/uml/`](https://github.com/cristophh07-dot/Entrega3_Estructura_de_datos/tree/develop/docs/uml) del repositorio, junto con su código fuente en Mermaid (archivos `.mmd`).

### Diagrama de clases

Muestra todas las clases del sistema con sus atributos y métodos, y cómo se relacionan: la herencia (`Activo` → `Accion` y `RentaFija` → `CDT`, `Bono` y `TES`; `VistaBase` → las vistas con formulario) y qué clases usa cada una. Es muy grande: haz clic en la imagen para verla completa y acércala para leer los detalles.

![Diagrama UML de clases](images/uml_clases.png)

### Diagrama de paquetes

Muestra qué archivo depende de cuál. Sirve para comprobar la regla de las capas: la interfaz (`vista_*`) usa el motor y los modelos, `portafolio` consolida los cálculos del motor, y los modelos no dependen de nada más.

![Diagrama UML de paquetes](images/uml_paquetes.png)

Los diagramas de esta página (modelos, interfaz y secuencia) son una versión resumida hecha para explicar la arquitectura, y no reemplazan al UML oficial.
