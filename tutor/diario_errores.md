# Diario de errores

Lo mantiene el tutor (`/tutor corregir`, `/tutor diario`). Una entrada por error o laguna.
**Estados:** `pendiente` → `repasar` → `dominado (fecha)`, con el criterio de `tutor/README.md`
(dominado = ✔ en frío otra vez ≥ 3 días después + ✔ en una variante).

**Formato:**

```
## <tema> — <fecha>
- Qué pasó:
- Causa: concepto | álgebra | hipótesis oculta | lectura del enunciado | no reconoció la herramienta
- Movidas: M# (de tutor/movidas.md)
- Regla para reconocerlo:
- Intentos: AAAA-MM-DD ✔/✘ frío|variante
- Estado:
```

---

## 1P Ej. 2 — pérdida absoluta ⇒ mediana — 2026-09-30
- Qué pasó: respondió "imposible porque el módulo no es derivable" y cerró ahí.
- Causa: concepto. No derivable en un punto ≠ no minimizable; hay que partir en tramos. Además, `E[|Y−c|]` **es** una integral.
- Movidas: M7, M3
- Regla para reconocerlo: pérdida absoluta ⇒ mediana, y la condición de óptimo es `P(Y≤c|x)=½`. Argumento sin integrales: correr `c` en `δ` cambia el costo en `δ·(P(Y<c) − P(Y>c))`; el óptimo equilibra las dos masas.
- Intentos: 2026-11-09 ✘ frío (Guía A 4 b: no veía para qué escribir g(c)=E|Y−c| como integral si "se deriva e iguala a 0"; pidió la resolución completa)
- Estado: pendiente (rehacer 4 b en frío ≥ 2026-11-11, sin abrir la resolución del pizarrón)
- Nota 2026-11-12: pidió el desarrollo completo de b–d del 1P (pizarrón v28: calentamiento discreto 1, 2, 10 → tramos → 2F(c)−1). En el parcial también había respondido 2 c con "Ȳ" (la de la cuadrática) y en 2 a desarrolló (Y−f)², la pérdida del enunciado de clase y no la del ejercicio.

## 1P Ej. 3 b — por qué los datos aumentados no dan Lasso — 2026-11-12
- Qué pasó: respondió "No, porque Lasso trabaja sobre valor absoluto y eso hace que no sea derivable" (puntaje parcial). La conclusión es correcta, pero el argumento no menciona qué produce el truco. (3 a lo tuvo bien, √λ y 0, aunque lo vivía como "reconocer la opción".)
- Causa: concepto. El argumento es sobre el término agregado: cada fila nueva suma (b − aβⱼ)², cuadrático en βⱼ para cualquier a, b; un cuadrado nunca es λ|βⱼ|. "No derivable" solo sirve si se dice que la parábola sí lo es en 0 y el módulo no.
- Movidas: M7 (y "desarrollar el cuadrado y comparar coeficientes" para 3 a, fuera del catálogo)
- Regla para reconocerlo: "datos aumentados / instancias artificiales" ⇒ escribir el residuo² de la fila nueva, desarrollarlo y comparar coeficiente a coeficiente con la penalización. b = punto hacia el que encoge; a entra al cuadrado ⇒ a = √λ.
- Intentos: (ninguno todavía)
- Estado: pendiente (rehacer 3 a con p = 2 y la oración de 3 b en frío)

## 1P Ej. 6 — predictores ortogonales y estandarizados — 2026-11-13
- Qué pasó: en a) puso X = I (2×2), xⱼᵀxⱼ = 0 y xⱼᵀxₖ = 0; en b) X'X = I, (X'X)⁻¹X' = I, β̂ = Iy. Dejó en blanco β̂₀, β̂ⱼ y c–f (no sabía qué esperaban las de "una línea / una palabra").
- Causa: hipótesis oculta + lectura del enunciado. "Estandarizado" ⇒ xⱼᵀxⱼ = N (no 0 ni 1); "si dudaste en incluir algo, sí" = la columna de unos (1ᵀxⱼ = 0 por centrado). X es N×(p+1), no una matriz concreta.
- Movidas: M6 (y M7 para el soft-thresholding de f)
- Regla para reconocerlo: "ortogonales + estandarizados" ⇒ X'X = N·I y todo es invertir una diagonal. Las de una línea piden la fórmula + el verbo: OLS se desacopla, d "nada", Ridge escala por N/(N+λ), Lasso resta λ y corta en 0.
- Intentos: (ninguno todavía)
- Estado: pendiente (rehacer a–f en frío ≥ 2026-11-15; variante: estandarizar con Σx² = 1 en vez de N)

