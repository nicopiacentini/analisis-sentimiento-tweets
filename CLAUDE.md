# TP1 — Ciencia de Datos (UTN, 2do cuatrimestre 2026)

> ## ⚠️ Este archivo está duplicado
>
> **`CLAUDE.md` y `AGENTS.md` son dos copias idénticas del mismo archivo.** Existen las dos porque cada
> herramienta lee un nombre distinto (Claude Code lee `CLAUDE.md`; Codex, Cursor y otros leen
> `AGENTS.md`), y no se usa un symlink porque en Windows no sobrevive al clon.
>
> **Toda edición a uno hay que replicarla en el otro, en el mismo commit.** No hay sincronización
> automática: si divergen, cada herramienta va a seguir reglas distintas y nadie se va a enterar.
> Verificación antes de commitear —no tiene que imprimir nada—:
>
> ```bash
> git diff --no-index CLAUDE.md AGENTS.md
> ```

Clasificación de sentimiento (3 clases) sobre tweets en español que hablan de inteligencia artificial.
Grupo 1.

- Consigna: [Consignas.pdf](Consignas.pdf) — **fuente de verdad** de qué se entrega y qué se evalúa.
- Entregable: [TP1_grupo_1.ipynb](TP1_grupo_1.ipynb).
- Dataset: [ia_tweets.csv](ia_tweets.csv), en la raíz del repo.
- Setup del entorno: [README.md](README.md).

## Rol de la IA en este TP

**La IA no escribe la base del trabajo.** El grupo construye el notebook a mano; la IA entra después,
como **refinadora**: evalúa lo que ya está escrito, lo testea y propone sugerencias. Las decisiones —y
el código que las implementa— son del grupo.

De ahí salen estas reglas, que están por encima de cualquier otra cosa en este archivo:

- **No escribir código del notebook sin que te lo pidan explícitamente.** Ante un "¿está bien esto?" la
  respuesta es un diagnóstico, no un reemplazo. Si el diagnóstico implica un cambio, se propone el
  cambio mínimo y se espera la decisión.
- **Explicar siempre el porqué.** Una sugerencia sin fundamento no sirve acá: lo que la cátedra evalúa
  son las decisiones y su justificación, no la cantidad de código.
- **Preferir lo simple y explicable a lo sofisticado.** La consigna es explícita: *"una solución generada
  automáticamente que no puedan explicar vale menos que una más simple que entiendan por completo"*, y
  *"durante la presentación se les van a hacer preguntas sobre cualquier parte del notebook, incluidas
  las que no hayan escrito ustedes"*. Una técnica que el grupo no pueda defender en la presentación es
  una mala sugerencia, por buena que sea la métrica.
- **Nada de mejoras de oficio**: ni refactors, ni renombres masivos, ni reescribir una celda que
  funciona porque hay una forma más elegante.
- **Declarar el uso de IA es obligatorio.** La consigna pide una sección al final del notebook que
  indique en qué partes del proceso se usó IA generativa y con qué fin. Cada vez que la IA toque algo
  que termine en el entregable, corresponde una línea ahí. Mantener esa sección al día es parte del
  trabajo, no un trámite del final.

Lo que sí se espera de la IA, en orden de utilidad: encontrar errores y fragilidades en el código del
grupo; correr chequeos sobre datos y resultados (leakage, baselines, sanity checks); proponer
alternativas con sus contras; y ayudar a redactar justificaciones que el grupo ya decidió.

## Entregable

1. **Un `.ipynb`** con: análisis exploratorio, preprocesamiento del texto, ingeniería de features,
   entrenamiento de modelos, evaluación de resultados, conclusiones y la sección de declaración de uso
   de IA. Con explicaciones claras de cada decisión.
2. **Una presentación de 20 minutos**: cómo abordaron el problema, hallazgos del dataset, qué decisiones
   tomaron, qué funcionó mejor (y qué probaron), qué mejorarían.

**Run All es una condición dura de la consigna**: el notebook tiene que correr entero, de cero y en
orden, en un kernel limpio. Implica tres cosas concretas:

- Ninguna celda puede depender de una variable definida más abajo.
- `ia_tweets.csv` se lee con **ruta relativa** desde la raíz del repo, nunca con una ruta absoluta de
  una máquina.
- Nada puede tardar tanto que nadie lo corra. Ojo con `GridSearchCV` sobre `SVC` con una matriz TF-IDF.

