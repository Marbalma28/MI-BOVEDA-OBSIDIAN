---
tags: [derivadas, taylor, orden-n, práctica8, parcial]
estado: completo
tema: Series y Taylor
---

# Derivadas de orden n

## ¿Qué es?

La derivada de orden $n$ de $f(x)$, notada $f^{(n)}(x)$, es aplicar la derivada $n$ veces seguidas.

$$f^{(0)}(x) = f(x), \quad f^{(1)}(x) = f'(x), \quad f^{(2)}(x) = f''(x), \quad \ldots$$

Son necesarias para construir el [[Polinomio de Taylor de e^x en x0=0]] y para calcular el [[Resto de Lagrange]].

---

## Patrones de derivadas más importantes

### $e^x$

$$f^{(n)}(x) = e^x \quad \text{para todo } n$$

> Siempre la misma. La más fácil en parcial.

---

### $\sin(x)$

| $n$ | $f^{(n)}(x)$ |
|-----|-------------|
| 0 | $\sin(x)$ |
| 1 | $\cos(x)$ |
| 2 | $-\sin(x)$ |
| 3 | $-\cos(x)$ |
| 4 | $\sin(x)$ |

> El patrón se repite cada 4. Para saber $f^{(n)}$: calculá $n \mod 4$.

---

### $\cos(x)$

| $n$ | $f^{(n)}(x)$ |
|-----|-------------|
| 0 | $\cos(x)$ |
| 1 | $-\sin(x)$ |
| 2 | $-\cos(x)$ |
| 3 | $\sin(x)$ |
| 4 | $\cos(x)$ |

> También período 4, pero desplazado respecto a $\sin$.

---

### $\ln(x)$

$$f^{(n)}(x) = \frac{(-1)^{n+1}(n-1)!}{x^n} \quad \text{para } n \geq 1$$

Primeras derivadas:

| $n$ | $f^{(n)}(x)$ |
|-----|-------------|
| 0 | $\ln(x)$ |
| 1 | $\dfrac{1}{x}$ |
| 2 | $-\dfrac{1}{x^2}$ |
| 3 | $\dfrac{2}{x^3}$ |
| 4 | $-\dfrac{6}{x^4}$ |

> Los signos alternan y aparece $(n-1)!$ en el numerador.

---

### $x^\alpha$ (potencia general)

$$f^{(n)}(x) = \alpha(\alpha-1)(\alpha-2)\cdots(\alpha - n + 1) \cdot x^{\alpha - n}$$

Caso especial $\alpha = m$ entero positivo:

$$f^{(n)}(x) = \begin{cases} \dfrac{m!}{(m-n)!} x^{m-n} & \text{si } n \leq m \\ 0 & \text{si } n > m \end{cases}$$

> Si derivás un polinomio suficientes veces, se anula.

---

### $\frac{1}{1-x}$

$$f^{(n)}(x) = \frac{n!}{(1-x)^{n+1}}$$

> Útil para reconocer la [[Serie de Maclaurin]] geométrica.

---

## Truco para parcial: reconocer el patrón

Cuando te dan una función y pedís el polinomio de Taylor, lo primero es calcular las primeras 3 o 4 derivadas a mano y buscar el patrón:

1. ¿Las derivadas se repiten? → $e^x$, $\sin$, $\cos$
2. ¿Los signos alternan? → $\ln$, $\sin$, $\cos$
3. ¿En algún momento se anulan? → polinomio (potencia entera)
4. ¿Aparece un factorial creciente? → $\ln$, potencias negativas

---

## Errores frecuentes

> [!warning] Período de $\sin$ y $\cos$
> El patrón de derivadas de $\sin$ y $\cos$ tiene período 4, no 2. No confundas $f^{(2)}(\sin) = -\sin$ con $f^{(4)}(\sin) = +\sin$.

> [!warning] Derivada de $\ln(1+x)$ vs $\ln(x)$
> Si la función es $\ln(1+x)$, aplicá regla de la cadena: $f'(x) = \dfrac{1}{1+x}$, no $\dfrac{1}{x}$.

> [!warning] No confundir $f^{(n)}(x_0)$ con $f^{(n)}(x)$
> Para el polinomio de Taylor necesitás evaluar cada derivada en $x_0$, no dejarla en términos de $x$.

---

## Links relacionados

- [[Polinomio de Taylor de e^x en x0=0]]
- [[Resto de Lagrange]]
- [[Serie de Maclaurin]]
- [[Práctica 8]]
