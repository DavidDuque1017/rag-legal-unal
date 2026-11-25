# `datos/`: el material del RAG

| Ruta | Qué es | Quién lo toca |
|---|---|---|
| `normas/` | El corpus: una norma por archivo Markdown, con su ficha arriba. Es la «base de datos» de donde sale todo | Nicolás (y quien amplíe el corpus) |
| `chunks.jsonl` | La salida del partidor: las normas recortadas en chunks. Se **genera** con `python -m rag.partir`; no se edita a mano | David (partidor) |
| `ejemplo/chunks.jsonl` | 62 artículos del Estatuto partidos de forma simple, para trabajar sin esperar al partidor | Nadie: es de referencia |
| `preguntas.jsonl` | El examen: 73 preguntas con el artículo correcto de cada una | Nicolás; todos pueden proponer preguntas |

Los archivos se leen siempre con `rag.datos.cargar_chunks()` y `rag.datos.cargar_preguntas()`.

## `chunks.jsonl`

Un chunk por línea, en JSON:

```json
{"id": "acuerdo-008-2008-csu#art-12", "norma": "Acuerdo 008 de 2008 del CSU", "articulo": "Artículo 12", "jerarquia": "Capítulo II > Artículo 12", "texto": "ARTÍCULO 12. ...", "enlace": "https://legal.unal.edu.co/...", "vigente": "sí", "modificado_por": []}
```

- `id`: `<norma>#art-<n>`; un parágrafo agrega `-par-<n>` (`acuerdo-008-2008-csu#art-12-par-1`). Debe ser único.
- `texto`: lo que se busca y se cita. Literal, tal como está en la norma.
- El resto son metadatos para mostrar la fuente y la vigencia.

## `preguntas.jsonl`

Una pregunta por línea:

```json
{"id": "s001", "pregunta": "¿Cuántas veces puedo cancelar una asignatura?", "ids_correctos": ["acuerdo-008-2008-csu#art-15"], "respuesta_referencia": "...", "tiene_sustento": true}
```

- `ids_correctos`: los artículos donde está la respuesta.
- `tiene_sustento: false` marca preguntas que la normativa no responde: ahí el sistema debe abstenerse. `evaluar.py` las salta al medir la búsqueda.
- ¿Una pregunta hizo fallar tu pieza y no está en el examen? Agrégala en tu PR con su `id` siguiente.
