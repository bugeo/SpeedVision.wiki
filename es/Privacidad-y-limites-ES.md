🌐 [Italiano](Privacy-e-limiti) · [English](Privacy-and-limits-EN) · [Deutsch](Datenschutz-und-Grenzen-DE) · **Español** · [Français](Confidentialite-et-limites-FR)

# Privacidad y límites

## Tus datos se quedan en el PC

La apertura del vídeo, la estabilización, el reconocimiento de vehículos, los cálculos y las exportaciones se hacen todos en tu ordenador. SpeedVision solo usa internet para:

- descargar una vez el modelo YOLOX desde GitHub;
- la calibración con el mapa, que carga mapas y fotos por satélite (OpenStreetMap, Esri) y la búsqueda de lugares. En ese caso se envía lo que buscas y la zona que miras, nunca el vídeo.

## Matrículas y personas

Los vídeos de tráfico contienen datos personales: matrículas, caras, personas a bordo. En Europa están protegidos por el RGPD.

- Las imágenes sin pixelar deben guardarse y compartirse con cuidado.
- La carpeta `imagenes` e `informe.pdf` están sin pixelar. La carpeta `imagenes_anonimizadas` e `informe_anonimizado.pdf` muestran los mismos fotogramas con todo el recuadro de cada vehículo seguido pixelado: la forma del vehículo sigue siendo reconocible, las matrículas y las caras no. En las mediciones manuales se cubre un área del tamaño de un coche alrededor del punto indicado.
- Los vehículos no seguidos (por ejemplo aparcados), los peatones y las matrículas fuera de esas zonas siguen siendo visibles: **revisa las imágenes antes de compartirlas**.

Infórmate también sobre las normas para grabar la vía pública en tu país.

## Las mediciones no están homologadas

SpeedVision es una herramienta para conocer el tráfico, por ejemplo para documentar un problema de velocidad en tu calle y hablarlo con el ayuntamiento. **No es un radar**: sus mediciones no tienen valor legal y no pueden usarse para multas ni sanciones.

La precisión depende sobre todo de:

- la distancia entre las líneas, es decir, el método de [calibración](Calibracion-ES);
- la posición de la cámara (consulta [Consejos de grabación](Consejos-de-grabacion-ES));
- la precisión de los recuadros o de los clics en cada vehículo.

Cada velocidad va acompañada de su incertidumbre: consulta [Cómo se calcula la velocidad](Calculo-de-la-velocidad-ES).
