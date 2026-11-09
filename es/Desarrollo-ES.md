🌐 [Italiano](Sviluppo) · [English](Development-EN) · [Deutsch](Entwicklung-DE) · **Español** · [Français](Developpement-FR)

# Desarrollo

SpeedVision está escrito en C# con WPF sobre .NET 10. Es software libre con licencia [MIT](https://github.com/bugeo/SpeedVision/blob/main/LICENSE): los avisos y las propuestas son bienvenidos en las [Issues](https://github.com/bugeo/SpeedVision/issues), los cambios en las pull requests.

## Compilar y probar

Necesitas el [SDK de .NET 10](https://dotnet.microsoft.com/download) y, para las pruebas de vídeo, FFmpeg.

```
git clone https://github.com/bugeo/SpeedVision.git
cd SpeedVision
dotnet build SpeedVision.sln -c Release
dotnet test SpeedVision.sln -c Release
dotnet run --project src/TrafficSpeedAnalyzer.App -c Release
```

La nueva interfaz multiplataforma (Avalonia), todavía en desarrollo, se inicia con `dotnet run --project src/TrafficSpeedAnalyzer.Desktop -c Release`; sus pruebas guardan una captura de cada paso en la carpeta `screenshots` junto a las pruebas.

En Windows, `scripts\ci.cmd` compila y ejecuta las pruebas, escribiéndolo todo en `ci-log.txt`. Cierra SpeedVision antes de compilar: los archivos en uso bloquean la compilación.

- Las pruebas de vídeo generan pequeños vídeos con FFmpeg y comprueban que cada fotograma leído sea exactamente el solicitado; sin FFmpeg se omiten.
- Las pruebas de detección descargan el modelo YOLOX-S la primera vez.

## Estructura

```
src/
  TrafficSpeedAnalyzer.Core       cálculos: geometría, calibración, cruces, velocidades,
                                  exportación CSV y PDF, traducciones
  TrafficSpeedAnalyzer.Video      FFmpeg/FFprobe: metadatos, índice de fotogramas, lectura exacta,
                                  estabilización
  TrafficSpeedAnalyzer.Detection  YOLOX con ONNX Runtime (DirectML en Windows, CoreML en Mac), gestión de modelos, proceso de análisis
  TrafficSpeedAnalyzer.Presentation  view models (MVVM con CommunityToolkit.Mvvm), exportaciones, imágenes
                                  con SkiaSharp: sin WPF, común a Windows, Mac y Linux
  TrafficSpeedAnalyzer.App        interfaz WPF (WPF-UI) para Windows
  TrafficSpeedAnalyzer.Desktop    interfaz multiplataforma (Avalonia) para Windows, Mac y Linux: en desarrollo
tests/
  TrafficSpeedAnalyzer.Core.Tests       trayectorias sintéticas a velocidad conocida, seguidor, PDF, traducciones
  TrafficSpeedAnalyzer.Video.Tests      análisis y vídeos generados con contenido conocido
  TrafficSpeedAnalyzer.Detection.Tests  modelo real en vídeos a velocidad conocida
  TrafficSpeedAnalyzer.Presentation.Tests  view models sin interfaz: medición manual, preguntas, imágenes exportadas
  TrafficSpeedAnalyzer.Desktop.Tests  ventana real sin pantalla: guía paso a paso, líneas dibujadas con el ratón, velocidades esperadas, capturas
docs/                                   web del proyecto (GitHub Pages)
```

`Core` no depende de WPF: los cálculos se prueban sin interfaz.

## Compilación automática y versiones

El flujo de trabajo `.github/workflows/build.yml` compila y ejecuta las pruebas en Windows con cada envío y cada pull request. También prueba en un Mac con chip de Apple (`macos-15`): compila FFmpeg con `scripts/build-ffmpeg-macos.sh` (x264 y vidstab, fuentes fijadas a commits concretos) y ejecuta las pruebas de cálculo, vídeo, detección y view models. La detección usa CoreML, aceptado solo si encuentra los mismos vehículos que la CPU.

Para publicar una versión, crea una etiqueta `vX.Y.Z` (por ejemplo desde Releases → Draft a new release): el flujo ejecuta `scripts/package-release.ps1`, que prepara el zip autónomo para Windows (ejecutable con .NET incluido y FFmpeg en la carpeta `ffmpeg`, descargado de una versión fija y verificado con SHA-256) y lo adjunta a la versión. Para crear el mismo zip en local usa `scripts\package-release.ps1` (`scripts\publish.ps1`, en cambio, incluye el FFmpeg instalado en el PC); para cambiar la versión de FFmpeg, modifica la versión y el SHA-256 al principio de `package-release.ps1`.

## Traducciones

La interfaz está en italiano, inglés, francés, alemán y español.

- En el código los textos están en italiano: `Loc.T("texto")` para un texto fijo, `Loc.S($"texto {valor}")` para un texto con valores. En XAML: `{loc:Tr 'texto'}`.
- Las traducciones están en `src/TrafficSpeedAnalyzer.Core/Localization/strings_xx.json`, con la frase italiana como clave:

```json
"Velocità (km/h)": "Velocidad (km/h)",
"Veicolo {0}": "Vehículo {0}"
```

- Los marcadores como `{0}` y `{1:0.0}` deben quedar iguales en la traducción.
- Un texto sin traducción aparece en italiano.

Para añadir un idioma: crea `strings_xx.json` y añade el idioma a la lista `Loc.Languages` en `Loc.cs`, con el nombre y la cultura para números y fechas.

La wiki también es multilingüe: las páginas en italiano están en la carpeta `wiki` y las traducciones en `wiki/en`, `wiki/de`, `wiki/es` y `wiki/fr`.

## Lista de coches de referencia

`src/TrafficSpeedAnalyzer.Core/Calibration/veicoli_riferimento.csv` contiene los coches para la calibración con un vehículo conocido: marca, modelo, generación, años, longitud y batalla en milímetros, tipo. El archivo está separado por `;` y se lee al arrancar; las filas no válidas se ignoran y se anotan en el registro. Las adiciones y correcciones, con la fuente de las medidas, son muy útiles.
