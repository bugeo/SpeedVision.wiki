🌐 [Italiano](Novita) · [English](Whats-new-EN) · [Deutsch](Neuigkeiten-DE) · **Español** · [Français](Nouveautes-FR)

# Novedades

Las mejoras más recientes, de la más nueva a la más antigua. Cada una enlaza con la página que la explica.

## Noviembre de 2026

### Botones en la parte superior de los resultados

Límite de velocidad, estadísticas, exportación y vídeo son ahora cuatro botones en una fila al pie de los resultados; el filtro es un botón encima de la lista. Filtro, límite y estadísticas se abren en una ventana, así la lista de pasos sigue a la vista; Exportar y Generar vídeo preguntan enseguida dónde guardar. Consulta [Resultados y exportación](Resultados-y-exportacion-ES).

### Punto de fuga estimado a partir de los carriles

Con al menos 2 carriles, en la calibración un punto rojo muestra dónde podría estar el punto de fuga de los segmentos A y B, calculado a partir de los bordes de la calzada y las líneas entre carriles (suponiendo carriles de igual anchura). Es solo una ayuda: tú decides si orientar los segmentos hacia él. Si cae fuera de la imagen, una flecha roja en el borde indica hacia dónde está.

### Vídeo de los pasos

En los resultados, «Crear el vídeo de los pasos…» guarda un vídeo MP4 con el recorrido de cada vehículo correcto: el vídeo se detiene en la entrada y aparece el cronómetro, continúa y se detiene en la salida con el tiempo medido y la velocidad. Muestra el logotipo de SpeedVision y los vehículos siempre aparecen pixelados. Si el vídeo original tiene sonido, se oyen los vehículos mientras el vídeo avanza. Consulta [Resultados y exportación](Resultados-y-exportacion-ES).

### Puntos que parpadean en el paso Carretera

Los puntos que aún tienes que mover parpadean, así ves enseguida qué arrastrar; los que ya has movido se vuelven blancos con el borde verde. En el análisis de vehículos, los dos botones de inicio están ahora uno debajo del otro. Consulta [Carretera](Carretera-ES).

### Tres pestañas en los resultados: correctos, por corregir, descartados

En los resultados hay una tercera pestaña, «Descartados», con los vehículos seguidos por el análisis sin un paso válido entre las líneas A y B: antes no se veían. Se tratan como los que hay que corregir. Ya no se borra ningún vehículo: «Eliminar» mueve un vehículo de «Por corregir» a «Descartados», y el botón de los pasos correctos ahora se llama «Por corregir». Consulta [Resultados y exportación](Resultados-y-exportacion-ES).

### Ruedas encontradas con una red neuronal

El punto donde la rueda delantera toca el asfalto ahora lo encuentra una pequeña red neuronal, incluida en el programa y ejecutada en tu ordenador. Se entrenó con vídeos sintéticos del simulador de carretera 3D y con coches reales marcados a mano. En un vídeo sintético de prueba que la red no vio durante el entrenamiento el error medio de la velocidad bajó del 1,8 % al 0,3 %, y la rueda se encuentra en casi todos los fotogramas en lugar de en la mitad. El método anterior sigue disponible: se elige en «Ajustes», «Medición con la rueda», «Cómo encontrar las ruedas». Consulta [Cómo se calcula la velocidad](Calculo-de-la-velocidad-ES).

### Pasos correctos y no válidos

En los resultados los pasos están divididos en dos pestañas. En «Pasos correctos» están aquellos cuya rueda delantera se siguió de forma regular cerca de las líneas A y B, donde se decide la velocidad: solo estos entran en estadísticas, gráfico, exportación y PDF. Los demás están en «No válidos»: se pueden corregir con «Editar», directamente en la lista, y devolver con «Mover a pasos válidos». En los pasos correctos el botón «No válido» mueve un paso a los no válidos sin borrarlo. En el paso «Análisis de vehículos» los contadores (vehículos seguidos, trayectorias descartadas, fotogramas sin movimiento saltados) son ahora tres recuadros con un icono. Consulta [Resultados y exportación](Resultados-y-exportacion-ES).