## Entorno

**Local, no Colab**: Python 3.13.15 en `.venv`, VSCode con el kernel del venv. El setup completo (uv,
venv, librerías, `nbstripout`, `nbdime`) está en el [README.md](README.md) y no se repite acá. Tres
cosas que importan para trabajar:

- Correr Python con el intérprete del venv (`.venv/Scripts/python.exe` en Windows) o con el venv
  activado. El Python del sistema no tiene pandas instalado.
- Librería nueva en el notebook → línea nueva en `requirements.txt` con la versión exacta.
- `nbstripout` limpia los outputs al commitear: lo que se ve en la máquina propia **no** es lo que hay
  en git. Un notebook que se ve completo localmente puede estar sin ejecutar en el repo.

## Idioma y tono

Todo el contenido —markdown, comentarios, nombres de variables, prints— va en **español rioplatense**,
con tono de informe técnico universitario: claro y ordenado, **sin tono de tutorial** ni explicaciones
didácticas. El README ya está escrito así; mantener esa voz.

## El problema

Predecir `polarity` (`P` / `N` / `NEU`) de un tweet a partir de su texto y de los metadatos disponibles.

### Dataset: `ia_tweets.csv`

**4038 filas × 14 columnas, sin valores faltantes.**

| Columna | Qué es | Nota |
|---|---|---|
| `ID` | Identificador de fila | 4038 únicos; no es feature |
| `text` | Texto del tweet | La variable principal. 3981 únicos |
| `polarity` | **Target**: `P`, `N`, `NEU` | 3 clases, desbalanceado |
| `favorite_count`, `retweet_count` | Métricas de interacción | La consigna pide mirar distribución y outliers |
| `user_followers_count`, `user_friends_count`, `user_favourites_count`, `user_statuses_count` | Metadatos numéricos del autor | Enteros, de escalas muy dispares entre sí |
| `user_verified`, `user_has_extended_profile`, `user_default_profile` | Flags del autor | Binarias 0/1 |
| `user_is_translator`, `user_protected` | Flags del autor | **Constantes en 0** en las 4038 filas |

Hechos ya verificados sobre el dataset (medidos, no supuestos):

- **Desbalance fuerte**: `NEU` 2689 (66,6 %), `P` 757 (18,7 %), `N` 592 (14,7 %). La consecuencia directa
  y la más fácil de pasar por alto: **una accuracy de 0,666 es exactamente el puntaje de un modelo que
  predice siempre `NEU`.** Cualquier modelo que ronde ese número hay que sospecharlo antes de festejarlo.
- `user_is_translator` y `user_protected` **no varían**: no aportan información. Conviene decirlo en el
  EDA y dejarlas afuera, en vez de que entren al modelo sin que nadie las mire.
- **57 textos duplicados** (3981 textos únicos sobre 4038 filas).
- **Cero nulos en todas las columnas.** El análisis de faltantes que pide la consigna va a dar vacío: se
  reporta que no hay y se sigue.

### Lo que pide la consigna, etapa por etapa

- **Exploración**: cuántos tweets por clase, si está balanceado y cómo afecta eso al entrenamiento;
  cuántas filas, qué columnas, qué tipos, si hay faltantes.
- **Análisis de variables**: distribución de `favorite_count` y `retweet_count`, si los tweets positivos
  reciben más interacción que los negativos, si hay outliers.
- **Ingeniería de features**: features nuevas derivadas del texto (longitud, cantidad de hashtags,
  cantidad de menciones, las que se les ocurran), **con la justificación de por qué podrían servir**.
- **Preprocesamiento de texto**: decidir, antes de vectorizar, qué se hace con URLs, hashtags, menciones
  `@usuario` y emojis — eliminar, transformar, convertir en feature o dejar tal cual. La consigna pide
  la reflexión explícita, no sólo el resultado.
- **Modelado**: varios clasificadores (Gaussian Naive Bayes, Logistic Regression, Decision Tree, Random
  Forest, SVM, o los que quieran), investigando qué hiperparámetros ajustar en cada uno. La consigna
  marca explícitamente que recuerden cómo escala SVM con la cantidad de features en representaciones de
  texto.
- **Evaluación**: elegir y justificar qué métrica optimizar, teniendo en cuenta que es **multiclase**;
  comparar el desempeño de los modelos.

