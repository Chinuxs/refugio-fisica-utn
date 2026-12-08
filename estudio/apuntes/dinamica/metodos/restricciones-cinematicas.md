# Restricciones cinemáticas — cuerdas, poleas y resortes

## 🎯 Qué recordar

**Antes de buscar una ecuación de fuerzas o energía, identificar cómo están
vinculados los desplazamientos.** Una cuerda tensa e inextensible impone una
longitud constante. Una polea fija que redirige la cuerda no convierte el
recorrido de un bloque en su proyección horizontal.

La deformación del resorte se mide desde su longitud natural, no desde el
origen de coordenadas del bloque. Si el extremo fijo no se mueve, la variación
de deformación coincide con el desplazamiento axial firmado del extremo libre.

## 🖼️ Esquema / dibujo

~~~text
  extremo fijo        extremo móvil       polea fija
       |---/\/\/\/\---●-------- l₁ ----------O
                      → x                    \
                                              \ l₂
                                               \
                                                [B] ↘ s

             movimiento del extremo       recorrido del bloque
             libre hacia la polea          alejándose de la polea
~~~

Esquema propio: resorte horizontal y bloque sobre rampa, unidos por una
cuerda que pasa por una polea fija. El resorte no forma parte de la longitud
de la cuerda.

~~~text
     A ●
       |\
     h | \ d
       |  \
       +---● B
         C  α (entre el plano y la horizontal)
~~~

| Magnitud | Qué representa | Uso |
| --- | --- | --- |
| $h$ | Módulo del cambio de altura vertical | Potencial gravitatoria, con signo según la referencia |
| $d$ | Recorrido del bloque sobre la rampa recta | Longitud de cuerda desplazada en este vínculo; trabajo del roce |
| $C$ | Proyección horizontal del recorrido del bloque | Coordenada horizontal del bloque; no determina aquí la deformación |
| $x$ | Deformación algebraica del resorte desde su longitud natural | Potencial elástica |

## 📐 Fórmula

### 1. Obtener la relación sin Newton ni Hooke

Suponer cuerda tensa, inextensible, un único tramo recto variable a cada
lado de la polea fija y longitud de arco de contacto constante.
Sean $l_1$ y $l_2$ las longitudes de esos dos tramos de cuerda:

$$
L=l_1+l_2+L_{\mathrm{cte}},\qquad
\Delta L=0\Rightarrow \Delta l_1+\Delta l_2=0.
$$

Elegir $s$ positivo cuando el bloque se aleja de la polea por el plano,
y $x$ positivo cuando el resorte se alarga hacia ella. Con el otro extremo
del resorte fijo:

$$
\Delta l_2=\Delta s,\qquad
\Delta l_1=-\Delta x,\qquad
\boxed{\Delta x=\Delta s}.
$$

La dirección de cada movimiento es diferente, pero los módulos de sus
desplazamientos a lo largo de sus respectivas guías coinciden.
Si el resorte parte sin deformación, $x_i=0$ y $x_f=\Delta s$.
Si ya estaba deformado, $x_f=x_i+\Delta s$ con estos signos.

### 2. Separar geometría y ley física

Para una rampa recta inclinada un ángulo $\alpha$ respecto de la horizontal,
en un descenso de recorrido $d$:

$$
\Delta h=-d\sin\alpha,\qquad C=d\cos\alpha.
$$

Estas proyecciones describen el movimiento del bloque, no la longitud de
la cuerda. En el vínculo del dibujo, $x_f-x_i=d$, no $C$.

| Configuración | Cómo relacionar desplazamientos |
| --- | --- |
| Cuerda simple por polea fija | Variaciones opuestas de las longitudes de los dos tramos; desplazamientos de extremos de igual módulo bajo la geometría descrita |
| Polea móvil sostenida por dos tramos paralelos | Contar ambos tramos variables; por ejemplo $L=L_0-s+2y$ implica $\Delta s=2\Delta y$ |
| Resorte conectado directamente, sin cuerda | Calcular el cambio de distancia entre sus extremos a partir de la geometría |
| Cuerda extensible, floja o con vínculo que cambia | Revisar el modelo: si es floja, la longitud de los tramos tensos no fija el movimiento; si es extensible, la longitud puede variar |

Si el vínculo permanece válido durante el movimiento, puede derivarse
la ecuación de longitud respecto del tiempo para relacionar velocidades y
aceleraciones **algebraicas en las coordenadas elegidas**, no vectores
que necesariamente tengan la misma dirección.

## ⚠️ Error frecuente

- Proyectar el recorrido sobre el eje del resorte sólo porque está horizontal.
- Confundir deformación final con variación de deformación si el resorte
  ya estaba estirado o comprimido.
- Igualar automáticamente desplazamientos, velocidades o aceleraciones
  cuando hay poleas móviles, varios tramos o cuerdas diferentes.
- Buscar una ecuación de Hooke o MAS para una incógnita que surge de la
  geometría del vínculo.

**Control rápido:** dibujar los dos estados, seguir una misma cuerda,
identificar qué tramos cambian y verificar que la suma de sus variaciones
sea cero. Después elegir el principio físico.

## 🔗 Ver también

- [Balances, tramos y pérdidas](../../trabajo-energia/balances-y-tramos.md)
- [Sistemas y vínculos: poleas móviles (contiene resoluciones)](../../../ejercicios/dinamica/sistemas-y-vinculos.md#polea-movil)
- [Elegir ejes y asignar signos](elegir-ejes-y-signos.md)

**Origen:** consulta durante la práctica del TP 6, ejercicio 21, figura
06-08, página impresa 32 (PDF p. 4). La configuración de resorte, polea y
rampa surge del TP; cuerda tensa e inextensible y modelo ideal son hipótesis
de la deducción propia. No se incluye la resolución numérica del ejercicio.
