# Sprint 1, cierre (24 al 27 de noviembre)

El sprint 1 arrancó el 13-11 y se pausó por la situación de la U. Lo cerramos este **viernes 27 de noviembre a las 8 p. m.** La demo de la primera versión sigue el **viernes 11 de diciembre**.

- **Meta:** que entre una pregunta y salga una respuesta con el artículo citado y comprobado, y saber con números cuántas acierta.
- **Corpus:** solo el Estatuto Estudiantil (Acuerdo 008 de 2008), en [`datos/normas/acuerdo-008-2008-csu.md`](../datos/normas/acuerdo-008-2008-csu.md).
- **Examen:** [`datos/preguntas.jsonl`](../datos/preguntas.jsonl), 73 preguntas (58 con sustento y 15 sin él).
- **Tablero:** https://github.com/users/Mr-Percival/projects/1
- **Cómo se entrega:** [`CONTRIBUTING.md`](../CONTRIBUTING.md), con los comandos de git paso a paso.

## Índice

| Persona | Pieza | Issue | Archivo que entregas |
|---|---|---|---|
| David | Partidor (ajuste) | [#10](https://github.com/Mr-Percival/rag-legal-unal/issues/10) y PR [#9](https://github.com/Mr-Percival/rag-legal-unal/pull/9) | `rag/partir.py`, `datos/chunks.jsonl`, `tests/test_partir.py` |
| Kelineth | Búsqueda BM25 | [#11](https://github.com/Mr-Percival/rag-legal-unal/issues/11) | `rag/buscar_bm25.py` |
| Juan Diego | Búsqueda por embeddings | [#12](https://github.com/Mr-Percival/rag-legal-unal/issues/12) | `rag/buscar_denso.py` |
| Gustavo | Respuesta con cita | [#13](https://github.com/Mr-Percival/rag-legal-unal/issues/13) | `rag/responder.py` |
| Tomás | Verificador de citas | [#14](https://github.com/Mr-Percival/rag-legal-unal/issues/14) | `rag/verificar_cita.py` |
| Ramon | Diagramas y tablero | [#15](https://github.com/Mr-Percival/rag-legal-unal/issues/15) | `docs/flujos/ingesta.md`, `docs/flujos/consulta.md` |
| Nicolás | Ensamble y medición | [#16](https://github.com/Mr-Percival/rag-legal-unal/issues/16) | `evaluar.py`, `datos/preguntas.jsonl` |

**Ninguna pieza depende de otra.** Si necesitas los chunks y el partidor no ha llegado, `rag.datos.cargar_chunks()` te da los de ejemplo. Si necesitas un buscador y el tuyo no es de búsqueda, usa `rag.buscar_simple`.

## Lo que hacen todos, en orden

1. **Lee tu sección** de esta guía y tu issue. Si algo no se entiende, pregúntalo como comentario en tu issue (así la respuesta queda para todos).
2. **Mueve tu tarjeta** del tablero de *Por hacer* a *En curso*.
3. **Prepara tu copia** del repositorio (rama o *fork*): ver [`CONTRIBUTING.md`](../CONTRIBUTING.md), paso 1.
4. **Corre lo que ya existe** para entender dónde encaja tu pieza:
   ```bash
   python evaluar.py rag.buscar_simple            # el número a superar: recall@5 cerca de 26 %
   python evaluar.py rag.buscar_simple --fallos   # qué preguntas falla y por qué
   python -m rag.pipeline "¿Puedo aplazar el semestre?"   # el recorrido completo con piezas de referencia
   ```
5. **Construye tu pieza** cumpliendo el contrato (abajo). Por dentro, el método y la herramienta los escoges tú.
6. **Escribe al menos una prueba** en `tests/test_<tu_pieza>.py`.
7. **Mide** con `evaluar.py` (si tu pieza busca) o con tu prueba (si no).
8. **Abre el PR** con la plantilla y `Cierra #<tu issue>`, y mueve la tarjeta a *En revisión*.
9. **El viernes** muestras tu pieza corriendo y tu número en 5 minutos.

---

## David · Partidor (issue #10, PR #9)

**Qué es:** el partidor recorta la norma en chunks, uno por artículo o parágrafo, con su etiqueta (norma, jerarquía, enlace, vigencia). Todo lo demás busca y cita sobre esos chunks.

**Lo que ya hiciste:** el PR #9. Se probó el 24-11: 19 pruebas en verde, 90 chunks y `recall@5` = 25,9 % con `buscar_simple` sobre tus chunks.

**Lo que falta:**
- Dos artículos quedaron de más de 3.000 caracteres sin partir. Pártelos por parágrafo o numeral y **repite el encabezado del artículo** en cada pedazo («ARTÍCULO 15. …»), para que el pedazo se entienda solo.
- Los `id` de los pedazos siguen la regla del contrato: `acuerdo-008-2008-csu#art-15-par-1` (así `evaluar.py` cuenta el acierto aunque salga un parágrafo).
- Revisa a fondo el código que generó la IA: el viernes te pueden preguntar cualquier línea.

**Hecho cuando:**
- Ningún chunk pasa de unos 1.500 caracteres.
- Tus pruebas siguen en verde: la norma se reconstruye desde los chunks sin perder ni duplicar texto.
- `python evaluar.py rag.buscar_simple` no baja con tus chunks frente a los de ejemplo.

**Cómo se corre:** `python -m rag.partir` (genera `datos/chunks.jsonl`) y `python -m unittest tests.test_partir -v`.

## Kelineth · Búsqueda BM25 (issue #11)

**Qué es:** buscar por palabras, como un Ctrl+F con puntaje. BM25 premia los chunks que comparten palabras con la pregunta, sobre todo las palabras raras («P.A.P.A.», «doble titulación»).

**Contrato** (en `rag/buscar_bm25.py`):

```python
def buscar(pregunta: str, k: int = 5) -> list[dict]:
    # devuelve [{"id": ..., "puntaje": ..., "texto": ...}], del más al menos relevante
```

**Hecho cuando:**
- `python evaluar.py rag.buscar_bm25` supera a `rag.buscar_simple` en `recall@5`.
- Comparas al menos dos formas de preparar el texto (por ejemplo, con y sin tildes, con raíces o lemas, quitando palabras vacías) y dices cuál quedó y por qué, con el número.

**Para empezar:** la librería `bm25s`. Lee `rag/buscar_simple.py`: son 20 líneas que ya cumplen el contrato; tu archivo tiene la misma forma.

**Después (27-11 al 4-12):** ampliar el corpus con las demás normas de pregrado y el calendario académico.

## Juan Diego · Búsqueda por embeddings (issue #12)

**Qué es:** buscar por significado. Cada texto se vuelve un vector y los que significan lo mismo quedan cerca, aunque no compartan palabras («¿me pueden echar por malas notas?» encuentra «pérdida de la calidad de estudiante»).

**Contrato** (en `rag/buscar_denso.py`): el mismo `buscar(pregunta, k)` de BM25.

**Hecho cuando:**
- `python evaluar.py rag.buscar_denso` supera a `rag.buscar_simple` en `recall@5`.
- Comparas al menos dos modelos de embeddings y justificas el que escoges (acierto, tamaño, velocidad).

**Para empezar:** `sentence-transformers` con un modelo multilingüe (`intfloat/multilingual-e5-small` o `-base`, `BAAI/bge-m3`, `Qwen/Qwen3-Embedding-0.6B`). El corpus es pequeño: NumPy basta como índice (similitud coseno), no hace falta una base vectorial. Ojo: los modelos e5 piden los prefijos `query: ` y `passage: `.

**No subas** los vectores calculados ni los modelos descargados al repositorio: se calculan al correr.

**Después:** prompt, abstención y la versión 2 del verificador.

## Gustavo · Respuesta con cita (issue #13)

**Qué es:** la parte que habla. Recibe la pregunta, pide los 5 mejores chunks al buscador y le pide a un LLM que responda **solo** con eso, copiando la frase exacta que lo sustenta. Si no hay sustento, se abstiene.

**Contrato** (en `rag/responder.py`):

```python
from rag.buscar_simple import buscar as buscar_simple

def responder(pregunta: str, buscar=buscar_simple) -> dict:
    # {"respuesta": str, "ids_citados": [str], "cita_literal": str, "sin_sustento": bool}
```

Recibe el buscador como parámetro: hoy usas `buscar_simple` y el viernes se le pasa el mejor. Guíate por `responder_simple` en `rag/pipeline.py`, que ya devuelve este formato sin LLM.

**Hecho cuando:**
- Responde con un LLM a partir de los 5 chunks y devuelve el formato del contrato.
- En las 15 preguntas sin sustento del examen (`"tiene_sustento": false`), reportas en cuántas se abstuvo.
- En las preguntas con sustento, reportas en cuántas la cita literal aparece de verdad en el chunk citado (si el verificador de Tomás no ha llegado, compruébalo con un `in` simple).

**Para empezar:** la API gratuita de Gemini (Google AI Studio) o de Groq, pidiendo salida en JSON. **La llave va en una variable de entorno** (`GEMINI_API_KEY` o `GROQ_API_KEY`), nunca en el código.

**Después:** análisis de errores (las 3 causas que más fallos explican).

## Tomás · Verificador de citas (issue #14)

**Qué es:** el control antifraude. El LLM dice «copié esta frase del artículo 12»; tu código comprueba que la frase esté de verdad en ese chunk. Si no está, el modelo se la inventó y la respuesta no debe salir.

**Contrato** (en `rag/verificar_cita.py`):

```python
def verificar_cita(cita: str, ids_citados: list[str]) -> bool:
    # True si la cita literal aparece en alguno de los chunks citados
```

Los chunks se leen con `rag.datos.cargar_chunks()`; búscalos por su `id`.

**Hecho cuando:**
- Se comprueba con código, no con un modelo.
- Tolera diferencias que no cambian el texto (espacios, saltos de línea, mayúsculas, comillas rectas o tipográficas) y no tolera palabras cambiadas, agregadas o quitadas.
- Hay pruebas en `tests/test_verificar_cita.py` con casos que deben pasar y casos que no (por ejemplo, la cita con un número cambiado: «tres (3) créditos» por «cuatro (4) créditos»).
- Una cita vacía o un id que no existe devuelven `False`, sin error.

**Para empezar:** `rag/datos.py`, `rag/pipeline.py` y el [README](../README.md) para ver el proyecto completo.

**Después:** partidor v2: anteponer a cada chunk su contexto (norma, capítulo, artículo) y medir si sube `recall@5`.

## Ramon · Diagramas y tablero (issue #15)

**Qué es:** el plano del sistema. Dos diagramas de secuencia en Mermaid (GitHub los dibuja solos dentro de un bloque ` ```mermaid `).

**Entregas:**
1. `docs/flujos/ingesta.md`: tu diagrama de ingesta, con dos ajustes: las normas **se guardan a mano** en `datos/normas/` (el Régimen Legal tiene verificación anti-robots, no se descargan por código) y la rama de OCR queda como opcional (hoy las normas se guardan como texto).
2. `docs/flujos/consulta.md`: pregunta → `buscar(pregunta, k)` → `responder(pregunta, buscar)` → `verificar_cita(cita, ids)` → respuesta con cita, o «no encontré sustento». Con los nombres y formatos de los contratos de esta guía.
3. Mantener el tablero al día: que cada pieza esté en su columna y que lo nuevo tenga su issue.

**Hecho cuando:** los dos diagramas se ven en GitHub y coinciden con los contratos.

**Después:** reingesta reproducible: un comando que reconstruye chunks e índices desde `datos/normas/`.

## Nicolás · Ensamble y medición (issue #16)

- Revisar y unir los PR.
- Escribir las respuestas de referencia de las 8 preguntas reales (issues con la etiqueta `pregunta`).
- Dejar `evaluar.py` midiendo todos los buscadores y las respuestas, para que el viernes un comando imprima el número de cada pieza.

---

## Lo que viene

| Fechas | Meta |
|---|---|
| 27-11 al 4-12 | Sprints 2 y 3 juntos: más normas y calendario, búsqueda híbrida, abstención y verificador v2, chunks con contexto, reingesta, interfaz desplegada y prueba con 5 estudiantes |
| 4-12 al 11-12 | Solo corregir los 3 fallos principales, medición final y demo |

El reparto de esas semanas se confirma el viernes 27.
