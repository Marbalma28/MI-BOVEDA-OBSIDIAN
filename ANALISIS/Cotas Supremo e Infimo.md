---
tags: [practica1, cotas, supremo, infimo, maximo, minimo, parcial]
estado: completo
tema: Números Reales
catedra: Cabana – Análisis Matemático A (066) – UBA XXI
---

# Cotas, Supremo e Ínfimo

## Definiciones

| Concepto | Definición formal | En palabras |
|---------|-------------------|-------------|
| **Cota superior** | $c \geq a \quad \forall a \in A$ | número mayor o igual que todos los del conjunto |
| **Supremo** $\sup A$ | la **menor** cota superior | el borde derecho del conjunto |
| **Máximo** | supremo que **pertenece** a $A$ | el mayor elemento del conjunto |
| **Cota inferior** | $c \leq a \quad \forall a \in A$ | número menor o igual que todos los del conjunto |
| **Ínfimo** $\inf A$ | la **mayor** cota inferior | el borde izquierdo del conjunto |
| **Mínimo** | ínfimo que **pertenece** a $A$ | el menor elemento del conjunto |

---

## La diferencia clave: supremo vs máximo

| Conjunto | Supremo | ¿Tiene máximo? |
|---------|---------|----------------|
| $A = (-\infty, 5]$ | $\sup A = 5$ | **Sí**, $\max A = 5$ (porque $5 \in A$) |
| $B = (-\infty, 5)$ | $\sup B = 5$ | **No** (porque $5 \notin B$) |
| $C = [-4, 8)$ | $\sup C = 8$ | **No** (porque $8 \notin C$) |

> **Regla:** si el extremo está incluido (corchete $[$), hay máximo/mínimo.
> Si no está incluido (paréntesis $($ ), hay supremo/ínfimo pero no máximo/mínimo.

---

## Ejercicios clave — Ej. 1.8

| Conjunto | Acot. inf. | Acot. sup. | Ínfimo | Mínimo | Supremo | Máximo |
|---------|------------|------------|--------|--------|---------|--------|
| $(0, +\infty)$ | Sí | No | $0$ | No | — | — |
| $[0, 1]$ | Sí | Sí | $0$ | $0$ | $1$ | $1$ |
| $[0, 1)$ | Sí | Sí | $0$ | $0$ | $1$ | **No** |
| $\mathbb{N}$ | Sí | No | $1$ | $1$ | — | — |
| $\{4; 4.9; 4.99; 4.999; \ldots\}$ | Sí | Sí | $4$ | $4$ | $5$ | **No** |
| $\{x \in \mathbb{R} / \|x\| > 7\}$ | No | No | — | — | — | — |
| $\{x \in \mathbb{R} / x^2 - 3x + 2 < 0\}$ | Sí | Sí | $1$ | **No** | $2$ | **No** |
| $\{y \in \mathbb{R} / y = x^2 - 3x + 2,\ x \in \mathbb{R}\}$ | Sí | No | $-\frac{1}{4}$ | $-\frac{1}{4}$ | — | — |

---

## Ejercicio clave — Ej. 1.9

$$A = \left\{\frac{n}{n+1} : n \in \mathbb{N}\right\} = \left\{\frac{1}{2},\ \frac{2}{3},\ \frac{3}{4},\ \frac{4}{5},\ \ldots\right\}$$

**a. Mostrar que 1 es cota superior de $A$:**

Para todo $n \in \mathbb{N}$: $n < n+1 \Rightarrow \dfrac{n}{n+1} < 1$ ✓

**b. Exhibir $a \in A$ con $0.9 < a < 1$:**

Con $n = 10$: $a = \dfrac{10}{11} \approx 0.909$ ✓

**c. Exhibir $a \in A$ con $0.99 < a < 1$:**

Con $n = 100$: $a = \dfrac{100}{101} \approx 0.99$ ✓

**d. Para todo $b < 1$, existe $a \in A$ con $b < a < 1$:**

Se probó en b) y c): siempre hay elementos tan cerca de 1 como queramos.

**e. ¿Es 1 el supremo?** **Sí** — es la menor cota superior (todo lo menor que 1 deja de ser cota superior por el punto d).

**f. ¿Es 1 el máximo?** **No** — porque $1 \notin A$.
Si $\dfrac{n}{n+1} = 1 \Rightarrow n = n+1 \Rightarrow 0 = 1$, absurdo.

---

## Errores frecuentes

> [!warning] Supremo ≠ máximo
> El supremo siempre existe si el conjunto está acotado superiormente.
> El máximo existe solo si el supremo **pertenece** al conjunto.

> [!warning] Un conjunto puede no tener cota superior
> $\mathbb{N}$, $(0, +\infty)$: no tienen cota superior, por lo tanto no tienen supremo ni máximo.

> [!warning] Ínfimo puede no ser mínimo
> $(0, 1)$: $\inf = 0$, pero $0 \notin (0,1)$ → no tiene mínimo.

---

## Links relacionados

- [[Conjuntos Numericos]]
- [[Intervalos]]
- [[Funciones - Generalidades]]
