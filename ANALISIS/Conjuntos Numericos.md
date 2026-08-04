---
tags: [practica1, numeros-reales, conjuntos, parcial]
estado: completo
tema: Números Reales
catedra: Cabana – Análisis Matemático A (066) – UBA XXI
---

# Conjuntos Numéricos

## Jerarquía

$$\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$$

## Definiciones

| Conjunto | Símbolo | Qué incluye |
|----------|---------|-------------|
| Naturales | $\mathbb{N}$ | $\{1, 2, 3, \ldots\}$ |
| Enteros | $\mathbb{Z}$ | $\{\ldots, -2, -1, 0, 1, 2, \ldots\}$ |
| Racionales | $\mathbb{Q}$ | Fracciones $\frac{a}{b}$ con $b \neq 0$ |
| Irracionales | $\mathbb{I}$ | Decimal infinito no periódico |
| Reales | $\mathbb{R}$ | $\mathbb{Q} \cup \mathbb{I}$ |

> **Clave:** $\mathbb{Q} \cap \mathbb{I} = \emptyset$ — ningún número puede ser racional e irracional al mismo tiempo.

---

## Racionales vs Irracionales

### ¿Cómo reconocerlos?

**Racional:** se puede escribir como $\dfrac{a}{b}$ con $a, b \in \mathbb{Z}$, $b \neq 0$.
Su expresión decimal es **exacta o periódica**.

**Irracional:** NO se puede escribir como fracción.
Su expresión decimal es **infinita y no periódica**.

### Ejemplos de la Práctica 1

| Número | Tipo |
|--------|------|
| $-4$ | Racional |
| $-\sqrt[3]{8} = -2$ | Racional |
| $-\dfrac{3}{2}$ | Racional |
| $\dfrac{2}{3}$ | Racional |
| $5$ | Racional |
| $\sqrt{3}$ | **Irracional** |
| $-\sqrt{3}$ | **Irracional** |
| $\sqrt{3} - 1$ | **Irracional** |
| $-\sqrt{3} - 1$ | **Irracional** |

---

## Orden en la recta — Ej. 1.1

$$-4 < -\sqrt{3}-1 < -\sqrt[3]{8} < -\sqrt{3} < -\tfrac{3}{2} < -1 < \tfrac{2}{3} < \sqrt{3}-1 < \sqrt{3} < 5$$

> **Tip:** para ordenar irracionales, usá aproximaciones decimales.
> $\sqrt{3} \approx 1.732$, $\sqrt{2} \approx 1.414$, $\pi \approx 3.14$, $e \approx 2.718$

---

## Irracionales — Ej. 1.7

$\sqrt{5}$ está entre 2 y 3. Sus primeras cifras: $2.2360679\ldots$

**¿Cómo demostrar que $\sqrt{5}$ es irracional?** (por el absurdo)

Suponemos $\sqrt{5} \in \mathbb{Q}$, es decir $\sqrt{5} = \dfrac{p}{q}$ con $p, q$ coprimos.

$$5 = \frac{p^2}{q^2} \Rightarrow 5q^2 = p^2$$

Entonces $p^2$ es divisible por 5, y como 5 es primo, también $p$ lo es.
Sea $p = 5k$: $\Rightarrow 5q^2 = 25k^2 \Rightarrow q^2 = 5k^2$

Entonces $q$ también es divisible por 5 → contradicción con que $p, q$ son coprimos.
Por lo tanto $\sqrt{5} \in \mathbb{I}$.

---

## Decimal periódico → fracción — Ej. 1.6

Hallar la fracción de $0.3344444\ldots = 0.33\overline{4}$

**Procedimiento:**

Sea $a = 0.33\overline{4}$

$$100a = 33.\overline{4} \qquad 1000a = 334.\overline{4}$$

$$1000a - 100a = 334.\overline{4} - 33.\overline{4} = 301$$

$$900a = 301 \Rightarrow a = \frac{301}{900}$$

---

## Errores frecuentes

> [!warning] $\sqrt[3]{8} = 2$, no es irracional
> La raíz cúbica de un cubo perfecto es entera. Solo son irracionales las raíces de números que no son potencias perfectas.

> [!warning] $-\sqrt{3} - 1$ es irracional
> Suma de racional e irracional = irracional.

---

## Links relacionados

- [[Intervalos]]
- [[Valor Absoluto]]
- [[Cotas Supremo e Infimo]]
