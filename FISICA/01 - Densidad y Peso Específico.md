---
tags: [fisica, cbc, hidrostatica]
---

# 01 - Densidad y Peso Específico

⬅️ Volver al [[00 - Hidrostática (Índice)]]

## 🧃 La idea, explicada fácil

Imaginate que tenés un balde lleno de agua y otro balde igual lleno de plomo. **Pesan distinto**, aunque ocupan el mismo espacio (mismo volumen). Eso es justamente lo que mide la densidad: **cuánta masa hay "apretada" en un volumen dado**.

La densidad **no depende de cuánto material tengas**. Un balde de agua y una pileta de agua tienen la *misma densidad*, aunque la pileta pese muchísimo más. Por eso decimos que la densidad es una magnitud **intensiva** (no se "suma" al juntar más materia), a diferencia de la masa, que es **extensiva** (si juntás dos baldes de agua, la masa se duplica).

> [!tip] Truco para no confundir
> Pensá en la densidad como una "receta de cocina": no importa si hacés el doble de torta, la receta (proporción de ingredientes) es la misma. La densidad es la "receta" de cuánta masa por cada metro cúbico tiene un material.

## 📐 Fórmulas

**Densidad** ($\delta$, delta):

$$\delta = \frac{m}{V}$$

**Peso específico** ($\rho$, rho — es la misma idea pero con peso en vez de masa):

$$\rho = \frac{P}{V} = \delta \cdot g$$

donde $g$ es la aceleración de la gravedad.

> [!info] ¿Por qué esas letras tan raras?
> $\delta$ (delta) se parece a nuestra "d" de densidad. $\rho$ (rho) se parece a la "p" de peso, aunque en realidad corresponde a nuestra "r".

## 🔑 Cosas para tener claras

- Si el cuerpo es **homogéneo**, la densidad es igual en todas sus partes.
- Si es **heterogéneo**, la densidad varía punto a punto, y se puede hablar de una densidad **media** (masa total / volumen total).
- La densidad de los **líquidos** varía muy poco con la presión y la temperatura (por eso decimos que son "incompresibles").
- La densidad de los **gases** sí es muy sensible a la presión y la temperatura.

## 📏 Unidades

| Magnitud | Unidades posibles | Unidad SI |
|---|---|---|
| Densidad | kg/lt, kg/dm³, g/mm³, lb/pie³ | kg/m³ |
| Peso específico | kgf/lt, gf/mm³ | N/m³ |

**Dato útil:** la densidad del agua es **1 kg/lt** (o 1000 kg/m³, o 1 g/cm³ — todas formas de decir lo mismo).

## 📊 Tabla de pesos específicos (de la guía)

| Material | Peso específico (N/m³) |
|---|---|
| Agua (4°C, 1 atm) | 9.999,70 |
| Agua de mar (15°C, 1 atm) | 10.250,00 |
| Alcohol | 8.000,00 |
| Aceite de oliva | 9.200,00 |
| Aire frío (0°C, 1 atm) | 12,90 |
| Hierro | 78.000,00 |
| Madera dura (quebracho) | 13.000,00 |
| Plomo | 114.000,00 |
| Papel | 12.000,00 |
| Nafta | 7.500,00 |
| Aluminio | 27.000,00 |

## 🧮 Ejercicio resuelto (de ejemplo, para entender la lógica)

No hay ejercicios puramente de densidad en la práctica, pero la idea de densidad aparece constantemente en los ejercicios de [[07 - Principio de Arquímedes y Flotación]]. Por ejemplo, en el **Ejercicio 15**:

> ¿Cuál es la masa de un cuerpo que flota en equilibrio sobre un líquido de densidad 0,8 g/cm³, desalojando 20 cm³ de líquido?

Acá la clave es que, si el cuerpo **flota en equilibrio**, su peso es igual al empuje (peso del líquido desalojado). Por lo tanto:

$$m_{cuerpo} \cdot g = \delta_{liquido} \cdot g \cdot V_{desalojado}$$
$$m_{cuerpo} = \delta_{liquido} \cdot V_{desalojado} = 0,8 \, \frac{g}{cm^3} \cdot 20 \, cm^3 = 16 \, g$$

> [!check] Respuesta de la guía
> $\delta_{cuerpo} = 1500 \, kg/m^3$ — *(este dato corresponde a otro ejercicio de la guía, fijate de no confundirlos; la lógica de despejar densidad/masa es la misma)*

## ➡️ Seguís con

[[02 - Fuerza y Presión]]
