# El Refugio de Física

## Objetivo

Construir una base de conocimiento personal y colaborativa para estudiar
Física I en UTN FRLP.

El repositorio no debe ser solamente una colección de archivos o resultados
numéricos. Cada material debe ayudar a:

- comprender el concepto físico;
- reconocer el tipo de problema;
- elegir una estrategia;
- detectar errores frecuentes;
- preparar evaluaciones escritas y orales.

## Filosofía de trabajo

1. Interpretar el problema.
2. Representarlo mediante dibujos, esquemas o diagramas.
3. Identificar los principios físicos aplicables.
4. Elegir un sistema de referencia y ejes convenientes.
5. Plantear las ecuaciones.
6. Resolver y verificar unidades.
7. Explicar qué se aprendió.

Priorizar la comprensión sobre la memorización de fórmulas.

## Aprendizaje activo: el estudiante conduce la resolución

**Regla fundamental:** el estudiante debe intentar resolver cada ejercicio por su cuenta.
El asistente actúa como acompañante y revisor, no como solucionador automático.
No adelantar fórmulas, planteos, ecuaciones desarrolladas ni resultados de un
**ejercicio particular**, salvo petición explícita o una dificultad concreta
que requiera una ayuda gradual.

### Integridad del enunciado antes de resolver

- Presentar primero el enunciado **completo**, incluidos todos los incisos,
  datos y unidades, y consultar la figura original antes de interpretar.
  Si no está accesible o es ilegible, decir qué falta y pedir la parte
  necesaria; no inventarla ni presentar una transcripción parcial como completa.
- Resolver por partes significa abordar los incisos uno a uno **después**
  de presentar el problema completo. No modificar geometría, vínculos,
  fuerzas ni condiciones para simplificarlo.
- Separar datos observados, hipótesis e interpretaciones propias. Declarar
  suposiciones y ambigüedades; un esquema didáctico no sustituye una figura
  oficial. El estudiante decide el sistema y el planteo.

Secuencia de trabajo:

1. El estudiante interpreta el enunciado.
2. Identifica el sistema físico y, si corresponde, dibuja el esquema.
3. Decide qué principios físicos aplicar, sin que el asistente los anticipe.
4. Construye sus ecuaciones y fija ejes y signos.
5. Realiza los cálculos y controla unidades.
6. El asistente revisa lo hecho, pregunta o da pistas **de menor a mayor**
   sólo cuando sean necesarias; evita reemplazar el razonamiento.

**Separar niveles de ayuda:** el enunciado original va primero; las pistas
opcionales en un documento distinto; las soluciones y comprobaciones en otro,
marcado como material que revela resultados. No mostrar la resolución completa
para “ayudar” sin que el estudiante la haya solicitado. Las fichas conceptuales
sí pueden explicar fórmulas generales, sin resolver el ejercicio en curso.

Para Cuerpo Rígido, usar [el recorrido desde cero](estudio/apuntes/cuerpo-rigido/desde-cero.md)
y las fichas antes de [pistas del TP 9](estudio/apuntes/cuerpo-rigido/pistas-tp9.md).
La [guía por casos](estudio/apuntes/cuerpo-rigido/resolucion-por-casos.md)
queda como referencia de comprobación **posterior al intento**.

Para el segundo parcial se aplica la misma separación:
[práctica sin respuestas](estudio/parciales/Segundo_Parcial/practica.md),
[pistas opcionales](estudio/parciales/Segundo_Parcial/pistas.md),
[teoría para explicar](estudio/parciales/Segundo_Parcial/preguntas-teoricas.md)
y [comprobaciones que revelan resultados](estudio/parciales/Segundo_Parcial/comprobaciones.md).
Las guías por casos de TyE, MAS e Impulso también contienen resultados;
usarlas para contrastar después del planteo propio.

### Preparación de examen: autonomía antes de ayuda

