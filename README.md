# Minitarea 4: la aproximación de Apophis

Minitarea 4 de Mecánica Celeste (2026-2), Universidad de Antioquia, profesor Jorge I. Zuluaga. Autor: Mateo Chavarria Gonzalez.

Se integra la órbita del asteroide (99942) Apophis con `rebound` desde un año antes de su paso cercano a la Tierra del 13 de abril de 2029, con cinco modelos de gravedad que incluyen distintos cuerpos. Se compara la distancia de máxima aproximación de cada modelo con el valor de NASA Science.

## Qué hace

1. Calcula el radio de la órbita geoestacionaria a partir del día sideral y de μ de la Tierra.
2. Arma cinco simulaciones con vectores de estado de JPL Horizons: solo el Sol; Sol y Tierra; Sol y baricentro Tierra-Luna; Sol, baricentro Tierra-Luna, Venus y Marte; y Sol con todos los planetas. Apophis va como última partícula.
3. Arma una simulación de referencia con el Sol, los ocho planetas y la Luna, y toma de ahí la posición verdadera de la Tierra.
4. Busca la distancia mínima de cada modelo por etapas: pasos de 10 minutos, 1 minuto y 10 segundos.
5. Para el mejor modelo, grafica las órbitas, la trayectoria geocéntrica de Apophis entre 24 horas antes y después del paso, y la distancia en función del tiempo.

## Resultado

| Modelo | Distancia mínima | Mínimo respecto al paso nominal |
|---|---|---|
| Solo el Sol | 56654 km | 240.7 min |
| Sol y Tierra | 50857 km | 53.2 min |
| Sol y baricentro Tierra-Luna | 58323 km | 9.7 min |
| Sol, baricentro T-L, Venus y Marte | 57507 km | 3.0 min |
| Sol y todos los planetas | 38912 km | 0.2 min |
| Valor predicho (NASA Science) | 38378 km | |

Solo el modelo con todos los planetas se acerca al valor predicho (1.4 % de diferencia). La Tierra aislada se descoloca 885405 km de su posición real después de un año, mientras que el baricentro Tierra-Luna queda a 19322 km.

## Contenido

| Archivo | Qué es |
|---|---|
| `La_aproximacion_de_Apophis.ipynb` | Notebook de la minitarea. |
| `LICENSE` | Licencia MIT. |

## Cómo correrlo

Se escribió y corrió en Google Colab. Abre el notebook y ejecuta las celdas en orden; la primera instala `pymcel` y `rebound`. Necesita conexión a internet para consultar Horizons. La armada de las simulaciones y la búsqueda del mínimo toman unos minutos.

## Fuentes

- [pymcel](https://pypi.org/project/pymcel/), la librería del curso, para las constantes y la consulta a Horizons.
- [REBOUND](https://rebound.readthedocs.io) (Rein y Liu 2012), para la integración.
- [JPL Horizons](https://ssd.jpl.nasa.gov/horizons/), para los vectores de estado.
- [Apophis, NASA Science](https://science.nasa.gov/solar-system/asteroids/apophis/), para la fecha del paso y la distancia a la superficie de la Tierra.
- Notebooks y notas de clase del curso (prof. Zuluaga).

## Uso de IA

Se usó Claude (Anthropic) como asistente para las gráfica y para revisar las celdas de texto. El código fue revisado y el profesor lo evaluó como parte del curso.

## Licencia

MIT, © 2026 Mateo Chavarria Gonzalez. Ver [`LICENSE`](LICENSE).
