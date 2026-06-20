# Errores Frecuentes en Integrales

#integrales #errores #parcial
up:: [[[00 GUIA DE NOTAS]]]]

---

## Signos al evaluar en negativos

$$(-2)^3 = -8 \quad \text{no} \quad 8$$
$$(-2)^2 = 4 \quad \text{(par → positivo)}$$

> Siempre calculá la potencia antes de multiplicar por el coeficiente.

---

## Regla de la potencia con $n = -1$

$$\int \frac{1}{x}\,dx \neq \frac{x^0}{0} \quad \leftarrow \text{no existe}$$
$$\int \frac{1}{x}\,dx = \ln|x| + C \quad \checkmark$$

---

## No cambiar los límites en sustitución definida

Si hacés sustitución $z = g(x)$ en una integral definida y operás en $z$, los límites también cambian:

$$x = a \Rightarrow z = g(a), \qquad x = b \Rightarrow z = g(b)$$

Si no los cambiás, tenés que volver a $x$ antes de evaluar.

---

## Elegir mal $u$ y $dv$ en por partes

Si la integral que aparece del lado derecho es **más difícil** que la original → invertí la elección.

Usar siempre la regla **LIATE** como guía:
$$\text{L} \succ \text{I} \succ \text{A} \succ \text{T} \succ \text{E}$$

---

## Asumir que toda función tiene primitiva elemental

$\displaystyle\int e^{-x^2}\,dx$ **no tiene** primitiva elemental — es la campana de Gauss.

Si aparece en un parcial, el ejercicio te va a pedir otra cosa (Taylor, TFC, etc.), no calcularla directamente.

---

## Olvidar el $+C$ en integrales indefinidas

Las integrales indefinidas siempre llevan $+ C$. En las definidas no hace falta porque desaparece al restar $F(b) - F(a)$.

---

## Desarrollar mal $(a+b)^2$

$$(2x+3)^2 = 4x^2 + 12x + 9 \quad \text{no} \quad 4x^2 + 9$$

Siempre desarrollar completamente antes de integrar término a término.
