# Hello AI — Guías del repositorio

Este repositorio contiene materiales y notebooks de la unidad "IA en el Aula — Nivel Avanzado". Aquí encontrarás una descripción de cada guía, sus objetivos y aprendizajes generales, y pasos claros para instalar y ejecutar las guías en Windows PowerShell dentro de un entorno virtual (venv).

## Estructura relevante

- `hello_ai/`

  - `hello_ai.py` — script de ejemplo que usa la API de OpenAI (cliente `openai` moderno) y carga variables con `python-dotenv`.
  - `.env` — (no subido) archivo para la clave `OPENAI_API_KEY`.
  - `venv/` — entorno virtual local (si ya existe).

- `hello_ai_vscode/`
  - `setup_hello_ai.ipynb` — Guía de instalación y primeros pasos. Explica cómo instalar dependencias, preparar `.env` y hacer las primeras peticiones a la API.
  - `Guia3_IntroAPIsAI_Notebook.ipynb` — Introducción a las APIs de modelos de lenguaje. Objetivo: entender parámetros clave (`temperature`, `max_tokens`, `messages`, etc.) y buenas prácticas para prompts y respuestas estructuradas (JSON).
  - `Guia4_Introduccion_LangChain_OpenAI.ipynb` — Introducción a LangChain con OpenAI. Objetivo: aprender chains, prompts, memoria y ejemplos de encadenamiento para asistentes educativos.
  - `Guia5_HuggingFace_Intro.ipynb` — Introducción práctica a Hugging Face. Objetivo: entender `transformers`, `datasets`, `tokenizers`, pipelines, embeddings y opciones local vs remoto.
  - `hello_ai.ipynb` — Notebook complementario con ejemplos pequeños (inicialización del cliente y llamadas de ejemplo).

---

## Objetivos y aprendizajes por guía (resumen)

- `setup_hello_ai.ipynb`

  - Objetivos: configurar el entorno, instalar dependencias básicas (`openai`, `python-dotenv`), y preparar variables de entorno. Enseña cómo inicializar el cliente y ejecutar la primera solicitud.
  - Aprendizajes generales: cómo almacenar la clave en `.env`, cargarla con `python-dotenv`, y buenas prácticas para parámetros de la API.

- `Guia3_IntroAPIsAI_Notebook.ipynb`

  - Objetivos: comprender los parámetros más importantes de una consulta a un LLM (model, messages, temperature, max_tokens, top_p, stop, penalizaciones) y practicar con ejemplos y ejercicios.
  - Aprendizajes generales: control de creatividad/precisión, generación estructurada (JSON), manejo de errores comunes (401, rate-limit) y plantillas reutilizables para peticiones.

- `Guia4_Introduccion_LangChain_OpenAI.ipynb`

  - Objetivos: presentar LangChain, su modelo de cadenas (chains), prompt templates, memoria conversacional y cómo integrar LangChain con OpenAI.
  - Aprendizajes generales: construcción de prompt chains, encadenamiento de pasos, añadir memoria (ConversationBuffer), y patrones para crear asistentes educativos con RAG en pasos posteriores.

- `Guia5_HuggingFace_Intro.ipynb`

  - Objetivos: introducir el ecosistema Hugging Face, `transformers`, `datasets`, `tokenizers`, uso de `pipeline`, carga de modelos y embeddings.
  - Aprendizajes generales: diferencias entre ejecución local y remota (Inference API), tokenización, inference con `pipeline` y `AutoModel`, creación de embeddings y su uso para búsqueda semántica y RAG.

- `hello_ai.py` y `hello_ai.ipynb`
  - Objetivos: ejemplos mínimos para inicializar cliente OpenAI y ejecutar llamadas sencillas (saludo creativo, variación por `temperature`).
  - Aprendizajes generales: plantilla de uso rápido, cómo imprimir respuestas y comparar resultados con distintos `temperature`.

---

## Requisitos mínimos

- Python 3.10+ recomendado.
- Conexión a Internet para descargar paquetes y para llamar a APIs o descargar modelos (si se usa ejecución remota).
- Claves/credenciales:
  - `OPENAI_API_KEY` — requerida para las guías que usan OpenAI.
  - `HF_TOKEN` (opcional) — para llamadas a la Inference API de Hugging Face si necesita autenticación.

---

## Instalación (desde Windows PowerShell)

1. Crear y activar un entorno virtual (en la carpeta del repositorio):

```powershell
# Desde la raíz del proyecto (donde está README.md)
python -m venv .venv
# Activar el venv en PowerShell
.\.venv\Scripts\Activate.ps1
# Verificar (opcional)
python --version
```

