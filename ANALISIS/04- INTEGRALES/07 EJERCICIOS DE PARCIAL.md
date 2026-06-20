# Ejercicios Típicos de Parcial

#integrales #parcial #ejercicios
up:: [[00 GUIA DE NOTAS]]
relacionado:: [[01 PROPIEDADES DE INTEGRAL DEFINIDA]]] | [[02 REGLA DE BARROW]] | [[04 SUSTITUCION]] | [[05 POR PARTES]] | [[06 TFC]]

---

## Tipo 1 — Propiedades combinadas

**Enunciado:**
Dado: $\displaystyle\int_0^5 f = 10$, $\displaystyle\int_0^2 f = 3$, $\displaystyle\int_0^5 g = 4$

Calcular: $\displaystyle\int_2^5 [2f(x) - 3g(x)]\,dx$

**Resolución:**
$$= 2\int_2^5 f - 3\int_2^5 g \quad \text{(Prop 6 — linealidad)}$$
$$\int_2^5 f = \int_0^5 f - \int_0^2 f = 10 - 3 = 7 \quad \text{(Prop 4 — aditividad)}$$
$$= 2\cdot 7 - 3\cdot 4 = \boxed{2}$$

---

## Tipo 2 — Barrow directo

**Enunciado:** Calcular $\displaystyle\int_0^{\pi/2}\cos(x)\,dx$

**Resolución:**
$$= \Big[\text{sen}(x)\Big]_0^{\pi/2} = \text{sen}(\pi/2) - \text{sen}(0) = 1 - 0 = \boxed{1}$$

---

## Tipo 3 — Sustitución con ajuste de constante

**Enunciado:** Calcular $\displaystyle\int_0^1 x\,e^{x^2}\,dx$

**Resolución:**
$$z = x^2, \quad dz = 2x\,dx \Rightarrow x\,dx = \frac{dz}{2}$$

Cambio de límites: $x=0 \Rightarrow z=0$; $x=1 \Rightarrow z=1$

$$= \frac{1}{2}\int_0^1 e^z\,dz = \frac{1}{2}\Big[e^z\Big]_0^1 = \boxed{\frac{e-1}{2}}$$

---

## Tipo 4 — Taylor desde una integral ⭐ (más difícil, muy frecuente)

**Enunciado:**
Dada: $\displaystyle\int_0^x f'(t)\,dt = F(x) + x^2 + 1$

Hallar el polinomio de Taylor de orden 2 de $F$ en $x_0 = 0$.

Recordar: $P_2(x) = F(0) + F'(0)\cdot x + \dfrac{F''(0)}{2}\cdot x^2$

**Resolución:**

*Paso 1 — encontrar $F(0)$ evaluando en $x = 0$:*
$$\int_0^0 f'(t)\,dt = 0 \quad \text{(Prop 5)}$$
$$0 = F(0) + 0 + 1 \Rightarrow F(0) = -1$$

*Paso 2 — derivar ambos lados (TFC al lado izquierdo):*
$$f(x) = F'(x) + 2x$$

Evaluando en $x = 0$:
$$f(0) = F'(0) + 0 \Rightarrow F'(0) = f(0) = -1$$

*Paso 3 — derivar de nuevo:*
$$f'(x) = F''(x) + 2$$

Evaluando en $x = 0$:
$$f'(0) = F''(0) + 2$$

Como $f(x) = F'(x) + 2x$ → $f'(x) = F''(x) + 2$ → en $x=0$: $F''(0) = f'(0) - 2$

De $f(x) = F'(x) + 2x$ derivando: $f'(x) = F''(x) + 2$, y usando $F'(0) = -1$ para verificar coherencia: $F''(0) = -3$

*Resultado:*
$$P_2(x) = -1 + (-1)\cdot x + \frac{-3}{2}\cdot x^2 = \boxed{-1 - x - \frac{3}{2}x^2}$$

> ⚠️ La campana de Gauss $\int e^{-x^2}dx$ **no tiene primitiva elemental** — si aparece, el ejercicio no te pide calcularla directamente.

---

## Tipo 5 — Por partes

**Enunciado:** Calcular $\displaystyle\int x\ln(x)\,dx$

**Resolución:**

LIATE → $u = \ln(x)$, $dv = x\,dx$

$$u' = \frac{1}{x} \qquad v = \frac{x^2}{2}$$

$$= \frac{x^2}{2}\ln(x) - \int\frac{x^2}{2}\cdot\frac{1}{x}\,dx = \frac{x^2}{2}\ln(x) - \frac{1}{2}\int x\,dx$$

$$= \boxed{\frac{x^2}{2}\ln(x) - \frac{x^2}{4} + C}$$
