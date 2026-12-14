# Plan para el recuperatorio del 2P: Guía C (sáb 14/11 → vie 20/11)

Mismo método que las guías A y B: cada esquema te da **la movida y la estructura con huecos**,
no la resolución. Se completa en hoja en blanco y se contrasta **solo** con *Resultados*
de `exams/Guia_C_recuperatorio_2P.pdf`. Si te trabás, consultá en este orden:
`tutor/movidas.md` → `/tutor duda` → notebook (una línea y la cerrás).

## La cuenta: qué falta para regularizar

Regla: ≥ 4 en cada parcial y ≥ 10 sumando. Con 5 en el recup del 1P necesitás **5**; con 6, alcanza un **4**.
**Objetivo: 6**, para tener margen por si la corrección del 1P sale más baja de lo que esperás.

## Tu 2P, casillero por casillero

| 2P | Tema | Vale | Lo que pasó | Remedio | Costo |
|---|---|---|---|---|---|
| Ej. 5 | EM y responsabilidades | 1,5 | a–c en blanco; d) "costo computacional" | **C1** | bajo, es una receta |
| Ej. 7 | LDA a mano, Σ diagonal | 1 | cuatro cruces, todas de cuenta | **C2** | bajo |
| Ej. 6 | V/F LDA vs logística | 1,5 | 4/6: fallaste log-odds de LDA y outliers | **C3** | bajo, 8 frases |
| Ej. 4 | ECM de Ridge 1D | 2 | a) bien; b) signo y S; c–f no | **C4** | medio |
| Ej. 3 | Newton vs gradiente | 2 | a) y b) mal; c) incompleta | **C5** | bajo-medio |
| Ej. 1 | double dipping | 1 | 3/4; la permutación la leíste al revés | **C6** | bajo |
| Ej. 2 | Saeb | 1 | b) bien; a) marcaste los distractores | **C7** | bajo |

**Dónde están los puntos.** Con C1 + C2 + C3 ya tenés 4 puntos de costo bajo, más los ~1,5 que
ya hacías en papers y en el V/F. C4 y C5 suman otros 4 y son el colchón para llegar a 6.

**Qué se saltea:** todo lo que no es un casillero del 2P. No hay Parte II (el parcial es a mano),
ni QDA, ni masking, ni el ej. 8 de la clase 8 (K componentes multivariado).

---

## Sábado 14 (tarde, si podés; 40 min): EM, solo la idea

- Leé de `src/notebooks/explained/8_aprendizaje_no_supervisado.ipynb` **solo** §5 ("Si
  conociéramos las Δᵢ") y §6 ("El E-step"), "La idea en criollo" de cada una. Cerrala.
- **C1 a)** en hoja (M1, M10): en `ℓ₀`, los términos con `μ₂` son `Σ Δᵢ log φ₂(yᵢ) = −½ Σ Δᵢ (yᵢ − μ₂)² + cte`.
  Derivá: `Σ Δᵢ (____) = 0` ⇒ `μ̂₂ = ____ / ____`. Para `π`: `Σ Δᵢ / π − Σ(1−Δᵢ) / (____) = 0`.
- Nada más. Si no estudiás hoy, el domingo arrancás por acá.

## Domingo 15: el día fuerte (EM entero + LDA a mano)

### C1 b–h 🧮 (mañana, 50 min). Es el que más puntos devuelve
- **b)** Bayes, igual que en LDA: `γᵢ = (prior × verosimilitud de la comp. 2) / (suma de las dos)`.
  En el numerador va `____ · φ₂(yᵢ)`.
- **c)** Hacé el **cociente** `γ/(1−γ)`: se cancela `1/√(2π)` y queda `π/(1−π) · exp{ ____ }`.
  Abrí `y² − (y−2)²` (M1 de álgebra: el `y²` se va). Lineal en `y` ⇒ es un log-odds de LDA.
- **d)** `γᵢ = 1/(1 + e^{−(log-odds)})`. Con log-odds `−2`: `1/(1 + e²)`. Usá `e^{−2} ≈ 0,135`.
- **e)** Copiá las fórmulas de a) y reemplazá `Δᵢ → γᵢ`. Para `μ₁` los pesos son `____`.
  Armá una tablita con columnas `yᵢ | γᵢ | 1−γᵢ | γᵢyᵢ | (1−γᵢ)yᵢ`: es lo que evita errores.
- **f, g)** Punto medio ⇒ `φ₁(y) = φ₂(y)` ⇒ se cancelan ⇒ `γ = ____`.
- **h)** Dos líneas para memorizar: *"log de una suma: no se separa"* y *"la latente es la etiqueta Δ; γ es su estimación"*.
- **Rehacé al toque los números del 2P** (y = 0, 2, 4; μ = 0, 4) sin mirar: tiene que darte
  γ = (0; 0,5; 1), μ₁ = 2/3, μ₂ = 10/3, π = 0,5.

### C2 🧮 (tarde, 35 min). Una cuenta entera, sin saltear ningún término
- **a)** Σ diagonal ⇒ `Σ⁻¹ = diag(1/____, 1/____)` (M5: diagonal = invertir cada número).
  `δ₂` tiene **tres** términos más el prior: `xᵀΣ⁻¹μ₂`, `−½ μ₂ᵀΣ⁻¹μ₂` (**este es el que se te perdió**) y `log π₂`.
