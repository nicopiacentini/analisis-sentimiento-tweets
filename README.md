> **Copia pública** del TP1 de Ciencia de Datos (UTN FRBA, 2do cuatrimestre 2026), hecho en grupo (Grupo 1). El repositorio original del grupo es privado.

# TP-CienciaDeDatos

TP1 - Grupo 1. El trabajo vive en [`TP1_grupo_1.ipynb`](TP1_grupo_1.ipynb).

Para arrancar de cero, seguí las secciones en orden: 1 (Python), 2 (venv),
3 (librerías), 4 (herramientas de git). La 5 son las reglas para commitear.

---

## 1. Instalar Python 3.13.15

Todo el grupo usa **Python 3.13.15**, fijo. El notebook anda en cualquier 3.12 a
3.14 (numpy 2.5 pide `>=3.12`, spaCy declara `<3.15`), pero si cada uno corre una
versión distinta aparecen diferencias molestas de reproducir.

3.13 todavía recibe bugfixes, así que python.org **sí** publica instalador
(`python-3.13.15-amd64.exe`) y bajarlo de ahí es una vía perfectamente válida. Lo
que sigue usa `uv` porque fija el patch exacto con un solo comando, igual en
Windows, macOS y Linux, sin tener que buscar el instalador correcto:

```bash
pip install uv
python -m uv python install 3.13.15
```

Verificá que quedó instalado:

```bash
python -m uv python list --only-installed
```

Tiene que aparecer una línea con `3.13.15`.

> Si ya tenés un 3.13.15 instalado por otro lado (el instalador de python.org,
> pyenv, el package manager de tu distro), saltá directo a la sección 2: `uv venv`
> lo detecta solo y no baja nada.

---

## 2. Crear el venv

Parado en la carpeta del repo (con `uv` instalado, para elegir la versión en vez de usar "el que tengas en PATH"):

```bash
python -m uv venv --python 3.13.15 --seed .venv
```

El `--seed` es importante: sin él, uv arma el venv **sin pip adentro** y el
`pip install` de la sección 3 te va a agarrar el pip global en vez del del entorno.

Después activalo:

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Confirmá que estás parado en el entorno correcto:

```bash
python --version
```

Tiene que decir `Python 3.13.15`. Si dice otra cosa, el venv no está activado.

La carpeta `.venv/` no se commitea: es tuya y pesa cientos de megas.

---

## 3. Instalar las librerías

Con el venv **activado**:

```bash
pip install -r requirements.txt
```

El modelo de lenguaje de spaCy en español (`es_core_news_sm`) no viene en el paquete
y no está en PyPI, así que `requirements.txt` lo instala desde su release de GitHub.
No hace falta correr `python -m spacy download` aparte.

El modelo de ironía de pysentimiento (`robertuito-irony`, unos 435 MB) tampoco viene
en el paquete: se descarga solo de Hugging Face la primera vez que se corre el notebook,
así que esa primera corrida necesita internet.

Eso deja instalado, todo fijado a la última versión estable:

| Librería | Versión | Para qué |
| --- | --- | --- |
| numpy | 2.5.3 | arrays y cálculo numérico |
| pandas | 3.0.6 | carga y manipulación del dataset |
| matplotlib | 3.11.2 | gráficos base |
| seaborn | 0.13.2 | gráficos estadísticos |
| scikit-learn | 1.9.1 | modelos, pipelines y métricas |
| spaCy | 3.8.16 | procesamiento de texto |
| es_core_news_sm | 3.8.0 | modelo de spaCy para español |
| pysentimiento | 0.7.3 | detección de ironía (feature `prob_ironia`) |
| transformers | 5.22.1 | ejecuta el modelo de ironía de pysentimiento |
| torch | 2.15.0 | ejecuta el modelo de ironía de pysentimiento |
| ipykernel | 7.3.0 | kernel que ejecuta el notebook |
| nbstripout | 0.9.1 | limpia outputs al commitear (sección 4) |
| nbdime | 4.0.4 | diffs de notebook legibles (sección 4) |

Las últimas dos son herramientas de git, no librerías del notebook. Instalarlas
**no alcanza**: guardan su configuración en `.git/config`, que no se clona, así que
hay que configurarlas una vez por clon (sección 4).

En VSCode, arriba a la derecha del notebook elegí el kernel del `.venv`. Si preferís
correr `jupyter notebook` a mano, sumá también `pip install notebook`.

> **Ojo con pandas 3.x:** cambió el dtype de strings por defecto, copy-on-write
> ahora es obligatorio y se cayeron APIs viejas (`applymap` pasó a ser `map`).
> Si seguís un tutorial escrito para pandas 2.x, algunas cosas se comportan
> distinto.

