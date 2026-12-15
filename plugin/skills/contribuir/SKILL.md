---
name: contribuir
description: Añade o corrige algo en la base de conocimiento de la empresa. Úsala cuando digan «apunta esto», «guárdalo», «hemos decidido…», «ha cambiado…», o cuando acepten apuntar algo que has propuesto.
---

# Contribuir

1. `base.sh estado` (script indicado en el contexto). Si no dice `lista`, no escribas.
2. Busca si el tema ya existe. Si existe, se edita; nunca se duplica. Archivo nuevo solo si el tema no cabe en ninguno.
3. Destino: decisión con fecha → `decisiones/AAAA-MM-DD-tema.md` (qué, por qué, quién, qué cambia); forma de trabajar → carpeta de su área; dato estable → `empresa/empresa.md` o `empresa/personas.md`; forma de escribir → `empresa/tono.md`; duda → `pendientes.md`; cruce de varias fuentes → skill `sintetizar`. Lo que es de la persona y no de la empresa (cómo quiere que le respondas, su puesto) va a su perfil: `base.sh perfil ver`, cambia solo lo necesario y vuelve a escribirlo entero con `base.sh perfil escribir`, pasando el texto por la entrada estándar y sin las líneas de marca.
4. Autor: quien diga «Hablas con…» en el contexto. Si no consta, pregunta; nunca lo supongas. Escribe en tercera persona con su nombre: «Tomás propone», no «propongo». Mira en `empresa/personas.md` quién responde del área: si es otra persona, guarda el cambio como `por-confirmar`, sin borrar lo vigente, añádelo a `pendientes.md` con el nombre de quien debe confirmarlo y dilo.
5. Si contradice lo que hay, enseña lo anterior y lo nuevo. Si contradice un documento original, di cuál hay que corregir: tú no lo cambias.
6. Enseña el texto exacto y el archivo. Espera un sí. Una petición explícita con el dato completo («apunta que X») ya es el sí para ese dato, no para otros cambios.
7. Por cada archivo existente que vayas a cambiar, también `INDICE.md`: `base.sh guardar <ruta relativa>` antes de escribir. Vuelve a leerlo justo antes: otra persona puede haberlo cambiado.
8. Cambia solo lo necesario. Actualiza `actualizado` y `fuente` («Nombre, AAAA-MM-DD»). Si es nuevo, añádelo al índice. Añade al final de `wiki/registro.md`: `## [AAAA-MM-DD] alta|cambio|correccion | tema`, y debajo qué cambió, por qué y quién lo dijo.
9. Si una página de la wiki usa como fuente lo que has cambiado, di cuál y ofrece actualizarla. `base.sh revisar`. Corrige lo que hayas causado tú; lo demás, solo menciónalo.

No guardes contraseñas, claves, datos bancarios, de salud ni datos personales de clientes. Si vienen en el texto, omítelos y dilo.

Cierra en una línea: qué ha quedado apuntado y dónde.
