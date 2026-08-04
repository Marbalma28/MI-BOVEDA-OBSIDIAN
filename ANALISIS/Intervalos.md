---
tags: [practica1, intervalos, conjuntos, parcial]
estado: completo
tema: Números Reales
catedra: Cabana – Análisis Matemático A (066) – UBA XXI
---

# Intervalos

## Tipos de intervalos

| Notación | Condición | Extremos incluidos |
|----------|-----------|--------------------|
| $(a, b)$ | $a < x < b$ | ninguno |
| $[a, b]$ | $a \leq x \leq b$ | ambos |
| $[a, b)$ | $a \leq x < b$ | solo $a$ |
| $(a, b]$ | $a < x \leq b$ | solo $b$ |
| $(a, +\infty)$ | $x > a$ | — |
| $[a, +\infty)$ | $x \geq a$ | — |
| $(-\infty, a)$ | $x < a$ | — |
| $(-\infty, a]$ | $x \leq a$ | — |
| $\mathbb{R}$ | todo | $(-\infty, +\infty)$ |

> **Regla gráfica:** `[` = punto lleno ● (incluido); `(` = punto vacío ○ (no incluido)

---

## Operaciones — Ej. 1.2

### Intersección $\cap$
Los $x$ que pertenecen a **ambos** intervalos simultáneamente.

| Operación | Resultado |
|-----------|-----------|
| $[-1,3] \cap [0,6]$ | $[0, 3]$ |
| $(-\infty,2) \cap (-1,+\infty)$ | $(-1, 2)$ |

### Unión $\cup$
Los $x$ que pertenecen a **al menos uno** de los intervalos.

| Operación | Resultado |
|-----------|-----------|
| $[-1,3] \cup [0,6]$ | $[-1, 6]$ |
| $(-\infty,2) \cup (-1,+\infty)$ | $\mathbb{R}$ |

---

## Escribir conjuntos como intervalos — Ej. 1.3

| Conjunto | Intervalo |
|---------|-----------|
| $\{x \in \mathbb{R} / 2x - 1 < x + 3\}$ | $(-\infty, 4)$ |
| $\left\{x \in \mathbb{R} / -\dfrac{x}{3} < 2x + 1\right\}$ | $\left(-\dfrac{3}{7}, +\infty\right)$ |
| $\left\{x \in \mathbb{R} / \dfrac{6}{x-1} \geq 5\right\}$ | $\left(1, \dfrac{11}{5}\right]$ |
| $\{x \in \mathbb{R} / \|x\| < 2\}$ | $(-2, 2)$ |
| $\{x \in \mathbb{R} / \|x - 3\| < 2\}$ | $(1, 5)$ |
| $\{x \in \mathbb{R} / \|x\| > 5\}$ | $(-\infty,-5) \cup (5,+\infty)$ |
| $\{n \in \mathbb{N} / 8 \leq n < 10\}$ | $\{8, 9\}$ (conjunto finito) |

---

## Paso a paso: resolver $\dfrac{6}{x-1} \geq 5$

1. $\dfrac{6}{x-1} - 5 \geq 0 \Rightarrow \dfrac{6 - 5(x-1)}{x-1} \geq 0 \Rightarrow \dfrac{11 - 5x}{x-1} \geq 0$

2. Raíces: $x = \dfrac{11}{5}$ (numerador) y $x = 1$ (denominador, excluido)

3. Tabla de signos:

| Intervalo | $11 - 5x$ | $x - 1$ | Cociente |
|-----------|-----------|---------|---------|
| $x < 1$ | $+$ | $-$ | $-$ |
| $1 < x < \frac{11}{5}$ | $+$ | $+$ | $+$ ✓ |
| $x > \frac{11}{5}$ | $-$ | $+$ | $-$ |

4. Resultado: $\left(1, \dfrac{11}{5}\right]$ (incluimos $\dfrac{11}{5}$ porque el cociente vale 0 ahí)

---

## Errores frecuentes

> [!warning] La $\infty$ nunca va con corchete
> Siempre se escribe $(-\infty, a)$ o $(a, +\infty)$, nunca $[-\infty, a]$.

> [!warning] Intersección vs unión
> "Todos los reales que son mayores que 2 **y** menores que 5" → intersección → $(2, 5)$
> "Todos los reales que son mayores que 5 **o** menores que 2" → unión → $(-\infty, 2) \cup (5, +\infty)$

> [!warning] Al dividir en una inecuación por algo con variable
> Hay que analizar el signo de esa expresión y armar tabla de signos.

---

## Links relacionados

- [[Conjuntos Numericos]]
- [[Valor Absoluto]]
- [[Inecuaciones]]
