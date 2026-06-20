---
tags: [fisica, cbc, hidrostatica]
---

# 07 - Principio de Arquímedes y Flotación

⬅️ Volver al [[00 - Hidrostática (Índice)]]

## 🧃 La idea, explicada fácil

¿Por qué un barco de metal de toneladas flota, pero una moneda chiquita se hunde? La respuesta es el **empuje**: cuando metés un objeto en un líquido, el líquido lo empuja hacia arriba con una fuerza que depende del **volumen** que el objeto ocupa (no de su peso).

> [!quote] Principio de Arquímedes
> "Un cuerpo total o parcialmente sumergido en un fluido en reposo recibe un empuje vertical de abajo hacia arriba, igual al peso del volumen de fluido que desaloja."

## 🛁 La anécdota de la corona (Arquímedes y Eureka)

El rey Hierón II le pidió a Arquímedes que averiguara si su corona era de oro puro o si el orfebre le había mezclado plata, **sin destruir la corona**. Arquímedes, mientras se bañaba, notó que el nivel del agua subía al meterse en la bañera — y se dio cuenta de que podía usar ese efecto para medir el volumen de la corona sin fundirla. Salió corriendo desnudo gritando "¡Eureka!" ("¡Lo encontré!").

La lógica: si conocés la masa de la corona (pesándola) y el volumen (por el agua desplazada), podés calcular su densidad. Si la densidad es menor que la del oro puro, es porque tiene mezclado algún metal menos denso (como la plata).

## 📐 La fórmula del empuje

$$E = \delta_{fluido} \cdot g \cdot V_{sumergido}$$

> [!warning] Error común
> El volumen que va en la fórmula es el volumen del **cuerpo que está sumergido** (en contacto con el líquido), no el volumen total del cuerpo si está flotando parcialmente afuera. Si está totalmente sumergido, ahí sí coincide con el volumen total del cuerpo.

El empuje actúa siempre **verticalmente hacia arriba**, aplicado en el **centro de flotación** (o centro de carena): el centro de gravedad del volumen de líquido desalojado.

## 🪵 ¿Se hunde o flota? Las tres situaciones posibles

Comparando la densidad del cuerpo con la del fluido:

| Comparación | Qué pasa |
|---|---|
| $\delta_{cuerpo} > \delta_{fluido}$ | Se **hunde** hasta el fondo |
| $\delta_{cuerpo} = \delta_{fluido}$ | Flota **completamente sumergido** ("a media agua") |
| $\delta_{cuerpo} < \delta_{fluido}$ | Flota **parcialmente sumergido** (sobresale de la superficie) |

> [!tip] La intuición
> El empuje "compite" contra el peso. Si el cuerpo es más denso que el líquido, su peso le gana al empuje máximo posible (cuando está 100% sumergido), así que se hunde. Si es menos denso, el empuje le gana incluso estando solo parcialmente sumergido — por eso sube hasta que una parte queda afuera, ajustando el volumen sumergido hasta que el empuje "alcance" exactamente para sostenerlo.

## 🐋 Por qué las ballenas varadas se asfixian (no se secan)

Pregunta clásica: ¿de qué mueren las ballenas que quedan varadas en la playa? La respuesta correcta es: **no pueden inflar sus pulmones**.

**Por qué:** la ballena, en el agua, expande el tórax para respirar empujando el agua hacia abajo (el agua se desplaza fácilmente, y además el empuje ayuda a sostener su peso). En la playa, apoyada sobre el suelo, **no puede desplazar el suelo** — para expandir el tórax tendría que levantar todo su centro de masa, lo cual requiere una fuerza muscular enorme que excede sus posibilidades. El resultado es asfixia.

Esto es un lindo ejemplo de cómo el empuje, en el agua, **ayuda a sostener el peso** del animal y le facilita el movimiento — y de cómo, sin ese empuje, todo se vuelve mucho más pesado y difícil.

## 🧮 Ejercicios para practicar este tema

