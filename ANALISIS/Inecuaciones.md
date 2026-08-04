---
tags: [practica1, inecuaciones, desigualdades, parcial]
estado: completo
tema: Números Reales
catedra: Cabana – Análisis Matemático A (066) – UBA XXI
---

# Inecuaciones

## ¿Qué es una inecuación?

Una desigualdad algebraica con incógnita. La solución es un conjunto de valores (intervalo), no un único número.

---

## Regla de oro

| Operación | ¿Cambia el signo? |
|-----------|-------------------|
| Sumar o restar cualquier número | **NO** |
| Multiplicar/dividir por $c > 0$ | **NO** |
| Multiplicar/dividir por $c < 0$ | **SÍ** ← error más común |

---

## Tipos y método

### Inecuaciones lineales

Despejar $x$ como en una ecuación, cuidando el signo al multiplicar por negativos.

### Inecuaciones cuadráticas

1. Pasar todo a un lado: $ax^2 + bx + c \geq 0$ (o $\leq 0$)
2. Encontrar raíces con la fórmula cuadrática
3. Hacer tabla de signos por intervalos
4. Elegir los intervalos que satisfacen la inecuación

### Inecuaciones con cociente

1. Pasar todo a un lado con denominador común
2. Analizar cuándo el cociente es positivo/negativo
3. Tabla de signos: identificar raíces del numerador y del denominador (excluir las del denominador)

---

## Ejercicios clave — Ej. 1.4

### a. $-2x > 4$

$$x < -2 \quad \Rightarrow \quad S = (-\infty, -2)$$

(Se divide por $-2$ → se invierte el signo)

---

### b. $5x - 3 \leq 7 - 3x$

$$8x \leq 10 \Rightarrow x \leq \frac{5}{4} \quad \Rightarrow \quad S = \left(-\infty, \frac{5}{4}\right]$$

---

### c. $2x - \dfrac{1}{2} \geq 7x + \dfrac{7}{6}$

$$2x - 7x \geq \frac{7}{6} + \frac{1}{2} \Rightarrow -5x \geq \frac{10}{6} = \frac{5}{3}$$

$$x \leq -\frac{1}{3} \quad \Rightarrow \quad S = \left(-\infty, -\frac{1}{3}\right]$$

---

### d. $\dfrac{4x-8}{5} < \dfrac{x-6}{3}$

$$3(4x-8) < 5(x-6) \Rightarrow 12x - 24 < 5x - 30 \Rightarrow 7x < -6$$

$$x < -\frac{6}{7} \quad \Rightarrow \quad S = \left(-\infty, -\frac{6}{7}\right)$$

---

### e. $1 - x^2 \leq -3$

$$x^2 \geq 4 \Rightarrow |x| \geq 2 \quad \Rightarrow \quad S = (-\infty, -2] \cup [2, +\infty)$$

---

### f. $x^2 - x - 2 \geq 0$

Raíces: $x = 2$ y $x = -1$

Tabla de signos de $(x-2)(x+1)$:

| Intervalo | $(x+1)$ | $(x-2)$ | Producto |
|-----------|---------|---------|---------|
| $x < -1$ | $-$ | $-$ | $+$ ✓ |
| $-1 < x < 2$ | $+$ | $-$ | $-$ |
| $x > 2$ | $+$ | $+$ | $+$ ✓ |

$$S = (-\infty, -1] \cup [2, +\infty)$$

---

## Inecuación doble — Ej. 1.3 tipo c

Resolver $-3 \leq 2x + 1 \leq 7$:

Se resuelven las dos inecuaciones simultáneamente:

$$-3 \leq 2x + 1 \Rightarrow x \geq -2$$

$$2x + 1 \leq 7 \Rightarrow x \leq 3$$

$$S = [-2, 3]$$

---

## Errores frecuentes

> [!warning] Invertir el signo al dividir por negativo
> $-2x > 4 \Rightarrow x < -2$ (NO $x > -2$).

> [!warning] Inecuación cuadrática: no dividir por $x$
> Si la inecuación es $x^2 > 3x$, NO dividir ambos lados por $x$ (porque $x$ puede ser negativo). Siempre pasar todo a un lado: $x^2 - 3x > 0$.

> [!warning] Cociente con variable en denominador
> Nunca multiplicar en cruz directamente. Analizar siempre por tabla de signos.

---

## Links relacionados

- [[Intervalos]]
- [[Valor Absoluto]]
- [[Conjuntos Numericos]]