## Criterios técnicos

### Métrica y baseline

Multiclase y desbalanceado: la accuracy sola esconde el problema (ver arriba: 0,666 gratis prediciendo
siempre `NEU`). El default razonable es **macro-F1**, que pondera las tres clases igual, con la matriz de
confusión 3×3 al lado para ver qué clase se está perdiendo. La elección es del grupo y hay que
justificarla — es parte de lo que se evalúa.

Cualquiera sea la métrica elegida, **el punto de comparación es un baseline explícito**, no cero:
`DummyClassifier(strategy='most_frequent')` y un TF-IDF + Logistic Regression sin tunear. Un modelo
complejo que no le gana a eso es un hallazgo para el informe, no algo para esconder.

### Leakage

Un pipeline con leakage no tira error: devuelve métricas, y **mejores**. Los tres lugares donde aparece
en este TP:

1. **Vectorizador fuera del `Pipeline`.** Un `TfidfVectorizer` o `CountVectorizer` fiteado sobre todo el
   dataset antes del split arma el vocabulario y los IDF con palabras del test. Va **adentro** del
   `Pipeline`, para que `cross_val_score` y `GridSearchCV` lo fiteen fold por fold.
2. **Escalado fuera del `Pipeline`.** Mismo problema con `StandardScaler` sobre las columnas numéricas.
3. **Duplicados.** Con 57 textos repetidos, el mismo tweet puede caer en train y en test. Si se
   deduplica, se deduplica **antes** del split.

El split va **estratificado** (`stratify=y`) por el desbalance, y con `random_state` fijo.

### Qué está prohibido

- Prohibido elegir la semilla que da el resultado lindo. Se fija una vez, antes de ver los resultados.
- Prohibido reportar como resultado final la métrica del modelo **medida sobre el mismo set con el que
  se lo eligió**. `GridSearchCV` elige por CV dentro de train; el test se toca una sola vez, al final.
- Prohibido silenciar con `try/except` un error que aparece al correr una celda para que el Run All
  llegue hasta el final.
- Ningún chequeo vale por "no tiró excepción": tiene que afirmar sobre un valor. Un pipeline que corre
  entero y clasifica todo como `NEU` es el escenario esperado, no el raro.
- Si un resultado parece demasiado bueno, el primer sospechoso es el pipeline, no la suerte.

## Estado actual del notebook

Hoy [TP1_grupo_1.ipynb](TP1_grupo_1.ipynb) es un andamiaje, no el TP: seis celdas con material de
ejemplo, todavía sin adaptar al dataset de tweets.

- La celda *"Elementos necesarios"* arma un `ColumnTransformer` con columnas del **Titanic de seaborn**
  (`sex`, `embarked`, `who`, `age`, `fare`, `sibsp`, `parch`). Ninguna de esas columnas existe en
  `ia_tweets.csv`: es una plantilla a reemplazar.
- `evaluate_model(...)` es la "mega función" que hace GridSearch y arma seis gráficos (matriz de
  confusión, ROC, precision-recall, métricas vs. threshold, curva de aprendizaje, curva de complejidad).

Cosas detectadas ahí que **se reportan y no se tocan** — las resuelve el grupo cuando llegue a esa parte:

- `evaluate_model` está escrita para **clasificación binaria**: `predict_proba(X_test)[:, 1]`,
  `roc_curve` y `precision_recall_curve` asumen dos clases. Con las tres de `polarity` hay que decidir
  qué se hace (one-vs-rest, quedarse con la matriz de confusión 3×3, etc.).
- El `param_grid` usa `'classifiermax_depth'` y `'classifiermin_samples_split'`: les faltan los dos
  guiones bajos del separador de sklearn (`classifier__max_depth`). Tal como está, `GridSearchCV` corta
  con `ValueError: Invalid parameter`.
- En esa misma celda, el `Pipeline(...)` se arma antes de definir `preprocessor`, y hay una línea de
  texto suelta (`DecisionTreeClasifier -> cambiar por clasificador a usar`) en medio del código. La celda
  no corre: son notas.
- `evaluate_model` toma `X`, `y`, `X_train`, `y_train`, `X_test` e `y_test` de variables globales.
- Sobre el SVM que la consigna marca: `SVC` con kernel RBF sobre una matriz TF-IDF de miles de columnas
  escala mal. La alternativa es `LinearSVC`, pero **no tiene `predict_proba`**, así que rompe
  `evaluate_model` tal como está escrita hoy.