Si agregás una librería nueva al notebook, sumala también a `requirements.txt` con
su versión exacta (la sacás con `pip freeze`), así al resto no le explota al abrirlo.

---

## 4. Configurar nbstripout y nbdime

Las dos ya vienen instaladas por el `requirements.txt`. Lo que falta es activarlas
en **tu** clon, con el venv activado y parado en la carpeta del repo.

### 4.1 nbstripout (obligatorio)

Los notebooks guardan los resultados de cada celda (tablas, gráficos, imágenes en
base64) **adentro del archivo `.ipynb`**. Sin esto, con solo abrir y ejecutar el
notebook git cree que cambiaron miles de líneas, y cada merge termina en conflicto.

`nbstripout` limpia esos outputs en el momento de commitear. El archivo en tu compu
queda intacto — seguís viendo tus gráficos en VSCode/Jupyter — pero lo que sube a
git va limpio.

```bash
python -m nbstripout --install
git config --local filter.nbstripout.extrakeys "metadata.kernelspec metadata.language_info.version metadata.vscode cell.metadata.vscode"
```

La segunda línea es importante: sin ella, el notebook se lleva al commit el nombre
de **tu** kernel y **tu** versión de Python (`display_name: tp-cds-313`, etc.). Como
cada uno arma el venv en su máquina, eso solo genera conflictos.

> El `.gitattributes` ya está en el repo, así que **no** hace falta pasarle
> `--attributes`. Pero el filtro en sí se escribe en `.git/config`, que no se
> clona: por eso cada uno lo tiene que correr en su máquina.

**Verificá que quedó andando:**

```bash
git config --local --get filter.nbstripout.clean
```

Tiene que imprimir algo terminado en `-m nbstripout`. Si no imprime nada, el filtro
no está puesto y tus commits van a ensuciar el notebook.

### 4.2 nbdime (opcional, pero recomendado)

`nbstripout` achica el diff; `nbdime` lo hace *entendible*: en vez de JSON crudo,
`git diff` te muestra qué celda cambió y qué líneas de código, y además da un merge
driver que resuelve solo varios conflictos de notebook.

```bash
python -m nbdime config-git --enable
git checkout .gitattributes
```

El `git checkout` del final no es opcional: `config-git --enable` agrega sus propias
líneas al `.gitattributes`, que en este repo **ya están**. Sin ese paso te quedan
duplicadas y el archivo se vuelve confuso.

Para que el diff no te muestre ruido de metadata ni los IDs de celda:

```bash
git config --local diff.jupyternotebook.command "git-nbdiffdriver diff -M -I"
```

En Windows, si al hacer `git diff` te aparece `git-nbdiffdriver: command not found`,
es que la carpeta `Scripts` de pip no está en el PATH. La ruta suele ser
`C:\Users\<usuario>\AppData\Roaming\Python\Python3XX\Scripts`. Poné la ruta completa
al `.exe` en el comando:

```bash
git config --local diff.jupyternotebook.command "\"C:/Users/<usuario>/AppData/Roaming/Python/Python3XX/Scripts/git-nbdiffdriver.exe\" diff -M -I"
```

**Ojo: el paso 4.1 deja a nbdime sin efecto.** `nbstripout --install` no toca solo
`.git/config`: también escribe una línea propia en `.git/info/attributes`.

```
*.ipynb diff=ipynb
```

Ese archivo tiene **más prioridad** que el `.gitattributes` del repo, así que le gana
a `*.ipynb diff=jupyternotebook` y `git diff` te sigue mostrando JSON crudo por más
que hayas hecho todo lo de esta sección. Verificá cuál driver está ganando:

```bash
git check-attr diff -- TP1_grupo_1.ipynb
```

Si responde `diff: ipynb`, nbdime no está actuando. Borrá **esa sola línea** de
`.git/info/attributes` (las de `filter=nbstripout` dejalas, esas sí hacen falta) y
volvé a correr el comando: tiene que decir `diff: jupyternotebook`. Recién ahí
`git diff` te muestra `## modified /cells/0/source:` en vez del JSON.

Si no lo activás no se rompe nada: git ignora en silencio las líneas del
`.gitattributes` que apuntan a un driver que no existe.

---

## 5. Reglas de commits

Aun con nbstripout, los `.ipynb` son JSON: si dos personas tocan **la misma celda**
al mismo tiempo, el conflicto se resuelve a mano y es incómodo. Para evitarlo:

- Avisar en el grupo qué sección está tocando cada uno.
- `git pull` antes de empezar a trabajar, siempre.
- Commit apenas terminás un bloque, en vez de acumular cambios de días.
- Commits chicos y con mensaje claro de qué parte del TP tocaste.
- No commitear `.venv/`.