Si PowerShell bloquea la ejecución de scripts al activar, puede ejecutar (con privilegios) `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` para permitir activar el venv con scripts locales.

2. Instalar dependencias por necesidades (recomendado instalar lo básico y luego añadir según la guía que vayas a ejecutar).

Dependencias mínimas para las guías de OpenAI / setup:

```powershell
pip install --upgrade pip
pip install openai python-dotenv
```

Dependencias para LangChain (Guía 4):

```powershell
pip install langchain langchain-openai
```

Dependencias para Hugging Face (Guía 5, local):

```powershell
pip install transformers datasets huggingface_hub tokenizers
# Si usas PyTorch (recomendado para transformers localmente) instálalo según tu plataforma.
# Instalar CPU-only PyTorch (ejemplo genérico):
pip install torch
```

Nota: `torch` puede requerir una instalación específica (CUDA) según tu GPU. Si no tienes GPU o deseas evitar problemas, instala la versión CPU-only indicada en la documentación de PyTorch.

3. (Opcional) Crear un archivo `requirements.txt` con las librerías que uses más frecuentemente. Ejemplo:

```
openai
python-dotenv
langchain
langchain-openai
transformers
datasets
huggingface_hub
tokenizers
torch
```

E instalar todo con:

```powershell
pip install -r requirements.txt
```

---

## Preparar variables de entorno

Crea un archivo `.env` en la carpeta donde ejecutarás los scripts/notebooks e incluye al menos:

```
OPENAI_API_KEY=tu_clave_openai_aqui
# (opcional) HF_TOKEN=tu_token_huggingface_aqui
```

Nunca subas tu `.env` a repositorios públicos.

En notebooks y scripts se usa `python-dotenv` para cargar estas variables (ej. `load_dotenv()`).

---

## Cómo ejecutar cada guía

1. Ejecutar el script `hello_ai/hello_ai.py` (ejemplo rápido):

```powershell
# Activar venv si no está activo
.\.venv\Scripts\Activate.ps1
# Desde la carpeta hello_ai
cd .\hello_ai
python hello_ai.py
```

Asegúrate de tener `OPENAI_API_KEY` en `.env` dentro de `hello_ai/` o en variables de entorno del sistema.

2. Abrir y ejecutar los notebooks (VSCode / Jupyter):

- Con Jupyter Notebook / Lab:

```powershell
# Activar venv
.\.venv\Scripts\Activate.ps1
pip install jupyterlab notebook ipykernel
# (opcional) registrar kernel del venv para usarlo en notebooks
python -m ipykernel install --user --name=hello_ai_venv
# Lanzar JupyterLab o Notebook
jupyter lab
# o
jupyter notebook
```

- Con VSCode: abre la carpeta del proyecto (`code .`), selecciona el kernel del venv en la esquina superior derecha del notebook y ejecuta las celdas.

3. Ejecución específica por guía

- `setup_hello_ai.ipynb` — Ejecuta las celdas en orden; contiene instrucciones para instalación en la primera sección y cómo inicializar el cliente OpenAI.

- `Guia3_IntroAPIsAI_Notebook.ipynb` — Ejecuta después de haber instalado `openai` y `python-dotenv`. Contiene ejemplos para experimentar con `temperature`, `max_tokens` y plantillas JSON.

- `Guia4_Introduccion_LangChain_OpenAI.ipynb` — Requiere `langchain` y `langchain-openai`. Crea/activa el venv, instala paquetes y ejecuta las celdas; asegúrate de tener `OPENAI_API_KEY` disponible.

- `Guia5_HuggingFace_Intro.ipynb` — Requiere `transformers`, `datasets`, `huggingface_hub`, `tokenizers` y `torch` para ejecutar localmente. Alternativamente, usa la Inference API de HF (requiere `HF_TOKEN`) si no quieres descargar modelos.

---

## Consejos y buenas prácticas

- Mantén la clave `OPENAI_API_KEY` fuera del código; usa `.env` y `python-dotenv`.
- Empieza probando con valores pequeños de `temperature` cuando necesites respuestas deterministas.
- Para notebooks grandes, registra el kernel del venv para que las celdas usen el entorno correcto.
- Si trabajas con Hugging Face y careces de GPU, usa modelos pequeños (ej. `all-MiniLM-L6-v2` para embeddings o `distilbert` para clasificación).
- Documenta versiones de paquetes (añade `requirements.txt` con versiones fijadas) para reproducibilidad en clase.

---

## Recursos

- Documentación OpenAI: https://platform.openai.com/docs
- LangChain: https://langchain.com
- Hugging Face: https://huggingface.co/docs
