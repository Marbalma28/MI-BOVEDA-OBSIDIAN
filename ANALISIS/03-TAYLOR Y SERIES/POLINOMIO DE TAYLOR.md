---
tags: [taylor, series, práctica8, parcial]
estado: completo
tema: Series y Taylor
función: e^x
centro: x₀ = 0
---

# Polinomio de Taylor de $e^x$ en $x_0 = 0$

## Enunciado típico de parcial

Hallar el polinomio de Taylor de orden 3 de $f(x) = e^x$ centrado en $x_0 = 0$. Luego acotar el error al aproximar $e^{0.1}$ usando dicho polinomio.

---

## Definición

$$P_n(x) = \sum_{k=0}^{n} \frac{f^{(k)}(x_0)}{k!}(x - x_0)^k$$

Para $x_0 = 0$ se llama **serie de Maclaurin**.

---

## Paso a paso

### Paso 1 — Tabla de derivadas

| $k$ | $f^{(k)}(x)$ | $f^{(k)}(0)$ |
|-----|-------------|-------------|
| 0   | $e^x$       | $1$         |
| 1   | $e^x$       | $1$         |
| 2   | $e^x$       | $1$         |
| 3   | $e^x$       | $1$         |

> **Clave:** todas las derivadas de $e^x$ son $e^x$. Patrón reconocible en parcial.

### Paso 2 — Armar el polinomio

$$P_3(x) = \frac{1}{0!} + \frac{1}{1!}x + \frac{1}{2!}x^2 + \frac{1}{3!}x^3$$

$$\boxed{P_3(x) = 1 + x + \frac{x^2}{2} + \frac{x^3}{6}}$$

### Paso 3 — Aproximar $e^{0.1}$

$$P_3(0.1) = 1 + 0.1 + \frac{(0.1)^2}{2} + \frac{(0.1)^3}{6}$$

$$= 1 + 0.1 + 0.005 + 0.000\overline{16} \approx 1.10516\ldots$$

### Paso 4 — Acotar el error (resto de Lagrange)

$$|R_n(x)| \leq \frac{M \cdot |x - x_0|^{n+1}}{(n+1)!}$$

donde $M = \max_{c \in [x_0,\, x]} |f^{(n+1)}(c)|$.

Para $n = 3$, $x_0 = 0$, $x = 0.1$:

$$f^{(4)}(x) = e^x \quad \Rightarrow \quad \max_{c \in [0,\, 0.1]} e^c = e^{0.1} < e < 3$$

$$|R_3(0.1)| \leq \frac{3 \cdot (0.1)^4}{4!} = \frac{3 \cdot 0{,}0001}{24} \approx 1{,}25 \times 10^{-5}$$

> El error es menor a $1.25 \times 10^{-5}$. La aproximación es muy buena.

---

## Errores frecuentes

> [!warning] Olvidar dividir por $k!$
> El coeficiente del término de orden $k$ es $\dfrac{f^{(k)}(x_0)}{k!}$, no solo $f^{(k)}(x_0)$.

> [!warning] Rango incorrecto para $M$
> $M$ debe ser el máximo de $|f^{(n+1)}|$ en el intervalo **entre $x_0$ y $x$**, no en todo $\mathbb{R}$.

> [!warning] Confundir orden del polinomio y del resto
> Si el polinomio es de orden $n = 3$, la derivada del resto es de orden $n+1 = 4$.

---

## Links relacionados

- [[Resto de Lagrange]]
- [[Serie de Maclaurin]]
- [[Práctica 8]]
- [[Derivadas de orden n]]

---

## Ejercicios similares para practicar

- $P_4(x)$ de $\sin(x)$ en $x_0 = 0$ → acotar error en $x = 0.2$
- $P_3(x)$ de $\ln(1+x)$ en $x_0 = 0$ → acotar error en $x = 0.5$
- $P_2(x)$ de $\cos(x)$ en $x_0 = \dfrac{\pi}{2}$
## Releer P. de Taylor típicos de parcial 
+ Ejercicio 3: inciso g
+ Ejercicio 8: dados los polinomios de f y g, hallar el de t=f·g y s=f/g. **¡Concepto clave! hay que multiplicar o dividir los polinomios intercalando al orden n pedido.**
+ Ejercicio 14: te dan f'' y el polinomio de orden 2, Tenes que encontrar a, luego construir el de orden 3. **practicar con ejercicio 13** 
+ 