# Segundo cerebro

Plugin de Nimbel Code para Claude Code. Crea la base de conocimiento de una empresa en su propia carpeta de documentos (SharePoint, OneDrive, Google Drive, Dropbox o un servidor de archivos), la carga en cada conversación y ayuda a mantenerla al día.

## Instalar

Necesitas Claude en el ordenador, con un plan de pago, y Git. No hace falta cuenta de GitHub.

1. Abre una conversación en la pestaña Code y pega este mensaje:

   ```text
   Instala el plugin «segundo-cerebro» de Nimbel Code con estos comandos:
   claude plugin marketplace add https://github.com/Nimbel-Code-Dev/segundo-cerebro.git
   claude plugin install segundo-cerebro@nimbel-segundo-cerebro
   Si no encuentras «claude», usa el programa de la variable CLAUDE_CODE_EXECPATH.
   ```

2. Abre una conversación nueva y escribe: «Quiero empezar con el segundo cerebro de mi empresa».

Si tu empresa ya tiene una base, no hace falta nada de esto: arrastra a una conversación de la pestaña Code el archivo `COMO UNIRSE.txt` que hay dentro de ella y escribe «Quiero unirme a la base. Sigue los pasos de este archivo».

## Actualizar

Pega este mensaje y abre después una conversación nueva:

```text
Actualiza el plugin «segundo-cerebro» con estos comandos:
claude plugin marketplace update nimbel-segundo-cerebro
claude plugin update segundo-cerebro@nimbel-segundo-cerebro
Si no encuentras «claude», usa el programa de la variable CLAUDE_CODE_EXECPATH.
```

## Qué carpetas usa

Solo las que autorices al empezar. Los permisos los pone tu empresa: lo delicado, como las nóminas, mejor en una carpeta a la que la IA no tenga acceso. Además, el plugin tiene la instrucción de no abrir ni indexar las carpetas excluidas y de no guardar nada de ellas en la base.

## Dónde se guarda la información

La base está en la carpeta de tu empresa y tu perfil, en tu ordenador. Este repositorio solo contiene el plugin.
