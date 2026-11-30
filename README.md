# Segmentación de tejidos cerebrales en resonancia magnética (MNI152)

Segmento líquido cefalorraquídeo (LCR), sustancia gris y sustancia blanca **solo por brillo** (k-means) en un cerebro promedio, y analizo con detalle **cuándo y por qué falla**: efecto de volumen parcial, sesgo de intensidad del escáner y un control que destruye la anatomía sin cambiar el volumen.

El objetivo no es obtener la mejor segmentación posible, sino entender los límites de un método simple y de las métricas que se usan para evaluarlo.

## Resumen de resultados

| Experimento | Resultado |
|---|---|
| Segmentación por brillo (k-means) | Acuerdo 89,1 %. Dice: LCR 0,736 · gris 0,897 · blanca 0,931 |
| Vóxeles con mezcla de tejidos | 30,5 % / 47,5 % / 69,0 % del cerebro según el umbral (0,7 / 0,8 / 0,9). Con umbral 0,8: error 0,2 % en vóxeles puros y 22,6 % en mixtos |
| Sesgo de intensidad de ±15 % | Volumen total de sustancia gris +1,1 %, pero entre −29,5 % y +11,4 % según la zona. Dice gris 0,897 → 0,859 |
| Corrección simple en 1D (la mía) | Dice gris 0,861: **no recupera** el rendimiento |
| Corrección N4 en 3D (SimpleITK) | Dice gris 0,865: **mejora parcial** (recupera un 16–28 % de lo perdido) |
| Vóxeles barajados (control) | El volumen de gris no cambia (890.938 mm³), pero el Dice cae de 0,897 a 0,521 (azar) |
| Volumen de gris: k-means frente a referencia | 890.938 mm³ frente a 1.091.139 mm³ (k-means cuenta un 18,3 % menos) |

## Datos