## 1P Ej. 4 — coordinate descent con predictores idénticos — 2026-09-30
- Qué pasó: eligió la opción correcta (el primero se lleva todo) pero no pudo justificarla; le costó el residuo parcial.
- Causa: hipótesis oculta. `xᵀx/N = 1` por estandarización ⇒ `a₂ = a − c = λ`, y soft-thresholding manda a 0 lo que no supera `λ`.
- Movidas: M6, M7
- Regla para reconocerlo: "barrido cíclico en ese orden + `β=0`" vuelve determinista el algoritmo. Residuo parcial = lo que **falta explicar** de `y` tras descontar a los demás. Ridge reparte, Lasso elige.
- Intentos: (ninguno todavía)
- Estado: pendiente

## 1P Ej. 5 — OLS con predictores estandarizados — 2026-09-30
- Qué pasó: derivó e igualó a 0 (correcto) pero no llegó a la fórmula; eligió la opción 2 por intuición de estadística inferencial. La resolución da la opción 5 (2 y 3).
- Causa: hipótesis oculta + álgebra. No usó `Σx = 0` (estandarizar ⇒ media 0 ⇒ suma 0) para desacoplar `β0` y no resolvió el 2×2 en `β1, β2`.
- Movidas: M1, M6
- Regla para reconocerlo: derivar e igualar a 0 **es** la ecuación normal `XᵀXβ = Xᵀy`. Que el enunciado defina `ρ` anticipa `1/(1−ρ²)`. `β0 = 0` si `y` viene centrado, `β0 = ȳ` si no; si hay ambigüedad, pensar en la opción que agrupa a las dos.
- Intentos: (ninguno todavía)
- Estado: pendiente

## ESL 4.2 — de E[Y|x]=posterior a "importa el orden, no el valor" — 2026-10-01
- Qué pasó: al leer la notebook del cap. 4, se perdió después de "¿Con qué justificación? Esperanza condicional": la pregunta "¿importa que los f̂_k sean posteriores?" queda abierta y las secciones siguientes (suman 1, objetivos t_k, masking) no parecen conectadas.
- Causa: concepto (falta el hilo) — en parte, defecto de la notebook, no solo del alumno.
- Movidas: M3, M1
- Regla para reconocerlo: Bayes ⇒ argmax del posterior; E(Y_k|x)=Pr(G=k|x) justifica el objetivo; OLS da la mejor aproximación lineal L2, no el posterior; para clasificar solo importa el ORDEN de los f̂_k, y se rompe cuando la aproximación lineal lo invierte (masking).
- Intentos: (ninguno todavía)
- Estado: pendiente

## Clase 6 §5 — para qué sirve descomponer Σ = UDUᵀ — 2026-10-07
- Qué pasó: leyó la descomposición espectral como un método para *estimar* las covarianzas de LDA/QDA, y la cuenta de la inversa y del determinante (celda 27 de la notebook explicada) no le dejó claro el objetivo.
- Causa: concepto (en parte, defecto de la notebook: la verificación aparece antes del motivo). La estimación es el plug-in de §4; la descomposición sirve para *usar* Σ̂ una vez estimada.
- Movidas: M5
- Regla para reconocerlo: en los ejes de la elipse, Mahalanobis = Σ z_l²/λ_l y log|Σ| = Σ log λ_l. Para qué sirve: (1) geometría (|Σ| es el volumen² de la elipse, de ahí el −½log|Σ_k|), (2) estabilidad numérica (det directo da 0 o ∞ con p grande), (3) se ven los λ chicos que RDA levanta. No es más rápido que invertir: las dos cosas cuestan O(p³).
- Intentos: (ninguno todavía)
- Estado: pendiente

