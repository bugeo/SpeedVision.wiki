🌐 [Italiano](Installazione) · [English](Installation-EN) · [Deutsch](Installation-DE) · **Español** · [Français](Installation-FR)

# Instalación

## Qué necesitas

- Windows 10 u 11 de 64 bits.
- Nada más que instalar: el zip contiene el programa con .NET y FFmpeg, que sirve para leer los vídeos.
- Solo para la calibración con el mapa necesitas **Microsoft Edge WebView2**, ya incluido en Windows 11 y en Windows 10 actualizado.

No hace falta una tarjeta gráfica: si la hay, el programa intenta usarla para el análisis automático; si no, usa el procesador.

## Instalar SpeedVision

1. Abre la página [Releases](https://github.com/bugeo/SpeedVision/releases) y descarga el zip de la última versión (`SpeedVision-vX.Y.Z-win-x64.zip`, unos 150 MB).
2. Clic derecho sobre el zip, **«Extraer todo»**, y elige una carpeta, por ejemplo `Documentos\SpeedVision`. No abras el programa desde dentro del zip sin extraerlo: no encontraría FFmpeg.
3. Abre `SpeedVision.exe` desde la carpeta extraída.

Si Windows muestra «Windows protegió su PC», pulsa «Más información» y luego «Ejecutar de todas formas»: ocurre con los programas descargados de internet que aún no están firmados digitalmente.

En la carpeta extraída, junto a `SpeedVision.exe`, están:

- `ffmpeg\`: FFmpeg (`ffmpeg.exe` y `ffprobe.exe`), con su licencia y procedencia;
- `Map\`: la página del mapa para la calibración;
- `veicoli_riferimento.csv`: la lista de coches para la calibración con un vehículo conocido.

Para actualizar SpeedVision, extrae la nueva versión encima de la antigua: los ajustes y los modelos descargados se conservan.

## Si el programa dice «Hace falta FFmpeg»

Solo ocurre si falta la carpeta `ffmpeg` junto a `SpeedVision.exe`, por ejemplo si copiaste solo el ejecutable. Vuelve a extraer el zip completo. También puedes instalar FFmpeg desde PowerShell con `winget install --id Gyan.FFmpeg -e`, o indicar dónde está con «Indicar dónde está ffmpeg.exe…».

## El modelo para el reconocimiento de vehículos

La primera vez que usas el [análisis automático](Analisis-de-vehiculos-ES), el programa descarga el modelo YOLOX elegido, una sola vez, desde GitHub. El archivo se comprueba (SHA-256) y se guarda en:

```
%LocalAppData%\TrafficSpeedAnalyzer\models
```

En un PC sin internet puedes copiar allí el modelo a mano.

## Idioma

La interfaz está en italiano, inglés, francés, alemán y español. Al arrancar sigue el idioma de Windows; puedes cambiarlo en «Ajustes», arriba a la derecha. Las exportaciones (nombres de archivo, CSV, PDF) también están en el idioma elegido.
