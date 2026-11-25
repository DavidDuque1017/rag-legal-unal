# Cómo trabajamos

Tres herramientas, cada una con un uso: el **issue** dice qué hay que hacer, el **tablero** muestra en qué va cada uno y el **pull request** (PR) es la entrega.

## 1. Issues: una pieza, un issue

- Cada pieza del sprint tiene un issue con la etiqueta `pieza` y la del sprint (`sprint-1`, `sprint-2`...). Dice qué construir, el archivo, el contrato y **cuándo está hecho**.
- El issue tiene un responsable. Si no puedes con tu pieza, avísalo en el issue o en el grupo antes del viernes; no después.
- Las dudas sobre una pieza van como comentario en su issue, así quedan para todos.
- Las preguntas reales sobre la normativa siguen yendo con la plantilla «Pregunta» (etiqueta `pregunta`).

## 2. Tablero: en qué va cada uno

Tablero del proyecto en GitHub Projects (enlace en la pestaña *Projects* del repositorio). Columnas:

| Columna | Quién mueve la tarjeta | Cuándo |
|---|---|---|
| Por hacer | Nicolás | Al abrir el sprint |
| En curso | Tú | Cuando empiezas a trabajar |
| En revisión | Tú | Cuando abres el PR |
| Hecho | Automático | Cuando se une el PR que cierra el issue |

Mira el tablero antes de la reunión del viernes: ahí se ve quién va bien y quién necesita ayuda.

## 3. Pull requests: así se entrega

Nada entra a `main` sin PR. Lo que no está en `main` el viernes a las 8 p. m. no cuenta.

1. **Copia de trabajo.** Si eres colaborador, crea una rama: `git checkout -b <tu-nombre>/<pieza>` (por ejemplo `kelineth/bm25`). Si no, haz *fork* del repositorio y trabaja en tu copia.
2. **Trabaja y mide.** `python evaluar.py rag.<tu_modulo>` debe superar el piso de `rag.buscar_simple`. Si tu pieza tiene pruebas, que pasen.
3. **Abre el PR** hacia `main`. La plantilla te pide tres cosas: qué pieza es, tu número y cómo se corre. Escribe `Cierra #<número del issue>` para que el issue se cierre solo al unirse.
4. **Revisión.** Nicolás (u otro integrante) revisa, comenta y aprueba. Si piden cambios, súbelos a la misma rama: el PR se actualiza solo.
5. **Se une** y la tarjeta pasa a *Hecho*.

Reglas cortas:

- Un PR por pieza, pequeño. Toca solo tus archivos; si necesitas cambiar algo común (`rag/datos.py`, `evaluar.py`), dilo en el PR.
- Sin llaves de API, datos personales ni material con derechos de autor: el repositorio es público. Las llaves van en variables de entorno.
- Si usaste IA para escribir el código, está bien; dilo en el PR y asegúrate de entender cada línea, porque el viernes lo explicas tú.

## 4. El viernes

Cada uno muestra su pieza corriendo y su número en 5 minutos, desde `main`. Se muestran código y números, no diapositivas.
