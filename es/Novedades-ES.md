🌐 [Italiano](Novita) · [English](Whats-new-EN) · [Deutsch](Neuigkeiten-DE) · **Español** · [Français](Nouveautes-FR)

# Novedades

Las mejoras más recientes, de la más nueva a la más antigua. Cada una enlaza con la página que la explica.

## Noviembre de 2026

### Ruedas encontradas mejor

La rueda delantera se encuentra ahora en más vehículos: coches oscuros, llantas oscuras, vehículos grandes cerca de la cámara. Además del neumático oscuro con la llanta más clara, el programa mira el contorno del neumático sobre el asfalto y elige la rueda delantera sobre toda la trayectoria, siguiendo la que se mueve con el vehículo. En un vídeo de prueba con velocidades conocidas la rueda delantera se usa ahora en los 6 vehículos (antes 4), y una furgoneta medida a 31 km/h en lugar de 48 ahora da 50. Consulta [Cómo se calcula la velocidad](Calculo-de-la-velocidad-ES#el-punto-de-referencia-del-vehículo).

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
