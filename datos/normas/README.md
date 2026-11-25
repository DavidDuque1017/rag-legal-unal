# `datos/normas/`: el corpus

Cada norma es **un archivo Markdown** con su ficha arriba y el texto completo abajo. No hay que lidiar con PDF ni con la página del Régimen Legal: el texto ya está limpio y listo para partir.

| Archivo | Norma | Artículos | Estado |
|---|---|---|---|
| `acuerdo-008-2008-csu.md` | Acuerdo 008 de 2008 del CSU, Estatuto Estudiantil (disposiciones académicas) | 62 | Listo |

Las demás normas de pregrado se agregan en el sprint fundido (27-11 al 4-12).

## Formato

```markdown
---
norma: Acuerdo 008 de 2008
organo: Consejo Superior Universitario
tema: Estatuto Estudiantil en sus disposiciones académicas
enlace: https://legal.unal.edu.co/rlunal/home/doc.jsp?d_i=34983
vigente: parcial                # sí | no | parcial
modificada_por: ...
relacionadas: ...
formato_origen: HTML
guardada_por: Mr-Percival
fecha_de_consulta: 2026-11-13
---

ACUERDO 008 DE 2008
...
ARTÍCULO 1. ...
PARÁGRAFO. ...
```

- **Nombre del archivo:** `<tipo>-<número>-<año>-<órgano>.md`, en minúsculas y sin tildes (`acuerdo-008-2008-csu.md`). Ese nombre es el inicio del `id` de cada chunk.
- **El texto es literal:** no se resume ni se corrige, porque el sistema cita frases exactas.
- **Las normas se guardan a mano:** el Régimen Legal tiene verificación anti-robots y no se salta.
- Limitación conocida: el Acuerdo 008 se guardó desde el texto de la página, así que perdió el subrayado que marca lo modificado y puede faltarle un parágrafo del artículo 15.