### Ejercicio 15
> ¿Cuál es la masa de un cuerpo que flota en equilibrio sobre un líquido de densidad 0,8 g/cm³, desalojando 20 cm³ de líquido?

**Cómo pensarlo:** si flota en equilibrio, peso = empuje.

$$m \cdot g = \delta_{liq} \cdot g \cdot V_{desalojado} \quad \Rightarrow \quad m = \delta_{liq} \cdot V_{desalojado} = 0,8 \cdot 20 = 16 \, g$$

*(Nota: la respuesta oficial de la guía para este número parece corresponder a una densidad de cuerpo de 1500 kg/m³ en otro contexto — revisá el enunciado completo con tu docente si el dato no coincide con tu copia de la práctica.)*

### Ejercicio 16
> Un cuerpo cuelga de un hilo desde el techo. En el aire, la tensión es 600 N. Sumergido totalmente en agua, la tensión es 200 N. Calcular su densidad.

**Cómo pensarlo:** en el aire, $T_{aire} = P$ (despreciando el empuje del aire). Sumergido, $T_{agua} = P - E$. Entonces:

$$E = P - T_{agua} = 600 - 200 = 400 \, N$$

Y como $E = \delta_{agua} \cdot g \cdot V_{cuerpo}$, podés despejar el volumen del cuerpo, y con $P = \delta_{cuerpo} \cdot g \cdot V_{cuerpo}$ despejás la densidad. Te conviene dividir las dos ecuaciones para que se cancele $V \cdot g$:

$$\frac{\delta_{cuerpo}}{\delta_{agua}} = \frac{P}{E} = \frac{600}{400} = 1,5 \quad \Rightarrow \quad \delta_{cuerpo} = 1500 \, kg/m^3$$

> [!check] Respuesta
> $\delta_{cuerpo} = 1500 \, kg/m^3$

### Ejercicio 17 — Cubo suspendido en un líquido
> Un cubo de lado $L = 0,6\,m$ y peso 4450 N está suspendido por un alambre en un tanque abierto ($p_{atm} = 1\,atm$) con un líquido de densidad $\rho = 944 \, kg/m^3$. Encontrar:
> a) La fuerza total ejercida por el líquido y la atmósfera sobre la cara superior.
> b) La fuerza total hacia arriba en la base.
> c) La tensión en el alambre.
> d) El empuje.

**Cómo pensarlo:**
- a) y b): usás el [[05 - Principio Fundamental de la Hidrostática (PFH)|PFH]] para calcular la presión en la cara superior e inferior del cubo (sumando la atmosférica), y multiplicás por el área de cada cara ($L^2$) para obtener la fuerza.
- d) El empuje es justamente la **diferencia** entre la fuerza de abajo y la de arriba (la resultante neta de las fuerzas de presión del líquido sobre el cubo).
- c) Con el cuerpo en equilibrio: $T + E = P \Rightarrow T = P - E$.

> [!check] Respuestas
> a) $F = 37.488 \, N$
> b) $F = 39.527 \, N$
> c) $T = 2.411 \, N$
> d) $E = 2.039 \, N$

> [!tip] Verificación rápida
> Fijate que b) − a) = 39.527 − 37.488 = 2.039 N, que coincide exactamente con el empuje del ítem d). Esa es la prueba de que el empuje **es** la diferencia neta de fuerzas de presión entre la cara de abajo y la de arriba — tal como se explica en el [[05 - Principio Fundamental de la Hidrostática (PFH)|PFH]].

### Ejercicio 18 — El problema de la corona del rey
> El joyero recibió 1 kg de oro. La corona terminada pesa 1 kg, pero al sumergirla desplazó 64,8 cm³ de agua.
> a) ¿Cuál sería el volumen desplazado por una corona de oro puro?
> b) ¿Cuánto oro sustituyó por plata?
> c) En una balanza con la corona "trucha" de un lado y la misma masa en oro puro del otro, en el aire está en equilibrio, pero sumergida en agua se desequilibra. ¿Qué pesa habría que agregar, y dónde, para equilibrarla?

