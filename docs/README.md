# `docs/`: la página y los diagramas

| Ruta | Qué es | Quién lo toca |
|---|---|---|
| `index.html` | La página del proyecto, publicada en https://mr-percival.github.io/rag-legal-unal/ (GitHub Pages) | Nicolás |
| `datos.json` | El contenido de la página: sprints, novedades y reunión. La página lo lee al cargar; para actualizarla se edita este archivo, no el HTML | Nicolás |
| `og.png` | Imagen de vista previa al compartir el enlace | Nadie |
| `flujos/` | Diagramas de secuencia en Mermaid: `ingesta.md` (de la norma a los chunks) y `consulta.md` (de la pregunta a la respuesta) | Ramon (#15) |

Mermaid se escribe como texto dentro de un bloque de código marcado como `mermaid`, y GitHub lo dibuja solo:

````markdown
```mermaid
sequenceDiagram
    Estudiante->>Buscador: buscar(pregunta, k=5)
    Buscador-->>Estudiante: 5 chunks
```
````
