# Hoja de ruta para el final: lun 14/12/2026 → dom 28/02/2027

11 semanas. Mismo método que `tutor/README.md` (**30 % leer, 70 % producir**), con una
diferencia: ahora la lectura sale de **los capítulos de ESL** (`libros/`) y la evaluación,
de **los 4 exámenes** de `parciales/Parciales y recuperatorios.pdf` (1P, 1R, 2P, 2R).

**Supuestos (corregilos acá si no valen):** ~2 h por día, 5 días de estudio + 1 de repaso
+ 1 libre (≈ 12 h/semana). Las semanas de Navidad y Año Nuevo tienen media carga. El final
cae en la última semana de febrero: **cuando sepas la fecha, anotala acá: `____/02/2027`**.

---

## 1. Qué se evalúa y cuánto pesa

Los 4 exámenes suman 40 puntos. Repartidos por bloque de estudio:

| Bloque | Tema | ESL | Ejercicios de examen | Puntos | Peso |
|---|---|---|---|---|---|
| **B1** | Teoría de la decisión | cap. 1–2 | 1P-2 · 1R-2 | 2,75 | 7 % |
| **B2** | SVD, OLS, predictores ortogonales/estandarizados | 3.1–3.2 | 1P-1, 1P-5, 1P-6 · 1R-1, 1R-3 | 8 | 20 % |
| **B3** | Ridge, Lasso, coordinate descent | 3.3–3.5, 3.8.6 | 1P-3, 1P-4 · 1R-4, 1R-5 | 5,25 | 13 % |
| **B4** | LDA, logística, Newton/IRLS | cap. 4 | 2P-3, 2P-6, 2P-7 · 2R-3, 2R-5 | 8,5 | 21 % |
| **B5** | Sesgo-varianza, df, CV | cap. 7 | 2P-4 · 2R-2, 2R-6 | 5 | 13 % |
| **B6** | No supervisado: EM y PCA | 6.8 (+ clase 8, apunte PCA) | 2P-5 · 2R-4 | 3 | 8 % |
| **P** | Papers | — | 1P-7 · 1R-6, 1R-7 · 2P-1, 2P-2 · 2R-1 | 7,5 | 19 % |
| **X** | Extensiones sin examen | cap. 5, 6, 11 | ninguno | 0 | — |

Tres conclusiones que ordenan el plan:

1. **B2 + B4 son el 41 %.** Son los bloques que se trabajan con más tiempo.
2. **Los papers valen casi un 20 % y no están en el repo.** Hace falta conseguir Breiman (2001),
   Donoho (2017, *50 years of Data Science*), Efron (2020), Saeb et al. (2017), Simmons et al. (2011)
   y Ball et al. (double dipping) y guardarlos en `libros/papers/`. **Tarea de la semana 1.**
3. **Los cap. 5, 6 y 11 no aparecen en ningún examen.** Van al bloque X, en las semanas 9–10.
   Si la cátedra confirma que no entran al final, esas horas se pasan a simulacros.

## 2. Material de cada bloque

| Bloque | Leer en ESL (🔎 a fondo · 👀 de pasada · ✂️ saltear) | Diccionario (no se estudia de punta a punta) | Práctica |
|---|---|---|---|
| B1 | 🔎 2.1–2.4, 2.9 · 👀 cap. 1, 2.5–2.8 | clase 1 | Guía A bloque 2 |
| B2 | 🔎 3.2, 3.2.3 · 👀 3.1, 3.2.1–3.2.2 · ✂️ 3.2.4 | clases 2–3, `apuntes/descomposicion-matrices-svd.md` | Guía A bloques 1 y 3 |
| B3 | 🔎 3.4.1–3.4.3, 3.8.6 · 👀 3.3, 3.4.4, 3.5.1 · ✂️ 3.5.2–3.8.5, 3.9 | clases 4–5 | Guía A bloque 4 |
| B4 | 🔎 4.3, 4.3.2, 4.4.1, 4.4.5 · 👀 4.1–4.2, 4.3.1, 4.3.3, 4.4.2–4.4.4, 4.5 | clase 6, `apuntes/Capitulo 4/` | Guía B bloques 1–3, Guía C 2, 3, 5, 9 |
| B5 | 🔎 7.1–7.3, 7.6, 7.10 (con 7.10.2) · 👀 7.4–7.5, 7.7, 7.11–7.12 · ✂️ 7.8–7.9 | clase 7 | Guía B bloque 4, Guía C 4, 8 |
| B6 | 🔎 6.8 · 👀 3.5.1 (PCR, puente con PCA) | clase 8, `apuntes/cap14_5_pca_componentes_principales.ipynb`, `exams/presentacion_pca/` | Guía C 1, 10 |
| P | los papers | resúmenes propios en `tutor/fichas/papers_*.md` | Guía A bloque 5, Guía B 22–23, Guía C 6–7 |
| X | 👀 5.1–5.2, 🔎 5.4–5.4.1 (df de un suavizador, puente con 7.6) · 👀 6.1–6.2, 🔎 6.6 (Naive Bayes) · 👀 11.3–11.5 | — | `/tutor practica` |