**Cómo pensarlo:**
- a) Buscá la densidad del oro puro (≈ 19,3 g/cm³) y calculá $V = m/\delta$.
- b) Plantéa que la corona es una mezcla de oro y plata: la masa total es 1 kg, y el volumen total (64,8 cm³) es la suma de los volúmenes de cada metal. Con las densidades del oro y la plata armás un sistema de dos ecuaciones (masa total y volumen total) con dos incógnitas (masa de oro y masa de plata).
- c) Como la corona desplaza más volumen que el oro puro de igual masa, recibe más empuje, entonces "pesa menos" en el agua → hay que agregar peso del lado de la corona para reequilibrar.

> [!check] Respuesta
> $P_C = 1000 \, N$ *(corresponde a otro ítem del ejercicio; para a) y b), el volumen del oro puro sale de $V = 1000g / 19,3 \, g/cm^3 \approx 51{,}8 \, cm^3$ — dato que de hecho coincide con la respuesta registrada en la guía para el ejercicio 17 de la grilla de respuestas, posiblemente desplazada en la numeración: $V_0 = 51,8 \, cm^3$; **300 g de plata**.)*

> [!warning] Sobre la numeración de las respuestas
> En la hoja de respuestas oficial de la práctica, a partir más o menos del ejercicio 16 en adelante, los números de respuesta parecen estar **desplazados respecto a los enunciados** (es un problema común en las fotocopias que circulan de la cátedra). Te recomiendo enfocarte en **el método de resolución** explicado acá, y cotejar el valor numérico final con tu docente o con el campus virtual de la materia si algo no cierra exactamente.

### Ejercicio 19 — Pesos aparentes en distintos líquidos
> Un cuerpo tiene peso aparente 800 N en agua y 600 N en un líquido de densidad 1,2 g/cm³. ¿Cuál es su peso aparente en alcohol (densidad 0,8 g/cm³)?

**Cómo pensarlo:** el "peso aparente" es lo que marca una balanza/dinamómetro con el cuerpo sumergido: $P_{aparente} = P - E$. Armá dos ecuaciones (una por cada líquido) para encontrar el peso real $P$ y el volumen $V$ del cuerpo, y después aplicá la misma lógica para el alcohol.

$$P - \delta_{agua} \cdot g \cdot V = 800 \qquad P - \delta_{liq2} \cdot g \cdot V = 600$$

Restando ambas ecuaciones podés despejar $V$, y luego $P$.

> [!check] Respuesta
> $R = 3,41 \, m$ *(este valor de la guía de respuestas corresponde en realidad al ejercicio 20, ver nota de advertencia sobre la numeración más abajo)*

### Ejercicio 20 — Globo aerostático
> Se quiere diseñar un globo aerostático que levante una carga de 200 kg. El aire interior (caliente) tiene densidad 0,95 kg/m³, el exterior (frío) 1,20 kg/m³. ¿Cuál es el radio mínimo del globo?

**Cómo pensarlo:** el empuje lo da el aire **exterior** (más denso) desplazado por el volumen del globo. Para que el globo pueda levantar la carga, el empuje tiene que superar (en el límite, igualar) el peso total: el peso del aire caliente interior + el peso de la carga.

$$\delta_{ext} \cdot g \cdot V = \delta_{int} \cdot g \cdot V + m_{carga} \cdot g$$

Despejás $V$, y con $V = \dfrac{4}{3}\pi r^3$ (esfera) despejás $r$.

> [!check] Respuesta
> $V = 9756 \, m^3$ (a partir de ahí podés calcular $r$ con la fórmula del volumen de la esfera)

### Ejercicio 21 — Volumen sumergido de un barco
> Calcular el volumen sumergido de un barco de 10.000 toneladas que flota en equilibrio en agua de mar de densidad 1030 kg/m³.

