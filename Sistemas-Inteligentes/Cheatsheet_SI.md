# Cheatsheet — Sistemas Inteligentes (FES Acatlán, MAC)

> U3 Sistemas Expertos · U4 Modelos Evolutivos / AG · U5 ML, Perceptrón, Ciclo de vida, Redes en Keras, Arquitecturas
> Basado en las diapositivas del curso y el examen del 2º parcial resuelto por el profe.
> Las fórmulas usan `$...$`: se ven en la vista previa de VSCode (`Ctrl+Shift+V`).

---

## Índice

1. [Sistemas Expertos](#1-sistemas-expertos-u3)
2. [Algoritmos Genéticos](#2-algoritmos-genéticos-u4)
3. [AG aplicados (Flappy Bird / Aterrizador)](#3-ag-aplicados-flappy-bird--aterrizador-lunar)
4. [IA, ML y Regresión Lineal](#4-ia-ml-y-regresión-lineal)
5. [Descenso de gradiente y Perceptrón](#5-descenso-de-gradiente-y-perceptrón)
6. [Ciclo de vida del ML](#6-ciclo-de-vida-del-ml)
7. [Preprocesamiento y data leakage](#7-preprocesamiento-y-data-leakage)
8. [Métricas](#8-métricas)
9. [Redes en Keras: salida + loss](#9-redes-en-keras-capa-de-salida--loss)
10. [CNN](#10-cnn)
11. [Overfitting, underfitting y callbacks](#11-overfitting-underfitting-y-callbacks)
12. [Transfer learning](#12-transfer-learning-mobilenetv2)
13. [Arquitecturas: RNN, GAN, Siamesas](#13-arquitecturas-rnn-gan-siamesas)
14. [El scaler al predecir](#14-el-scaler-al-predecir)
15. [Errores que el profe penaliza](#15-errores-que-el-profe-penaliza)

---

## 1. Sistemas Expertos (U3)

**SBC (Sistema Basado en Conocimiento)** = Base de Conocimiento + Motor de Inferencia
(vs. programa tradicional = Algoritmo + Datos, con el conocimiento escondido en if/else).

Cadena: **Datos** (temp = 39.2) → **Información** (fiebre alta) → **Conocimiento** (fiebre + tos ⇒ evaluar infección) → **Decisión**.

**Sistema Experto (SE):** SBC que emula el razonamiento de un experto humano en un dominio **acotado**.
Ejemplos: **MYCIN** (medicina, backward), **DENDRAL** (química), **XCON** (configuración de equipos, forward).

### Componentes

| Componente | Qué hace |
| --- | --- |
| Base de Conocimiento | Reglas, heurísticas, taxonomías. **Largo plazo**, estable entre ejecuciones |
| Base de Hechos / Memoria de trabajo | Datos del caso actual. Se actualiza al inferir; se **reinicia** con cada caso |
| Motor de inferencia | Aplica reglas (Modus Ponens: A y A→B ⇒ B) |
| Subsistema de explicación | Responde "¿por qué?" (qué regla se disparó) |
| Interfaz de usuario | Para el usuario no experto |
| Adquisición de conocimiento | Experto humano + Ingeniero del conocimiento |

### Fases de desarrollo (ciclo iterativo)

1. **Identificación** — problema, alcance, experto, objetivos
2. **Conceptualización** — conceptos clave, relaciones, estrategias del experto
3. **Formalización** — pasar a esquema formal (reglas, frames, redes)
4. **Implementación** — codificar en un shell o lenguaje lógico
5. **Pruebas** — validar con casos históricos y nuevos junto al experto

### Adquisición del conocimiento = **cuello de botella** (Feigenbaum)
El conocimiento experto es tácito e intuitivo.

- **Manual:** entrevistas (no estructuradas → estructuradas), **análisis de protocolos / think-aloud**, observación directa. Costo: mucho tiempo del experto.
- **Semiautomática:** herramientas interactivas, cuestionarios que detectan huecos, **rejillas de repertorio** (ETS, AQUINAS).
- **Múltiples expertos:** consenso (**método Delphi**), partición por subdominios, resolución de conflictos con pesos / factores de certeza.
- **Automática / inductiva:** inducir reglas de casos históricos (árboles **ID3 / C4.5** por entropía; cada rama = regla SI–ENTONCES). Antecedente del ML.

### Representación del conocimiento

- **Reglas de producción:** `SI <antecedentes> ENTONCES <consecuente> (CF = 0.9)`
  - ✅ intuitivas, modulares, explicables
  - ❌ con miles de reglas: conflictos y ciclos; no capturan jerarquías
- **Marcos (Frames, Minsky):** tipo objeto/clase; **slots**, valores por defecto, herencia, procedimientos.
- **Redes semánticas:** grafo; nodos = conceptos, aristas = relaciones (`es_un`, `tiene`).
- Resumen: **reglas = cómo actuar**; **frames/redes = qué son las cosas y cómo se relacionan**.

Retos de la BC: **completitud**, **consistencia**, sin reglas **redundantes o circulares**.

### Motor de inferencia — ciclo
**Emparejar (Match)** → **Resolver conflictos** (prioridad, especificidad) → **Ejecutar (Act)** → repetir.

| | Forward chaining | Backward chaining |
| --- | --- | --- |
| Guiado por | **Datos** (data-driven) | **Objetivos** (goal-driven) |
| Parte de | Hechos iniciales → conclusiones | Hipótesis → busca qué la demuestra |
| Conviene cuando | Ya tienes todos los datos; ¿qué puedo concluir? | Pocas hipótesis, muchos datos posibles; evitar preguntas innecesarias |
| Ejemplos | Alarmas industriales, fraude, **XCON**, **CLIPS** | **MYCIN**, mesa de ayuda, **Prolog** |

### Herramientas

| Herramienta | Enfoque |
| --- | --- |
| CLIPS / Jess | Shell de reglas (NASA), algoritmo **Rete**, forward |
| Prolog | Programación lógica, **backward nativo**, cláusulas de Horn, unificación |
| Drools | Motor de reglas de negocio (Java), vigente |
| Python (`experta`) | Educativo |

```prolog
sintoma(ana, fiebre).  sintoma(ana, tos).  sintoma(ana, dolor_garganta).
diagnostico(P, gripe) :- sintoma(P, fiebre), sintoma(P, tos), sintoma(P, dolor_garganta).
recomendar(P, reposo_y_medico) :- diagnostico(P, gripe).
% ?- diagnostico(ana, D).   ->  D = gripe.
% :- se lee "si"; Mayúsculas = variables
```

### SE vs. ML

| | SE (simbólica) | ML/DL (subsimbólica) |
| --- | --- | --- |
| Fuente | Reglas de expertos | Patrones de datos |
| Explicabilidad | **Alta** | Media/baja (caja negra) |
| Datos no estructurados | Muy limitado | Excelente |
| Mantenimiento | Frágil al crecer | Reentrenar, monitorear deriva |

Hoy: **sistemas híbridos / neuro-simbólicos** (la red predice, las reglas garantizan políticas y auditoría).

---

## 2. Algoritmos Genéticos (U4)

**Idea (John Holland, 1975):** búsqueda con **varios candidatos a la vez**, guiada **solo por la aptitud**. Sirve cuando el espacio de búsqueda es enorme.

### Terminología

| Término | Significado |
| --- | --- |
| Población | Conjunto de candidatos |
| Individuo / cromosoma | Un candidato (`01101`) |
| Gen | Cada bit |
| Decodificar | Bits → valor (`01101` = 8+4+1 = 13) |
| Aptitud (fitness) | Qué tan bueno es ($f(x)$). Lo **único** que el AG necesita saber |
| Selección | Elegir padres según aptitud |
| Cruza | Mezclar genes de dos padres |
| Mutación | Cambiar un gen al azar |
| Generación | Una vuelta del ciclo |

### Ciclo
Población inicial → **medir aptitud** → ¿parar? → **selección** → **cruza** → **mutación** → nueva población → …

### Selección por ruleta (proporcional)

$$p_i = \frac{f_i}{\sum_j f_j} \qquad \text{valor esperado}_i = n \cdot p_i = \frac{f_i}{\bar f}$$

**Ejemplo del curso** ($f(x)=x^2$, $x\in[0,31]$, 5 bits):

| | Cadena | x | f | p | Acumulada | Esperado |
| --- | --- | --- | --- | --- | --- | --- |
| A | 01101 | 13 | 169 | 0.144 | 0.144 | 0.58 |
| B | 11000 | 24 | 576 | 0.492 | 0.637 | 1.97 |
| C | 01000 | 8 | 64 | 0.055 | 0.692 | 0.22 |
| D | 10011 | 19 | 361 | 0.309 | 1.000 | 1.23 |

Suma = 1170, media = 292.5. Giros U = 0.10, 0.30, 0.50, 0.85 → **A, B, B, D**.
Regla: se elige el primero cuya **acumulada ≥ U**.

### Cruza de un punto
`0110|1` × `1100|0` → `01100`, `11001`  ·  `11|000` × `10|011` → `11011`, `10000`
Nueva media 292.5 → 438.5; máx 576 → 729. Sin elitismo, **el mejor puede perderse**.

### Variantes

- **Selección:** ruleta (sensible: un valor enorme domina; valores parecidos no discriminan), **torneo** (k al azar, gana el mejor — la más usada), **ranking**, **elitismo** (copiar al mejor intacto).
- Presión de selección muy fuerte → **convergencia prematura**; muy suave → no avanza.
- **Cruza:** un punto, dos puntos (tramo de en medio), **uniforme** (cada gen al azar), **aritmética** (promedio, para reales).
- **Mutación:** mantiene diversidad. Regla usual $p_m \approx 1/L$ (L = bits). Muy alta = búsqueda aleatoria; muy baja = poca exploración.

---

## 3. AG aplicados (Flappy Bird / Aterrizador lunar)

Cuando **no hay fórmula** de aptitud: hay que **simular** para medir.
Lo que se diseña: **los genes** y **la medida de éxito**. El ciclo es el mismo.

### Flappy Bird
- Entradas: `dx` (distancia a la tubería), `dy` (altura relativa al hueco).
- Genes: $G = (w_{dx}, w_{dy}, b)$
- Decisión: $\text{puntaje} = w_{dx}\,dx + w_{dy}\,dy + b$; **salta si puntaje > 0** (¡es un perceptrón!).
- Aptitud: **fotogramas sobrevividos** (medida simple y neutral; no inventar premios que sesguen).

### Aterrizador lunar
- Entradas (5): $x, y, v_x, v_y, p$ (p = posición de la plataforma).
- 3 salidas (motor, izq., der.) × (5 pesos + sesgo) = **18 genes**.
- Problema: si solo se premia aterrizar, al inicio todos sacan lo mismo → no aprende.
- Solución: **crédito parcial** en cada instante:

$$\Phi = -\sqrt{(x-p)^2 + (y-y_s)^2} - k\sqrt{v_x^2+v_y^2} \qquad \text{aptitud} \mathrel{+}= \Phi_{\text{ahora}} - \Phi_{\text{antes}} - c$$

- `c` evita que flote. Al final: premio grande por aterrizar; **castigo por chocar mayor** que lo que se gana acercándose.

| Síntoma | Ajuste |
| --- | --- |
| Todos mueren igual | Equilibrar premios/castigos |
| Flota sin aterrizar | Subir el descuento por tiempo `c` |
| Se estanca pronto | Elitismo o más población |
| Varía mucho entre corridas | Menos mutación, más generaciones |

---

## 4. IA, ML y Regresión Lineal

**IA ⊃ ML ⊃ Deep Learning.**
- **ML (Arthur Samuel, 1959):** aprender sin ser programado explícitamente.
- **Mitchell (E, T, P):** aprende de la experiencia E en la tarea T si su desempeño P mejora con E.
- Componentes: **datos, modelo, función de pérdida, optimizador**.

| | Supervisado | No supervisado | Refuerzo |
| --- | --- | --- | --- |
| Datos | Etiquetados (x, y) | Sin etiquetas | Recompensas/castigos |
| Tareas | Regresión, clasificación | Clustering, reducción de dim. | Agente que actúa |
| Algoritmos | Reg. lineal, árboles, SVM | K-Means, PCA, Apriori | — |

### Regresión lineal

$$h_\theta(x) = \theta_0 + \theta_1 x \qquad J(\theta) = \frac{1}{2m}\sum_{i=1}^{m}\left(h_\theta(x^{(i)}) - y^{(i)}\right)^2$$

- $J$ es **convexa** (un mínimo global); el $\tfrac12$ simplifica la derivada; el cuadrado evita que los errores se cancelen y castiga los grandes.
- **Ecuación normal** (cerrada, no itera; cara por la inversa en alta dimensión):

$$\theta = (X^\top X)^{-1} X^\top y$$

```python
X_b = np.c_[np.ones((m, 1)), X]                 # columna de 1s para theta_0
theta = np.linalg.inv(X_b.T @ X_b) @ X_b.T @ y
```

---

## 5. Descenso de gradiente y Perceptrón

### Descenso de gradiente

$$\frac{\partial J}{\partial\theta_0} = \frac1m\sum(h_\theta(x^{(i)})-y^{(i)}) \qquad \frac{\partial J}{\partial\theta_1} = \frac1m\sum(h_\theta(x^{(i)})-y^{(i)})\,x^{(i)}$$

$$\theta_j \leftarrow \theta_j - \alpha\,\frac{\partial J}{\partial \theta_j}$$

**Ejemplo:** x = (1, 2, 3), y = (2, 5, 5), θ = (0, 0), α = 0.1 → errores (−2, −5, −5)
∂J/∂θ0 = −12/3 = −4; ∂J/∂θ1 = (−2 −10 −15)/3 = −9 → **θ0 = 0.4, θ1 = 0.9**. Converge a (1, 1.5), J = 0.25.

- α pequeña → lento; α grande → oscila / diverge. Diagnóstico: graficar J vs. iteraciones.

### Neurona artificial

$$z = w_0 + \sum_j w_j x_j = \mathbf{w}^\top\mathbf{x}\ (x_0 = 1), \qquad a = g(z)$$

| Activación | g(z) | Uso |
| --- | --- | --- |
| Identidad | z | Regresión |
| Escalón | 1 si z > 0, 0 si no | Perceptrón |
| Sigmoide | 1/(1+e^{-z}) | Probabilidad / clasif. binaria |
| ReLU | max(0, z) | Capas ocultas |
| Softmax | e^{z_k}/Σe^{z_j} | Salida multiclase |

Sin activación no lineal, apilar capas **sigue siendo lineal**.

### Perceptrón (Rosenblatt, 1958)
- $\hat y = \text{escalón}(\mathbf w^\top \mathbf x)$. Frontera: hiperplano $\mathbf w^\top\mathbf x = 0$. En 2D: $x_2 = -\dfrac{w_0 + w_1x_1}{w_2}$.
- **w** es perpendicular a la frontera y apunta a la clase 1; el sesgo la traslada.
- No se usa MSE: con escalón el gradiente es 0 casi siempre. Se usa el **criterio del perceptrón**.

$$\mathbf w \leftarrow \mathbf w + \alpha\,(y - \hat y)\,\mathbf x$$

(solo se actualiza cuando se equivoca: suma **x** si y=1 y ŷ=0; resta **x** si y=0 y ŷ=1)

**Algoritmo:** w = 0 → por época, recorrer ejemplos y actualizar en errores → parar cuando una época no tenga errores.
**Teorema de Novikoff (1962):** si los datos son **linealmente separables**, converge en pasos finitos.

**OR** (w=(0,0,0), α=1, x=(1,x1,x2)): converge a **w = (0, 1, 1)** (época 4 sin errores).
**AND:** converge en época 6 a **w = (−2, 2, 1)** → frontera $x_2 = 2 - 2x_1$. Los pesos no son únicos.

> **Cómo hacer la tabla a mano:** columnas `x | y | z = w·x | ŷ | acción | w nuevo`. Recuerda: z = 0 ⇒ ŷ = 0.

### XOR no es separable (demostración)
(1) $w_0 \le 0$, (2) $w_0+w_1>0$, (3) $w_0+w_2>0$, (4) $w_0+w_1+w_2\le0$.
(2)+(3): $2w_0+w_1+w_2>0$; (1)+(4): $2w_0+w_1+w_2\le0$ → **contradicción**.

**Solución:** capa oculta → **XOR = OR AND NAND** (perceptrón multicapa). Se entrena con **backpropagation** (regla de la cadena).

```python
def perceptron_fit(X, y, alpha=1.0, max_epocas=20):
    w = np.zeros(X.shape[1])
    for epoca in range(max_epocas):
        errores = 0
        for xi, yi in zip(X, y):
            y_hat = 1 if w @ xi > 0 else 0
            if y_hat != yi:
                w = w + alpha * (yi - y_hat) * xi
                errores += 1
        if errores == 0:
            return w, epoca + 1
    return w, max_epocas

# sklearn
from sklearn.linear_model import Perceptron        # coef_ = pesos, intercept_ = w0
from sklearn.neural_network import MLPClassifier   # XOR: MLPClassifier(hidden_layer_sizes=(4,), activation="tanh", solver="lbfgs")
```

---

## 6. Ciclo de vida del ML

Iterativo, centrado en datos (**70–80 % del esfuerzo**), la métrica nace del objetivo.
**Feature engineering** es la etapa a la que más se regresa (suele dar más que cambiar de algoritmo).

**CRISP-DM (1996)** — 6 fases cíclicas:

| Fase | Pregunta |
| --- | --- |
| Negocio | ¿Qué resolvemos y cómo se mide? |
| Datos | ¿Qué tenemos y de qué calidad? |
| Preparación | ¿Cómo lo dejamos listo? |
| Modelado | ¿Qué técnica? |
| Evaluación | ¿Cumple el objetivo del negocio? |
| Despliegue | ¿Cómo llega al usuario? (+ monitoreo de **deriva** → reentrenar) |

**Calidad:** "garbage in, garbage out" — faltantes, duplicados, atípicos, inconsistencias (Age < 0, Fare = 0), desbalance.

### Partición
**Train** (ajusta parámetros) · **Validación** (elige modelo e hiperparámetros) · **Prueba** (desempeño final, **una sola vez**).
Con desbalance → **estratificada** (`stratify=y`).

### Tipos de variables y tratamiento (para red neuronal)

| Tipo | Ejemplo | Tratamiento | Por qué |
| --- | --- | --- | --- |
| Numérica continua | Ingreso 14500.50, Age, Fare | `StandardScaler` / `MinMaxScaler` / `RobustScaler` | Magnitudes grandes dominan los gradientes |
| Numérica discreta | Num_dependientes, SibSp | Escalar igual | Rango comparable, respeta el orden |
| Categórica nominal | Estado_civil, Sex, Embarked | **One-hot** | 0,1,2 inventaría un orden falso |
| Categórica ordinal | Nivel_educativo, Pclass | **Ordinal** (0,1,2 respetando el orden) | Conserva la jerarquía |
| Binaria | Tiene_tarjeta 0/1 | **Dejar 0/1** | One-hot sería redundante |
| Texto | Motivo_credito, Name | Bag of Words, `CountVectorizer`, `TextVectorization` (n-gramas) | La red solo procesa números |

> Ojo: **Label encoding** = entero arbitrario, solo para árboles o como paso intermedio. One-hot explota con alta cardinalidad.

### Feature engineering
**Imputación → Codificación → Escalado → Creación → Selección**

- **Imputación:** eliminar filas (si son pocas), **media/mediana** (mediana robusta a atípicos), **moda** (categóricas), **indicador de faltante** (`Age_missing`), KNN/iterativo. Titanic: Age → mediana por Pclass; Cabin (687 faltantes) → `HasCabin`; Embarked → moda.
- **Escalado** (µ, σ, min, max **solo con train**):
  - Estandarización $z = (x-\mu)/\sigma$
  - Min–max $x' = (x - x_{min})/(x_{max}-x_{min}) \in [0,1]$
  - Robusto $x' = (x - \text{mediana})/\text{IQR}$
  - Necesario: KNN, SVM, redes, regresión regularizada. **No** necesario: árboles y bosques.
- **Creación (Titanic):** `Title` (de Name), `FamilySize = SibSp + Parch + 1`, `IsAlone`, `Deck` (letra de Cabin), `HasCabin`, `FareBand`.
- **Selección:** **Filter** (correlación, info. mutua, χ²) · **Wrapper** (RFE, forward) · **Embedded** (Lasso, importancia en árboles).

---

## 7. Preprocesamiento y data leakage

**Data leakage:** el modelo usa en entrenamiento información que no tendrá al predecir. → métricas **optimistas**, falla en producción.

> ### Regla de oro: **split → `fit` solo con train → `transform` en train y test**

Qué aprende cada `fit` (y por eso no debe ver test): imputador (media), `OneHotEncoder` (categorías), `StandardScaler` (µ, σ), `MinMaxScaler` (min, max).

Fuentes de leakage típicas: imputar/escalar/codificar antes del split, seleccionar variables con test, duplicados entre train y test, sobremuestrear antes del split, variables que solo existen después del evento (**target leakage**).

### Flujo correcto (versión del profe, P1)

```python
# 1. Variable derivada fila a fila con valores ORIGINALES (antes de escalar). No aprende nada → válido antes del split
df["Ingreso_per_capita"] = df["Ingreso"] / df["Integrantes_hogar"]
X = df[["Edad", "Ciudad", "Ingreso", "Ingreso_per_capita"]]
y = df["Reingreso"]                                  # ¡y nunca dentro de X!

# 2. Split estratificado ANTES de cualquier fit
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.30, random_state=42, stratify=y)

# 3. Imputación aprendida solo con train
edad_mean = X_train["Edad"].mean()
X_train["Edad"] = X_train["Edad"].fillna(edad_mean)
X_test["Edad"]  = X_test["Edad"].fillna(edad_mean)

# 4. One-hot: fit en train, transform en ambos
encoder = OneHotEncoder(sparse_output=False, handle_unknown="ignore")
encoder.fit(X_train[["Ciudad"]])
ciudad_tr = encoder.transform(X_train[["Ciudad"]])
ciudad_te = encoder.transform(X_test[["Ciudad"]])

# 5. Scaler: fit en train, transform en ambos
num_cols = ["Edad", "Ingreso", "Ingreso_per_capita"]
scaler = StandardScaler().fit(X_train[num_cols])
X_train[num_cols] = scaler.transform(X_train[num_cols])
X_test[num_cols]  = scaler.transform(X_test[num_cols])
```

### Versión con Pipeline (más limpia)

```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder

pre = ColumnTransformer([
    ("num", Pipeline([("imp", SimpleImputer(strategy="mean")),
                      ("sc",  StandardScaler())]), num_cols),
    ("cat", OneHotEncoder(handle_unknown="ignore", sparse_output=False), ["Ciudad"]),
])
X_train_p = pre.fit_transform(X_train)
X_test_p  = pre.transform(X_test)
```

**Errores del examen original (P1):** fillna con media de todo (leakage) · encoder.fit con todo (leakage) · scaler.fit con todo (leakage) · per cápita con ingreso **ya escalado** (pierde sentido) · falta `stratify=y` (15 % positivos).

---

## 8. Métricas

### Matriz de confusión (filas = realidad, columnas = predicción)

| | Pred 0 | Pred 1 |
| --- | --- | --- |
| **Real 0** | TN | FP (falsa alarma) |
| **Real 1** | FN (se escapó) | TP |

$$\text{Accuracy} = \frac{TP+TN}{TP+TN+FP+FN} \qquad \text{Precision} = \frac{TP}{TP+FP} \qquad \text{Recall} = \frac{TP}{TP+FN}$$

$$F_1 = 2\cdot\frac{P\cdot R}{P+R} = \frac{2TP}{2TP+FP+FN} \qquad \text{Especificidad} = \frac{TN}{TN+FP}$$

- **Precision:** de los que marqué positivos, ¿cuántos lo eran? → pocas falsas alarmas.
- **Recall / sensibilidad:** de los positivos reales, ¿cuántos detecté? → pocos positivos perdidos.
- **Coherencia:** minimizar **FN → Recall**; minimizar **FP → Precision**; ambos → F1.
- **Trampa de la exactitud:** con desbalance, comparar contra el modelo que predice siempre la mayoritaria (Titanic 62 %; P5 90 %).
- Ninguna métrica pasa de 1.

**P5 (examen):** TN=175, FP=5, FN=12, TP=8 → Acc = 183/200 = **0.915**, Prec = 8/13 ≈ **0.615**, Rec = 8/20 = **0.40**.
Accuracy no sirve (90 % sanos: decir "sano" a todos da 0.90). Error más grave: **FN**. Priorizar **Recall**.

### Regresión

| Métrica | Qué mide |
| --- | --- |
| MAE | Error absoluto medio, en unidades del target |
| MSE | Error cuadrático medio, castiga errores grandes |
| RMSE | √MSE, regresa a las unidades del target |
| R² | Fracción de la varianza explicada |

---

## 9. Redes en Keras: capa de salida + loss

| Problema | Salida | Loss | `model.predict` devuelve → predicción |
| --- | --- | --- | --- |
| **Regresión** | 1 neurona, **lineal** (sin activación) | `mse` (o `mae`) | El valor continuo directo |
| **Binaria** | 1 neurona, **sigmoid** | `binary_crossentropy` | Probabilidad 0–1 → `(p >= 0.5)` |
| **Multiclase, etiquetas enteras** | K neuronas, **softmax** | `sparse_categorical_crossentropy` | K probs que suman 1 → `np.argmax(p, axis=1)` |
| **Multiclase, one-hot** | K neuronas, **softmax** | `categorical_crossentropy` | K probs → `np.argmax(p, axis=1)` |
| Multietiqueta (varias a la vez) | K neuronas, **sigmoid** | `binary_crossentropy` | `(p >= 0.5)` por columna |

- `sparse_` ⇔ etiquetas **enteras**; sin `sparse_` ⇔ **one-hot**.
- Nunca **ReLU** en la salida de un clasificador. Nunca **métricas** (accuracy, F1) ni **optimizadores** (adam) como loss.
- En binaria, `predict` **no** devuelve 0/1: devuelve probabilidad; la clase sale del umbral.

```python
model.compile(optimizer="adam", loss="...", metrics=["accuracy"])
```

---

## 10. CNN

```python
X_train = X_train.astype("float32") / 255.0                              # (1) [0,255] -> [0,1]
cnn = tf.keras.Sequential([
    tf.keras.layers.Input(shape=(32, 32, 3)),                            # (2) alto, ancho, CANALES (RGB=3, gris=1)
    tf.keras.layers.Conv2D(32, (3, 3), padding="same", activation="relu"),  # (3) "same" conserva tamaño ("valid" también vale)
    tf.keras.layers.MaxPool2D((2, 2)),                                   # (4) reduce a la mitad
    tf.keras.layers.Conv2D(64, (3, 3), padding="same", activation="relu"),
    tf.keras.layers.MaxPool2D((2, 2)),
    tf.keras.layers.Flatten(),                                           # (5) aplana para las Dense
    tf.keras.layers.Dense(64, activation="relu"),
    tf.keras.layers.Dense(5, activation="softmax"),                      # (6) 5 clases excluyentes
])
cnn.compile(optimizer="adam",
            loss="sparse_categorical_crossentropy",                      # (7) etiquetas enteras 0..4
            metrics=["accuracy"])
```

### Tamaños y parámetros

- Salida conv/pool: **valid** $\lfloor (n-k)/s \rfloor + 1$ · **same** $\lceil n/s \rceil$
- Parámetros Conv2D: $(k\cdot k\cdot C_{in} + 1)\cdot F$ · Dense: $(n_{in}+1)\cdot n_{out}$ · Pooling y Flatten: 0

| Capa | Salida | Parámetros |
| --- | --- | --- |
| Input | 32×32×3 | 0 |
| Conv2D 32 same | 32×32×32 | 896 |
| MaxPool | 16×16×32 | 0 |
| Conv2D 64 same | 16×16×64 | 18,496 |
| MaxPool | 8×8×64 | 0 |
| Flatten | 4096 | 0 |
| Dense 64 | 64 | 262,208 |
| Dense 5 | 5 | 325 |

### Ventajas de CNN vs. MLP con `Flatten()` directo

1. **Conserva la estructura espacial:** filtros aprenden patrones locales (bordes, texturas, formas) usando la vecindad; aplanar la destruye.
2. **Muchos menos parámetros:** pesos compartidos (el mismo filtro recorre la imagen) + pooling → menos costo y menos sobreajuste.
3. **Robustez a desplazamientos:** detecta el patrón en cualquier posición.

---

## 11. Overfitting, underfitting y callbacks

| Curvas | Diagnóstico | Acciones |
| --- | --- | --- |
| `loss` ↓ sigue bajando, `val_loss` ↓ y luego **↑** (brecha) | **Sobreajuste** (memoriza) | EarlyStopping / ModelCheckpoint, Dropout, L2, Data Augmentation, menos capacidad, más datos |
| Ambas **juntas pero altas y estancadas** | **Subajuste** (muy simple) | Más capas/neuronas/filtros, ajustar learning rate u optimizador, más épocas, feature engineering |
| Ambas bajas y juntas | Buen ajuste | — |
| Oscila / `nan` | LR muy alto | Bajar LR, `clipnorm`, revisar NaN en datos |

> "Curvas juntas" **no** significa buen modelo si las dos están altas.
> Curvas de aprendizaje (error vs. tamaño de train): brecha grande ⇒ sobreajuste; ambas altas ⇒ subajuste.

```python
from tensorflow.keras.callbacks import EarlyStopping, ModelCheckpoint, ReduceLROnPlateau

es  = EarlyStopping(monitor="val_loss", patience=5, restore_best_weights=True)
ck  = ModelCheckpoint("mejor.keras", monitor="val_loss", save_best_only=True)
rlr = ReduceLROnPlateau(monitor="val_loss", factor=0.5, patience=3, min_lr=1e-6)

model.fit(X_train, y_train, validation_split=0.2, epochs=50, callbacks=[es, ck, rlr])

# Regularización
tf.keras.layers.Dense(64, activation="relu", kernel_regularizer=tf.keras.regularizers.l2(1e-4))
tf.keras.layers.Dropout(0.3)
```

---

## 12. Transfer learning (MobileNetV2)

**Errores del examen (P7):**
1. **Dividir entre 255** → MobileNetV2 espera **[−1, 1]**, no [0, 1]. Usar `preprocess_input` o `Rescaling(1/127.5, offset=-1)`.
2. **Toda la red `trainable=True` desde la época 1 con lr = 1e-2** → cabeza aleatoria + LR alto = gradientes grandes que **destruyen los pesos preentrenados**; con 360 fotos, sobreajuste.
3. **`training=True` con batches de 16** → las capas **BatchNormalization** sobrescriben las estadísticas de ImageNet con valores ruidosos.

**Procedimiento correcto:**

```python
base = tf.keras.applications.MobileNetV2(input_shape=(224, 224, 3),
                                         include_top=False, weights="imagenet")
base.trainable = False                                   # FASE 1: base congelada

aug = tf.keras.Sequential([tf.keras.layers.RandomFlip("horizontal"),
                           tf.keras.layers.RandomRotation(0.1),
                           tf.keras.layers.RandomZoom(0.1)])

inputs = tf.keras.Input(shape=(224, 224, 3))
x = aug(inputs)
x = tf.keras.layers.Rescaling(1.0 / 127.5, offset=-1.0)(x)  # -> [-1, 1]  (o preprocess_input)
x = base(x, training=False)                              # BN en modo inferencia
x = tf.keras.layers.GlobalAveragePooling2D()(x)          # o Flatten (más params)
x = tf.keras.layers.Dropout(0.3)(x)
outputs = tf.keras.layers.Dense(6, activation="softmax")(x)
model = tf.keras.Model(inputs, outputs)

model.compile(optimizer=tf.keras.optimizers.Adam(1e-3),
              loss="sparse_categorical_crossentropy", metrics=["accuracy"])
model.fit(train_ds, validation_data=val_ds, epochs=20, callbacks=[es])

# FASE 2 (opcional): fine-tuning de las ÚLTIMAS capas
base.trainable = True
for layer in base.layers[:-30]:
    layer.trainable = False
model.compile(optimizer=tf.keras.optimizers.Adam(1e-5),   # RECOMPILAR con LR muy bajo
              loss="sparse_categorical_crossentropy", metrics=["accuracy"])
model.fit(train_ds, validation_data=val_ds, epochs=5, callbacks=[es])
```

Resumen: **augmentation + escala correcta → congelar y entrenar cabeza (1e-3) → descongelar últimas capas, `training=False`, recompilar (1e-5), pocas épocas.**

---

## 13. Arquitecturas: RNN, GAN, Siamesas

| Arquitectura | Entrada | Mecanismo clave | Uso |
| --- | --- | --- | --- |
| MLP | Vectores tabulares | Capas densas | Regresión/clasificación tabular |
| CNN | Imágenes / rejillas | Convoluciones locales | Visión, detección |
| Transformer | Texto / secuencias | **Autoatención** global | LLMs, traducción, documentos largos |
| RNN/LSTM/GRU | Secuencias / tiempo | Estado oculto $h_t$ + compuertas | Series de tiempo, IoT, ECG/EEG, audio streaming |
| GAN | Ruido z + datos reales | Juego G vs. D | Datos sintéticos, augmentation, super-resolución |
| Siamesa | Pares / tríos | Pesos compartidos + distancia | Rostros, firmas, duplicados, one-shot |

### RNN
$$h_t = \tanh(W_h h_{t-1} + W_x x_t + b), \qquad \hat y_t = g(W_y h_t)$$
- Mismos pesos en todos los pasos.
- Problema: gradiente que **se desvanece o explota** → olvida dependencias lejanas.
- **LSTM:** estado de celda + compuertas de **olvido, entrada y salida**. **GRU:** versión simplificada, menos parámetros, más rápida.
- vs. Transformers: RNN procesa paso a paso (poca paralelización); Transformer ve toda la secuencia con atención.
- **No usar** en: tabulares estáticos (MLP / XGBoost), textos muy largos (Transformer), imágenes sueltas (CNN).

### GAN (Goodfellow, 2014)
- **Generador G** (falsificador): ruido $z \sim \mathcal N(0,I)$ → muestra falsa $G(z)$.
- **Discriminador D** (detective): clasificador binario real vs. falso.

$$\min_G \max_D\ \mathbb E_{x\sim p_{datos}}[\log D(x)] + \mathbb E_{z\sim p_z}[\log(1 - D(G(z)))]$$

- Retos: **inestabilidad** (si D aprende muy rápido, G no recibe gradiente útil), **mode collapse** (G genera poca variedad).
- Variantes: **DCGAN** (convoluciones), **cGAN** (condicional a etiqueta), **CycleGAN / Pix2Pix** (imagen a imagen).
- Hoy destacan los modelos de difusión, pero las GAN generan en **un solo paso** (rápidas). Riesgo: deepfakes.

### Redes Siamesas
- Dos ramas **con pesos compartidos** $f_\theta$ → embeddings $v_1, v_2$ → distancia $d = \lVert v_1 - v_2\rVert_2$; $d < \tau$ ⇒ iguales.
- **Contrastive loss** (pares): acerca iguales, aleja distintos más allá de un margen m.
- **Triplet loss** (ancla A, positivo P, negativo N): $d(f(A), f(P)) + \alpha < d(f(A), f(N))$.
- Ventaja: **one-shot / few-shot learning**; agregar un usuario nuevo = guardar su embedding, sin reentrenar.
- Conviene cuando: clases enormes o dinámicas, 1–5 ejemplos por clase, la pregunta es "¿qué tan parecidos son A y B?".

### ¿Qué arquitectura elegirías?

| Problema | Arquitectura |
| --- | --- |
| Consumo eléctrico de mañana con los últimos 30 días | RNN / LSTM / GRU |
| ¿La firma del cheque coincide con la del contrato? | Siamesa |
| Imágenes sintéticas de fallas raras para balancear | GAN (cGAN / DCGAN) |
| Neumonía en radiografías | CNN + transfer learning |
| Reseñas largas con sarcasmo | Transformer |

---

## 14. El scaler al predecir

**Correcta: solo `transform` con el scaler ajustado en `X_train`.**

```python
x = scaler.transform(nueva_casa)     # ✅ Opción B
model.predict(x)
```

- ❌ `model.predict(nueva_casa)` → valores crudos (150, 4, 3) a una red que espera media 0, σ 1.
- ❌ `scaler.fit(nueva_casa)` → borra lo aprendido de train; con 1 dato µ = el dato y σ = 0 → `transform` da `[[0, 0, 0]]` siempre.
- Si también escalaste **y**: `scaler_y.inverse_transform(model.predict(scaler_X.transform(nueva)))`.

> `fit` = aprender (solo train) · `transform` = aplicar (train, test, producción) · `fit_transform` = ambas, solo en train.

---

## 15. Errores que el profe penaliza

- **P1:** dejar el split al final o mover solo el scaler (imputación y encoder siguen con fuga) · `transform` antes de `fit` · meter la `y` dentro de `X` · señalar líneas **sin explicar por qué** ni qué efecto tienen.
- **P2:** confundir nominal/ordinal y continua/discreta · eliminar el texto en vez de vectorizarlo · one-hot a una variable 0/1 · proponer "limpieza" (nulos, outliers) cuando piden codificar/escalar.
- **P3:** métricas u optimizadores como loss · ReLU en la salida · sigmoid/`binary_crossentropy` en multiclase · decir que `predict` devuelve 0/1 en binaria · probabilidades de ejemplo que **no suman 1**.
- **P4:** `shape=(32, 32)` sin canales · `relu` en la salida · `accuracy` como loss · `binary_` o `categorical_crossentropy` con etiquetas enteras.
- **P5:** denominadores mal (multiplicar, TP dos veces) · métricas > 1 · llamar FP a un FN · elegir FN como grave pero priorizar Precision · decir que accuracy no sirve **sin mencionar el desbalance**.
- **P6:** decir que el modelo B es bueno porque sus curvas van juntas · describir curvas **sin nombrar** el diagnóstico.
- **P7:** decir que el reescalado está mal **sin decir el rango correcto [−1, 1]** · no mencionar que 1e-2 es muy alto · culpar al tamaño o resolución de las imágenes.
- **Extra:** elegir C pensando que hay que ajustar el scaler a cada dato nuevo.