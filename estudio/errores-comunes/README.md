# Errores frecuentes

Este registro reúne confusiones que conviene detectar durante la resolución de
problemas y la preparación de evaluaciones.

## Cinemática

- Confundir trayectoria con desplazamiento.
- Pensar que velocidad cero implica aceleración cero.
- Mezclar la descripción cinemática con las causas dinámicas.
- Confundir velocidad con rapidez.

## Dinámica

- Dibujar una fuerza centrípeta adicional.
- No elegir ejes convenientes.
- No descomponer correctamente las fuerzas.
- Aplicar fórmulas antes de construir el diagrama de cuerpo libre.
- Confundir una fuerza individual con la fuerza resultante.

## Trabajo y Energía

- **Elegir por palabras aisladas:** «impulsada por un resorte» no obliga a
  usar impulso; analizar incógnita, sistema e intervalo.
- **Mezclar alturas de referencia:** si la posición inicial fija $h=0$,
  la altura final debe medirse desde allí, no desde la base de la rampa.
- **DCL de plano inclinado:** peso vertical, normal perpendicular al plano,
  fuerza elástica según el resorte. Para un balance energético no siempre
  hace falta descomponer el peso.

- **Confundir recorrido con deformación del resorte:** no proyectar el
  movimiento del bloque sobre el eje del resorte si una cuerda y una polea
  transmiten su movimiento. Primero deducir el vínculo por longitud de cuerda;
  distinguir deformación final de su variación.
  [Restricciones cinemáticas](../apuntes/dinamica/metodos/restricciones-cinematicas.md).
- **Contar dos veces el peso o el resorte:** si se incluyeron como potencial,
  su trabajo no vuelve a sumarse en el mismo balance.
- **Confundir trabajo, variación y disipación:** el trabajo del roce cinético
  sobre una superficie fija es negativo; la energía disipada se informa positiva.
- **Perder rapidez y perder energía en el mismo porcentaje:** $K$ depende
  del cuadrado de la rapidez, con la misma masa.
- **Extender el roce a toda la pista:** usar sólo el tramo y el recorrido
  indicados; un intento que termina dentro de la zona no es un cruce completo.

[Balances, tramos y pérdidas](../apuntes/trabajo-energia/balances-y-tramos.md).

## Movimiento Armónico Simple

- **Confundir constante de fuerza con fuerza elástica:** N/m identifica rigidez
  $k$; N identifica fuerza. No elegir por el nombre solamente.
- **Olvidar la raíz cuadrada de la frecuencia angular:** $k/m$ tiene
  dimensiones s⁻²; $\sqrt{k/m}$ tiene dimensiones s⁻¹ (rad/s).
  El control dimensional detecta ese error sin memorizar toda la fórmula.
- **Elegir ecuaciones por acumulación de fórmulas:** identificar incógnita,
  datos y condiciones; no introducir fase o tiempo si no hacen falta.
  [Selector de relaciones MAS](../apuntes/movimiento-armonico-simple/elegir-ecuaciones.md).

- **Mezclar frecuencia y frecuencia angular:** $f=1/T$ (Hz),
  $\omega=2\pi f$ (rad/s); no introducir cuadrados en esa relación.
- **Confundir rigidez y fuerza restauradora:** $k$ mide rigidez (N/m);
  la fuerza neta del MAS apunta hacia el equilibrio, no necesariamente
  contra la velocidad. En equilibrio $a=0$, aunque la rapidez sea máxima
  en una oscilación no trivial.
- **Buscar una fórmula que contenga el dato modificado:** primero identificar
  las dependencias del período. Distinguir masa–resorte ideal de péndulo
  simple y comparar configuraciones con subíndices.

- **Elegir fase sólo con una posición:** comprobar también la velocidad y su signo.
- **Usar deformación estática como amplitud:** fijar el equilibrio del
  sistema que realmente oscila, especialmente si acaba de recibir otra masa.
- **Prolongar el MAS al perder contacto con el resorte:** comprobar si el
  bloque estaba unido o solamente apoyado.
- **Cambiar la frecuencia angular al derivar:** todas las funciones del
  mismo movimiento deben conservar el mismo argumento y origen temporal.

[Fase inicial, equilibrio y masa oscilante](../apuntes/movimiento-armonico-simple/fase-y-equilibrio.md).

## Impulso y cantidad de movimiento

