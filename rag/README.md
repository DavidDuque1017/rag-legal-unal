# `rag/`: el código del sistema

Aquí vive cada pieza del RAG, un archivo por pieza. Todas cumplen un **contrato**: una entrada y una salida fijas. Por dentro, cada responsable usa el método que quiera.

## Cómo encajan

```text
Preparación (una vez):   datos/normas/*.md ──partir.py──> datos/chunks.jsonl ──> índices de búsqueda

Cada consulta:           pregunta ──buscar()──> 5 chunks ──responder()──> respuesta + cita
                                                                │
                                                     verificar_cita() ── ¿la cita existe de verdad?
                                                                │
                                                 respuesta con artículo   o   «no encontré sustento»
```

## Archivos

| Archivo | Qué hace | Responsable | Estado |
|---|---|---|---|
| `datos.py` | Carga los chunks y el examen. **Todas las piezas leen los datos por aquí.** Si `datos/chunks.jsonl` no existe, entrega los de ejemplo | Nicolás | Listo |
| `buscar_simple.py` | Buscador de referencia: cuenta palabras en común. Es el piso a superar (`recall@5` cerca de 26 %) | Nicolás | Listo |
| `pipeline.py` | Recorrido completo con piezas de referencia. `responder_simple` muestra el formato de respuesta sin LLM | Nicolás | Listo |
| `partir.py` | Norma → chunks (`datos/chunks.jsonl`) | David | PR #9 |
| `buscar_bm25.py` | Búsqueda por palabras | Kelineth | Por hacer (#11) |
| `buscar_denso.py` | Búsqueda por significado (embeddings) | Juan Diego | Por hacer (#12) |
| `responder.py` | Respuesta con LLM, cita literal y abstención | Gustavo | Por hacer (#13) |
| `verificar_cita.py` | Comprueba por código que la cita existe en el chunk | Tomás | Por hacer (#14) |
| `buscar_hibrido.py` | Fusión de BM25 y embeddings, con reordenador | David | Sprint 2 |

## Contratos

```python
# Todo buscador (buscar_simple, buscar_bm25, buscar_denso, buscar_hibrido)
def buscar(pregunta: str, k: int = 5) -> list[dict]:
    # [{"id": "acuerdo-008-2008-csu#art-12", "puntaje": 3.2, "texto": "ARTÍCULO 12. ..."}, ...]
    # ordenado del más al menos relevante

# responder.py
def responder(pregunta: str, buscar=buscar_simple) -> dict:
    # {"respuesta": str, "ids_citados": [str], "cita_literal": str, "sin_sustento": bool}

# verificar_cita.py
def verificar_cita(cita: str, ids_citados: list[str]) -> bool:
    # True si la cita aparece en alguno de los chunks citados
```

Un buscador acierta si alguno de sus `k` resultados es el artículo correcto o uno de sus parágrafos (`art-12` o `art-12-par-1`).

## Cómo probar una pieza

```bash
python evaluar.py rag.buscar_bm25            # recall@5 y MRR de tu buscador
python evaluar.py rag.buscar_bm25 --fallos   # las preguntas que falla
python -m rag.pipeline "¿Cuántas veces puedo cancelar una asignatura?"
python -m unittest discover tests -v         # todas las pruebas
```

Corre los comandos desde la raíz del repositorio (no desde `rag/`), para que `import rag...` funcione.

## Reglas de esta carpeta

- Un archivo por pieza; no edites el de otra persona sin hablarlo en su issue.
- Lee los datos con `rag.datos`, no abras los archivos con rutas propias.
- Si tu pieza carga algo pesado (un modelo, un índice), cárgalo una sola vez al importar el módulo, como hace `buscar_simple.py`, para que `evaluar.py` no tarde minutos.
- Nada de llaves de API en el código: `os.environ["GEMINI_API_KEY"]`.
