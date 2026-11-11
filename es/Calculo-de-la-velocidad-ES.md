🌐 [Italiano](Come-si-calcola-la-velocita) · [English](How-speed-is-calculated-EN) · [Deutsch](Geschwindigkeitsberechnung-DE) · **Español** · [Français](Calcul-de-la-vitesse-FR)

# Cómo se calcula la velocidad

## El principio

Velocidad = distancia entre las líneas A y B ÷ tiempo empleado en recorrerla.

La distancia viene de la [calibración](Calibracion-ES), en metros. El tiempo viene del vídeo, y aquí está la parte delicada: a 30 fotogramas por segundo, entre un fotograma y otro pasan 33 milisegundos, y a 50 km/h un coche recorre casi medio metro.

## Tiempos reales de los fotogramas

Cada fotograma tiene su propia marca de tiempo leída del archivo, no calculada como «número de fotograma ÷ fotogramas por segundo». Así las mediciones siguen siendo correctas incluso con los vídeos de frecuencia variable de los móviles.

## El instante del cruce

Para cada línea:

1. se busca el par de fotogramas a ambos lados del cruce: antes, el vehículo está a un lado de la línea; después, al otro;
2. a partir de la distancia en píxeles del punto de referencia a la línea, antes y después, se obtiene en qué fracción del intervalo se produjo el cruce (interpolación);
3. con más puntos alrededor de la línea se usa una recta de regresión, que reduce el ruido de los clics o del recuadro.

Si el vehículo aparece ya más allá de la primera línea, el instante se reconstruye hacia atrás solo si faltan como máximo 120 ms; si no, el paso se descarta.

Las distancias en píxeles solo sirven para interpolar en el tiempo: la escala en metros siempre viene de la calibración, así que la perspectiva no introduce errores en este cálculo.

## El punto de referencia del vehículo

En el análisis automático el punto preferido es aquel en que la **rueda delantera toca el asfalto**.

- Está en el plano de la carretera, como las líneas A y B: no hay error de paralaje.
- Siempre es el mismo punto del vehículo. La esquina del recuadro, en cambio, es el parachoques, levantado del suelo, y el borde del recuadro cambia mientras el vehículo pasa: primero se ve el frontal, luego el lateral. En pruebas con vídeos reales esto desplazaba la velocidad algunos puntos porcentuales.

SpeedVision encuentra las ruedas en la parte baja del recuadro de cada vehículo con uno de dos métodos, que se elige en «Ajustes», «Medición con la rueda», «Cómo encontrar las ruedas»:

- **Red neuronal** (predeterminado): una pequeña red neuronal, incluida en el programa y ejecutada en tu ordenador, indica directamente el punto donde cada rueda toca el asfalto. Se entrenó con fotogramas sintéticos, de los que se conocen los puntos exactos, y con coches reales marcados a mano. Funciona también con coches oscuros, sombras, reflejos y llantas poco visibles. En un vídeo sintético de prueba que la red no vio durante el entrenamiento, el error medio de la velocidad bajó del 1,8 % al 0,3 %; en otro la precisión es similar al método clásico, pero se miden con la rueda el doble de vehículos.
- **Círculos del neumático** (método clásico, el de las versiones anteriores): busca un disco con el neumático oscuro y la llanta más clara, que toca el fondo del recuadro; el punto en el suelo es el centro más el radio.

El método se aplica desde el próximo análisis: para comparar los dos, repite el análisis después de cambiarlo. En ambos casos la rueda delantera solo se usa si se encuentra en la mayoría de los fotogramas y siempre a la misma distancia del frontal; las «ruedas» fuera de lugar (sombras, ruedas tapadas) se descartan.

Entre los **pasos correctos** solo quedan los vehículos con la rueda bien seguida cerca de las líneas A y B: alrededor de cada línea hacen falta al menos dos fotogramas con la rueda por cada lado (se puede cambiar en «Ajustes», «Medición con la rueda»), sin huecos, y posiciones que avancen de forma regular. Un salto significa que en esos fotogramas se tomó otra cosa (la rueda trasera, una sombra, una marca vial) y la velocidad no sería fiable. Los demás vehículos van a los **por corregir**, junto con los medidos en la esquina del recuadro descritos abajo: no se exportan hasta que tú los devuelvas a los correctos (consulta [Resultados y exportación](Resultados-y-exportacion-ES)). En tomas desde arriba las ruedas no se ven y todos los vehículos acaban ahí.

Cuando la rueda no es fiable (vehículo lejano o tapado por otro, oscuridad, toma de frente), el punto es la **esquina inferior del recuadro** en la parte delantera del vehículo: la derecha para quien va de izquierda a derecha, la izquierda para quien va de derecha a izquierda.

En los resultados, en el PDF y en `info.txt` se indica para cada paso qué punto se ha usado («rueda delantera» o «esquina del recuadro»). El punto es el mismo para la entrada y para la salida.

En la medición manual el punto lo eliges tú: lo importante es que sea siempre el mismo.

## La incertidumbre

Cada velocidad indica una incertidumbre en km/h, que combina las de los dos instantes de cruce. No incluye el error en la distancia entre las líneas, que depende del método de calibración y se aplica por igual a todos los pasos.
