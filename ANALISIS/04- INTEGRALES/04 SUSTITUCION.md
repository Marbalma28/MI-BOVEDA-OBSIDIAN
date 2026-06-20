# Sustitución (Cambio de Variable)

#integrales #sustitución #métodos
up:: [[00 GUIA DE NOTAS]]
relacionado:: [[03 TABLA DE PRIMITIVAS]] | [[05 POR PARTES]]

---

Sale de la **regla de la cadena al revés**. Sirve cuando el integrando tiene una función compuesta y su derivada aparece multiplicando.

$$\int f(g(x))\cdot g'(x)\,dx = \int f(z)\,dz \qquad z = g(x)$$

---

## Pasos

1. Identificar la función "interior" $g(x)$ → llamarla $z$
2. Calcular $dz = g'(x)\,dx$
3. Reemplazar todo en la integral: $x$ y $dx$ desaparecen, queda solo en $z$
4. Integrar en $z$ (usar [[03_Tabla_de_Primitivas]])
5. Volver a sustituir $z = g(x)$ para escribir en $x$

> **Señal de que conviene sustituir:** ves $f(\text{algo})$ y el "algo" derivado aparece multiplicando.

---

## Ejemplos

### Ej 1 — clásico

$$\int e^{\text{sen}(x)}\cdot\cos(x)\,dx$$

$$z = \text{sen}(x) \quad\Rightarrow\quad dz = \cos(x)\,dx$$

$$= \int e^z\,dz = e^z + C = \boxed{e^{\text{sen}(x)} + C}$$

---

### Ej 2 — ajustar la constante

$$\int \text{sen}(x^3)\cdot x^2\,dx$$

$$z = x^3 \quad\Rightarrow\quad dz = 3x^2\,dx \quad\Rightarrow\quad x^2\,dx = \frac{dz}{3}$$

$$= \frac{1}{3}\int\text{sen}(z)\,dz = \frac{-\cos(z)}{3} + C = \boxed{\frac{-\cos(x^3)}{3} + C}$$

> Cuando la derivada aparece con un coeficiente distinto, compensás multiplicando y dividiendo por esa constante.

---

### Ej 3 — $x$ en el numerador (más difícil)

$$\int \frac{x}{2x+5}\,dx$$

$$z = 2x+5 \quad\Rightarrow\quad dz = 2\,dx \quad\Rightarrow\quad dx = \frac{dz}{2}$$

Despejás $x$: $z = 2x+5 \Rightarrow x = \dfrac{z-5}{2}$

$$= \frac{1}{2}\int \frac{\frac{z-5}{2}}{z}\,dz = \frac{1}{4}\int\frac{z-5}{z}\,dz = \frac{1}{4}\int\left(1 - \frac{5}{z}\right)dz$$

$$= \frac{1}{4}\left[z - 5\ln|z|\right] + C = \boxed{\frac{1}{4}\left[(2x+5) - 5\ln|2x+5|\right] + C}$$

---

### Ej 4 — tg(x)

$$\int \text{tg}(x)\,dx = \int\frac{\text{sen}(x)}{\cos(x)}\,dx$$

$$z = \cos(x) \quad\Rightarrow\quad dz = -\text{sen}(x)\,dx$$

$$= -\int\frac{1}{z}\,dz = -\ln|z| + C = \boxed{-\ln|\cos(x)| + C}$$

---

## Sustitución en integrales definidas

Cuando la integral tiene límites, tenés dos opciones:

**Opción A:** Cambiar los límites también.
$$x = a \Rightarrow z = g(a), \quad x = b \Rightarrow z = g(b)$$
$$\int_a^b f(g(x))\cdot g'(x)\,dx = \int_{g(a)}^{g(b)} f(z)\,dz$$

**Opción B:** Resolver la indefinida, sustituir $z = g(x)$ de vuelta, y recién entonces evaluar en los límites originales.

> ⚠️ Error frecuente: no cambiar los límites al usar la Opción A.

**Ejemplo definida:**
$$\int_0^1 x\,e^{x^2}\,dx \quad z = x^2,\; dz = 2x\,dx$$

Límites: $x=0 \Rightarrow z=0$; $x=1 \Rightarrow z=1$

$$= \frac{1}{2}\int_0^1 e^z\,dz = \frac{1}{2}\Big[e^z\Big]_0^1 = \frac{e-1}{2}$$
