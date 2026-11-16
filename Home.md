# Seguimiento de portafolio de inversión

Bienvenido a la wiki del proyecto. Aquí está explicado cómo está hecha la aplicación, cómo se usa, cómo se calcula cada número y cómo trabajamos en equipo con Git.

**¿Qué hace la aplicación?** Es un programa de escritorio en Python que lleva el seguimiento de un portafolio con acciones (renta variable) y con CDT, bonos y TES (renta fija). Registra compras, ventas, dividendos, intereses y pagos de capital; valora cada activo a precio de mercado o según sus condiciones contractuales, y calcula:

- el valor invertido y el valor actual,
- la ganancia y de dónde sale (valorización, ventas, dividendos e intereses),
- la rentabilidad acumulada y la rentabilidad efectiva anual (E.A.),
- cómo está repartido el portafolio entre renta fija y renta variable,
- cómo se ha movido cada acción, con una gráfica de velas japonesas y tus compras y ventas marcadas,
- todo lo anterior en pesos (COP) o en dólares (USD).

![Dashboard del portafolio](images/dashboard.png)

## Contenido de la wiki

| Página | Qué encuentras |
|---|---|
| [Arquitectura](Arquitectura) | Las cuatro capas del sistema, sus clases y diagramas |
| [Manual de uso](Manual-de-uso) | Cómo usar cada pantalla, con capturas |
| [Cálculos financieros](Calculos-financieros) | Las fórmulas, con ejemplos numéricos |
| [Flujo de Git](Flujo-de-Git) | Ramas, commits, Pull Requests y cómo resolver conflictos |

## Para empezar en dos minutos

```powershell
git clone https://github.com/cristophh07-dot/Entrega3_Estructura_de_datos.git
cd Entrega3_Estructura_de_datos
py -m venv .venv
.venv\Scripts\activate
py -m pip install -r requirements.txt

py main.py --cargar-ejemplo
```

La última línea abre la aplicación con un portafolio de ejemplo ya cargado. Con `py main.py` se abre con la base de datos propia, y con `py main.py --mock` con datos falsos en memoria, sin internet. Las instrucciones completas están en el [README](https://github.com/cristophh07-dot/Entrega3_Estructura_de_datos#readme).

## Equipo

| Integrante | Responsabilidad |
|---|---|
| Cristopher | Motor de cálculo (`motor/`), `main.py` y administración del repositorio |
| Josué | Modelos (`modelos/`), datos (`datos/`) y diagramas UML (`docs/uml/`) |
| Johan | Interfaz gráfica (`interfaz/`), README y wiki |

## Reglas comunes del proyecto

- El dinero se guarda en **pesos colombianos (COP)**.
- Las tasas son **efectivas anuales** y se escriben en decimal en el código (`0.12` = 12 %). En pantalla se escriben en porcentaje.
- La base de tiempo es de **365 días**.
- Las fechas son `datetime.date` y en pantalla se escriben como `AAAA-MM-DD`.
- Cada archivo tiene **una sola clase** y se llama como ella en `snake_case`.