## Convenciones del notebook

- Secciones numeradas en markdown, siguiendo el orden de la consigna: contexto → EDA → análisis de
  variables → preprocesamiento de texto → ingeniería de features → modelado → evaluación → conclusiones
  → declaración de uso de IA.
- **Cada decisión va con una celda markdown corta que la justifica**: feature nueva, qué se hizo con
  URLs / hashtags / menciones / emojis, hiperparámetros, métrica elegida. Es lo que se evalúa y lo que
  se va a preguntar en la presentación.
- No inventar datos. Si falta un dato, se adopta un supuesto razonable y se lo deja **explicitado** en el
  notebook, con su justificación.
- Semilla fija (`random_state`) en el split, en los modelos y en la CV.
- Imports en una sola celda, arriba de todo.
- Si una sección depende de otra todavía no implementada, dejarla preparada con un bloque explícito y un
  comentario de qué falta — no vacía ni silenciosamente rota, porque tiene que sobrevivir al Run All.

## Reglas de trabajo

### Canario

Empezar cada respuesta nombrando **en qué sección del TP se está trabajando**: `[EDA]`,
`[Preprocesamiento]`, `[Features]`, `[Modelado]`, `[Evaluación]`, `[Documentación]`. Cuando el gesto
desaparece, es señal de que este archivo dejó de pesar en el contexto y conviene abrir sesión nueva.

### Objetivo verificable antes de arrancar

Traducir la tarea a algo chequeable antes de escribir la primera línea. "Mejorar el preprocesamiento" no
es un objetivo; "el macro-F1 de TF-IDF + Logistic Regression medido por CV sobre train, contra el del
`DummyClassifier`, con la matriz de confusión de las tres clases" sí. Para tareas de varios pasos, plan
corto con la verificación de cada paso.

### Cambios quirúrgicos

Son cuatro personas sobre un mismo notebook, donde un reformateo cosmético cambia el `.ipynb` entero y
hace incomparable el diff. Además, cada uno tiene que poder defender lo suyo en la presentación.

- No reordenar, renumerar ni reformatear celdas adyacentes al cambio.
- No reescribir la redacción de celdas markdown que escribió otro integrante.
- Si aparece código muerto o restos de la plantilla del Titanic, **mencionarlo — no borrarlo**.
- Limpiar sólo lo que el propio cambio dejó huérfano (imports, variables sin uso).
- `git pull` antes de empezar; commit chico apenas se termina un bloque (sección 5 del README).

### Tiers de modelo al delegar

Al delegar en un subagente, `model` explícito siempre:

- `haiku` — lo mecánico: contar clases, extraer tablas, renombrar columnas, chequeos de formato.
- `sonnet` — default.
- `opus` — lo genuinamente difícil: diagnosticar leakage, diseñar la estrategia de features de texto,
  explicar por qué un modelo pierde contra el baseline.

Ante la duda entre dos tiers, el más barato y escalar si falla; una tarea que ya se sabe difícil va al de
arriba de entrada.

## Pendientes / decisiones abiertas

- Qué se hace con URLs, hashtags, menciones y emojis: eliminar, transformar, o convertir en feature.
- Representación del texto: BoW vs. TF-IDF, n-gramas, `min_df` / `max_features`, y si se usa spaCy
  (`es_core_news_sm`, ya está en `requirements.txt`) para lematizar o sólo para stopwords.
- Cómo se combinan texto y metadatos en un mismo `ColumnTransformer`.
- Qué se hace con el desbalance: `class_weight='balanced'`, resampleo, o nada más que elegir bien la
  métrica.
- Métrica a optimizar, decidida y justificada.
- Qué se hace con los 57 textos duplicados.
- Versionar `ia_tweets.csv` y `Consignas.pdf`: hoy no están commiteados, `.gitignore` no los excluye y el
  README ya sacó la regla de "no commitear datasets pesados". El dataset pesa 918 KB y el notebook lo
  necesita para el Run All, así que lo razonable es commitearlo.
- `CLAUDE-Simu.md` es el archivo de otro TP y quedó suelto en esta carpeta: moverlo o borrarlo.
- Reparto de secciones entre los cuatro integrantes.