- **Confundir momento con energía:** $p_x=mv_x$ (kg·m/s);
  $K=mv^2/2$ (J). Comprobar dimensiones antes de sustituir.
- **Restar una velocidad negativa dos veces:** usar componentes con signo
  en la suma de momentos y en restitución; las masas se suman.
- **Suponer rebote en sentidos opuestos:** dos móviles pueden separarse
  viajando en el mismo sentido; comprobar velocidad relativa final.
- **Confundir energía cinética total con la del CM:** si el momento total
  se conserva y la masa total es constante, se conservan la velocidad del CM
  y su energía cinética traslacional, incluso si disminuye la energía
  cinética total. En un choque horizontal, justificar el impulso externo
  horizontal despreciable.

- **Conservar momento sin sistema ni intervalo:** primero evaluar el impulso externo.
- **Usar módulos en un choque con sentidos opuestos:** escribir velocidades
  algebraicas o componentes en una misma referencia.
- **Conservar $K$ en un choque plástico:** distinguir impacto de caída,
  frenado o compresión posterior.
- **Confundir $K_{CM}$ con $K$ total:** conservar momento y masa mantiene
  $K_{CM}$, pero puede cambiar la energía del movimiento relativo.
- **Redondear velocidades antes de calcular diferencias de energías grandes:**
  conservar cifras intermedias y redondear al informar el resultado.

[Condiciones de conservación y choques](../apuntes/impulso-cantidad-movimiento/conservacion-y-choques.md).

## Estrategia transversal de examen

- **Bloquear todo un ejercicio por un inciso:** resolver primero los incisos
  independientes; marcar el pendiente y volver cuando haya tiempo.
- **Confundir corrección guiada con dominio:** comprobar la transferencia
  mediante una variante sin apuntes ni pistas.
- **Redondear o perder unidades:** mantener precisión intermedia y sustituir
  los resultados en las ecuaciones originales.

[Protocolo de autonomía](../parciales/Segundo_Parcial/diagnostico-y-autonomia.md).

## Movimiento Circular

- Pensar que rapidez constante implica aceleración nula.
- Confundir velocidad angular con velocidad tangencial.
- Usar el valor en rpm como si estuviera en rad/s. Ver
  [significado del dato y conversión rápida](../apuntes/movimiento-circular/Movimiento_Circular_UTN_FRLP.md#velocidad-angular-frecuencia-y-período).
- No identificar la dirección radial.
- Usar `mv²/r` como una fuerza extra y no como la resultante radial.
- No analizar por separado las direcciones radial y tangencial.

## Cuerpo Rígido y Rotación

- **Usar cualquier distancia como brazo de palanca:** el torque depende
  de la distancia **perpendicular a la línea de acción** de la fuerza;
  también importan signo y eje. [Ficha de torque](../apuntes/cuerpo-rigido/torque.md).
- **Confundir equilibrio de torques con ausencia de fuerzas:** torques
  opuestos pueden cancelarse; para equilibrio estático hay que revisar
  también la resultante de fuerzas.
- **Tratar la inercia como una propiedad independiente del eje:**
  medir todas las distancias al mismo eje y recordar que cada aporte
  depende de \(r_\perp^2\). Un aro y un disco de igual M y R no tienen
  la misma I. [Ficha de inercia](../apuntes/cuerpo-rigido/momento-de-inercia.md).
- **Aplicar Steiner a ejes no paralelos** o partir de una inercia cuyo
  eje no pasa por el centro de masa. [Ficha de Steiner](../apuntes/cuerpo-rigido/steiner.md).
- **Omitir la energía de rotación** de una pieza que gira, o sumar
  energía de traslación del centro de masa cuando está fijo.
  [Ficha de energía](../apuntes/cuerpo-rigido/energia-rotacional.md).
- **Convertir rpm como si fueran rad/s:** una vuelta son \(2\pi\)
  radianes y un minuto, 60 segundos. [Conversión en la guía desde cero](../apuntes/cuerpo-rigido/desde-cero.md#conversión-breve-para-no-mezclar-unidades).
- **Conservar el momento angular del objeto equivocado** o suponer que
  conservar momento angular implica conservar energía cinética. Para
  plataformas con masas móviles, elegir el **sistema completo** y
  examinar el torque externo respecto del eje.
  [Ficha de momento angular](../apuntes/cuerpo-rigido/momento-angular.md).

Para practicar sin mirar respuestas: [pistas graduales del TP 9](../apuntes/cuerpo-rigido/pistas-tp9.md).

