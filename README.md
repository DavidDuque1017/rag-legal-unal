# RAG Legal UNAL

Proyecto del **Semillero AtarraIA (Redes Neuronales)** de la Universidad Nacional de Colombia, sede Medellín.

Vamos a construir un sistema al que le preguntes por la normativa de la UNAL (acuerdos, resoluciones, estatutos y reglamentos) y te responda **citando la norma exacta**, no inventándose la respuesta.

**Página del proyecto:** https://mr-percival.github.io/rag-legal-unal/ · **Tablero:** https://github.com/users/Mr-Percival/projects/1

## Empieza aquí

1. **Tu tarea de esta semana:** [`tareas/sprint-1-cierre.md`](tareas/sprint-1-cierre.md). Busca tu nombre: dice qué construyes, el contrato y cuándo está hecho.
2. **Tu issue:** está enlazado en esa guía y en el [tablero](https://github.com/users/Mr-Percival/projects/1). Las dudas de tu pieza van como comentario ahí.
3. **Cómo entregar:** [`CONTRIBUTING.md`](CONTRIBUTING.md), con los comandos de git paso a paso (rama o fork, commit y pull request).
4. **Prueba que todo corre** en tu computador (Python 3.11 o superior):
   ```bash
   git clone https://github.com/Mr-Percival/rag-legal-unal.git
   cd rag-legal-unal
   pip install -r requirements.txt
   python evaluar.py rag.buscar_simple       # imprime recall@5 y MRR del buscador de referencia
   python -m rag.pipeline "¿Puedo aplazar el semestre?"
   ```

## Cómo funciona un RAG

El modelo no se sabe la normativa. Piénsalo como un examen a libro abierto: primero se buscan las páginas que sirven y solo con eso se responde, citando.

1. **Normas:** las guardamos a mano del [Régimen Legal de la UNAL](http://www.legal.unal.edu.co) como Markdown en `datos/normas/`.
2. **Chunks:** las partimos en pedazos con sentido (artículo, parágrafo): `rag/partir.py`.
3. **Búsqueda:** por palabras (BM25) y por significado (embeddings) encontramos los 5 pedazos que más tienen que ver con la pregunta: `rag/buscar_*.py`.
4. **LLM + contexto:** le pasamos al modelo la pregunta y esos pedazos, y le pedimos que responda solo con eso: `rag/responder.py`.
5. **Cita verificada:** comprobamos por código que la frase citada existe en el artículo: `rag/verificar_cita.py`. Si no hay sustento, el sistema dice «no encontré sustento».
6. **Medición:** `evaluar.py` le pasa un examen de 73 preguntas y da el número de aciertos.

## Mapa del repositorio

| Ruta | Qué hay | Léelo si... |
|---|---|---|
| [`tareas/`](tareas/) | La guía de cada sprint | Quieres saber qué te toca |
| [`rag/`](rag/) | El código: un archivo por pieza (partir, buscar, responder, verificar) | Vas a programar |
| [`datos/`](datos/) | Las normas en Markdown, los chunks y el examen de preguntas | Necesitas entender los datos |
| [`datos/normas/`](datos/normas/) | El corpus: una norma por archivo, ya en texto limpio | Vas a partir o ampliar el corpus |
| `evaluar.py` | Mide un buscador contra el examen: `python evaluar.py rag.<modulo>` | Quieres tu número |
| `tests/` | Pruebas de cada pieza | Vas a abrir un PR (todo PR lleva una prueba) |
| [`docs/`](docs/) | La página del proyecto y los diagramas de flujo | Quieres ver el sistema completo |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Issues, tablero y pull requests | Vas a entregar |
| [`decisiones.md`](decisiones.md) | Lo que se ha decidido y por qué | Te preguntas por qué algo es así |
| [`recursos.md`](recursos.md) | Videos y lecturas del grupo | Quieres estudiar |

## Estado

- **Sprint 1, cierre:** viernes 27 de noviembre, 8 p. m. RAG mínimo de punta a punta sobre el Estatuto Estudiantil, con una pieza por persona.
- **Sprint fundido 2+3** (27-11 al 4-12): más normas y calendario, mejoras medidas, interfaz desplegada y prueba con estudiantes.
- **Demo de la primera versión:** viernes 11 de diciembre.
- Nos reunimos los viernes a las 8 p. m. Todos rotamos por datos, búsqueda, modelo y evaluación.

## ¿Tienes una pregunta real sobre la normativa?

[Déjala aquí](https://github.com/Mr-Percival/rag-legal-unal/issues/new?template=pregunta.yml): con esas preguntas medimos si el RAG acierta. La ruta de aprendizaje opcional, por nivel, está en la [página del proyecto](https://mr-percival.github.io/rag-legal-unal/#ruta).

## Equipo

Es un proyecto del Semillero AtarraIA y lo construimos entre todos. Para dudas de organización: [@Mr-Percival](https://github.com/Mr-Percival).

## Licencia

[MIT](LICENSE).
