# NovaDB

**Motor de memoria semántica jerárquica para agentes de IA.**

NovaDB guarda recuerdos como nodos con embeddings, los organiza en tres capas (MACRO, MEDIO y MEMORIA) y los persiste en un archivo local. Un servidor MCP expone esa memoria a agentes compatibles, y MindReader la muestra como un grafo 3D en el navegador.

Este repositorio es un monorepo en Python: motor de memoria, servidor MCP y visualizador. Está pensado para que un agente pueda **memorizar**, **recordar por significado** y **reorganizar** conocimiento a largo plazo.

![MindReader mostrando el grafo 3D de NovaDB](docs/mindreader.png)

*MindReader: grafo de fuerzas 3D con nodos MACRO, MEDIO y MEMORIA. Captura local con un grafo de demostración.*

## Qué demuestra este proyecto

- Embeddings de texto con Gemini (`gemini-embedding-001`, 768 dimensiones) o con el modelo local `all-MiniLM-L6-v2` (384 dimensiones).
- Búsqueda por similitud coseno y ruteo jerárquico MACRO → MEDIO → MEMORIA.
- Consolidación en dos fases: el motor **propone** grupos de memorias huérfanas y un agente (o una persona) **ejecuta** el nombre del nodo MEDIO.
- Persistencia en JSON o MessagePack, con validación de dimensiones al recargar.
- Servidor MCP con herramientas de memoria, contexto, sistema y administración.
- Visualizador MindReader: API FastAPI + interfaz Astro/React con `react-force-graph-3d`.

## Requisitos