- **b)** `δ₁ = δ₂` y pasá todo a enteros.
- **c)** Calculá `δ₁ − δ₂` como número. **Chequeo:** reemplazá `x₀` en la recta de b): ¿da menos o más que `c`?
- **d)** Euclídea: `‖x₀ − μₖ‖²`. Mahalanobis: lo mismo pero dividiendo cada coordenada² por su varianza.
- **e)** **Chequeo de 5 s antes de escribir:** `log(número < 1) < 0`. El prior chico **resta**.
- **f)** Despejá `π₁` de `log((1−π₁)/π₁) = 0,875`.

## Lunes 16: V/F + ECM

### C3 (mañana, 20 min)
- Respondé las 8 sin mirar. Para cada F, escribí la línea.
- Tres frases que resuelven casi todo el bloque (ESL 4.4.5, `books/explained/cap4_metodos_lineales_clasificacion.ipynb`):
  1. *Misma forma, distinta estimación*: LDA, verosimilitud **conjunta**; logística, **condicional**.
  2. *LDA usa todos los puntos* ⇒ más eficiente si el modelo es cierto, menos robusta a outliers.
  3. *Separables*: la logística diverge, LDA no.

### C4 🧮 (noche, 40 min). Tu entrada del diario "Guía B 19 a"
- **a)** M1, y escribí la segunda derivada (`2S + 2λ > 0`). Esa línea suele valer puntos.
- **b)** `E[Σ xᵢyᵢ] = Σ xᵢ E[yᵢ] = Σ xᵢ (____) = ____ · S`. Los `xᵢ` son fijos: la `E` pasa de largo.
  **Restá `β`** con denominador común: el sesgo tiene `λ` arriba.
- **c)** M4: `Var(Σ xᵢyᵢ) = Σ xᵢ² Var(yᵢ) = ____`. `b₀` es constante ⇒ `Var(algo + cte) = Var(algo)`.
- **d)** M2: `β̂ − β = (β̂ − E β̂) + (E β̂ − β)`. Cruzado = `2 · (constante) · E[____] = 0`.
  La frase que tiene que aparecer: **"porque `E β̂ − β` es un número y `β̂ − E β̂` tiene media 0"**.
- **e)** Reemplazá `λ = 0` y tomá límite en b), c) y d). Tres números por caso.
- **f)** Derivá el ECM respecto de `λ` (cociente) o, más corto, multiplicá cruzado y simplificá: `S` se va.
- **g)** Números: `λ* = ____`, ECM(λ*) < ECM(0).

## Martes 17: Newton + papers

### C5 🧮 (mañana, 40 min). Tu entrada del diario "Clase 6 §6"
- **a)** Es el Guía B 11 b en 1D: `∂pᵢ/∂β = pᵢ(1−pᵢ)·xᵢ` (derivada de σ).
- **b)** Newton **de raíces** sobre `g = ℓ'`: `β ← β − g/g' = β − ℓ'/____` (M9).
  En la matricial: el **vector** que multiplica es el gradiente; la **matriz** que se invierte es `−H`.
  Signo: `−H⁻¹∇` con `H = −XᵀWX` ⇒ `+(XᵀWX)⁻¹∇`.
- **c)** En `β = 0` todos los `pᵢ = ____`. Tres números: `ℓ'(0)`, `ℓ''(0)`, `β¹`.
- **d)** GD **minimiza** `−ℓ`: `β ← β − η·∇(−ℓ) = β ____ η·Xᵀ(y − p̂)`. No hay inversa.
- **e)** Tabla de 4 filas × 2 columnas (dirección, magnitud, costo, iteraciones). **Contestá los tres
  ejes que pide el enunciado**: en el 2P contestaste uno.
- **f)** Guía B 15 a: separable ⇒ `pᵢ → yᵢ` ⇒ `ℓ' → ____`, `ℓ'' → ____`.

### C6 y C7 (noche, 25 min)
- **C6:** para cada caso, la pregunta es *¿los datos con los que se evalúa participaron en alguna elección?*
  En las de permutación hay tres números: **tasa base**, **media nula** (si es mayor que la tasa base, hay fuga)
  y **percentil 95**, contra el que se compara el observado (significancia).
- **C7:** la pregunta es *¿cómo se usa el modelo?* Paciente nuevo ⇒ subject-wise. Mismo paciente a futuro ⇒ corte temporal.
  "Obligatoriamente" aplicado a pronóstico es el distractor.

## Miércoles 18: simulacro

- **Mañana (45 min):** rehacé **C2 c–e** y **C1 d–e** con otros números que inventes vos (cambiá `x₀` y `π`).
- **Noche: simulacro cronometrado.** Pedilo con `/tutor practica simulacro_recup_2P`: siete
  ejercicios nuevos, uno por casillero, con giro. Corregilo con `/tutor corregir`, y lo que falle va al diario.

## Jueves 19: repaso en frío, liviano

- Rederivá **sin mirar** C1 (EM, del domingo: 4 días de distancia), C4 d–f (del lunes) y C5 b (del martes).
  Si salen, las entradas del diario pasan a `repasar`.
- Repasá las 8 frases de C3 y las dos preguntas de C6/C7 (5 min).
- **Nada nuevo después de las 20 h. Dormir.**

---

**Si te atrasás, este es el orden de prioridad:** C1 → C2 → C3 → C4 → C6 → C7 → C5.
(C5 va último solo porque cuesta un poco más que los papers, pero vale 2 puntos: no lo saltees si llegás.)

**En el examen:** empezá por EM y LDA (cuentas cerradas, puntos seguros), después el V/F y los papers,
y dejá Ridge y Newton para el final. **Ningún inciso en blanco**: la frase de M2 o la tabla de
Newton valen puntos aunque no cierre la cuenta.