## 3. La semana tipo

| Día | Qué | Tiempo |
|---|---|---|
| Lun | Leer la 1.ª mitad del bloque en ESL (solo 🔎). Cerrar el libro y escribir la ficha (`tutor/fichas/<bloque>.md`). `/tutor ficha` | 2 h |
| Mar | 🧮 Derivaciones en frío del bloque, en hoja en blanco. `/tutor corregir` | 2 h |
| Mié | 2.ª mitad del bloque: leer, completar la ficha, 🧮 | 2 h |
| Jue | **Ejercicios de examen del bloque**, cronometrados (≈ 10 min por punto), sin apuntes. `/tutor corregir` | 2 h |
| Vie | `/tutor practica <tema>`: ejercicio con giro. Lo que falló entra al diario | 1,5 h |
| Sáb | `/tutor diario`: 2–3 entradas de **otros** bloques (repaso espaciado) + 30 min de papers | 1,5 h |
| Dom | Libre | — |

**Para trabarse:** `tutor/movidas.md` → `/tutor duda` → notebook (una línea y la cerrás).

## 4. El calendario

| Sem. | Fechas | Bloque | Qué hay que poder hacer al final de la semana | Hecho |
|---|---|---|---|---|
| 1 | 14–20 dic | **Diagnóstico + B1** | Triage de los 27 ejercicios (ver §5). Papers descargados. Derivar en frío que la pérdida cuadrática da E[Y∣x] y la absoluta, la mediana. 1P-2 y 1R-2 cronometrados | ☐ |
| 2 | 21–27 dic | **B2** (media carga) | OLS: ecuación normal, matriz sombrero, la SVD y sus productos (UᵀU vs UUᵀ). 1P-1 y 1R-1 | ☐ |
| 3 | 28 dic–3 ene | **B2 + B3a** (media carga) | Predictores ortogonales y estandarizados (1P-5, 1P-6, 1R-3). Ridge por la SVD: factor d²/(d²+λ) | ☐ |
| 4 | 4–10 ene | **B3b + ✅ Checkpoint 1** | Lasso: soft-thresholding, coordinate descent, datos aumentados (1P-3, 1P-4, 1R-4, 1R-5). **Sáb: 1P entero (2 h) · Dom: 1R entero (2 h)** | ☐ |
| 5 | 11–17 ene | **B4a** | Bayes ⇒ LDA: δₖ con todos sus términos, frontera, Σ diagonal, caso 1D (2P-7, 2R-3). Regresión sobre indicadoras y masking | ☐ |
| 6 | 18–24 ene | **B4b** | Logística: ℓ, gradiente Xᵀ(y−p), hessiano −XᵀWX, paso de Newton contra GD, separabilidad, LDA vs logística (2P-3, 2P-6, 2R-5) | ☐ |
| 7 | 25–31 ene | **B5 + papers de evaluación** | EPE = σ² + sesgo² + var (diciendo por qué muere cada cruzado), ECM de estimadores encogidos (2P-4, 2R-2), df = tr(S), curvas (2R-6). CV bien y mal hecha; Saeb, Ball, Simmons (2P-1, 2P-2, 2R-1) | ☐ |
| 8 | 1–7 feb | **B6 + ✅ Checkpoint 2** | EM: Δ vs γ, paso E por Bayes, paso M ponderado, K componentes (2P-5, 2R-4). PCA: Lagrange ⇒ autovector ≡ SVD. **Sáb: 2P entero · Dom: 2R entero** | ☐ |
| 9 | 8–14 feb | **X (cap. 5–6) + Breiman/Donoho/Efron** | df de un suavizador como tr(S) (enlaza con B5); Naive Bayes; mezclas para clasificar (enlaza con B6). Papers: 1P-7, 1R-6, 1R-7 | ☐ |
| 10 | 15–21 feb | **X (cap. 11) + simulacros** | Redes: estructura y backprop como regla de la cadena. **Simulacro A (mié) y B (sáb)**: exámenes nuevos que mezclan los bloques, `/tutor practica simulacro_final` | ☐ |
| 11 | 22–28 feb | **Afinado y final** | Solo repaso en frío del diario y las 🧮 de la §6. Un simulacro corto (≤ 90 min) 3 días antes del final. **Nada nuevo los últimos 2 días** | ☐ |

**Si te atrasás**, se recorta en este orden: X (cap. 11) → X (cap. 5–6) → el 👀 de cada bloque.
**Nunca** se recortan los checkpoints, los simulacros ni el sábado de diario.

## 5. Diagnóstico (semana 1, lunes, ≈ 90 min)

No es un examen. Para **cada uno de los 27 ejercicios** del PDF, 3 minutos como máximo:
leé el enunciado y anotá en la tabla, **sin resolverlo**:

- 🟢 sé la movida y el primer paso · 🟡 reconozco el tema pero no arranco · 🔴 ni idea.

| Examen | Ej. 1 | Ej. 2 | Ej. 3 | Ej. 4 | Ej. 5 | Ej. 6 | Ej. 7 |
|---|---|---|---|---|---|---|---|
| 1P | | | | | | | |
| 1R | | | | | | | |
| 2P | | | | | | | — |
| 2R | | | | | | | — |

Pasámelo con `/tutor` y reacomodamos las semanas: un bloque todo 🟢 se comprime y uno con
mucho 🔴 se queda con el tiempo que liberó.

## 6. Derivaciones en frío del final (lo que tiene que salir sin mirar)

| # | Derivación | Bloque | Movidas |
|---|---|---|---|
| 1 | Pérdida cuadrática ⇒ E[Y∣x]; absoluta ⇒ mediana; 0-1 ⇒ clasificador de Bayes | B1 | M3, M2, M7 |
| 2 | Ecuación normal y matriz sombrero; productos de la SVD (cuáles dan I y cuáles no) | B2 | M1, M5 |
| 3 | OLS con predictores ortogonales/estandarizados (XᵀX = N·I) y con 2 correlacionados (1/(1−ρ²)) | B2 | M6, M1 |
| 4 | Ridge: solución, hessiano, número de condición, encogimiento por la SVD, datos aumentados | B3 | M1, M5 |
| 5 | Lasso ortonormal = soft-thresholding; coordinate descent con predictores repetidos | B3 | M7, M6 |
| 6 | Frontera de LDA (vectorial y 1D con umbral x*) | B4 | M3, M5 |
| 7 | Logística: ℓ, gradiente, hessiano, Newton = IRLS; comparación con GD | B4 | M10, M1, M9 |
| 8 | EPE(x₀) = σ² + sesgo² + var; ECM de un estimador encogido y su λ* (u α*) | B5 | M2, M4 |
| 9 | df(λ) de Ridge = Σ d²/(d²+λ) | B5 | M4, M5 |
| 10 | EM: paso E por Bayes, paso M ponderado, πₖ = Nₖ/N | B6 | M10, M1, M8 |
| 11 | PCA: Lagrange ⇒ autovector de XᵀX ≡ columnas de V | B6 | M8, M5 |

Criterio de **dominado**: el de `tutor/README.md` (en frío, otra vez ≥ 3 días después, y una variante).

## 7. Cómo sé que voy bien: tablero

**Checkpoints y simulacros.** Cronometrados, a mano, sin apuntes, corregidos con `/tutor corregir`.
Meta: **≥ 6/10 en cada uno** y ningún ejercicio en blanco.

| Prueba | Fecha | Nota | Bloques flojos | Qué hago con eso |
|---|---|---|---|---|
| 1P (checkpoint 1) | sáb 9/1 | | | |
| 1R (checkpoint 1) | dom 10/1 | | | |
| 2P (checkpoint 2) | sáb 6/2 | | | |
| 2R (checkpoint 2) | dom 7/2 | | | |
| Simulacro A | mié 17/2 | | | |
| Simulacro B | sáb 20/2 | | | |
| Simulacro corto | 3 días antes del final | | | |

**Derivaciones de la §6:** ☐1 ☐2 ☐3 ☐4 ☐5 ☐6 ☐7 ☐8 ☐9 ☐10 ☐11 (tildar cuando están en `dominado`).

**Diario:** cuántas entradas en `pendiente` quedan cada domingo. Meta: ninguna al llegar a la semana 11.

| Dom | 20/12 | 27/12 | 3/1 | 10/1 | 17/1 | 24/1 | 31/1 | 7/2 | 14/2 | 21/2 |
|---|---|---|---|---|---|---|---|---|---|---|
| Pendientes | | | | | | | | | | |

## 8. Qué entradas del diario se cierran en cada bloque

Ya hay 21 entradas en `pendiente` en `tutor/diario_errores.md`. Cada una se reintenta en frío
la semana de su bloque:

- **B1:** 1P Ej. 2 (pérdida absoluta) · Guía A 4 a (punto a punto)
- **B2:** 1P Ej. 5 (OLS estandarizado) · 1P Ej. 6 (ortogonales)
- **B3:** 1P Ej. 3 b (datos aumentados) · 1P Ej. 4 (coordinate descent)
- **B4:** ESL 4.2 (posterior y masking) · Clase 6 §5 (Σ = UDUᵀ) · Clase 6 §6 y 2P Ej. 3 (Newton) · 2P Ej. 6 (V/F) · 2P Ej. 7 (LDA a mano)
- **B5:** Clase 7 §3 · Guía B 19 a (cruzados) · 2P Ej. 4 (ECM de Ridge)
- **B6:** 2P Ej. 5 (EM) · las 4 de PCA
- **P:** 2P Ej. 1 y 2 (double dipping, Saeb)
