## Jira

Para el seguimiento del proceso de la tarea se ha seguido utilizando Jira. 

En el proyecto asignado por el equipo, se ha definido un nuevo sprint con una tarea asignada para cada uno de los integrantes del grupo, definiendo sus subtareas y características.

![Jira tarea](https://github.com/user-attachments/assets/eca6ca45-d1aa-4a2b-9b3a-7221e38dd69d)
![subtareas](https://github.com/user-attachments/assets/df5b91a8-6452-4149-b769-6b84eda5b11d)

Además se ha vinculado una nueva rama del repositorio con Jira (rama "fix/") para el seguimiento de los commits y acciones sobre la rama.

![Jira tarea](https://github.com/user-attachments/assets/7f43abe9-8864-439e-8fb2-627fc068dfa9)


## Seguimiento de ramas y commits

Además de la vinculación con Jira, el procedimiento seguido para la práctica es el siguiente:

1. Creación de la rama "fix/" a partir del contenido de la rama "main".
2. Trabajo en local mediante un "pull request" de la rama "fix/".
3. Realización de commit al repositorio remoto a la rama "fix/" una vez realizadas las correcciones.
4. Merge de la rama "main" con el contenido corregido de la rama "fix/".
5. Análisis de la rama "main" mediante Integración Continua con Github Actions.

*Nota* - también se ha incluido las ramas "fix/..." en el análisis de Integración Continua para un seguimiento de los cambios de la rama.

![commits realizados](https://github.com/user-attachments/assets/947a3f20-2e0f-469b-86fb-c210d740b892)

*Nota* - los commits de la rama "main" se corresponden con actualizaciones del archivo "main.yml".


