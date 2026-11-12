🌐 [Italiano](Risultati-ed-esportazione) · [English](Results-and-export-EN) · [Deutsch](Ergebnisse-und-Export-DE) · **Español** · [Français](Resultats-et-export-FR)

# Resultados y exportación

## La página de resultados

Abajo del panel hay cuatro botones en una fila: **Límite** (muestra el límite actual, por ejemplo «Límite: 50 km/h») y **Estadísticas** se abren en una ventana; **Exportar** y **Generar vídeo** preguntan enseguida dónde guardar. El botón **Filtro** está encima de la lista de pasos, también se abre en una ventana y se resalta cuando el filtro está activo.

De arriba abajo encontrarás:

1. **Filtro**, cerrado al principio: se abre con un clic. Filtra por velocidad («Velocidad superior a»), tipo de vehículo (coches, motos, autobuses, camiones, mediciones manuales), sentido de la marcha, carril y punto de medición («Rueda delantera» o «Esquina del recuadro», solo en las mediciones automáticas). Cuando oculta algo, el título pasa a ser «Filtro (activo)». Las estadísticas, el gráfico y la exportación incluyen solo los pasos mostrados.
2. **Límite de velocidad**, 50 km/h si no lo cambias (el programa recuerda el último valor).
3. **Media, mínima y máxima** de los pasos mostrados, y **Multas**: cuántos vehículos han superado el límite. El número es rojo si hay al menos uno.
4. **Gráfico** con el número de pasos por franjas de 5 km/h, de 0 a 100 km/h; las franjas por encima del límite son **rojas**. Una columna «100+» aparece solo si hace falta.
5. El botón de **exportación**.
6. La **lista** de todos los pasos; los que superan el límite tienen el **borde rojo** y los medidos en la rueda delantera llevan el **icono de una rueda** junto al número. Las flechas sobre la lista la ordenan del primer al último paso (al principio), del último al primero o por velocidad creciente o decreciente.

«Multas» cuenta los vehículos que superan el límite, pero las mediciones de SpeedVision no están homologadas y no pueden usarse para sanciones (consulta [Privacidad y límites](Privacidad-y-limites-ES)).

Al seleccionar un paso aparecen sus botones:

- «Entrada» y «Salida» muestran los fotogramas en que se cruzan las líneas (para un vehículo descartado sin paso, el primer y el último fotograma en que se sigue);
- «Editar» corrige sus puntos directamente en la lista, con «Cancelar edición» y «Guardar edición»: al guardarlo, el vehículo sigue en su pestaña hasta que lo muevas;
- los demás botones mueven el vehículo entre las pestañas (abajo). Ningún vehículo se borra.

Los vehículos están divididos en tres pestañas:

- **Correctos**: las mediciones fiables; solo estas entran en las estadísticas, el gráfico, la exportación CSV y los PDF. «Por corregir» mueve un paso a la pestaña siguiente.
- **Por corregir**: las mediciones automáticas en las que la rueda delantera no se siguió bien cerca de las líneas A y B (consulta [Cómo se calcula la velocidad](Calculo-de-la-velocidad-ES#el-punto-de-referencia-del-vehículo)) y las que quitaste de los correctos. «Mover a pasos válidos» las devuelve a los correctos, «Eliminar» las mueve a los descartados.
- **Descartados**: los vehículos seguidos por el análisis sin un paso válido entre las líneas (por ejemplo no cruzan ambas, o ya no las cruzan tras cambiar la calibración), y los eliminados de «Por corregir». En lugar de la velocidad aparece el motivo. Se corrigen con «Editar» y, si tienen un paso válido, se devuelven a los correctos con «Mover a pasos válidos».

Si la calibración con un coche aún no está completa, las velocidades permanecen ocultas: la distancia entre las líneas es solo provisional.

## Exportar

Pulsa **Exportar** y elige una carpeta. Si hay un filtro activo, solo se exportan los pasos mostrados (la descripción del botón dice cuántos).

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

### El vídeo de los pasos

**Generar vídeo** abre primero una ventana para escribir la dirección de la calle y la fecha (se propone la detectada al importar el vídeo): aparecen en la parte inferior del vídeo, la calle a la izquierda y la fecha a la derecha; déjalas vacías para no mostrarlas. Después guarda un vídeo MP4 (hasta 1920×1080) con los pasos correctos uno tras otro, a la velocidad real del vídeo. Para cada vehículo:

1. el vídeo empieza 3 segundos antes de que el vehículo toque la primera línea;
2. cuando la toca suena una campanilla, el vídeo se detiene y aparece el cronómetro a cero;
3. el vídeo continúa y el cronómetro corre;
4. cuando toca la segunda línea vuelve a sonar la campanilla y el vídeo se detiene: el cronómetro se para en el tiempo medido;
5. tras 2 segundos suena un pitido y aparece la velocidad durante 3 segundos.

Un recuadro verde sigue al vehículo medido. Arriba están el logotipo de SpeedVision, el número del vehículo y tres recuadros: **Distancia A–B** (siempre, en metros con 2 decimales), **Tiempo** (desde la entrada) y **Velocidad** (2 segundos después de la salida). Si el vídeo original tiene sonido, mientras el vídeo avanza se oye el audio original (el ruido de los vehículos); en las pausas hay silencio. En la misma ventana está **Difuminar coches y personas**, activado al abrirla: los vehículos aparecen pixelados y el vídeo se puede compartir; desactívalo solo para uso interno. Contiene los mismos pasos que el CSV, filtro incluido.

### Los informes PDF

- **Primera página**: logotipo, vídeo, fecha de exportación, inicio de la grabación, distancia entre las líneas, método de calibración, filtro, número de pasos, media, mínima, máxima y gráfico.
- **Una página por vehículo**: velocidad, sentido, carril, horas, tiempo empleado, incertidumbre, tipo de detección y las imágenes de entrada y de salida.

Hay dos informes, idénticos salvo por las imágenes: `informe.pdf` las tiene sin pixelar, `informe_anonimizado.pdf` con los vehículos pixelados. Para compartir, usa el anonimizado.

«Abrir la carpeta exportada» abre la carpeta en el Explorador de archivos.