- Python 3.10 o superior (`requires-python` en `pyproject.toml`)
- Git
- [uv](https://docs.astral.sh/uv/) (recomendado) o `pip` + `venv`
- Node.js y npm, solo si vas a levantar el frontend de MindReader

## Inicio rápido

El clon crea la carpeta `NovaDB`. En sistemas de archivos sensibles a mayúsculas hay que entrar con ese mismo nombre.

### Opción A — `uv` (recomendada)

Instala `uv` una vez:

```bash
# Linux / macOS / WSL
curl -LsSf https://astral.sh/uv/install.sh | sh
```

```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Clona el repositorio e instala el motor, los extras y el servidor MCP:

```bash
git clone https://github.com/risaavedraf/NovaDB.git
cd NovaDB

# --all-packages instala también novadb-mcp
# --extra all instala embeddings locales, MCP y el backend de MindReader
uv sync --all-packages --extra all

# El servidor MCP importa mcp.server.fastmcp (API de mcp 1.x).
# Una resolución actual de mcp>=1.0.0 instala mcp 2.x, que ya no expone FastMCP.
uv pip install "mcp<2"

cp .env.example .env      # Linux / macOS / WSL
# En Windows PowerShell: Copy-Item .env.example .env
```

`GEMINI_API_KEY` es opcional. Si no hay clave, NovaDB intenta el embedder local.

Comprueba la instalación:

```bash
uv run python -c "from novadb.novadb import NovaDB; print('NovaDB OK')"
```

### Opción B — `pip` + `venv`

```bash
git clone https://github.com/risaavedraf/NovaDB.git
cd NovaDB

python -m venv venv
source venv/bin/activate        # Linux / WSL / macOS
# Windows PowerShell: .\venv\Scripts\activate

pip install -e ".[all]"
pip install -e ./novadb-mcp
pip install "mcp<2"

cp .env.example .env            # Linux / macOS / WSL
# Windows PowerShell: Copy-Item .env.example .env
```

`pip install -e ".[all]"` instala el paquete `novadb` con extras locales, MCP y visualización. El servidor vive en el paquete aparte `novadb-mcp`.

## Conectar un agente por MCP

El servidor se ejecuta como módulo `novadb_mcp.server`. Sustituye `/ruta/absoluta/a/NovaDB` por la ruta real del clon.

Si usas Gemini, define `GEMINI_API_KEY` en el entorno del proceso. El embedder también llama a `load_dotenv()`. La ruta por defecto de la base MCP es `NOVADB_PATH` (si no está definida: `nova_production.msgpack`).

### OpenCode

OpenCode usa `"type": "local"` y un **arreglo** en `command`.

Edita `opencode.json`:

```json
{
  "mcp": {
    "novadb": {
      "type": "local",
      "command": [
        "uv",
        "run",
        "--project", "/ruta/absoluta/a/NovaDB",
        "-m", "novadb_mcp.server"
      ]
    }
  }
}
```

### Clientes MCP estándar (Claude Desktop y similares)

Estos clientes usan `mcpServers`, un `command` en texto y un arreglo `args`.

```json
{
  "mcpServers": {
    "novadb": {
      "command": "uv",
      "args": [
        "run",
        "--project", "/ruta/absoluta/a/NovaDB",
        "-m", "novadb_mcp.server"
      ]
    }
  }
}
```

Si instalaste con `pip` + `venv`, apunta `command` al Python del entorno:

- Linux / macOS: `/ruta/absoluta/a/NovaDB/venv/bin/python`
- Windows: `/ruta/absoluta/a/NovaDB/venv/Scripts/python.exe`

y usa `args`: `["-m", "novadb_mcp.server"]`.

Herramientas registradas en el servidor:

| Grupo | Herramientas |
|-------|----------------|
| Memoria | `memorizar`, `recordar`, `obtener`, `olvidar` |
| Contexto | `reflejar`, `actualizar`, `conectar` |
| Sistema | `analizar`, `consolidar_proponer`, `consolidar_ejecutar`, `rebalancear`, `fisionar` |
| Administración | `guardar`, `cargar`, `exportar` |

Más detalle: [`novadb-mcp/README.md`](novadb-mcp/README.md) y [`docs/mcp_tools.md`](docs/mcp_tools.md).

## MindReader — visualizador 3D

MindReader lee un archivo MessagePack y dibuja el grafo en el navegador. El backend busca primero `db/nova_production.msgpack`; si no existe, usa `e2e_test_db.msgpack` en la raíz. Si ninguno existe, NovaDB arranca con un grafo vacío.

Hace falta haber instalado el extra de visualización (`fastapi` y `uvicorn`), incluido en `--extra all` o en `.[all]`.

### Terminal 1 — backend

Desde la raíz del monorepo.

Linux / macOS / WSL, con `uv`:

```bash
uv run python -m uvicorn mind-reader.api:app --host 127.0.0.1 --port 8000 --reload
```

Linux / macOS / WSL, con `venv`:

```bash
./venv/bin/python -m uvicorn mind-reader.api:app --host 127.0.0.1 --port 8000 --reload
```

Windows PowerShell, con `venv`:

```powershell
.\venv\Scripts\python.exe -m uvicorn mind-reader.api:app --host 127.0.0.1 --port 8000 --reload
```

Windows PowerShell, con `uv`:

```powershell
uv run python -m uvicorn mind-reader.api:app --host 127.0.0.1 --port 8000 --reload
```

La API queda en `http://127.0.0.1:8000`. El frontend pide `GET /api/graph` y `GET /api/node/{id}`.

### Terminal 2 — frontend

El código de la interfaz está en [`mind-reader/web/`](mind-reader/web/): Astro, React y `react-force-graph-3d`.

En este repositorio, `mind-reader/web/package.json` no está versionado: el `.gitignore` de la raíz ignora `*.json`. Por eso `npm install` falla en un clon limpio. Cuando ese archivo esté presente:

```bash
cd mind-reader/web
npm install
npm run dev
```

Astro sirve la interfaz en `http://localhost:4321`.

## Estructura del monorepo

| Ruta | Contenido |
|------|-----------|
| [`novadb/`](novadb/) | Motor: nodos, grafo, embeddings, búsqueda, consolidación, persistencia |
| [`novadb-mcp/`](novadb-mcp/) | Servidor MCP (`novadb_mcp`) |
| [`mind-reader/`](mind-reader/) | API FastAPI y frontend 3D |
| [`docs/`](docs/) | Arquitectura, funcionamiento, herramientas MCP y material de presentación |
| [`scripts/`](scripts/) | Utilidades, incluida la carga de un grafo de demostración para el visor |
| [`.env.example`](.env.example) | Variables opcionales (`GEMINI_API_KEY`, `NOVADB_PATH`, host y puerto de MindReader) |

Documentación útil para revisar el diseño:

- [`docs/how_it_works.md`](docs/how_it_works.md) — capas, consolidación y persistencia
- [`docs/architecture.md`](docs/architecture.md) — diagrama del monorepo
- [`novadb/API.md`](novadb/API.md) — API pública de la clase `NovaDB`
- [`novadb/README.md`](novadb/README.md) — notas del motor

## Arquitectura

Cada nodo tiene texto, vector, tipo y enlaces (`padres`, `hijos`, `vecinos`, `conexiones`).

1. **MEMORIA:** hecho o fragmento concreto.
2. **MEDIO:** grupo de memorias relacionadas.
3. **MACRO:** contexto amplio (un proyecto, un tema, una persona).

Al insertar, NovaDB vectoriza el texto y lo ancla al MEDIO o MACRO más similar si la similitud alcanza `umbral_padre` (0.70 en el constructor de `NovaDB`; el servidor MCP usa 0.50). Las memorias sin padre MEDIO quedan huérfanas.

**Consolidación en dos fases**

- `consolidar_proponer`: agrupa huérfanas con similitud coseno ≥ 0.82 y **no modifica** la base. Devuelve ids y un nombre sugerido.
- `consolidar_ejecutar`: crea el nodo MEDIO con el nombre recibido, cuelga las memorias y lo conecta al MACRO más similar.

`fisionar` divide un MEDIO sobrecargado en varios nodos MEDIO con K-Means.

La relevancia de cada nodo decae con el tiempo y sube cuando se consulta. `rebalancear` reorganiza el grafo usando esa relevancia.

## Modelos de embedding

| Modo | Modelo | Dimensiones | Requisito |
|------|--------|-------------|-----------|
| Gemini (si hay clave y el cliente arranca) | `gemini-embedding-001` | 768 | `GEMINI_API_KEY` y `google-genai` |
| Local (respaldo) | `all-MiniLM-L6-v2` | 384 | extra `local` (`sentence-transformers`) |

Si `GeminiEmbedder` falla (por ejemplo, sin clave), NovaDB registra el aviso y usa `LocalEmbedder`.

Una base creada con un embedder **no se puede cargar** con otro de distintas dimensiones. Al abrir el archivo, el motor compara las dimensiones guardadas y lanza `IncompatibleEmbedderError` si no coinciden.

## Estado del proyecto

Versión declarada del paquete `novadb`: **1.1.0**. Versión del servidor MCP: **1.0.0**.

Implementado en este repositorio:

- Motor con jerarquía de 3 capas, búsqueda por similitud, decaimiento temporal y persistencia JSON/MessagePack
- Consolidación en dos fases y mitosis K-Means de nodos MEDIO
- Servidor MCP con las herramientas listadas arriba
- MindReader: API de lectura y visor 3D

## Licencia

[MIT](LICENSE) · Copyright (c) 2026 risaavedraf