En simulacros, distinguir dos modos: intento autónomo (enunciado original
completo y figura, sin pistas ni fórmulas) y corrección guiada posterior.
No encadenar preguntas que entreguen la estrategia antes del primer intento.
Registrar si cada inciso fue autónomo o asistido; un resultado corregido no
demuestra todavía transferencia a un problema nuevo. Reforzar recuperación
activa de relaciones y unidades, selección por dependencias, justificación
de condiciones y avance por incisos independientes. Ver el
[diagnóstico y protocolo de práctica](estudio/parciales/Segundo_Parcial/diagnostico-y-autonomia.md).

### Selección de ejercicios para el segundo parcial

Priorizar las evaluaciones de los docentes actuales y los ejercicios de
los TP 6–8 vigentes que reproducen sus configuraciones, datos o incógnitas.
Después, variantes no vistas y sólo como complemento parciales históricos
de otros docentes. Distinguir coincidencia literal, variante y afinidad;
no garantizar una repetición. Consultar [patrones actualizados](estudio/parciales/Segundo_Parcial/patrones.md)
y [registro del simulacro](estudio/parciales/Segundo_Parcial/practica.md#simulacro-personalizado-1).
En MAS, identificar la incógnita, las dependencias y las unidades antes
de elegir una relación; no anticipar fórmulas en A0.

## Base de conocimiento de consulta rápida

El Refugio no busca parecer un libro. Cada concepto, herramienta matemática,
método o error detectado al resolver un ejercicio debe poder consultarse sin
volver a leer toda la resolución.

La prioridad es:

1. Encontrar rápido.
2. Recordar rápido.
3. Volver al ejercicio.

Evitar teoría innecesaria y no copiar capítulos completos de libros.

## Estructura principal

- `exposicion/`: materiales de la exposición de Cinemática y simulador de tiro
  oblicuo.
- `estudio/parciales/`: parciales, finales, recuperatorios y simulacros.
- `estudio/apuntes/`: conceptos, herramientas matemáticas, métodos y referencias
  rápidas.
- `estudio/ejercicios/`: ejercicios analizados y resueltos.

## Temas prioritarios actuales

- Dinámica.
- Movimiento Circular.
- Relación entre Dinámica y Movimiento Circular.
- Trabajo y Energía.
- Movimiento Armónico Simple.
- Impulso y cantidad de movimiento, centro de masa y choques.
- Cuerpo Rígido y Rotación: momento de inercia, torque, poleas, energía,
  rodadura y conservación del momento angular. Mantener teoría esencial,
  resolución por casos del TP 9 y fuentes con hipótesis y erratas explícitas.
- Estática y Rototraslación: equilibrio, estabilidad, vuelco, rodadura y CIR.
  Mantener teoría esencial, casos del TP 10 y fuentes; enlazar las inercias
  del tema Cuerpo Rígido para evitar duplicados.
- Modelo de cuerpo deformable, Elasticidad y Estática de los fluidos:
  `estudio/apuntes/elasticidad-hidrostatica/`. Se dispone de `tp11.pdf` con
  21 ejercicios y una presentación práctica con ocho casos. Usar numeración
  del PDF: PPTX práctico 13/18/21 equivalen a PDF 11/17/20. Desde el 7/11/2026
  hay teoría de cátedra `11 Hidrostática.pptx` (27 diapositivas): Elasticidad
  (Young, corte, módulo volumétrico, curva de tracción) e Hidrostática.
  El nuevo TP es copia binaria del anterior. Sears cap. 12, páginas impresas
  369–397, aporta Hidrostática y tensión superficial cualitativa (p. 378);
  su Hidrodinámica no amplía el parcial. No hay ejercicios de Elasticidad
  ni tensión superficial en TP 11: E1–E4 son procedimientos de teoría.
  Registrar erratas de la teoría (signos diap. 26, resta diap. 23, Δp en B)
  separadas de las correcciones de la presentación práctica anterior.

Para Trabajo y Energía, MAS, Impulso, Cuerpo Rígido y Estática y
Rototraslación y Elasticidad e Hidrostática, mantener dos guías breves por tema:
`teoria-esencial.md` (conceptos, fórmulas y condiciones) y
`resolucion-por-casos.md` (cómo reconocer el caso y qué plantear).
Basar los casos en los TP de la cátedra, indicar sus números de ejercicio y
registrar las fuentes en `fuentes.md`. Priorizar la consulta rápida; conservar
el material ampliado como referencia adicional.

## Trazabilidad de fuentes y alcance

La documentación debe permitir distinguir **de dónde sale** cada tema,
sin convertir cada oración en una cita. En `fuentes.md` incluir, cuando
corresponda, una tabla **por apartado o concepto** con estas procedencias:

- **Fuente de cátedra:** presentación, enunciado de TP u otro material
  oficial. Identificar archivo y diapositiva, página o número de ejercicio
  **sólo cuando esa ubicación esté comprobada**. Una referencia heredada
  de una revisión anterior debe identificarse como tal si no se volvió
  a contrastar con el original.
- **Bibliografía complementaria:** Sears u otra obra, con capítulo o
  sección disponible; no presentar su contenido como temario exigido.
- **Elaboración propia:** analogías, diagramas, reglas para elegir un
  planteo, deducciones, hipótesis o ejemplos agregados para aprender.
  Señalar expresamente que no son enunciados de cátedra.

En `teoria-esencial.md` alcanza con un enlace o una referencia breve
**por bloque temático** a `fuentes.md`. Nunca inventar números de
diapositivas, lecturas de figuras ni resultados; si el material primario
no está accesible, marcar **pendiente de contraste con el original**.

El **alcance de un parcial** debe indicar también su procedencia:
un temario informado por el estudiante o por el docente a través del
estudiante **no equivale a un programa oficial publicado**. Separar
visualmente lo que entra ahora de los complementos, sin eliminar estos
últimos. Ver [alcance del tercer parcial](estudio/parciales/Tercer_Parcial/README.md).

## Formato para documentar ejercicios

### Preparación de parciales

- Segundo parcial: Trabajo y Energía, MAS e Impulso/Cantidad de Movimiento.
  Revisión del 15/11/2026: siete PDF fechados (S1–S7, 17 problemas) más
  hojas auxiliares. La nueva F1, `Parcial_2025_1.png`, reproduce TP 6.19
  y TP 8.16 y contiene teoría; **2025 es sólo el nombre del archivo**, no
  una fecha confirmada. H1 es un enunciado junto a un manuscrito, no otro
  examen completo. No mezclar estas hojas en el denominador histórico.
  La auditoría de las cuatro carpetas registra 64 archivos y 15 copias
  binarias; los MP4 no se transcribieron y el OneNote no pudo recuperarse.
  Ver [patrones](estudio/parciales/Segundo_Parcial/patrones.md) y
  [fuentes y límites](estudio/parciales/Segundo_Parcial/auditoria-fuentes.md).
- Tercero: TP 9–11, excluyendo Rototraslación (TP 10: practicar sólo 1–9)
  e Hidrodinámica; el estudiante confirmó que entra sólo Hidrostática.
- Los índices en `estudio/parciales/` tienen enunciados, patrones y práctica.
  No inferir alcance actual de exámenes antiguos ni contar RAR/copias o
  soluciones como exámenes independientes. Auditoría en `auditoria-material.md`.

### Resoluciones

Cada ejercicio resuelto debería incluir, cuando corresponda:

1. Fuente o examen.
2. Tema.
3. Enunciado.
4. Datos.
5. Qué pide.
6. Diagrama o descripción del esquema.
7. Sistema de referencia y ejes.
8. Fuerzas o magnitudes involucradas.
9. Idea física principal.
10. Estrategia.
11. Desarrollo matemático.
12. Resultado con unidades.
13. Verificación física del resultado.
14. Error típico.
15. Pregunta oral relacionada.
16. Qué aprender de este ejercicio.

## Reglas conceptuales

- No presentar la fuerza centrípeta como una fuerza adicional.
- La fuerza centrípeta es la resultante radial de las fuerzas reales.
- Diferenciar rapidez de velocidad.
- Diferenciar trayectoria, posición y desplazamiento.
- Diferenciar Cinemática de Dinámica.
- En los diagramas de cuerpo libre, dibujar solamente fuerzas reales.
- Explicar siempre el significado físico de las ecuaciones.

## Estilo de escritura

- Español claro y accesible.
- Markdown simple.
- Explicaciones breves pero razonadas.
- Evitar lenguaje innecesariamente técnico.
- No copiar teoría sin explicarla.
- No dejar resultados sin unidades.
- No inventar datos ausentes en los enunciados.
- Marcar explícitamente cualquier hipótesis.
- Mantener los documentos útiles para estudiantes que no sean programadores.

## Diseño visual

Cuando un concepto pueda explicarse mediante un dibujo, esquema o diagrama,
debe preferirse el recurso visual antes que un bloque largo de texto.

- Un DCL vale más que un párrafo.
- Un triángulo vale más que una explicación extensa de seno y coseno.
- Un esquema de fuerzas vale más que una descripción textual.
- Usar diagramas ASCII sencillos o imágenes existentes siempre que ayuden.
- Para esquemas físicos nuevos, seguir el estilo SVG de Dinámica y Movimiento
  Circular: ejes, flechas, cuerpos y etiquetas legibles directamente en GitHub.
  En TyE, MAS e Impulso, los SVG se regeneran con
  `py herramientas/generar_diagramas_estudio.py` (sin dependencias externas).
  Revisar el resultado visual después de cambiar el generador.
- Mantener el texto breve y orientado a retomar el ejercicio.

### Comparaciones para reconocer sistemas

Antes de añadir una ficha, buscar gráficos y tablas existentes. Cuando
haya distintas casuísticas, priorizar una comparación de modelos,
magnitudes, símbolos, unidades y condiciones de aplicación. Mostrar
qué cambia y por qué, manteniendo escalas comunes y declarando parámetros
fijos. Distinguir referencias, signos y magnitudes lineales de angulares.
Preferir gráficos que ayuden a comprender; no agregar teoría por llenar
una tabla. Separar teoría, pistas y soluciones, e identificar su procedencia.

### Convención visual para fichas

Toda ficha nueva debe seguir este orden:

1. `## 🎯 Qué recordar`
2. `## 🖼️ Esquema / dibujo`
3. `## 📐 Fórmula`
4. `## ⚠️ Error frecuente`
5. `## 🔗 Ver también`

Usar siempre esos íconos y títulos para que la ubicación de la información sea
predecible. La plantilla está en
[`estudio/apuntes/PLANTILLA.md`](estudio/apuntes/PLANTILLA.md).

Para recursos SVG:

- usar una tipografía sans serif legible, como `Inter`, `Segoe UI` o `Arial`;
- usar `Cambria Math`, `STIX Two Math` o una serif para fórmulas;
- mantener contraste alto y no depender únicamente del color;
- incluir texto alternativo al insertar la imagen en Markdown;
- priorizar diagramas que aporten información, no decoración.

## Reglas para asistentes de IA

Antes de cambiar el repositorio:

1. Leer este archivo.
2. Revisar la estructura y los README relacionados.
3. No eliminar material sin autorización explícita.
4. Mantener enlaces relativos funcionando.
5. Evitar duplicar contenido.
6. Proponer cambios pequeños y revisables.
7. Respetar la terminología usada por la cátedra.
8. Indicar cuando un ejercicio o fuente no aporta información suficiente.
9. No reemplazar razonamientos por respuestas automáticas.
10. Mantener actualizado `PROJECT_STATUS.md` cuando se complete trabajo
    relevante.
