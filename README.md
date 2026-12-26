# Procesamiento de imágenes con Python y OpenCV

Filtrado gaussiano, pirámides, imágenes híbridas y fusión multiescala, construidos a partir de máscaras gaussianas propias y con un análisis experimental de cada resultado.

<p align="center">
  <img src="assets/hibrida.gif" width="480" alt="Imagen híbrida que se ve como un gato de cerca y como un perro de lejos">
</p>

<p align="center"><em>¿Gato o perro? La imagen es siempre la misma: solo cambia su tamaño.</em></p>

## Qué incluye

| Sección | Contenido |
|---|---|
| 1. Máscaras gaussianas | Discretización de la gaussiana y de sus dos primeras derivadas |
| 2. Filtrado | Suavizado, gradiente, laplaciana de la gaussiana y convolución separable propia con NumPy |
| 3. Pirámides | Pirámides gaussiana y laplaciana, y reconstrucción de la imagen |
| 4. Imágenes híbridas | Elección de las frecuencias de corte y análisis de lo que se percibe a cada escala |
| 5. Fusión de imágenes | Fusión con pirámides frente a la unión directa y a una sola escala |

## Resultados

### Detección de bordes

![Imagen original, magnitud y orientación del gradiente, y laplaciana de la gaussiana](assets/bordes.png)

Todo se calcula con derivadas de la gaussiana (σ = 1.5). En la orientación, el color indica la dirección del gradiente y el brillo, su magnitud.

La convolución separable propia, escrita con NumPy, tarda unas 14 veces más que `cv2.Sobel` (6,0 ms frente a 0,4 ms de mediana en Colab).

### Imágenes híbridas

![Tres imágenes híbridas vistas de cerca y de lejos](assets/parejas.png)

Cada una combina los detalles finos de una imagen con las formas generales de otra, de modo que lo que se percibe depende de la distancia.

El σ de cada filtro se calcula a partir de su frecuencia de corte, y la fórmula se comprueba midiendo el corte real del kernel (error inferior al 0,5 %). Después se comparan seis combinaciones de cortes por pareja: los del artículo de referencia (8 y 24 ciclos por imagen) sirven para dos de las tres, y en la del pez y el submarino funciona mejor 8 y 32.

### Reconstrucción con pirámides laplacianas

Lo que hace exacta la reconstrucción es usar la misma expansión al construir y al reconstruir, no el suavizado previo:

| Experimento | RMSE |
|---|---|
| Misma expansión en ambos pasos | 0.0 |
| Sin suavizado previo | 0.0 |
| Expansión distinta (`resize` y `pyrUp`) | 10.47 |
| Pirámide laplaciana construida de abajo a arriba | 14.22 |

### Fusión de imágenes

Con una sola escala hay que elegir entre una costura visible y perder detalle. La fusión con pirámides (abajo, en el centro) evita ese compromiso:

![Comparación de métodos de fusión](assets/comparacion_fusion.jpg)

## Valoración

El trabajo recibió una valoración muy positiva del profesor de la asignatura, sobre todo la parte de filtrado gaussiano, por su rigor y por la claridad con la que se explica. Entre los aspectos destacados están:

- La interpretación del gradiente como vector y del signo de la segunda derivada.
- El estudio de cómo afecta el ruido a las derivadas.
- La demostración experimental de que da igual en qué orden se apliquen los kernels.
- La comparación con `cv2.Sobel`, igualando antes la escala de ambas respuestas.

## Ejecución

Requiere Python 3.10 o posterior.

```bash
pip install -r requirements.txt
jupyter notebook procesamiento_imagenes.ipynb
```

Las imágenes de entrada no se incluyen. El cuaderno las busca en una carpeta `imagenes/`, junto al `.ipynb`:

`cat.bmp`, `dog.bmp`, `fish.bmp`, `submarine.bmp`, `marilyn.bmp`, `einstein.bmp`, `motorcycle.bmp`, `apple.jpg` y `orange.jpg`.

Los resultados ya están guardados en el cuaderno, así que se puede leer sin ejecutarlo.

## Referencias

- A. Oliva, A. Torralba y P. G. Schyns. *Hybrid images*. ACM Transactions on Graphics, 25(3), 527-532, 2006.
- P. J. Burt y E. H. Adelson. *A multiresolution spline with application to image mosaics*. ACM Transactions on Graphics, 2(4), 1983.

## Imágenes

Las fotografías que aparecen en las figuras no son mías y se usan solo con fines educativos. La manzana y la naranja proceden del trabajo de Burt y Adelson. Las parejas de las imágenes híbridas y la motocicleta son del material docente del curso CS143 de la Universidad de Brown.

## Sobre el proyecto

Autor: Izan Morales Castelar. Parte de las prácticas de Visión por Computador del Grado en Ingeniería Informática de la Universidad de Granada. Las funciones de lectura y visualización parten del código de apoyo de la asignatura.

### Uso de IA

En la práctica original utilicé como apoyo la versión gratuita de Claude, en concreto el modelo Sonnet 5.5. El uso en cada parte se detalla al final del cuaderno.
