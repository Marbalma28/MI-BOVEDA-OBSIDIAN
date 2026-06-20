---
tags: [fisica, cbc, hidrostatica]
---

# 04 - Unidades de Presión

⬅️ Volver al [[00 - Hidrostática (Índice)]]

## 🧃 La idea, explicada fácil

La presión es **la magnitud física con más variedad de unidades** que vas a encontrar. Esto es un dolor de cabeza al principio, pero la buena noticia es que todas se pueden convertir entre sí con factores fijos. Aquí va la "caja de herramientas" de conversión.

## 📐 La unidad del Sistema Internacional: el Pascal

$$1 \, Pa = 1 \, \frac{N}{m^2}$$

Es una unidad **chiquita**: 1 Pa es 1 newton repartido en 1 m² (un área grande). Por eso se usan sus múltiplos:

- $1 \, hPa$ (hectopascal) $= 100 \, Pa$
- $1 \, kPa$ (kilopascal) $= 1000 \, Pa$

## 🌍 La atmósfera (atm)

Como la presión atmosférica es algo tan cotidiano, se usa como referencia:

$$1 \, atm = 101.325 \, Pa \approx 101.300 \, Pa$$

> [!info] Por qué "casi 1" en kgf/cm²
> Una curiosidad útil: $p_{atm} \approx 1 \, kgf/cm^2$. Esta es una unidad práctica porque da un número fácil de recordar.

## 🩺 mmHg, cmHg y torr (unidades de la medicina)

Viene de los **barómetros de mercurio** (ver [[06 - Presión Atmosférica - Presión Absoluta y Manométrica|nota de presión atmosférica]]). La altura de una columna de líquido se puede usar para medir presión.

- $1 \, mmHg = 1 \, torr$ (en honor a Torricelli)
- $1 \, atm = 760 \, mmHg = 76 \, cmHg$
- $10 \, mH_2O \approx 76 \, cmHg$ (10 metros de agua generan la misma presión que toda la atmósfera)

> [!example] Presión sanguínea
> Cuando el médico dice "120/80" (o "doce-ocho" en cmHg), se refiere a la presión **máxima** (sistólica) y **mínima** (diastólica) de la sangre, medida en mmHg.

## 🚗 El psi (unidad anglosajona, neumáticos)

$$1 \, psi = 1 \, \frac{lbf}{plg^2}$$

(psi viene de *pounds per square inch* = libras por pulgada cuadrada)

$$1 \, psi \approx 0,07 \, kgf/cm^2 \approx 7000 \, Pa$$

## 🗂️ Tabla resumen de conversiones

| | Pa | atm | mmHg (torr) | psi | kgf/cm² |
|---|---|---|---|---|---|
| **1 Pa** | 1 | $9{,}87\times10^{-6}$ | $7{,}5\times10^{-3}$ | $145\times10^{-6}$ | $1{,}02\times10^{-5}$ |
| **1 atm** | 101.325 | 1 | 760 | 14,696 | 1,0332 |
| **1 mmHg** | 133,32 | $1{,}3\times10^{-3}$ | 1 | $19,3\times10^{-3}$ | $1{,}36\times10^{-3}$ |
| **1 psi** | 6894 | $68\times10^{-3}$ | 51,7 | 1 | $70,3\times10^{-3}$ |

> [!tip] No memorices la tabla entera
> Lo importante para el final es que sepas: $1 \, atm = 101.300 \, Pa = 760 \, mmHg$. Con eso podés armar una regla de tres para cualquier conversión que te pidan.

## 🧮 Ejercicios para practicar este tema

### Ejercicio 4
> Un recipiente de vidrio contiene mercurio hasta una altura de 10 cm. Expresar en atmósferas la presión manométrica (debida a la columna de mercurio) en el fondo del recipiente.

**Cómo pensarlo:** primero calculá la presión en Pa con el [[05 - Principio Fundamental de la Hidrostática (PFH)|PFH]] usando $\delta_{Hg} = 13.600 \, kg/m^3$, y después convertí a atm dividiendo por 101.300.

$$p = \delta_{Hg} \cdot g \cdot h = 13.600 \cdot 10 \cdot 0,10 = 13.600 \, Pa$$
$$p \, (en \, atm) = \frac{13.600}{101.300} \approx 0,134 \, atm$$

> [!check] Respuesta
> $p(10 \, cm) = 0,134 \, atm$

### Ejercicio relacionado del cuerpo teórico: presión de un neumático
> ¿Cuál es la presión del aire, en atmósferas, de un neumático inflado a 32 lb/plg²?

$$32 \, psi \times 0,07 \, \frac{atm}{psi} = 2,2 \, atm \, (\text{manométrica})$$

Y la presión **absoluta** (la real, total) sería $2,2 + 1 = 3,2 \, atm$, porque el manómetro del surtidor mide solo el "extra" por encima de la atmósfera. *(Esta distinción se explica en profundidad en* [[06 - Presión Atmosférica - Presión Absoluta y Manométrica]] *)*.

## ➡️ Seguís con

[[05 - Principio Fundamental de la Hidrostática (PFH)]]