### Ajustes y apoyo al proyecto

El idioma y el registro están ahora en la ventana «Ajustes», que se abre con el botón del engranaje arriba a la derecha. Al arrancar, bajo «Elegir un archivo…», el botón «Apoya el desarrollo de esta aplicación» abre la página para invitarme a un café.

### Distancia del mapa en el recuadro de la distancia

El mapa ya no es un método aparte: en el recuadro «Distancia entre las líneas», el botón «Detectar en el mapa» abre el mapa y la distancia medida vuelve a la casilla. Funciona con las dos referencias medidas sobre el terreno y con el punto de fuga. Los métodos son tres, en este orden: sobre el terreno, con el punto de fuga, con un coche. Consulta [Calibración](Calibracion-ES#distancia-detectada-en-el-mapa).

### Límite de velocidad en los resultados

En los resultados hay un límite de velocidad (50 km/h de partida): las franjas del gráfico por encima del límite son rojas, los pasos más rápidos tienen el borde rojo y la casilla «Multas» cuenta los vehículos que superan el límite. El filtro ahora es un recuadro cerrado que se abre cuando hace falta. Consulta [Resultados y exportación](Resultados-y-exportacion-ES).

### Medición desde la rueda delantera

La velocidad se calcula desde el punto en que la **rueda delantera toca el asfalto**, ya no desde la esquina del recuadro del vehículo.

- El punto está en el plano de la carretera, como las líneas A y B, así que no hay error de paralaje. La esquina del recuadro, en cambio, es el parachoques, levantado del suelo.
- Siempre es el mismo punto del vehículo, mientras que el borde del recuadro «baila» mientras el vehículo pasa (primero se ve el frontal, luego el lateral). En un vídeo real la diferencia entre los dos métodos era del 6 %.
- La rueda se encuentra incluso cuando está movida. Si en un paso no es fiable, el programa vuelve a la esquina del recuadro y lo indica en los resultados.

Detalles: [Cómo se calcula la velocidad](Calculo-de-la-velocidad-ES#el-punto-de-referencia-del-vehículo).

### Nada que instalar

El zip de las [versiones](https://github.com/bugeo/SpeedVision/releases) ya contiene .NET y FFmpeg: se extrae y se abre `SpeedVision.exe`. Consulta [Instalación](Instalacion-ES).

### Dos informes PDF y pixelado más ligero

- En cada exportación se crean `informe.pdf`, con las imágenes sin pixelar, e `informe_anonimizado.pdf`, con los vehículos pixelados: es el que hay que compartir.
- El pixelado usa cuadraditos más pequeños: matrículas y caras siguen siendo ilegibles, pero se reconocen la forma y el color del vehículo.
- El nombre del vídeo ya no aparece en la franja del logotipo.

Consulta [Resultados y exportación](Resultados-y-exportacion-ES) y [Privacidad y límites](Privacidad-y-limites-ES).

### Guía más sencilla

- **Fecha y hora de inicio** en una casilla guiada `__/__/____ __:__:__`: solo se escriben las cifras. Consulta [Vídeo](Video-ES#inicio-de-la-grabación).
- **El programa pasa solo al paso siguiente** cuando confirmas la fecha (o continúas sin ella) y cuando las líneas entre carriles están bien: ya no hay «Continuar» en esos pasos.
- **Paso Carretera en el orden correcto**: primero los bordes de la calzada, luego el número de carriles y después las líneas entre carriles. Consulta [Carretera](Carretera-ES).
- **Vídeos de ejemplo**: el botón «Descargar vídeos de ejemplo», junto a «Abrir vídeo», abre la carpeta de vídeos de prueba.
- La medición manual se abre desde los resultados, con «Editar»; ya no es un paso de la barra superior.
- Nuevo icono del programa; el logotipo de arriba abre la web.