## Clase 6 §6 — Newton-Raphson aplicado a la derivada — 2026-10-08
- Qué pasó: leyó "aplicarlo a la derivada" como "hacer Newton sobre f''". Interpretó f'' como regla de parada (parar si el paso sube; converger cuando f''→0) y no vio cómo un método de raíces encuentra máximos/mínimos.
- Causa: concepto. El puente es "óptimo ⇒ f'=0": Newton se aplica a g=f', y f'' aparece solo porque es g' (la pendiente de la tangente). Se para cuando f'(x)≈0 (el paso se anula); f''≈0 es la zona peligrosa (vértice en el infinito), no el criterio de convergencia. El signo de f'' decide hacia qué tipo de punto crítico va, no si se frena.
- Movidas: M9, M1
- Regla para reconocerlo: "optimizar con Newton" = "Newton de raíces sobre el gradiente". Reemplazá f→f', f'→f''. En varias variables: f'→∇f, f''→H.
- Intentos: (ninguno todavía)
- Estado: pendiente

## PCA (ESL 14.5) — lagunas de base al leer la derivación — 2026-10-10
- Qué pasó: al leer §1–§2 del notebook de PCA no pudo seguir cuatro pasos: por qué cada $\lambda_i$ se optimiza por separado, la regla $\partial_b\|a-Mb\|^2=-2M^T(a-Mb)$, por qué $\mathbf V_q\mathbf V_q^T$ es una proyección, y los multiplicadores de Lagrange (nunca los vio).
- Causa: no reconoció la herramienta (en los tres primeros: es la ecuación normal y la matriz hat de la clase 2 con $\mathbf X^T\mathbf X=I$) + concepto (Lagrange).
- Movidas: M8, M5, M1
- Regla para reconocerlo: "optimizar con restricción de igualdad" ($\|v\|=1$) ⇒ Lagrange ⇒ $\nabla f=\gamma\nabla g$; con $f=v^TAv$ da $Av=\gamma v$ y el objetivo vale $\gamma$. "Suma de términos que no comparten incógnitas" ⇒ se minimiza cada uno por separado. "$\mathbf V\mathbf V^T$ con columnas ortonormales" ⇒ matriz hat.
- Intentos: (ninguno todavía)
- Estado: pendiente (repasar con la derivación en frío de PCA: Pitágoras → forma cuadrática → Lagrange → autovector)

## PCA — qué representa V de la SVD (puente con clase 3) — 2026-10-20
- Qué pasó: entendía que V "pondera" las variables en los scores, pero no por qué *esa* V; seguía la derivación por Lagrange del cap14_5 sin conectarla con el "rotar–estirar–rotar" de la clase 3. (Antes: confundía qué se permuta en la línea base; se aclaró que se mezclan valores dentro de cada columna de Z, no los scores.)
- Causa: no reconoció la herramienta. Es la misma SVD de la clase 3 §5 leída sobre la matriz de datos.
- Movidas: M5
- Regla para reconocerlo: ‖Zw‖² = Σᵢ(zᵢᵀw)² = N·var(proyección sobre w) ⇒ "cuánto estira Z a w" = "cuánto se dispersan los países sobre w". v₁ = dirección de máximo estiramiento = PC1. De Z = UDVᵀ sale ZV = UD (scores) y Z = (UD)Vᵀ (reconstrucción): la fila k de V da el peso de la variable k en cada componente, y también de cada componente en la variable k.
- Intentos: (ninguno todavía)
- Estado: pendiente

