🌐 [Italiano](Risultati-ed-esportazione) · [English](Results-and-export-EN) · [Deutsch](Ergebnisse-und-Export-DE) · **Español** · [Français](Resultats-et-export-FR)

# Resultados y exportación

## La página de resultados

De arriba abajo encontrarás:

1. **Filtro**, cerrado al principio: se abre con un clic. Filtra por velocidad («Velocidad superior a»), tipo de vehículo (coches, motos, autobuses, camiones, mediciones manuales), sentido de la marcha, carril y punto de medición («Rueda delantera» o «Esquina del recuadro», solo en las mediciones automáticas). Cuando oculta algo, el título pasa a ser «Filtro (activo)». Las estadísticas, el gráfico y la exportación incluyen solo los pasos mostrados.
2. **Límite de velocidad**, 50 km/h si no lo cambias (el programa recuerda el último valor).
3. **Media, mínima y máxima** de los pasos mostrados, y **Multas**: cuántos vehículos han superado el límite. El número es rojo si hay al menos uno.
4. **Gráfico** con el número de pasos por franjas de 5 km/h, de 0 a 100 km/h; las franjas por encima del límite son **rojas**. Una columna «100+» aparece solo si hace falta.
5. El botón de **exportación**.
6. La **lista** de todos los pasos; los que superan el límite tienen el **borde rojo** y los medidos en la rueda delantera llevan el **icono de una rueda** junto al número. Las flechas sobre la lista la ordenan del primer al último paso (al principio), del último al primero o por velocidad creciente o decreciente.

«Multas» cuenta los vehículos que superan el límite, pero las mediciones de SpeedVision no están homologadas y no pueden usarse para sanciones (consulta [Privacidad y límites](Privacidad-y-limites-ES)).

Al seleccionar un paso aparecen sus botones:

- «Ir a la entrada» e «Ir a la salida» muestran los fotogramas en que se cruzan las líneas;
- «Editar» lo abre en la [medición manual](Medicion-manual-ES);
- «Eliminar» lo quita.

Si cambias la calibración, algunas mediciones pueden dejar de ser válidas (por ejemplo un vehículo que ya no cruza ambas líneas): se excluyen y aparece un aviso. Puedes restaurar la calibración o quitarlas todas con «Eliminar las mediciones no válidas».

Si la calibración con un coche aún no está completa, las velocidades permanecen ocultas: la distancia entre las líneas es solo provisional.

## Exportar

Pulsa «Exportar CSV, PDF e imágenes…» y elige una carpeta. Si hay un filtro activo, el botón pasa a ser «Exportar los N pasos filtrados…».

Se crea una carpeta `<nombre del vídeo>_misure_<fecha y hora>` con:

| Archivo | Contenido |
|---|---|
| `pasos.csv` | un paso por fila: Id, sentido, carril (con más de un carril), hora de entrada y de salida, tiempo empleado, velocidad |
| `informe.pdf` | resumen con estadísticas y gráfico, luego una página por vehículo con los datos y las imágenes sin pixelar |
| `informe_anonimizado.pdf` | el mismo informe con los vehículos pixelados, para compartir |
| `imagenes/` | fotograma de entrada y de salida de cada vehículo, a resolución completa, con las líneas y la hora sobreimpresas |
| `imagenes_anonimizadas/` | las mismas imágenes con los vehículos pixelados |
| `calibrazione.tsacal.json` | la calibración usada, reutilizable |
| `info.txt` | vídeo, calibración, método, filtro y advertencias |

Los nombres de archivos y carpetas, los encabezados del CSV y los textos del PDF siguen el idioma de la interfaz. El CSV usa el separador y los decimales del idioma: en español `;` y la coma, así se abre directamente en Excel.

### Los informes PDF

- **Primera página**: logotipo, vídeo, fecha de exportación, inicio de la grabación, distancia entre las líneas, método de calibración, filtro, número de pasos, media, mínima, máxima y gráfico.
- **Una página por vehículo**: velocidad, sentido, carril, horas, tiempo empleado, incertidumbre, tipo de detección y las imágenes de entrada y de salida.

Hay dos informes, idénticos salvo por las imágenes: `informe.pdf` las tiene sin pixelar, `informe_anonimizado.pdf` con los vehículos pixelados. Para compartir, usa el anonimizado.

«Abrir la carpeta exportada» abre la carpeta en el Explorador de archivos.
