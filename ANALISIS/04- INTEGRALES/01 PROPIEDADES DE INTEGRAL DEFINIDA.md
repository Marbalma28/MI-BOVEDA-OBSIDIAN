# Propiedades de la Integral Definida

#integrales #propiedades
up:: [[00_Integrales_INDEX]]

---

La **integral definida** mide el área con signo bajo una curva en $[a,b]$.

- Si $f \geq 0$ en $[a,b]$: el área es **positiva**.
- Si $f \leq 0$ en $[a,b]$: la integral da **negativa** (área por debajo del eje).

---

## Las 6 propiedades

| # | Nombre | Fórmula |
|---|--------|---------|
| 1 | Signo positivo | Si $f \geq 0$: $\int_a^b f(x)\,dx = A$ |
| 2 | Signo negativo | Si $f \leq 0$: $\int_a^b f(x)\,dx = -A$ |
| 3 | Invertir límites | $\int_a^b f = -\int_b^a f$ |
| 4 | Aditividad | $\int_a^c f = \int_a^b f + \int_b^c f$ |
| 5 | Límites iguales | $\int_a^a f(x)\,dx = 0$ |
| 6 | Linealidad | $\int_a^b [\alpha f + \beta g]\,dx = \alpha\int_a^b f + \beta\int_a^b g$ |

---

## Detalles de cada una

**Prop 3 — invertir límites:**
Cambiar el orden de los límites cambia el signo. Útil cuando un resultado queda con los límites "al revés".

**Prop 4 — aditividad:**
Podés partir el intervalo en cualquier punto intermedio. Indispensable cuando $f$ tiene distintas fórmulas por tramos, o cuando te dan integrales parciales y pedís una total.

**Prop 5 — límites iguales:**
Sin intervalo no hay área. Resultado siempre 0.

**Prop 6 — linealidad:**
- Separás sumas en dos integrales.
- Sacás constantes afuera.
- Es la propiedad más usada en ejercicios de polinomios.

> **Regla de oro:** si hay una suma adentro → separala. Si hay una constante multiplicando → sacala afuera.

---

## Ejercicio típico de parcial

Dado:
$$\int_0^5 f = 10, \quad \int_0^2 f = 3, \quad \int_0^5 g = 4$$

Calcular: $\displaystyle\int_2^5 [2f(x) - 3g(x)]\,dx$

**Resolución:**
$$= 2\int_2^5 f - 3\int_2^5 g \quad \text{(Prop 6)}$$
$$\int_2^5 f = \int_0^5 f - \int_0^2 f = 10 - 3 = 7 \quad \text{(Prop 4)}$$
$$= 2\cdot 7 - 3\cdot 4 = 14 - 12 = \boxed{2}$$
