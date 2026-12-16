---
name: mantener
description: Revisa que la base de conocimiento de la empresa siga siendo cierta y la ordena. Detecta datos viejos, contradicciones, duplicados, copias en conflicto y enlaces rotos. Úsala una vez al mes, cuando el contexto avise de conflictos o cuando pidan «revisa la base» o «¿está al día?».
---

# Mantener

Primero informa, después corrige solo lo aceptado.

1. `base.sh revisar` (script indicado en el contexto). Significado: `CONFLICTO` dos versiones por edición simultánea; `SIN_INDICE` archivo invisible; `SIN_CABECERA`; `ANTIGUO` más de 180 días; `ENLACE_ROTO`.
2. Comprobación de contenido, que el script no hace:
   - Cada `fuente` que sea un documento: ¿existe?, ¿es más reciente que `actualizado`?, ¿sigue diciendo lo mismo?
   - Cada página de la wiki contra sus `fuentes`: ¿lo que afirma sigue siendo cierto?
   - Contradicciones entre archivos de la base.
   - Duplicados y temas mezclados en un mismo archivo.
   - `pendientes.md`: qué se puede cerrar ya. Enseña primero lo que espera la confirmación de la persona con la que hablas; solo el responsable del área lo pasa a `vigente`.
   - Textos en primera persona: pásalos a tercera con el nombre, si consta.
   - Documentos nuevos en «Carpetas autorizadas» que el índice debería señalar.
3. Clasifica: **error** (la fuente dice otra cosa), **duda** (falta que alguien decida), **orden** (índice, enlaces, cabeceras). Que algo no aparezca no es una contradicción.
4. Presenta una tabla: qué pasa, dónde, qué propones. Errores primero, máximo 10 filas. Haz una pregunta por cada duda; no decidas tú.
5. Con el sí, aplica siguiendo los pasos 2 y 8 a 10 de `contribuir`. En un `CONFLICTO`, une las dos versiones, confirma el resultado y mueve la copia a `_historial/`; no la borres.

Cierra con cuántas cosas se han corregido y cuáles quedan pendientes y de quién.