Plantilla **MNI152** (promedio de resonancias T1 de 152 adultos, resolución de 1 mm, 197 × 233 × 189 vóxeles; 1.882.989 dentro de la máscara cerebral) y sus mapas de probabilidad de sustancia gris y blanca, incluidos en la librería [nilearn](https://nilearn.github.io/). No hay que descargar nada aparte.

## Métodos

1. **Segmentación:** k-means con 3 grupos sobre el brillo de los vóxeles dentro de la máscara cerebral, sin usar su posición. Los grupos se ordenan de oscuro a claro (LCR, sustancia gris, sustancia blanca). `n_init = 10` en el paso 2 y `n_init = 3` en los experimentos de sesgo; semilla 0.
2. **Referencia:** cada vóxel se asigna al tejido más probable según los mapas de la plantilla. El LCR se define como '1 − gris − blanca' (aproximación propia).
3. **Métricas:** acuerdo global y coeficiente de Dice por tejido.

## Análisis y hallazgos

### 1. Segmentación por brillo
El tejido peor segmentado es el LCR (Dice 0,736). Los errores se concentran en la confusión entre LCR y sustancia gris y en menor medida entre gris y blanca. K-means solo ve el histograma de brillo, no la posición de cada vóxel.
![Segmentación por K-Means](fig_kmeans.png)

### 2. Dónde falla: efecto de volumen parcial
La corteza mide pocos milímetros, de modo que muchos vóxeles de 1 mm contienen más de un tejido y su brillo es una mezcla. Defino la *pureza* de un vóxel como la probabilidad de su tejido dominante.

Con umbral 0,8, el 47,5 % de los vóxeles es mixto y concentra aproximadamente el 99 % de los errores (error del 22,6 % en mixtos frente al 0,2 % en puros). Los mixtos se localizan en la corteza, los bordes de los ventrículos y las transiciones entre tejidos. El porcentaje depende del umbral, por eso se dan tres.

![Tasa de error según la pureza del vóxel](fig_tasaerrorVSpureza.png)

![Localización y brillo de los vóxeles mixtos](fig_mixtos.png)

### 3. El escáner: sesgo de intensidad
Los escáneres reales no dan un brillo uniforme. Simulo un gradiente suave de ±15 % (30 % de rango) a lo largo del eje vertical y repito la segmentación.

- **Volumen total de sustancia gris:** 890.938 → 900.753 mm³ (+1,1 %). Casi no cambia.
- **Por zonas (quintos de altura, de inferior a superior):** +4,5 %, +11,4 %, +6,9 %, −8,9 % y −29,5 %.

Los errores se compensan en el total pero no en cada región. Un estudio que mida el volumen de una zona concreta se vería afectado aunque el volumen global parezca correcto.

![Cambio en el volumen de sustancia gris por zonas](images/fig_sesgo.png)

| | Acuerdo | Dice LCR | Dice gris | Dice blanca |
|---|---|---|---|---|
| Original | 0,891 | 0,736 | 0,897 | 0,931 |
| Con sesgo | 0,851 | 0,727 | 0,859 | 0,877 |
| Corrección 1D | 0,858 | 0,738 | 0,861 | 0,889 |
| N4 (3D) | 0,861 | 0,740 | 0,865 | 0,892 |

### 4. Por qué falló mi corrección
Mi corrección 1D ajusta un polinomio de segundo grado al brillo de lo que k-means clasifica como sustancia blanca (sin usar la referencia) y lo divide, con dos iteraciones. No mejoró el Dice de la sustancia gris (0,859 → 0,861) y empeoró la distribución por zonas: respecto al original, la sustancia gris cambió −47,5 % en la zona inferior y −17,7 % en la superior.

El diagnóstico apunta a que la hipótesis de partida era falsa: **en la imagen original el brillo mediano de la sustancia blanca no es constante en z** (de ~0,76 abajo a ~0,86 hacia z ≈ 100 y ~0,77 arriba, una variación de más del 10 %). La corrección interpretó esa variación como sesgo del escáner. Esa variación es compatible con diferencias anatómicas reales (por ejemplo, cerebelo y tronco encefálico en la parte inferior, o vóxeles mixtos en la superior), pero no lo he comprobado.

![Brillo mediano de la sustancia blanca según la altura](images/fig_blanca_z.png)

La corrección profesional **N4 en 3D** (SimpleITK) mejora el resultado solo en parte y no iguala el original.

### 5. Control: mezclar los vóxeles
Barajo el brillo de una fracción de los vóxeles (0, 25, 50, 75 y 100 %), destruyendo la anatomía, y clasifico con el mismo k-means.

| Fracción mezclada | Volumen de sustancia gris (mm³) | Dice gris |
|---|---|---|
| 0 % | 890.938 | 0,897 |
| 25 % | 890.938 | [..] |
| 50 % | 890.938 | [..] |
| 75 % | 890.938 | [..] |
| 100 % | 890.938 | 0,521 |

K-means solo usa el histograma de brillo, que no cambia al barajar, por lo que el volumen es idéntico en todos los casos. El Dice sí cae porque mide el solapamiento espacial.

Con todos los vóxeles mezclados, la clasificación equivale a asignar etiquetas al azar, y el Dice esperado en ese caso es 2·p·r / (p + r), donde p es la proporción de sustancia gris según k-means (0,473) y r según la referencia (0,579). Esto da 0,521, que coincide con el valor medido.

![Dice y volumen según la fracción de vóxeles mezclados y Corte axial con 0 %, 50 % y 100 % de vóxeles mezclados](fig_barajado.png)


Además, el volumen constante no es necesariamente el correcto: k-means cuenta 890.938 mm³ de sustancia gris frente a 1.091.139 mm³ de la referencia, un 18,3 % menos. Esta diferencia depende de cómo se ha definido la referencia (el LCR como complemento), así que la interpreto como un orden de magnitud y no como un valor exacto.

## Conclusiones

- El error de una segmentación por brillo se concentra en los vóxeles con mezcla de tejidos.
- Un sesgo de intensidad suave puede dejar casi intacto el volumen total y alterar mucho el de cada zona.
- **Un volumen correcto no prueba una segmentación correcta:** el volumen no depende de la posición de los vóxeles y además puede diferir del de la referencia. Para evaluar hay que medir también el solapamiento espacial (Dice).
- Corregir el sesgo exige un modelo que no confunda la anatomía con el defecto: la corrección simple empeoró el resultado y N4 lo mejoró solo en parte.

## Limitaciones

- El cerebro es un **promedio de 152 personas**: sirve para comparar métodos, pero no dice nada sobre un individuo.
- La referencia sale de los mismos mapas de probabilidad con los que se definen los vóxeles mixtos, así que no es una validación independiente y parte del resultado del análisis de vóxeles mixtos está en el diseño.
- El LCR se ha estimado como complemento de gris y blanca, lo que afecta a su Dice y a la comparación de volúmenes.
- El umbral que define un vóxel mixto es arbitrario.
- El sesgo simulado varía solo con la altura, y mi corrección también es unidimensional. Los escáneres reales tienen campos de intensidad en 3D.
- Se ha usado una sola semilla de k-means y un solo cerebro.

## Estructura del repositorio

```
├── segmentacion_cerebro_mni152.ipynb   # cuaderno con todo el análisis
├── README.md
└── images/                             # figuras usadas en este README
```

## Cómo ejecutarlo

1. Abrir el cuaderno en colab
2. Ejecuta las celdas de arriba abajo.

## Créditos

Idea inspirada en @vardhan.bio. Datos: plantilla MNI152, vía nilearn. Implementación, análisis y conclusiones propios.

---
Autora: Rocío Gómez Díaz · Ingeniería Biomédica, Universidad Rey Juan Carlos
