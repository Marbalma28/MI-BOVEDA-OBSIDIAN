# Integración por Partes

#integrales #porpartes #métodos
up:: [[00 GUIA DE NOTAS]]
relacionado:: [[04 SUSTITUCION]] | [[03 TABLA DE PRIMITIVAS]]

---

Sale del **producto de derivadas al revés**. Sirve cuando el integrando es un producto de dos funciones que no se puede resolver por sustitución.

$$\int F(x)\cdot g'(x)\,dx = F(x)\cdot g(x) - \int F'(x)\cdot g(x)\,dx$$

Memotecnia: $\int u\,dv = u\cdot v - \int v\,du$

---

## Regla LIATE — cómo elegir $u$

Elegís $u$ (lo que vas a **derivar**) según este orden de prioridad:

| Prioridad | Tipo | Ejemplos |
|-----------|------|---------|
| 1° | **L**ogarítmica | $\ln(x)$, $\log_a(x)$ |
| 2° | **I**nversa trigonométrica | $\arcsen(x)$, $\text{arctg}(x)$ |
| 3° | **A**lgebraica (polinomio) | $x^2$, $x$, $3x+1$ |
| 4° | **T**rigonométrica | $\text{sen}(x)$, $\cos(x)$ |
| 5° | **E**xponencial | $e^x$, $2^x$ |

$u$ = la función más arriba en LIATE. $dv$ = lo que queda (que tenés que poder integrar).

> Si la nueva integral del lado derecho es más difícil, probablemente elegiste mal — intentá intercambiar.

---

## Ejemplo del PDF

$$\int x\cdot\text{sen}(x)\,dx$$

$x$ es Algebraica, $\text{sen}(x)$ es Trigonométrica → $u = x$, $dv = \text{sen}(x)\,dx$

$$u = x \;\Rightarrow\; u' = 1 \qquad dv = \text{sen}(x)\,dx \;\Rightarrow\; v = -\cos(x)$$

$$= x\cdot(-\cos(x)) - \int 1\cdot(-\cos(x))\,dx$$

$$= -x\cos(x) + \int\cos(x)\,dx$$

$$= \boxed{-x\cos(x) + \text{sen}(x) + C}$$

---

## Ejemplo típico de parcial — $x\ln(x)$

$$\int x\ln(x)\,dx$$

LIATE → $u = \ln(x)$ (Logarítmica), $dv = x\,dx$

$$u = \ln(x) \;\Rightarrow\; u' = \frac{1}{x} \qquad v = \frac{x^2}{2}$$

$$= \frac{x^2}{2}\ln(x) - \int\frac{x^2}{2}\cdot\frac{1}{x}\,dx = \frac{x^2}{2}\ln(x) - \frac{1}{2}\int x\,dx$$

$$= \boxed{\frac{x^2}{2}\ln(x) - \frac{x^2}{4} + C}$$

---

## Casos típicos donde usar por partes

- $\int x\,e^x\,dx$
- $\int x\,\text{sen}(x)\,dx$
- $\int x\cos(x)\,dx$
- $\int \ln(x)\,dx$ ← truco: $u = \ln(x)$, $dv = dx$
- $\int x\ln(x)\,dx$
- $\int \arcsen(x)\,dx$
- $\int \text{arctg}(x)\,dx$
