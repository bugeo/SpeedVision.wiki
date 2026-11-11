🌐 [Italiano](Analisi-veicoli) · [English](Vehicle-analysis-EN) · [Deutsch](Fahrzeuganalyse-DE) · **Español** · [Français](Analyse-des-vehicules-FR)

# Análisis de vehículos

Pulsa «Analizar todo»: el programa encuentra los vehículos en cada fotograma y los sigue a lo largo del vídeo. Las velocidades aún no se calculan: hacen falta las líneas A y B, que colocarás en la [Calibración](Calibracion-ES).

## Cómo funciona

- El reconocimiento usa los modelos **YOLOX** (Megvii) con ONNX Runtime, en tu PC.
- Un seguidor (ByteTrack) une los recuadros del mismo vehículo de un fotograma al siguiente.
- En cada recuadro el programa busca las ruedas: el punto en que la rueda delantera toca el asfalto es la referencia más precisa para la medición (consulta [Cómo se calcula la velocidad](Calculo-de-la-velocidad-ES#el-punto-de-referencia-del-vehículo)).
- Se descartan las trayectorias demasiado cortas, las que quedan fuera de la carretera y los recuadros cortados por el borde de la imagen.

## Modelo

El modelo, la aceleración y las opciones se eligen en la ventana «Ajustes», arriba a la derecha; durante el análisis no se pueden cambiar. El modelo predeterminado es YOLOX-S.

| Modelo | Cuándo usarlo |
|---|---|
| Preciso (YOLOX-S) | recomendado |
| Equilibrado (YOLOX-Tiny) | PC lentos |
| Rápido (YOLOX-Nano) | PC muy lentos; se pierden más vehículos |

La primera vez pulsa «Descargar el modelo»: se descarga una sola vez desde GitHub. Los vídeos no se envían.

## Aceleración

Si el PC tiene una tarjeta gráfica compatible, SpeedVision intenta usarla (DirectML). Antes comprueba que dé los mismos resultados que el procesador en una imagen de prueba: en algunos PC la tarjeta gráfica devuelve resultados erróneos sin indicar ningún error. En ese caso usa el procesador y lo indica en el mensaje final.

«Prueba de velocidad» mide cuántos milisegundos hacen falta por fotograma en este PC y estima la duración del análisis completo.

## Opciones

- **Saltar los tramos sin movimiento**: el modelo no se ejecuta mientras la carretera está vacía. Hace el análisis mucho más rápido en los vídeos largos.
- **Confianza mínima para seguir un vehículo**: más alta significa menos vehículos falsos, pero algún vehículo perdido. El valor recomendado es 0,50.

## Iniciar e interrumpir

- «Analizar todo» analiza el vídeo desde el principio.
- «Desde el fotograma actual» empieza en el fotograma mostrado y llega hasta el final.
- «Interrumpir» detiene el análisis; los vehículos encontrados hasta ese momento se conservan.

Si vuelves a lanzar el análisis cuando ya hay resultados automáticos, el programa pregunta qué hacer: «Sí» elimina los pasos automáticos anteriores, «No» los conserva y añade los nuevos.

Al final, un mensaje indica los vehículos seguidos, el tiempo empleado, la velocidad del análisis en fotogramas por segundo y las trayectorias descartadas.
