🌐 [Italiano](Video) · [English](Video-EN) · [Deutsch](Video-DE) · **Español** · [Français](Video-FR)

# Vídeo

El primer paso: abre el vídeo que quieres analizar y comprueba que se lee correctamente.

## Abrir el vídeo

Arrastra el archivo al recuadro de la derecha, o pulsa «Abrir vídeo» o «Elegir un archivo…». SpeedVision lee todos los formatos que FFmpeg sabe leer: MP4, MOV, MKV, AVI…, también el HEVC de los iPhone y los vídeos con frecuencia de fotogramas variable.

Encima del vídeo aparecen la resolución, los fotogramas por segundo, la duración, el tamaño y el códec.

¿No tienes un vídeo propio? «Descargar vídeos de ejemplo», junto a «Abrir vídeo», abre en el navegador la [carpeta de vídeos de prueba](https://github.com/bugeo/SpeedVision/tree/main/samples): descarga uno y ábrelo.

### Frecuencia de fotogramas variable

Muchos móviles graban con una frecuencia de fotogramas que cambia durante la grabación. No es un problema: SpeedVision lee del archivo el tiempo real de cada fotograma, en lugar de calcularlo a partir del número de fotograma.

## Moverse por el vídeo

| Acción | Tecla |
|---|---|
| Fotograma anterior / siguiente | ← / → |
| Retroceder / avanzar 10 fotogramas | Mayús+← / Mayús+→ |
| Reproducir / pausa | Espacio |
| Inicio / final del vídeo | Inicio / Fin |
| Ampliar | rueda del ratón |
| Mover la vista ampliada | arrastrar con el botón derecho |

## Estabilización

Si el trípode vibra (viento, vehículos pesados), la imagen se desplaza y las líneas dejan de estar sobre las referencias del suelo. La estabilización alinea cada fotograma con el primero, sin cambiar los tiempos de los fotogramas.

- «Sí, estabilizar» crea una copia estabilizada del vídeo con FFmpeg (filtro vidstab). Funciona con el FFmpeg incluido en el zip.
- «Usar el original» vuelve al vídeo sin estabilizar.
- «Guardar copia…» guarda el vídeo estabilizado en la carpeta que elijas.
- «Liberar» elimina los vídeos estabilizados guardados, excepto el que está en uso.

Una copia ya estabilizada del mismo vídeo se reutiliza enseguida. En los bordes, la parte del encuadre que se pierde con la corrección se rellena repitiendo los píxeles del borde.

## Inicio de la grabación

Sirve para tener las horas reales (por ejemplo 08:30:12) en el CSV, en el PDF y en las imágenes. SpeedVision intenta leerlo de los metadatos del vídeo:

- los vídeos de los móviles suelen contenerlo; algunos guardan la hora de **fin** de la grabación, así que compruébalo;
- si falta, escríbelo a mano: la casilla ya tiene la forma `__/__/____ __:__:__`, basta con escribir las cifras del día, mes, año, horas, minutos y segundos, y el cursor salta solo las barras y los dos puntos.

Pulsa «Confirmar la fecha» o «Continuar sin fecha» (las horas serán el tiempo desde el inicio del vídeo): el programa pasa enseguida al paso [Carretera](Carretera-ES).

Para cambiar la fecha más tarde, vuelve al paso Vídeo: corrige las cifras y pulsa de nuevo «Confirmar la fecha» (o «Continuar sin fecha» para quitarla). El recuadro vuelve a resaltarse en verde hasta que se guarda el cambio.
