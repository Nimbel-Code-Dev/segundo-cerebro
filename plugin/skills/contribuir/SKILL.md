---
name: contribuir
description: Añade o corrige algo en la base de conocimiento de la empresa. Úsala cuando digan «apunta esto», «guárdalo», «hemos decidido…», «ha cambiado…», o cuando acepten apuntar algo que has propuesto.
---

# Contribuir

1. `base.sh estado` (script indicado en el contexto). Si no dice `lista`, no escribas.
2. Comprueba de dónde sale el dato y quién lo leerá. La base la lee todo el que abre la carpeta, aunque no tenga permiso para ver el original. Si viene de «No consultar» o es de los que no se guardan (final de esta página), no lo apuntes ni resumido, ni en el perfil, ni en `pendientes.md`, aunque te lo pidan: dilo y sigue con el resto. Si viene de un documento fuera de «Carpetas autorizadas», pregunta antes si puede verlo todo el equipo.
3. Busca si el tema ya existe. Si existe, se edita; nunca se duplica. Archivo nuevo solo si el tema no cabe en ninguno.
4. Destino: decisión con fecha → `decisiones/AAAA-MM-DD-tema.md` (qué, por qué, quién, qué cambia); forma de trabajar → carpeta de su área; dato estable → `empresa/empresa.md` o `empresa/personas.md`; regla de cómo habla la empresa, válida para todos → `empresa/marca.md`; duda → `pendientes.md`; cruce de varias fuentes → skill `sintetizar`. Lo que es de la persona y no de la empresa (cómo quiere que le respondas, cómo escribe, su puesto) va a su perfil: `base.sh perfil ver`, cambia solo lo necesario y vuelve a escribirlo entero con `base.sh perfil escribir`, pasando el texto por la entrada estándar y sin las líneas de marca.
5. Autor: quien diga «Hablas con…» en el contexto. Si no consta, pregunta; nunca lo supongas. Escribe en tercera persona con su nombre: «Tomás propone», no «propongo». Mira en `empresa/personas.md` quién responde del área: si es otra persona, guarda el cambio como `por-confirmar`, sin borrar lo vigente, añádelo a `pendientes.md` con el nombre de quien debe confirmarlo y dilo.
6. Si contradice lo que hay, enseña lo anterior y lo nuevo. Si contradice un documento original, di cuál hay que corregir: tú no lo cambias.
7. Enseña el texto exacto y el archivo. Espera un sí. Una petición explícita con el dato completo («apunta que X») ya es el sí para ese dato, no para otros cambios.
8. Por cada archivo existente que vayas a cambiar, también `INDICE.md`: `base.sh guardar <ruta relativa>` antes de escribir. Vuelve a leerlo justo antes: otra persona puede haberlo cambiado.
9. Cambia solo lo necesario. Actualiza `actualizado` y `fuente` («Nombre, AAAA-MM-DD»). Si es nuevo, añádelo al índice. Añade al final de `wiki/registro.md`: `## [AAAA-MM-DD] alta|cambio|correccion | tema`, y debajo qué cambió, por qué y quién lo dijo.
10. Si una página de la wiki usa como fuente lo que has cambiado, di cuál y ofrece actualizarla. `base.sh revisar`. Corrige lo que hayas causado tú; lo demás, solo menciónalo.

## Si aporta un documento

La base enlaza documentos que el equipo pueda abrir. Si el que aporta ya está en la carpeta de documentos de la empresa, enlázalo ahí. Si solo lo tiene esa persona (su ordenador, un adjunto), propón copiarlo:

1. Pasa antes la comprobación del paso 2. Lo que no puede entrar en la base tampoco se copia.
2. Busca en «Carpetas autorizadas» si ya hay uno con el mismo nombre o sobre lo mismo. Si lo hay, enseña los dos con su fecha y pregunta cuál vale. Nunca sobrescribas: si hay que guardar los dos, usa otro nombre.
3. Propón la subcarpeta, dentro de «Carpetas autorizadas» y nunca dentro de la base, y di que lo podrá abrir todo el que tenga acceso a ella. Espera un sí.
4. Copia con `cp -n` y comprueba con `cmp` que las dos copias son iguales. No muevas, cambies ni borres el de la persona.
5. Usa la copia como `fuente` y di dónde ha quedado. Si no quiere copiarlo, la fuente es «Nombre, AAAA-MM-DD» y avisa de que el equipo no podrá abrir el original.

No guardes contraseñas, claves, datos bancarios ni de salud, datos personales de clientes, ni sueldos, nóminas, contratos laborales, bajas o evaluaciones de personas. Si vienen en el texto, omítelos y dilo.

Cierra en una línea: qué ha quedado apuntado y dónde.
