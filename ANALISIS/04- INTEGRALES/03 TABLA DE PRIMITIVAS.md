# Tabla de Primitivas

#integrales #primitivas
up:: [[00_Integrales_INDEX]]
relacionado:: [[02_Barrow_Teorema_Fundamental]]

---

Encontrar una primitiva $F$ tal que $F' = f$. En integrales indefinidas siempre sumás $+ C$.

---

## Tabla completa

| $f(x)$ | $F(x) = \int f(x)\,dx$ | Condición |
|--------|------------------------|-----------|
| $x^n$ | $\dfrac{x^{n+1}}{n+1} + C$ | $n \neq -1$ |
| $\dfrac{1}{x}$ | $\ln\|x\| + C$ | $x \neq 0$ |
| $e^x$ | $e^x + C$ | — |
| $a^x$ | $\dfrac{a^x}{\ln a} + C$ | $a>0,\,a\neq 1$ |
| $\text{sen}(x)$ | $-\cos(x) + C$ | — |
| $\cos(x)$ | $\text{sen}(x) + C$ | — |
| $\dfrac{1}{\cos^2(x)}$ | $\text{tg}(x) + C$ | — |
| $\dfrac{1}{\sqrt{1-x^2}}$ | $\arcsen(x) + C$ | $\|x\|<1$ |
| $\dfrac{1}{1+x^2}$ | $\text{arctg}(x) + C$ | — |

---

## Regla de la potencia — la más usada

$$\int x^n\,dx = \frac{x^{n+1}}{n+1} + C \qquad (n \neq -1)$$

**Proceso:** sumás 1 al exponente, dividís por el nuevo exponente.

| Integral | Primitiva |
|----------|-----------|
| $\int x^4\,dx$ | $\dfrac{x^5}{5} + C$ |
| $\int \sqrt{x}\,dx = \int x^{1/2}\,dx$ | $\dfrac{x^{3/2}}{3/2} + C = \dfrac{2}{3}x^{3/2} + C$ |
| $\int \dfrac{1}{\sqrt{x}}\,dx = \int x^{-1/2}\,dx$ | $2\sqrt{x} + C$ |
| $\int x^{-2}\,dx$ | $-x^{-1} + C = -\dfrac{1}{x} + C$ |

> ⚠️ La regla NO vale para $n = -1$. En ese caso: $\int \frac{1}{x}\,dx = \ln|x| + C$

---

## Nota sobre la constante C

Al usar Barrow (integral definida), la constante $C$ **desaparece** al restar $F(b) - F(a)$. En integrales indefinidas siempre se escribe.
