---
tags: [taylor, resto, lagrange, error, práctica8, parcial]
estado: completo
tema: Series y Taylor
---

# Resto de Lagrange

## ¿Qué es?

Cuando aproximamos una función $f(x)$ con un polinomio de Taylor $P_n(x)$, cometemos un error. El **resto de Lagrange** $R_n(x)$ es ese error, y nos da una forma de acotarlo.

$$f(x) = P_n(x) + R_n(x)$$

---

## Fórmula

$$R_n(x) = \frac{f^{(n+1)}(c)}{(n+1)!}(x - x_0)^{n+1}$$

donde $c$ es algún punto (desconocido) entre $x_0$ y $x$.

Como no sabemos exactamente quién es $c$, lo que hacemos es **acotar**:

$$|R_n(x)| \leq \frac{M \cdot |x - x_0|^{n+1}}{(n+1)!}$$

donde:

$$M = \max_{c \,\in\, [x_0,\, x]} \left|f^{(n+1)}(c)\right|$$

---

## Cómo calcular $M$ en la práctica

| Función    | $f^{(n+1)}(x)$              | Cómo acotar $M$                                                           |
| ---------- | --------------------------- | ------------------------------------------------------------------------- |
| $e^x$      | $e^x$                       | $e^x$ es creciente → usar $e^{\max(x_0, x)}$, y si queda feo usar $e < 3$ |
| $\sin(x)$  | $\pm\sin(x)$ o $\pm\cos(x)$ | Siempre $\leq 1$, entonces $M = 1$                                        |
| $\cos(x)$  | $\pm\cos(x)$ o $\pm\sin(x)$ | Siempre $\leq 1$, entonces $M = 1$                                        |
| $\ln(1+x)$ | Depende del orden           | Evaluar en el extremo del intervalo más alejado de $x_0$                  |

---

## Paso a paso para acotar el error

### Paso 1 — Identificar $n$, $x_0$ y $x$

El polinomio es de orden $n$, centrado en $x_0$, y queremos acotar el error en $x$.

### Paso 2 — Calcular $f^{(n+1)}(x)$

Es la derivada de orden $n+1$ (una más que el grado del polinomio).

### Paso 3 — Encontrar $M$

Acotar $|f^{(n+1)}(c)|$ para $c$ en el intervalo entre $x_0$ y $x$.

> **Tip:** siempre conviene usar una cota generosa pero simple. Si $e^{0.1} < e < 3$, usamos $3$.

### Paso 4 — Aplicar la fórmula

$$|R_n(x)| \leq \frac{M \cdot |x - x_0|^{n+1}}{(n+1)!}$$

---

## Ejemplo concreto

> Acotar el error de $P_3(x)$ de $e^x$ en $x_0 = 0$ al aproximar $e^{0.1}$.

- $n = 3$, $x_0 = 0$, $x = 0.1$
- $f^{(4)}(x) = e^x$
- $M = \max_{c \in [0,\, 0.1]} e^c = e^{0.1} < e < 3$

$$|R_3(0.1)| \leq \frac{3 \cdot (0.1)^4}{4!} = \frac{3 \cdot 0{,}0001}{24} \approx 1{,}25 \times 10^{-5}$$

---

## Errores frecuentes

> [!warning] Derivada de orden $n$, no $n+1$
> El resto involucra la derivada de orden $n+1$. Si el polinomio es de grado 3, necesitás la derivada de orden 4.

> [!warning] $M$ en todo $\mathbb{R}$ en vez del intervalo
> $M$ se acota solo en el intervalo entre $x_0$ y $x$, no en todo el dominio.

> [!warning] Olvidar el valor absoluto
> La fórmula acota $|R_n(x)|$. Si $(x - x_0)$ es negativo, igual se usa $|x - x_0|^{n+1}$.

---

## Links relacionados

- [[Polinomio de Taylor de e^x en x0=0]]
- [[Serie de Maclaurin]]
- [[Práctica 8]]
- [[Derivadas de orden n]]
