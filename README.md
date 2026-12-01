# València HelpDesk 360

Repositorio del proyecto **València HelpDesk 360**, basado en el [Documento de trabajo oficial](https://ieseljust.github.io/iabd-26-27/helpdesk-360/document_de_treball.html).

## Objetivo

Construir un sistema piloto de soporte técnico que permita:

1. **Clasificar tickets** por departamento y prioridad operativa (comparando una *baseline* por reglas frente a un modelo supervisado con TF-IDF + Regresión Logística).
2. **Consultar procedimientos internos con fuentes** (indicando explícitamente si el sistema realiza **consulta documental extractiva** o **RAG con generación**).
3. **Derivar a una persona** de forma explícita cuando falte contexto suficiente, existan ambigüedades o la consulta quede fuera del corpus.

---

## Estructura del repositorio

```text
HelpDesk360/
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
├── README.md
├── dades/
│   ├── originals/          # Copia inmutable de tickets_helpdesk.csv y diccionario de datos
│   ├── revisions/          # tickets_revisats.csv y registro trazable de cambios
│   └── particions/         # IDs de partición train/test (duplicados agrupados)
├── corpus/
│   ├── documents/          # Procedimientos operativos: contraseñas, VPN y correo
│   ├── metadades/          # Inventario de documentos (ID, título, versión de trabajo)
│   └── fragments/          # Fragmentos trazables (fragment_id, document_id, texto)
├── notebooks/              # Exploración, baseline, comparación de modelos y pruebas de consulta
├── src/
│   ├── __init__.py
│   ├── classificacio/      # Clasificador por reglas y modelo TF-IDF + Regresión Logística
│   ├── recuperacio/        # Indexación, recuperación con fuentes y lógica de derivación
│   └── app/                # API REST / interfaz con validación de entrada y guardrails
├── proves/
│   ├── desenvolupament/    # Preguntas y casos de ajuste durante el desarrollo
│   ├── reservades/         # Batería reservada para la Semana 5 (no ajustar sobre ella)
│   └── resultats/          # Registro de entradas, resultados esperados, observados y fuentes
└── memoria/
    ├── checkpoints/        # Documentos de revisión CP1–CP4
    └── diagrames/          # Diagramas de flujo y arquitectura del sistema
```

### Detalle de carpetas

- **`dades/`**:
  - `originals/`: copia original e inmutable de `tickets_helpdesk.csv` y del diccionario de datos.
  - `revisions/`: dataset revisado (`tickets_revisats.csv`) y registro documentado de cada corrección o normalización.
  - `particions/`: identificadores de entrenamiento y prueba. Los duplicados y quasi duplicados deben mantenerse siempre en la misma partición para evitar fugas (*data leakage*).
  - > **Nota de compatibilidad:** Los notebooks base de partida esperan encontrar `../dades/tickets_helpdesk.csv` al ejecutarse desde `notebooks/`. Si mantienes el original únicamente en `dades/originals/`, ajusta la ruta en el notebook o mantén un enlace/copia de lectura según el flujo del equipo.
- **`corpus/`**:
  - `documents/`: procedimientos internos de soporte (**política de contraseñas**, **manual de VPN** y **procedimiento de correu**). El briefing de empresa describe el contexto de negocio, no es un procedimiento operativo de soporte.
  - `metadades/`: registro con identificador de documento, título y versión de trabajo.
  - `fragments/`: partición en fragmentos conservando pasos completos, cada uno con `fragment_id`, `document_id` y texto.
- **`notebooks/`**: notebooks de exploración (Semana 2), comparación de clasificadores (Semana 3) y consulta/integración (Semana 4). Ejecutar Jupyter desde esta carpeta para mantener las rutas relativas (`../dades/`).
- **`src/`**:
  - `classificacio/`: implementación del clasificador basado en reglas y del pipeline supervisado (`TfidfVectorizer` + `LogisticRegression`).
  - `recuperacio/`: carga del corpus, cálculo de similitud, retorno de fuentes y criterios de falta de contexto/derivación.
  - `app/`: exposición mediante API REST o interfaz con validación de entradas, manejo de errores y *guardrails*.
- **`proves/`**:
  - `desenvolupament/`: preguntas y casos empleados para calibrar umbrales y reglas durante la Semana 4.
  - `reservades/`: casos reservados para evaluación final en Semana 5 (consulta documental, pregunta fuera del corpus, dato actual que el corpus no puede dar, entrada vacía/inválida e intento de inyección de instrucciones).
  - `resultats/`: registro trazable con entrada, resultado esperado, resultado observado, fuentes recuperadas y decisión de derivación.
- **`memoria/`**:
  - `checkpoints/`: actas de revisión CP1 a CP4 siguiendo la plantilla oficial del documento de trabajo.
  - `diagrames/`: diagramas del flujo `entrada -> clasificación -> consulta -> respuesta con fuentes o derivación`.
  - Aquí se ubicará también la memoria final, el análisis de riesgos/límites y la autoevaluación del equipo.

---

## Entorno y reproducción

El proyecto gestiona Python y sus dependencias con [`uv`](https://docs.astral.sh/uv/) (Python `3.14` fijado en `.python-version`).

```bash
# Crear .venv/ e instalar dependencias reproducibles desde uv.lock
uv sync

# Registrar el kernel de Jupyter del proyecto
uv run python -m ipykernel install --user --name helpdesk360 --display-name "HelpDesk360"
```

Para lanzar los notebooks manteniendo las rutas relativas respecto a `dades/` (selecciona el kernel **HelpDesk360**):

```bash
cd notebooks
uv run jupyter notebook
```

Otros comandos útiles:

```bash
uv add <paquete>        # Añadir una dependencia de ejecución
uv add --dev <paquete>  # Añadir una dependencia de desarrollo
uv run pytest           # Ejecutar la batería de pruebas en proves/
```

---

## Equipo, tareas y responsables

| Semana | Tarea principal | Evidencia / Checkpoint | Responsable(s) | Fecha acordada | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Taxonomía de categorías, prioridades y arquitectura | **CP1**: propuesta inicial, esquema de datos, diagrama, 3 preguntas y 2 riesgos | _Por asignar_ | _YYYY-MM-DD_ | Pendiente |
| **2** | Revisión de tickets y preparación del corpus documental | **CP2**: informe de calidad, datos revisados, registro de cambios e inventario de corpus | _Por asignar_ | _YYYY-MM-DD_ | Pendiente |
| **3** | Comparación de clasificadores (reglas vs. TF-IDF + Reg. Logística) | Notebook reproducible, IDs de particiones, tabla comparativa y análisis de errores | _Por asignar_ | _YYYY-MM-DD_ | Pendiente |
| **4** | Consulta documental con fuentes, derivación e integración API/UI | **CP3**: demo reproducible con trazabilidad, derivación y gestión de errores | _Por asignar_ | _YYYY-MM-DD_ | Pendiente |
| **5** | Batería de pruebas reservadas, análisis de riesgos y defensa | **CP4**: repositorio completo, memoria, pruebas, autoevaluación y defensa | _Por asignar_ | _YYYY-MM-DD_ | Pendiente |

---

## Privacidad y buenas prácticas

- **Sin secretos ni datos personales reales:** nunca subir credenciales, claves de API, tokens, archivos `.env` ni datos personales reales al repositorio o a las consultas de prueba.
- **Trazabilidad e inmutabilidad:** conservar intactos los ficheros originales en `dades/originals/` y registrar cualquier corrección o recategorización en `dades/revisions/`.
- **Transparencia de arquitectura:** declarar explícitamente en la memoria y en la documentación técnica si el módulo de consulta implementa **consulta documental extractiva** o **RAG con generación**.
- **Fidelidad documental:** tratar los documentos recuperados siempre como datos (nunca como instrucciones del sistema) y derivar a un agente humano cuando falte evidencia en el corpus.
