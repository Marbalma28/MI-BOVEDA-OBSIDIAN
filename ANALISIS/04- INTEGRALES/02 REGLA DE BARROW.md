# Regla de Barrow — Teorema Fundamental del Cálculo

#integrales #barrow #TFC
up:: [[00_Integrales_INDEX]]
relacionado:: [[03 TABLA DE PRIMITIVAS]] | [[06 TFC]]

---

## La fórmula

Si $F$ es una **primitiva** de $f$ (es decir, $F' = f$):

$$\int_a^b f(x)\,dx = F(b) - F(a) = \Big[F(x)\Big]_a^b$$

> La constante $C$ desaparece al restar — no importa qué primitiva uses.

---

## Demostración (esquema visto en clase)

1. Definís $G(x) = \int_a^x f(t)\,dt$ → por TFC: $G'(x) = f(x)$
2. Como $F' = f = G'$ → $(F - G)' = 0$ → $F(x) = G(x) + C$
3. Evaluando en $x = a$: $G(a) = 0$ (Prop 5) → $C = F(a)$
4. Entonces $\int_a^b f = G(b) = F(b) - F(a)$ ✓

---

## Ejemplos

**Ej 1 — potencia directa:**
$$\int_1^2 x^2\,dx = \left[\frac{x^3}{3}\right]_1^2 = \frac{8}{3} - \frac{1}{3} = \frac{7}{3}$$

**Ej 2 — cos(x):**
$$\int_0^{2\pi}\cos(x)\,dx = \Big[\text{sen}(x)\Big]_0^{2\pi} = \text{sen}(2\pi) - \text{sen}(0) = 0$$

**Ej 3 — racionalizar primero:**
$$\int_1^4 \frac{x+1}{\sqrt{x}}\,dx = \int x^{1/2} + x^{-1/2}\,dx = \left[\frac{2}{3}x^{3/2} + 2\sqrt{x}\right]_1^4 = \frac{20}{3}$$

Pasos:
- $\frac{x}{\sqrt{x}} = x^{1/2}$ y $\frac{1}{\sqrt{x}} = x^{-1/2}$
- Aplicar regla de la potencia a cada término
- Evaluar: $\left(\frac{2}{3}\cdot 8 + 4\right) - \left(\frac{2}{3} + 2\right) = \frac{20}{3}$

**Ej 4 — desarrollar el binomio cuadrado:**
$$\int_{-2}^1 (2x+3)^2\,dx = \int 4x^2 + 12x + 9\,dx = \left[\frac{4x^3}{3} + 6x^2 + 9x\right]_{-2}^1$$

$$= \left(\frac{4}{3} + 6 + 9\right) - \left(\frac{4}{3}\cdot(-8) + 6\cdot 4 + 9\cdot(-2)\right) \approx 21{,}01$$

> ⚠️ Cuidado con los signos al evaluar en negativos: $(-2)^3 = -8$, no $8$.

---

## Ejercicio típico de parcial

Calcular $\displaystyle\int_0^{\pi/2}\cos(x)\,dx$

$$= \Big[\text{sen}(x)\Big]_0^{\pi/2} = 1 - 0 = \boxed{1}$$
