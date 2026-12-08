# MAS — elegir ecuaciones a partir del problema

## 🎯 Qué recordar

El MAS no exige aplicar un teorema nuevo para cada inciso. Es un modelo de
movimiento con aceleración restauradora proporcional a la elongación.
Dinámica, cinemática, energía y funciones horarias describen el mismo
fenómeno desde distintos puntos de vista. Elegir por incógnita, datos y
condiciones, no por cantidad de fórmulas recordadas.

## 🖼️ Esquema / dibujo

~~~text
             MODELO MAS IDEAL
                    |
          Newton + fuerza restauradora
                    |
           frecuencia angular ω
              /     |      \
      posición    energía   tiempo
       v, a       K, U, E   x(t), fase
~~~

## 📐 Fórmula

### Reconocer la magnitud por su unidad

| Dato | Símbolo | Unidad | Interpretación |
| --- | --- | --- | --- |
| Constante de fuerza, elástica o recuperadora del resorte | $k$ | N/m | Rigidez, no fuerza |
| Fuerza elástica | $F_e$ | N | Depende de deformación desde longitud natural |
| Masa | $m$ | kg | Inercia |
| Elongación / amplitud | $x$, $A$ | m | Desde equilibrio / máximo módulo de elongación |
| Frecuencia / frecuencia angular | $f$, $\omega$ | Hz / rad/s | Ciclos por segundo / cambio de fase por segundo |
| Período | $T$ | s | Tiempo de un ciclo |

Hooke: $F_e=-kz$, donde $z$ es deformación desde la longitud natural.
En el MAS masa-resorte ideal la resultante en el eje de oscilación es
$F_{\mathrm{net}}=-kx$, con $x$ desde el equilibrio. En vertical no confundir
$x$ con $z$: el peso modifica la posición de equilibrio.

### Reconstruir la relación central

Newton: $ma=-kx$. Por definición dinámica del MAS, $a=-\omega^2x$.
Comparando coeficientes para el oscilador ideal:

$$
\omega^2=k/m,\qquad \omega=\sqrt{k/m}.
$$

También $\omega=2\pi f=2\pi/T$. Elegir la relación según los datos disponibles.

### Selector de relaciones

| Si se pide… | Datos que conviene identificar | Herramienta |
| --- | --- | --- |
| Frecuencia angular | $m,k$; o $f$; o $T$ | Relación dinámica o definición de frecuencia |
| Máximos en módulo | $A,\omega$ | Extremos de las funciones de velocidad/aceleración |
| Velocidad en una posición sin dato temporal | $A,x,\omega$ | Balance energético o eliminación de fase |
| Aceleración en una posición | $x,\omega$ | Condición dinámica del MAS |
| Fuerza neta | $m,a$ o $k,x$ | Newton o resultante restauradora |
| Reparto de energía | $k,A,x$ o masa y velocidad | Balance de energía mecánica |
| Tiempo de paso, fase o ecuación horaria | Estado inicial, sentido, $\omega$, posición | Funciones horarias; elegir rama e intervalo físico |
| Cambio de período al modificar un parámetro | Modelo y factores relativos | Dependencias y cocientes |

No buscar la fase ni la función horaria si la incógnita se obtiene
directamente de una posición o un máximo. En un problema temporal,
declarar origen, sentido y primer paso si el enunciado no los fija;
no confundir distancia al equilibrio con elongación algebraica.

### Análisis dimensional como detector de errores

$$
1\,\mathrm N=1\,\mathrm{kg\,m/s^2},\qquad
[k]=\mathrm{N/m}=\mathrm{kg/s^2}.
$$

$$
[k/m]=\mathrm{s^{-2}},\qquad
[\sqrt{k/m}]=\mathrm{s^{-1}}=\mathrm{rad/s}.
$$

El radián es adimensional; se conserva la etiqueta rad/s para distinguir
frecuencia angular de ciclos/s. Las dimensiones permiten detectar
una raíz olvidada, pero no prueban por sí solas la ecuación ni sus factores
numéricos.

## ⚠️ Error frecuente

- Interpretar N/m como N y confundir constante de fuerza con fuerza.
- Escribir $\omega=k/m$ en lugar de $\omega^2=k/m$.
- Elegir una relación con una segunda incógnita no conocida aunque exista
  otra que conecta los datos directamente.
- Confundir frecuencia angular de la fase con velocidad lineal de la masa.
- Intentar memorizar todas las funciones horarias sin identificar primero
  qué se pide.

## 🔗 Ver también

- [Teoría esencial: relaciones explícitas](teoria-esencial.md)
- [Comparar osciladores y unidades](comparar-osciladores.md)
- [Fase y equilibrio](fase-y-equilibrio.md)
- [Comparación por cocientes](../dinamica/herramientas-matematicas/comparar-por-cocientes.md)

**Procedencia:** elaboración propia durante la revisión asistida del TP 7.13,
en diciembre de 2026; contraste con la teoría y las fuentes ya registradas.
No se resuelve numéricamente el ejercicio en curso. Consultar después del
intento autónomo, no como pista automática.