## PCA (ESL 14.5) §1 — la búsqueda por ángulos vs. la SVD — 2026-10-15
- Qué pasó: al leer la celda 6 (búsqueda en grilla de θ) creyó que $(\cos\theta,\sin\theta)$ tenía que salir de la SVD, y no distinguió "probar todos los candidatos" de "la fórmula cerrada". También dudó de si `mean(0)`/`std(0)` estandarizan por columna.
- Causa: concepto (parametrizar la restricción $\|v\|=1$ en 2D) + lectura de numpy (`axis=0` = un valor por columna).
- Movidas: M8
- Regla para reconocerlo: en $\mathbb R^2$, "vector unitario" ⇔ $(\cos\theta,\sin\theta)$; barrer θ es fuerza bruta sobre el mismo problema que la SVD resuelve de una (§2). Recta por el origen en dirección $v$ = $\{t\,v\}$, con $t$ haciendo de $\lambda$; pie de la perpendicular = $(v^Tx)\,v = Hx$.
- Intentos: (ninguno todavía)
- Estado: pendiente

## PCA (ESL 14.5) §2 Paso 3 — Vᵀv_j = e_j, D²e_j y el camino de la covarianza — 2026-10-22
- Qué pasó: leyó $v_j$ como "un vector unitario cualquiera que se multiplica a derecha" (no como la columna $j$ de $\mathbf V$), no vio por qué $\mathbf D^2e_j=d_j^2e_j$, y creyó que la SVD era una solución distinta de "autovectores de la covarianza $\mathbf X^T\mathbf X/N$".
- Causa: concepto (producto matriz × vector canónico = sacar una columna) + falta el hilo (Lagrange ya da la respuesta; la SVD solo la calcula).
- Movidas: M5, M8
- Regla para reconocerlo: $\mathbf A e_j$ = columna $j$ de $\mathbf A$; $\mathbf V^Tv_j$ = productos punto de $v_j$ con cada columna ⇒ $e_j$ solo porque $v_j$ ES una de ellas. Problema → Lagrange → autovectores de $\mathbf X^T\mathbf X$ (= de la covarianza, dividir por $N$ no mueve autovectores) → la SVD de $\mathbf X$ los entrega sin formar $\mathbf X^T\mathbf X$.
- Intentos: (ninguno todavía)
- Estado: pendiente

## Clase 7 §3 — de dónde salen sesgo², varianza y el "integrar contra p(x)" — 2026-10-25
- Qué pasó: siguió §1–§2 (selección con suerte, EPE ⇒ E[Y|x]) pero en §3 no vio de dónde salían $(\hat f-f)^2$ y $\mathrm{Var}(Y\mid x)$ tras tomar esperanza, ni a qué $p(x)$ se refería "integrando contra $p(x)$".
- Causa: concepto (falta el hilo) — sobre todo defecto de la notebook: el truco de sumar y restar y la integral del EPE estaban dichos en palabras, sin escribir. Se reescribieron §3–§6.
- Movidas: M2, M3
- Regla para reconocerlo: "sumar y restar un centro $b$" ⇒ $(a-c)^2=(a-b)^2+(b-c)^2+2(a-b)(b-c)$, y el cruzado muere si un factor es constante y el otro tiene esperanza 0. Con $b=f(x)=E[Y\mid x]$ sale el irreducible ($E[(Y-f)^2\mid x]$ ES la varianza); con $b=\bar f=E_\tau[\hat f]$ salen varianza + sesgo². "Integrar contra $p(x)$" = promediar en $x$ el resultado puntual (Paso 1 de la §2).
- Intentos: (ninguno todavía)
- Estado: pendiente (repasar: derivar en frío $Err(x_0)=\sigma^2+\text{sesgo}^2+\text{var}$ diciendo por qué muere cada cruzado)

