---
tags: [taylor, maclaurin, series, práctica8, parcial]
estado: completo
tema: Series y Taylor
---

# Serie de Maclaurin

## ¿Qué es?

Es un caso particular del [[Polinomio de Taylor de e^x en x0=0]] centrado en $x_0 = 0$.

$$P_n(x) = \sum_{k=0}^{n} \frac{f^{(k)}(0)}{k!} \, x^k$$

---

## Series de Maclaurin más importantes (para memorizar)

### $e^x$

$$e^x = \sum_{k=0}^{n} \frac{x^k}{k!} = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \cdots$$

> Todas las derivadas son $e^x$, evaluadas en 0 dan 1.

---

### $\sin(x)$

$$\sin(x) = \sum_{k=0}^{n} \frac{(-1)^k}{(2k+1)!} x^{2k+1} = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \cdots$$

> Solo términos impares. Los signos alternan: $+, -, +, -\ldots$

---

### $\cos(x)$

$$\cos(x) = \sum_{k=0}^{n} \frac{(-1)^k}{(2k)!} x^{2k} = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \cdots$$

> Solo términos pares. Los signos alternan: $+, -, +, -\ldots$

---

### $\ln(1+x)$

$$\ln(1+x) = \sum_{k=1}^{n} \frac{(-1)^{k+1}}{k} x^k = x - \frac{x^2}{2} + \frac{x^3}{3} - \cdots \quad (|x| \leq 1,\ x \neq -1)$$

> Válida solo en $(-1, 1]$. Ojo con el dominio en parcial.

---

### $\frac{1}{1-x}$

$$\frac{1}{1-x} = \sum_{k=0}^{n} x^k = 1 + x + x^2 + x^3 + \cdots \quad (|x| < 1)$$

> Serie geométrica. Aparece mucho como base para derivar otras series.

---

## Tabla resumen

| Función | Primeros términos | Patrón de signos | Términos |
|---------|------------------|-----------------|---------|
| $e^x$ | $1 + x + \frac{x^2}{2} + \frac{x^3}{6}$ | todos $+$ | todos |
| $\sin(x)$ | $x - \frac{x^3}{6} + \frac{x^5}{120}$ | $+,-,+,-$ | impares |
| $\cos(x)$ | $1 - \frac{x^2}{2} + \frac{x^4}{24}$ | $+,-,+,-$ | pares |
| $\ln(1+x)$ | $x - \frac{x^2}{2} + \frac{x^3}{3}$ | $+,-,+,-$ | todos |

---

## Errores frecuentes

> [!warning] Confundir $\sin$ y $\cos$
> $\sin(x)$ empieza en $x$ (término impar), $\cos(x)$ empieza en $1$ (término par).

> [!warning] Dominio de $\ln(1+x)$
> La serie solo converge para $-1 < x \leq 1$. Si el ejercicio pide acotar el error en $x = 2$, no se puede usar esta serie directamente.

> [!warning] El signo alternado
> El factor $(-1)^k$ hace que los signos alternen. Verificá siempre que el primer término sea positivo.

---

## Links relacionados

- [[Resto de Lagrange]]
- [[Derivadas de orden n]]
- [[Polinomio de Taylor de e^x en x0=0]]
- [[Práctica 8]]
