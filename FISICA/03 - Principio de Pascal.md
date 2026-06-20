---
tags: [fisica, cbc, hidrostatica]
---

# 03 - Principio de Pascal

⬅️ Volver al [[00 - Hidrostática (Índice)]]

## 🧃 La idea, explicada fácil

Imaginate un globo lleno de agua. Si lo apretás de un lado, ¿qué pasa? Todo el globo "siente" el apretón, no solo el lugar donde apretaste. Eso es, en esencia, el **Principio de Pascal**.

> [!quote] Enunciado formal
> Los cambios de presión en un fluido incompresible (líquido) en equilibrio, dentro de un recipiente de paredes indeformables, se transmiten **sin alteración** a todo el fluido.

Esto lo descubrió **Blaise Pascal** (físico y matemático francés, 1623-1662).

## 🔬 El experimento de la esfera con agujeritos

Si tenés una esfera rígida llena de agua con varios orificios y le conectás una jeringa, al apretar el émbolo, **todos los chorros salen al mismo tiempo** y con la misma fuerza (los que están al mismo nivel horizontal tienen el mismo alcance). Eso prueba que el cambio de presión se distribuyó instantáneamente por todo el líquido.

## 🏗️ La aplicación estrella: la prensa hidráulica

Es un "multiplicador de fuerzas". Tenés dos pistones de áreas distintas conectados por el mismo líquido. Como la **presión** se transmite igual en ambos lados:

$$\Delta p_1 = \Delta p_2 \quad \Rightarrow \quad \frac{F_1}{A_1} = \frac{F_2}{A_2}$$

> [!tip] La intuición clave
> Si $A_2$ (el pistón grande) es, por ejemplo, 10 veces más grande que $A_1$, entonces $F_2$ también va a ser 10 veces más grande que $F_1$. **Empujás poco de un lado y conseguís mucho del otro.** Por eso una persona puede levantar un auto con una prensa hidráulica.

### ⚠️ Pero ojo: no es magia, no se "crea" energía

Aunque la fuerza se multiplica, **la energía (el trabajo) no se multiplica**. Esto es clave y suele aparecer en preguntas conceptuales:

$$L_{F_1} = L_{F_2}$$

Lo que se gana en fuerza, se pierde en desplazamiento. El pistón chico se mueve mucho ($\Delta x_1$ grande) pero el pistón grande se mueve poquito ($\Delta x_2$ chico), de forma que:

$$F_1 \cdot \Delta x_1 = F_2 \cdot \Delta x_2$$

Esto también significa que el volumen desplazado es el mismo en ambas ramas: $\Delta V_1 = \Delta V_2$.

> [!example] Aplicaciones de la vida real
> Ascensores hidráulicos, frenos hidráulicos de los autos, elevadores de autos en los talleres. Todos funcionan con el mismo principio: presión chica + área chica = presión grande... pero la **presión** es la que se conserva, no la fuerza.

## 🧮 Ejercicios para practicar este tema

### Ejercicio 7 — El barril de Pascal (experimento histórico real)
> En 1646 Pascal hizo un experimento: un barril de vino con tapa de 0,12 m² conectado a un tubo de 3,1 mm de radio. Llenó el barril de agua y fue agregando agua por el tubo hasta que la tapa reventó cuando la columna en el tubo llegó a 12 m de altura. Calcular:
> a) la presión manométrica sobre la tapa.
> b) la fuerza resultante sobre la tapa.
> c) el peso del agua en el tubo que provocó la rotura.

**Cómo pensarlo:**
- a) Usá el [[05 - Principio Fundamental de la Hidrostática (PFH)|PFH]]: $p = \delta_{agua} \cdot g \cdot h = 1000 \cdot 10 \cdot 12$.
- b) Con esa presión y el área de la tapa: $F = p \cdot A$.
- c) El peso del agua en el **tubo** (no en el barril) se calcula con el volumen del tubo: $V = \pi r^2 \cdot h$, y luego $P = \delta \cdot V \cdot g$.

> [!check] Respuestas
> a) $p(12m) = 120.000 \, Pa$
> b) $F = 14.400 \, N$
> c) $P = 3{,}62 \, N$

> [!info] La moraleja de este ejercicio
> Con solo 3,62 N de peso de agua en un tubo finito, generó 14.400 N de fuerza sobre la tapa del barril. **Eso es el Principio de Pascal en su máxima expresión**: lo que importa es la altura de la columna (que define la presión), no el peso total del líquido que la genera.

### Ejercicio 14 — Elevador hidráulico
> Los émbolos grande y pequeño de un elevador hidráulico tienen diámetros de 24 cm y 8 cm, respectivamente, y están a igual altura.
> a) ¿Qué fuerza hay que aplicar al émbolo pequeño para sostener un auto de 1.000 kg sobre el émbolo grande?
> b) Si el émbolo grande sube 5 cm, ¿cuánto baja el émbolo pequeño?

**Cómo pensarlo:**
- a) Como están a igual altura, $\dfrac{F_1}{A_1} = \dfrac{F_2}{A_2}$, con $A = \pi r^2$ (radios: 4 cm y 12 cm). Despejá $F_1$ sabiendo que $F_2 = P_{auto} = m \cdot g$.
- b) Usá que el volumen desplazado es el mismo: $A_1 \cdot \Delta x_1 = A_2 \cdot \Delta x_2$.

> [!check] Respuesta (parcial, de la guía)
> $|E| = 0,160 \, N$ *(este valor parece corresponder a la fuerza pedida en el ítem a; verificalo con tu docente si te queda alguna duda con el enunciado completo del ejercicio 14, ya que la guía original puede tener un desplazamiento en la numeración de respuestas)*

> [!warning] Ojo con este ejercicio
> Las respuestas oficiales de la guía a veces se desalinean un poco entre el número de ejercicio y el número de respuesta (es común en las fotocopias de la cátedra). Si el resultado no te cierra, recalculalo con la fórmula y compará el **método**, no solo el número final.

## ➡️ Seguís con

[[04 - Unidades de Presión]]