## Guía B 19 a — el primer cruzado "muere por linealidad" — 2026-11-06
- Qué pasó: en $E[\varepsilon\,(f(x_0)-\hat f(x_0))]$ justificó que se anula "por linealidad de la esperanza, es un producto de ceros". La linealidad no parte la esperanza de un producto; $E[\varepsilon g]=E[\varepsilon]E[g]$ exige independencia. (Además, en el desarrollo había puesto $-2$ en el cruzado de $(a+b)^2$.) Después llamó "sesgo²" a $E(\bar f-\hat f)^2$ ("$\hat f$ menos su propia media"), que es la varianza; el sesgo² es $(f(x_0)-\bar f)^2$, un número. Pidió la resolución completa.
- Causa: hipótesis oculta
- Movidas: M2
- Regla para reconocerlo: cruzado = (media 0) × (algo aleatorio) ⇒ hace falta una palabra más: **independiente** (ε del dato nuevo ⟂ τ) o condicionar en τ (M3). Si los dos factores son constantes o uno lo es, alcanza linealidad. Contraejemplo: con $Y$ de τ el cruzado no muere (botón del pizarrón).
- Intentos: 2026-11-06 ✘ frío (con resolución)
- Estado: pendiente (rehacer en frío otro día, sin mirar, con una frase por cruzado)

## Guía A 4 a — el punto a punto justificado por la derivabilidad — 2026-11-09
- Qué pasó: planteó bien EPE = E_X[E_{Y|X}(·|X)] (regla del producto, p(x) afuera), pero para justificar el punto a punto con pérdida absoluta apeló a que "|·| solo no es derivable en 0" y a "errores independientes". Además ubicó el pico del módulo en x = 0 (el predictor) y se preguntó si estandarizar X lo rompe.
- Causa: concepto. El punto a punto es estructural y vale para cualquier pérdida: p(x) ≥ 0 y f(x) se elige libre en cada x (nada ata f(x) con f(x')). Lo independiente son las decisiones, no los errores. El pico de |y−c| está en c = y (residuo 0), no en x = 0; con Y continua, E|Y−c| es derivable en c, y los picos solo quedan si Y es discreta (ej. 3).
- Movidas: M3, M7
- Regla para reconocerlo: a) no usa derivadas, eso es b). Si aparece una restricción que ata los f(x) (f lineal, cupo de predicciones), el punto a punto se cae.
- Intentos: (ninguno todavía)
- Estado: pendiente (escribir la línea de a) sin mirar, junto con b) en frío)

## 2P Ej. 5 — EM: responsabilidades y paso M — 2026-11-14
- Qué pasó: a–c en blanco (no lo estudió). En d) dijo que la MV directa no se usa "por el costo computacional" y llamó variable latente a "la probabilidad de que un X pertenezca a un grupo". El docente corrigió: "son las etiquetas directamente; las estimamos con γ̂".
- Causa: no reconoció la herramienta (no la había visto) + concepto (Δ vs γ)
- Movidas: M10, M1 (paso M); el paso E es Bayes, igual que el posterior de LDA
- Regla para reconocerlo: "responsabilidad" ⇒ γᵢ = π φ₂(yᵢ) / [(1−π)φ₁(yᵢ) + π φ₂(yᵢ)]; con varianzas iguales su log-odds es lineal en y. Paso M = las fórmulas con Δ conocida, cambiando Δᵢ por γᵢ (promedios ponderados). Por qué EM: el log de una suma no se separa.
- Intentos: (ninguno todavía)
- Estado: pendiente (Guía C ej. 1)

## 2P Ej. 7 — LDA a mano con Σ diagonal — 2026-11-14
- Qué pasó: a) escribió δ₁ − δ₂ y no lo igualó a 0 ni puso números; b) dio clase 2 (correcta: 1), muy probablemente porque omitió −½ μ₂ᵀΣ⁻¹μ₂; c) "coincide" por arrastre, y dibujó los ejes a la misma escala aunque Var(x₂) = 4; d) escribió log 0,2 > log 0,8.
- Causa: álgebra (término constante olvidado, signo del log) + hipótesis oculta en c) (euclídea = LDA solo si Σ = s²I)
- Movidas: M3 (argmax), M5 (Σ diagonal ⇒ invertir cada entrada)
- Regla para reconocerlo: δₖ tiene tres términos más el prior; escribirlos todos antes de reemplazar. Chequear con la recta de la frontera. log de algo menor que 1 es negativo: el prior chico resta. "¿Coincide con la euclídea? ¿Por qué?" ⇒ casi siempre NO, porque Σ ≠ I.
- Intentos: (ninguno todavía)
- Estado: pendiente (Guía C ej. 2)

