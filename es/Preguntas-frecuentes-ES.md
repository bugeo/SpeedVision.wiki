🌐 [Italiano](Domande-frequenti) · [English](FAQ-EN) · [Deutsch](Haeufige-Fragen-DE) · **Español** · [Français](Questions-frequentes-FR)

# Preguntas frecuentes

## Al arrancar aparece «You must install .NET Desktop Runtime»

Con la versión descargada de [Releases](https://github.com/bugeo/SpeedVision/releases) no ocurre, porque ya incluye .NET. Si has compilado tú el programa, normalmente la compilación se interrumpió a medias porque SpeedVision estaba abierto: cierra todas las ventanas de SpeedVision (comprueba también el Administrador de tareas) y vuelve a compilar.

## «Hace falta FFmpeg para leer los vídeos»

El programa no encuentra la carpeta `ffmpeg` junto a `SpeedVision.exe`: normalmente porque se abrió desde dentro del zip sin extraerlo, o porque solo se copió el ejecutable. Extrae el zip completo con «Extraer todo» y abre `SpeedVision.exe` desde la carpeta extraída. Consulta [Instalación](Instalacion-ES#si-el-programa-dice-hace-falta-ffmpeg).

## La estabilización no está disponible

El programa está usando otro FFmpeg, instalado en el PC, que no incluye el filtro vidstab o el codificador H.264. Con la versión del zip no ocurre. Si usas tu propio FFmpeg, instala la versión completa con `winget install --id Gyan.FFmpeg -e`.

## El mensaje del análisis dice «CPU (la tarjeta gráfica daba resultados no válidos)»

En algunos PC la tarjeta gráfica devuelve resultados erróneos sin indicar ningún error. SpeedVision lo comprueba antes de cada análisis y en ese caso usa el procesador: los resultados son correctos, solo más lentos.

## El análisis es lento

- Activa «Saltar los tramos sin movimiento».
- Usa el modelo Equilibrado (YOLOX-Tiny) o Rápido (YOLOX-Nano).
- Con «Prueba de velocidad» ves cuánto tardará antes de lanzar el análisis completo.

Consulta [Análisis de vehículos](Analisis-de-vehiculos-ES).

## Las velocidades están ocultas («–»)

Estás calibrando con un coche y la calibración aún no está completa: la distancia entre las líneas es solo provisional. Reconoce un coche en el paso [Calibración](Calibracion-ES#con-un-coche-que-reconozco).

## «Ningún vehículo cruza las líneas A y B»

Faltan el análisis o la calibración, o los vehículos seguidos no cruzan ambas líneas. Comprueba que las líneas estén dentro del tramo en el que los vehículos se ven enteros.

## El mapa no se abre

La calibración con el mapa requiere Microsoft Edge WebView2 (ya incluido en Windows 11) y conexión a internet. Si el programa indica que faltan los archivos del mapa, vuelve a instalarlo.

## Mi modelo de coche no está en la lista

Escribe la longitud del coche en metros y pulsa «Usar esta longitud». También puedes añadirlo al archivo `veicoli_riferimento.csv` junto a `SpeedVision.exe` y proponerlo para todos con una [incidencia](https://github.com/bugeo/SpeedVision/issues).

## ¿Funciona en Mac o Linux?

No, SpeedVision es un programa para Windows.

## ¿Dónde encuentro el registro de errores?

Pulsa «Ajustes» arriba a la derecha y luego «Abrir el registro», o abre:

```
%LocalAppData%\TrafficSpeedAnalyzer\logs\app.log
```

Adjúntalo cuando abras una [incidencia](https://github.com/bugeo/SpeedVision/issues).
