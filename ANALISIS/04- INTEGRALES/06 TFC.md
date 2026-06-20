# TFC Parte 1 — Derivar una Integral

#integrales #TFC #taylor
up:: [[00_Integrales_INDEX]]
relacionado:: [[02 REGLA DE BARROW]] | [[07 EJERCICIOS DE PARCIAL]]

---

## La fórmula clave

$$\frac{d}{dx}\int_a^x f(t)\,dt = f(x)$$

La derivada de una integral con **límite superior variable** devuelve el integrando evaluado en ese límite.

> El límite inferior $a$ es constante — no importa cuál sea.

---

## Con regla de la cadena (límite compuesto)

Si el límite superior es una función de $x$:

$$\frac{d}{dx}\int_a^{g(x)} f(t)\,dt = f(g(x))\cdot g'(x)$$

---

## Por qué funciona

Si $G(x) = \int_a^x f(t)\,dt$, entonces por definición de primitiva:
$$G'(x) = f(x)$$
Eso es exactamente el TFC — $G$ es una primitiva de $f$.

---

## Uso en ejercicios de parcial

Aparece cuando te dan algo de la forma:

$$\int_0^x f'(t)\,dt = \text{(expresión en } x\text{)}$$

Y te piden derivar ambos lados para encontrar valores de $f$, $f'$, $f''$, y armar el polinomio de Taylor.

**Estrategia:**
1. Evaluás en $x = x_0$ para encontrar $F(x_0)$ usando Prop 5.
2. Derivás ambos lados → aplicás TFC al lado izquierdo → obtenés $f(x)$.
3. Evaluás en $x_0$ → obtenés $f'(x_0)$.
4. Derivás de nuevo → obtenés $f''(x_0)$.
5. Armás $P_2(x)$.

Ver ejemplo completo en [[07 EJERCICIOS DE PARCIAL]].
