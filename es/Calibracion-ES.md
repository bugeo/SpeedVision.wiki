🌐 [Italiano](Calibrazione) · [English](Calibration-EN) · [Deutsch](Kalibrierung-DE) · **Español** · [Français](Etalonnage-FR)

# Calibración

La calibración le dice al programa **dónde** medir (las líneas A y B) y **qué distancia** las separa (en metros). De ella depende la precisión de cada velocidad: un error del 5 % en la distancia se convierte en un error del 5 % en todas las velocidades.

Elige el método en «Cómo calibrar». El recuadro verde siempre indica el siguiente paso.

| Método | Qué necesitas | Precisión |
|---|---|---|
| Dos referencias medidas sobre el terreno | ir al lugar con una cinta métrica | la mejor |
| Dos referencias en el suelo y punto de fuga | dos marcas en el suelo a distancia conocida, perspectiva marcada | buena |
| Un coche que reconozco | un coche de modelo conocido grabado entero | buena, aprox. ±2–5 % |

La distancia entre las líneas también se puede detectar en el mapa, sin ir al lugar: consulta [Distancia detectada en el mapa](#distancia-detectada-en-el-mapa).

## Con dos referencias medidas sobre el terreno

1. Elige dos marcas bien visibles en el suelo a lo largo de la carretera: el inicio de una raya, una tapa de alcantarilla, una junta del asfalto.
2. Mide en el lugar, con una cinta métrica o una rueda de medición, su distancia en la dirección de la marcha.
3. Pulsa «Dibujar» junto a «Línea A» y traza la línea sobre la primera marca, de través en la carretera; haz lo mismo con la «Línea B».
4. Escribe la distancia en metros.

Arrastra los extremos o la línea entera para corregirla. Con la rueda del ratón amplías, con el botón derecho mueves la vista. «Intercambiar A y B» invierte las líneas; «Empezar de nuevo» las borra.

## Con dos referencias en el suelo y punto de fuga

Para tomas en perspectiva, cuando la carretera se aleja de la cámara.

1. Haz clic en el vídeo en la **referencia A**: una marca en el suelo cerca de la carretera.
2. Haz clic en la **referencia B**: otra marca en el suelo a lo largo de la carretera, cuya distancia a A has medido.
3. Mueve el ratón para elegir el **punto de fuga**: las dos rectas discontinuas que salen de las referencias deben seguir las líneas transversales de la carretera (pasos de peatones, juntas, bordes de las aceras). Las líneas guía blancas ayudan a comprobar la perspectiva. Haz clic. El punto también puede quedar por encima de la imagen.
4. Escribe la distancia medida entre A y B.

«Volver a colocar los puntos» empieza de nuevo.

## Con un coche que reconozco

Usa un coche de longitud conocida como regla. Antes tienes que haber hecho el [análisis de vehículos](Analisis-de-vehiculos-ES).

1. El programa propone un coche que ha pasado por el **carril más cercano**. Busca la marca y el modelo y pulsa «Es este». Si no encuentras el modelo pero conoces la longitud, escríbela en metros y pulsa «Usar esta longitud». Si no lo reconoces, «No lo sé» pasa al coche siguiente.
2. Las líneas A y B se colocan delante y detrás del coche, con el pivote en sus dos esquinas inferiores.
3. Con más de un carril, el programa propone luego un coche del **carril más lejano**. No añade más líneas: a partir de su tamaño calcula cuánto inclinar A y B hacia el punto de fuga, para que la distancia entre las líneas sea la misma en todos los carriles. También puedes pulsar «Omitir: así está bien».

Tras cada confirmación aparece un recuadro «Coche carril 1» (o del carril lejano) con la longitud usada y el botón «Editar».

La lista de modelos es el archivo `veicoli_riferimento.csv` junto a `SpeedVision.exe`: puedes abrirlo con Excel y añadir los coches que falten (marca, modelo, generación, años, longitud y batalla en milímetros, tipo).

La incertidumbre de la escala, aprox. ±2–5 %, depende de la precisión del recuadro del vehículo y del equipamiento (parachoques, enganches). Funciona bien con la cámara perpendicular a la carretera.

## Distancia detectada en el mapa

Si no puedes medir en el lugar pero el sitio se reconoce desde arriba, pulsa «Detectar en el mapa» en el recuadro «Distancia entre las líneas». Funciona con los dos primeros métodos, una vez dibujadas las líneas A y B.

1. El mapa se abre en la posición GPS guardada en el vídeo; si no, busca la calle o el lugar.
2. Amplía hasta ver los detalles de la carretera. Con «Satélite» ves rayas, tapas de alcantarilla y bordillos.
3. Haz clic donde la línea A se cruza con el borde de la carretera y luego donde la línea B se cruza con **el mismo** borde. Puedes arrastrar los puntos para corregirlos.
4. Pulsa «Usar esta distancia»: la distancia aparece en la casilla, donde aún puedes corregirla.

La ventana indica la precisión de los clics con la ampliación actual: amplía más para una medición más precisa. Si mueves las líneas después de la medición, el programa te pide que vuelvas a medir. El mapa y la búsqueda usan internet (OpenStreetMap, imágenes de Esri); el vídeo se queda en el PC. Hace falta Microsoft Edge WebView2.

## Guardar y reutilizar una calibración

«Guardar» crea un archivo `.tsacal.json` con las líneas y la distancia. Con «Cargar…» lo reutilizas para otros vídeos grabados desde la misma posición. Si el nuevo vídeo tiene proporciones diferentes, el programa avisa de que las líneas podrían no coincidir.

Pulsa «Continuar» para calcular las velocidades.