## 2P Ej. 6 — V/F LDA vs logística (log-odds y outliers) — 2026-11-14
- Qué pasó: 4/6. Puso F en "LDA y logística producen log-odds lineales" ("LDA no produce log-odds") y V en "LDA es más robusto a outliers lejanos".
- Causa: concepto. LDA tiene posterior (Bayes) y su log-odds es lineal por la Σ común; LDA usa todos los puntos para μ̂ y Σ̂, la logística les da peso p(1−p) ≈ 0 a los lejanos.
- Movidas: ninguna (resultados de ESL 4.4.5)
- Regla para reconocerlo: misma forma, distinta estimación (conjunta vs condicional). LDA: más eficiente si el modelo es cierto, menos robusta. Separables: la logística diverge, LDA no.
- Intentos: (ninguno todavía)
- Estado: pendiente (Guía C ej. 3)

## 2P Ej. 4 — sesgo, varianza y ECM de Ridge 1D — 2026-11-14
- Qué pasó: a) bien (M1). b) sesgo β·λ/(N x̄ + λ): signo perdido y N x̄ en lugar de S = Σxᵢ². c) en blanco. d) abrió (β̂ − β)² como a² − 2ab + b² sin sumar y restar E β̂ ("¿el sesgo es β̂?"). e) solo cualitativo. f) en blanco (λ* = σ²/β²).
- Causa: lectura del enunciado (S estaba definido) + no reconoció la herramienta (M2 en d, M4 en c)
- Movidas: M1, M4, M2
- Regla para reconocerlo: "xᵢ fijos" ⇒ la E y la Var pasan por los xᵢ (M4). "ECM a partir de lo anterior" ⇒ sumar y restar E β̂, cruzado = constante × (media 0). "¿Se puede usar en la práctica?" ⇒ depende de β y σ², desconocidos ⇒ no (CV). Mismo patrón que "Guía B 19 a".
- Intentos: (ninguno todavía)
- Estado: pendiente (Guía C ej. 4)

## 2P Ej. 3 — leer gradiente y hessiano en el paso de Newton; GD — 2026-11-14
- Qué pasó: a) "la hessiana es W y el gradiente p̂"; b) β − 2η·1/(∂f/∂x) (mezcla Newton 1D con GD); c) solo comparó costo e iteraciones, no dirección ni magnitud.
- Causa: no reconoció la herramienta (plantilla θ − H⁻¹∇) + lectura del enunciado en c) (tres ejes pedidos)
- Movidas: M9
- Regla para reconocerlo: en β + (XᵀWX)⁻¹Xᵀ(y − p̂), el vector es ∇ℓ y la matriz invertida es −H; el + sale de H = −XᵀWX. GD sobre −ℓ: β + η∇ℓ, sin inversa. Es la entrada "Clase 6 §6" sin resolver.
- Intentos: (ninguno todavía)
- Estado: pendiente (Guía C ej. 5)

## 2P Ej. 1 y 2 — double dipping (permutación) y Saeb — 2026-11-14
- Qué pasó: en Ej. 1 situación 4 marcó "Sí" diciendo que el test de permutación "los delata", con nula de media 51 % sobre tasa base 50 % (correcto: No). En Ej. 2 a marcó las dos opciones de pronóstico con "obligatoriamente" en vez de la de diagnóstico (subject-wise).
- Causa: no reconoció la herramienta (no leyó los números de la nula) + concepto (Saeb: la CV imita el uso real, no "siempre por sujeto")
- Movidas: ninguna (fuera del catálogo; papers)
- Regla para reconocerlo: permutación del procedimiento completo ⇒ tres números: tasa base, media nula (si es mayor que la base, hay fuga), percentil 95 vs observado (significancia). Saeb: paciente nuevo ⇒ subject-wise; mismo paciente a futuro ⇒ corte temporal.
- Intentos: (ninguno todavía)
- Estado: pendiente (Guía C ej. 6 y 7)
