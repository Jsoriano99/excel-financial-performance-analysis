# Fase 1: Framing the Problem (Plantear el problema)

> **Idea clave:** antes de abrir Excel, hay que saber **para quién** trabajamos, **qué pregunta** respondemos y **cómo vamos a medir** la respuesta. Si te saltas esta fase, puedes hacer un dashboard precioso que no sirve a nadie.

La Fase 1 tiene tres pasos, siempre en este orden:

1. **Stakeholder Discovery**: ¿quién va a usar el análisis?
2. **Sharp Question (CMT)**: ¿qué pregunta exacta respondemos?
3. **Translate to KPIs**: ¿con qué números lo medimos?

---

## Paso 1. Stakeholder Discovery (persona card)

Un *stakeholder* es la persona que necesita el análisis para tomar decisiones. Lo resumimos en una **persona card** (ficha de persona) con cuatro campos.

El documento del proyecto habla del "finance team" pero no da un nombre. **Supuesto:** el usuario principal es la directora o el director financiero.

| Campo | Contenido |
|-------|-----------|
| **Rol** | Head of Finance (dirección financiera) de la consultora |
| **Objetivos** | Ver el rendimiento de toda la empresa en un solo sitio. Saber qué países y qué servicios ganan dinero de verdad. Preparar el plan de 2024. |
| **Pain points** (problemas) | 1) Cada país tiene su propio modelo y nadie los suma. 2) No sabe qué parte del EBITDA se está comiendo el margen (¿COGS? ¿overheads?). 3) La previsión de 2024 para Marketing da miedo y no sabe por qué. |
| **Data fluency** (nivel con datos) | Media-alta: entiende muy bien las finanzas, pero no tiene tiempo de juntar hojas de Excel. Quiere filtros simples, no fórmulas. |

**¿Por qué importa?** Porque cada gráfico del dashboard final (Fase 6) tiene que responder a uno de esos *pain points*. Si un gráfico no ayuda a ningún problema de la persona, sobra.

---

## Paso 2. Sharp Question (método CMT)

Una pregunta "afilada" cumple **CMT**:

- **C**lear (clara): cualquiera la entiende.
- **M**easurable (medible): se responde con números.
- **T**ime-bound (con plazo): dice qué periodo miramos.

❌ Pregunta mala: *"¿Cómo va la empresa?"* (no es clara, no es medible, no tiene fechas).

✅ **Nuestra Sharp Question:**

> *¿Cómo se han repartido los ingresos y el margen EBITDA por país y línea de servicio (Accounting, AI, Marketing) en los últimos 10 años, y qué partidas de coste explican la caída prevista de Marketing entre 2023 y 2024?*

Comprobación CMT:

| Letra | ¿Cumple? | Por qué |
|-------|----------|---------|
| C | ✅ | Dice qué miramos (ingresos y margen EBITDA) y cómo lo cortamos (país, servicio). |
| M | ✅ | Ingresos, margen y costes son números. |
| T | ✅ | Últimos 10 años, con foco en 2023 vs 2024. |

---

## Paso 3. Translate to KPIs (métricas, dimensiones, filtros)

Aquí traducimos la pregunta a cosas que Excel puede calcular. Tres palabras que salen siempre en entrevistas:

- **Métrica (metric):** un número que se suma o se calcula. Ejemplo: ingresos.
- **Dimensión (dimension):** la forma de "cortar" ese número. Ejemplo: por país.
- **Filtro (filter):** lo que el usuario elige para ver solo una parte. Ejemplo: solo el año 2024.

### Las piezas de la cuenta de resultados (de arriba a abajo)

```
  Revenue (ingresos)
- COGS (coste de lo vendido: sueldos de consultores, etc.)
= Gross Profit (beneficio bruto)
- Overheads (gastos generales: oficinas, administración...)
= EBITDA (beneficio antes de intereses, impuestos y amortizaciones)
```

### KPIs del proyecto

Cada KPI va ligado a un *pain point* de la persona card:

| KPI | Cómo se calcula | Pain point que resuelve | Objetivo (target) |
|-----|-----------------|-------------------------|-------------------|
| Revenue (ingresos) | Suma de ingresos | 1) No hay visión total | Ver el total y su reparto por país y servicio |
| Gross Margin % (margen bruto) | Gross Profit ÷ Revenue | 2) ¿Dónde se va el margen? | Que no baje año contra año |
| EBITDA | Gross Profit − Overheads | 1) y 2) | Positivo en todos los servicios |
| EBITDA Margin % | EBITDA ÷ Revenue | 2) | Encontrar las combinaciones país-servicio con mejor margen para copiarlas |
| COGS % y Overheads % | Coste ÷ Revenue | 2) y 3) | Que los costes bajen si bajan los ingresos |
| Variación anual de ingresos (YoY %) | (Año − Año anterior) ÷ Año anterior | 3) Caída de Marketing | Recuperar hasta £100k de ingresos de Marketing en 2024 (cifra del documento del proyecto) |

- **Dimensiones:** País, Línea de servicio, Año.
- **Filtros (serán *slicers* en el dashboard):** País, Servicio, Año.

---

## 🟢 Excel en esta fase: tu primera hoja (el "diccionario de KPIs")

En la Fase 1 casi no se usa Excel, pero sí podemos crear una hoja que deja los KPIs por escrito. Así aprendes lo básico.

**Conceptos de base:**

- Una **celda** es cada cuadradito. Se nombra con letra de columna + número de fila: `B2` es columna B, fila 2.
- Una **columna** va de arriba a abajo (A, B, C...). Una **fila** va de izquierda a derecha (1, 2, 3...).
- Un **rango** es un grupo de celdas: `B2:B6` son las celdas de B2 a B6.

**Pasos:**

1. Abre Excel → **Libro en blanco**.
2. Haz clic en la celda `A1` y escribe `KPI`. Pulsa **Tab** para pasar a `B1` y escribe `Fórmula`. Sigue con `C1` = `Pain point` y `D1` = `Target`.
3. Desde la fila 2, copia la tabla de KPIs de arriba, un KPI por fila.
4. Pon la fila 1 en negrita: selecciona `A1:D1` (clic en A1, mantén pulsado y arrastra hasta D1) → pestaña **Inicio** → botón **N**.
5. Abajo a la izquierda, haz doble clic en la pestaña `Hoja1` y cámbiale el nombre a `KPI_Dictionary`.

**Tu primera fórmula (para practicar):** en una zona libre, por ejemplo `F2`, escribe `100000` (ingresos de ejemplo). En `G2`, escribe `25000` (EBITDA de ejemplo). En `H2` escribe:

```
=SI.ERROR(G2/F2;0)
```

- `=` le dice a Excel "esto es una fórmula".
- `G2/F2` divide EBITDA entre ingresos: es el **EBITDA Margin**.
- `SI.ERROR (IFERROR)` dice: "si da error (por ejemplo, ingresos = 0), muestra 0".
- El `;` separa las partes de la fórmula (en Excel en español se usa `;` y no `,`).

Pulsa **Enter**: verás `0,25`. Ahora selecciona `H2` → pestaña **Inicio** → botón **%**. Verás `25%`. 🎉

---

## ✅ Resultado de la Fase 1

| Pregunta | Respuesta |
|----------|-----------|
| ¿Para quién? | Head of Finance (supuesto) |
| ¿Qué problema? | No hay visión consolidada de ingresos y rentabilidad; Marketing cae en 2024 |
| ¿Qué KPIs? | Revenue, Gross Margin %, EBITDA, EBITDA Margin %, COGS % y Overheads %, YoY % |

---

## 🎤 Interview pitch (English)

> *"Before touching the data, I framed the problem. The stakeholder was the Head of Finance, whose main pain point was that each country had its own financial model, so there was no consolidated view. I turned that into a sharp, measurable and time-bound question: how revenue and EBITDA margin were split by country and service line over ten years, and which cost lines explained the forecast drop in Marketing from 2023 to 2024. Then I translated it into KPIs, such as revenue, gross margin, EBITDA margin and cost ratios, with country, service line and year as dimensions, and tied every KPI to one of the stakeholder's pain points."*