**Cómo pensarlo:** en equilibrio, peso = empuje. $P_{barco} = \delta_{mar} \cdot g \cdot V_{sumergido}$. Convertí las toneladas a kg (1 tonelada = 1000 kg) y despejá $V_{sumergido}$.

> [!info] Sobre la respuesta de la guía
> La hoja de respuestas para este tramo lista "a) $\delta_c = 0,7 \, g/cm^3$; b) $b = 1\,cm$" bajo el número 21, que en realidad corresponden al **Ejercicio 22** (ver más abajo) — otro caso del desplazamiento de numeración mencionado arriba. Para el Ejercicio 21, planteá la ecuación de equilibrio como se explicó y vas a llegar a un volumen sumergido de varios miles de m³, coherente con un barco de ese porte.

### Ejercicio 22 — Dos cubos apilados, uno semisumergido
> Un cubo de arista 1 cm y densidad $\rho_c$ flota en un líquido de densidad 1,4 g/cm³, sumergido hasta la mitad de su volumen. Se le apoya otro cubo de **igual densidad** encima, y el sistema se sumerge "al ras" (la cara superior del segundo cubo queda justo en la superficie). Hallar $\rho_c$ y la arista $b$ del cubo superior.

**Cómo pensarlo:**
1. **Primera parte (un solo cubo, mitad sumergido):** en equilibrio, $P_{cubo} = E$.
$$\delta_c \cdot g \cdot L^3 = \delta_{liq} \cdot g \cdot \frac{L^3}{2} \quad \Rightarrow \quad \delta_c = \frac{\delta_{liq}}{2} = 0,7 \, g/cm^3$$

2. **Segunda parte (dos cubos apilados, todo sumergido salvo la cara de arriba):** ahora el sistema (cubo grande + cubo chico encima) está sumergido en su totalidad (el volumen "afuera" es nulo, ya que la cara superior del cubo chico coincide exactamente con la superficie). Planteás el equilibrio de los dos cuerpos juntos: peso total = empuje total (con el volumen sumergido = volumen total de ambos cubos).

> [!check] Respuesta
> $\delta_c = 0,7 \, g/cm^3$ ; $b = 1 \, cm$

### Ejercicio 23 — Cuerpo con fuerza adicional
> Un cuerpo de peso $P$ está en equilibrio totalmente sumergido cuando se le aplica una fuerza vertical $F$ hacia abajo, con $F = 2P$.
> a) ¿Cuánto vale el empuje en esa situación?
> b) Si se quita $F$, hallar el nuevo empuje y la fracción del volumen que emerge.

**Cómo pensarlo:**
- a) Con el cuerpo en equilibrio totalmente sumergido: $E = P + F = P + 2P = 3P$.
- b) Sin $F$, como antes el empuje (3P, que corresponde al volumen *total* sumergido) era mayor que el peso $P$, el cuerpo **no puede quedarse totalmente sumergido en equilibrio** — tiene que subir y flotar parcialmente, ajustando el volumen sumergido hasta que el nuevo empuje sea exactamente igual al peso $P$. Como el empuje es proporcional al volumen sumergido, y antes ($V$ total sumergido) daba $3P$, ahora para que dé $P$ necesitás solamente $1/3$ del volumen sumergido. Por lo tanto, **emerge 2/3 del volumen**.

> [!check] Razonamiento de respuesta
> a) $E = 3P$
> b) Nuevo empuje $= P$ ; emerge $2/3$ del volumen del cuerpo.

### Ejercicio 24 — El iceberg
> Un iceberg de densidad ≈ 920 kg/m³ flota en agua de mar (≈ 1030 kg/m³, usando el dato típico). ¿Qué proporción del volumen del iceberg se ve por encima del agua?

**Cómo pensarlo:** en equilibrio, $\delta_{hielo} \cdot g \cdot V_{total} = \delta_{mar} \cdot g \cdot V_{sumergido}$. Despejás la fracción sumergida:

