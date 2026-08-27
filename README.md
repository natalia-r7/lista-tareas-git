# Lista de Tareas - Demo de Git

Proyecto sencillo de Programación Web con HTML, CSS y JavaScript.

## Funciones
- Agregar tareas.
- Marcar tareas como completadas.
- Eliminar tareas.
- Borrar todas las completadas.
- Guardar las tareas en el navegador con localStorage.

## Para abrirlo
Abre `index.html` en el navegador o usa Live Server en VS Code.

## Comandos para la demostración
```bash
git init
git add .
git commit -m "Creé estructura inicial"
git switch -c feature/agregar-tareas
git diff
git add .
git commit -m "Agregué función de tareas"
git push -u origin feature/agregar-tareas
```

En GitHub puedes crear un Pull Request de `feature/agregar-tareas` hacia `main`.

## Conceptos
- main: versión principal y estable.
- develop: integración del desarrollo.
- feature: nueva funcionalidad.
- release: preparación de una versión.
- hotfix: corrección urgente.
- git add: prepara cambios.
- git commit: guarda una versión.
- git push: sube cambios.
- git pull: trae e integra cambios.
- git fetch: trae información del remoto sin integrarla inmediatamente.
- git branch: administra ramas.
- git checkout: cambia de rama.
- git diff: muestra diferencias.
