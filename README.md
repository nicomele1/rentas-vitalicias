# Rentas vitalicias y el riesgo del salario mínimo

En Colombia ninguna pensión puede ser menor a un salario mínimo, así que las rentas vitalicias de un
SMMLV suben cada año con el mínimo y no con el IPC. Este proyecto calcula la reserva de una cartera de
rentas vitalicias y mide cuánto más hay que reservar si el mínimo sigue creciendo por encima de la
inflación.

Ojo con los datos: la cartera de 5.000 pólizas es inventada (sintética) y la tasa técnica del 4 % real
es un supuesto mío. Lo real es la tabla de mortalidad RV08 y el histórico del SMMLV y del IPC. Los
montos en pesos son de la cartera de ejemplo; lo que sirve para otra cartera es el método y el tamaño
relativo de los efectos.

## Pregunta

¿Cuánta reserva adicional necesita la cartera si el SMMLV sigue subiendo más que el IPC, y cuánto
capital haría falta para cubrir ese riesgo al 99,5 %?

## Por qué importa

Las mesadas mayores al mínimo se reajustan con el IPC del año anterior (Ley 100, art. 14), pero las
de un salario mínimo suben con el decreto del SMMLV (Constitución, art. 48). Entre 2004 y 2025 el
mínimo creció en promedio 1,9 puntos más que la inflación, y en 2026 subió 23 % con una inflación de
5,1 %. La aseguradora carga con esa diferencia durante toda la vida del pensionado y de su cónyuge.
En el sector se le llama deslizamiento del salario mínimo.

## Qué hice

- **Mortalidad** (`mortality.py`): tablas RV08 de hombres y mujeres sacadas de la Resolución 1555 de
  2010, con supervivencia mensual por UDD. Comprobé que reproducen la esperanza de vida publicada.
- **Rentas** (`annuities.py`): renta mensual anticipada con 13 mesadas, individual o conjunta con
  sustitución al 100 % al cónyuge. Probadas contra fórmulas cerradas y casos hechos a mano.
- **Cartera** (`portfolio.py`): 5.000 pólizas con semilla fija; 55 % en exactamente 1 SMMLV, el resto
  entre 1,01 y 25 SMMLV, y 57 % con cónyuge.
- **Reserva** (`reserves.py`, `sql/`): valor presente de las mesadas a la tasa técnica real. El cálculo
  por póliza va en Python y los agregados en SQL sobre DuckDB.
- **Indexación** (`indexation.py`): en términos reales, las mesadas de 1 SMMLV crecen con el
  diferencial SMMLV − IPC y las demás quedan constantes hasta que el mínimo las alcanza.
- **Riesgo** (`indexation.py`, `risk.py`): un AR(1) del diferencial y la inflación calibrado con
  2004–2025, 10.000 trayectorias y VaR/TVaR al 99,5 %.

Los supuestos, con unidad y fuente, están en [`config/assumptions.yaml`](config/assumptions.yaml), y
las decisiones que fui tomando en [`docs/decisions.md`](docs/decisions.md).

## Resultados

La reserva base (mínimo creciendo igual que el IPC) da 2,59 billones de pesos, unas 177 veces la
nómina mensual. Las pólizas de 1 SMMLV son el 55 % de la cartera y el 33 % de la reserva.

### Cada punto de diferencial cuesta cerca de 4 % de reserva

Con el diferencial promedio de 2004–2025 (+1,88 pp) la reserva sube 7,9 %, unos 204 mil millones.
El 95 % de ese aumento viene de las pólizas que hoy están en el mínimo; el resto, de mesadas un poco
mayores que el mínimo termina alcanzando.

![Escenarios determinísticos](reports/figures/indexacion_determinista.png)

### La reserva base se queda corta en todas las simulaciones

Con el AR(1), la insuficiencia esperada es 10,1 % de la reserva base, el VaR al 99,5 % es 17,5 % y el
TVaR 18,5 %. El capital (VaR menos la media) sale en 7,4 %, unos 192 mil millones. Si el diferencial
arranca en el +17,9 pp de 2026, la media sube a 16,6 % y el VaR a 25,8 %.

![Distribución de la insuficiencia](reports/figures/insuficiencia_montecarlo.png)

### 2026 rompe el modelo histórico

Si se incluye 2026 en la calibración, el AR(1) sale explosivo (persistencia mayor que 1). Por eso lo
dejé fuera y lo uso como escenario de estrés.

![Diferencial histórico y simulado](reports/figures/diferencial_trayectorias.png)

### La tasa técnica mueve más, pero la indexación no se puede cubrir

±100 pb de tasa cambian la reserva entre −9,0 % y +10,6 %; un choque de longevidad de −20 % en q_x la
sube 5,6 %, y un punto de diferencial, 3,8 %. El riesgo de tasa se maneja con los activos; para el
diferencial no hay un instrumento en el mercado.

![Sensibilidades](reports/figures/tornado_sensibilidades.png)

Las tablas están en [`reports/tables/`](reports/tables/) y hay un resumen ejecutable en
[`notebooks/01_resumen.ipynb`](notebooks/01_resumen.ipynb).

## Limitaciones

- La cartera es sintética. Con datos reales, lo que más cambia la conclusión es qué parte de la
  cartera está en el mínimo.
- La tasa técnica de 4 % no es la vigente de la Superfinanciera. Esto no replica la reserva
  regulatoria, y la medida de capital sigue la idea de Solvencia II, no la norma colombiana.
- La RV08 es estática: no proyecta mejoras de mortalidad. El choque de longevidad lo aproxima.
- Solo modelo al cónyuge, con vida independiente. No incluyo hijos ni la pensión temporal del
  cónyuge menor de 30 años.
- El AR(1) usa 22 datos, innovaciones normales y parámetros fijos, así que probablemente subestima la
  cola. El piso de 0 pp en el diferencial es una simplificación.
- El SMMLV lo tomé de Actualícese, que compila los decretos, porque el servidor del Banco de la
  República estaba caído. El valor de 2026 es transitorio (Decreto 0159 de 2026).
- No entran activos, ALM, gastos ni los mecanismos del Estado para cubrir el deslizamiento.

## Cómo correrlo

Python 3.11 o superior.

```bash
make setup     # entorno e instalación
make data      # opcional: reconstruye data/raw desde los originales archivados
make test      # pytest
make run       # crea data/processed/rentas.duckdb e imprime los resultados
make report    # regenera figuras y tablas
make notebook  # ejecuta el notebook
```

Corre en segundos. DuckDB está fijado en `<2` porque las versiones 2.x necesitan AVX y mi equipo no
lo tiene.

## Datos

| Dato | Tipo | Fuente |
|---|---|---|
| Mortalidad RV08 | Real | Superfinanciera, Resolución 1555 de 2010 |
| IPC dic–dic 2003–2025 | Real | DANE |
| SMMLV 1990–2026 | Real (fuente secundaria) | Actualícese, a partir de los decretos |
| Cartera de pólizas | Sintética | `rentas.portfolio` |
| Tasa técnica 4 % real | Supuesto | — |
| Parámetros del AR(1) | Calibrados | `rentas.indexation.calibrate` |

URLs y fechas de descarga en [`data/raw/SOURCES.md`](data/raw/SOURCES.md).