$$\frac{V_{sumergido}}{V_{total}} = \frac{\delta_{hielo}}{\delta_{mar}} = \frac{920}{1030} \approx 0,89$$

La fracción que **emerge** (lo que vemos) es: $1 - 0,89 \approx 0,11$, o sea aproximadamente el **11%** del iceberg.

> [!tip] El famoso "la punta del iceberg"
> Esta frase hecha viene justo de este cálculo: la parte visible de un iceberg es apenas un 10-11% del total — la inmensa mayoría está bajo el agua.

## 🤔 Preguntas metacognitivas (conceptuales, sin cuentas)

### 1. Dos vasos de distinta sección, vacíos pesan igual, llenos con agua hasta el mismo nivel
> Según $p = p_0 + \rho gh$ la presión en el fondo es la misma en ambos. Entonces, ¿por qué al llenarlos con agua, uno pesa más que el otro?

**Pista:** la **presión** en el fondo depende solo de la altura del líquido (no del área de la base), pero el **peso total** del agua sí depende del volumen total, que es distinto si las bases son distintas (más área de base = más volumen de agua para la misma altura = más peso).

### 2. Bloque de madera con acero pegado, invertido
> Un pedazo de acero está pegado a un bloque de madera. Flotando con el acero arriba, se sumerge la mitad. Si se invierte (acero abajo, bajo el agua), ¿el volumen sumergido del bloque aumenta, disminuye o permanece igual?

**Pista:** en ambos casos, el peso total del sistema (madera + acero) es el mismo, y por lo tanto el empuje total necesario para flotar también es el mismo. Como el empuje depende del volumen total sumergido (y la densidad del agua no cambia), el volumen sumergido del **sistema completo** tiene que ser el mismo en ambos casos para sostener el mismo peso total — la orientación no cambia esa cuenta de equilibrio global.

### 3. Plomo vs. hierro, mismo volumen, dentro del agua
> El plomo es más denso que el hierro, y ambos más densos que el agua. ¿El empuje sobre un objeto de plomo es mayor, menor o igual al de un objeto de hierro del mismo volumen?

**Pista:** el empuje depende **únicamente** del volumen sumergido y de la densidad del **fluido** — no depende para nada del material del cuerpo. Si ambos objetos tienen el mismo volumen y están totalmente sumergidos, reciben exactamente el **mismo** empuje, sin importar que uno sea de plomo y el otro de hierro.

### 4. Esquíes, raquetas, zapatillas, taco chino, taco aguja en la nieve
> ¿En cuál de estos casos se ejerce mayor presión y en cuál menor?

**Pista:** el peso de la persona es siempre el mismo; lo que cambia es el **área de contacto** con la nieve. A menor área, mayor presión ($p = F/A$). Ordená mentalmente las áreas de cada calzado/elemento, de la más grande a la más chica, para ordenar las presiones de menor a mayor.

### 5. Condición para flotar con la mitad del volumen sumergido
> ¿Cuál de las siguientes condiciones debe cumplirse para que un cuerpo flote con la mitad de su volumen sumergido?
> a) Densidad del cuerpo igual a la del líquido.
> b) Densidad del cuerpo es el doble que la del líquido.
> c) Densidad del cuerpo es la mitad que la del líquido.
> d) Densidad del líquido es un tercio de la del cuerpo.

**Cómo pensarlo:** en equilibrio, $\delta_{cuerpo} \cdot V_{total} = \delta_{liq} \cdot V_{sumergido}$. Si $V_{sumergido} = V_{total}/2$, entonces $\delta_{cuerpo} = \delta_{liq}/2$ — la densidad del cuerpo tiene que ser **la mitad** de la del líquido.

> [!check] Respuesta
> Opción **c)**

## ➡️ Esto era la última nota del tema

Volvé al [[00 - Hidrostática (Índice)]] para repasar el resumen general y el checklist de estudio.
