 Comandos Esenciales de Git para la Colaboración Remota y GitHub
1. Inicialización y Conexión
Estos comandos establecen y vinculan tu área de trabajo local con el repositorio remoto de GitHub.

git init: Inicializa un repositorio Git completamente nuevo en el directorio de trabajo actual. Es el primer paso para activar el control de versiones.

git remote add origin <URL del repositorio>: Vincula tu repositorio local con la URL del repositorio remoto en GitHub. Se utiliza el nombre origin como alias predeterminado para esta URL.

git push -u origin <nombre-rama>: Sube los commits de tu rama local al repositorio remoto. La opción -u establece la rama remota como la rastreada, haciendo que futuros git push o git pull sean más sencillos.

2. Guardado de Cambios (Committing)
Estos pasos son cruciales para registrar y documentar el progreso de tu trabajo en el historial del proyecto.

git add .: Agrega todos los archivos nuevos, modificados o eliminados en el directorio de trabajo al "área de staging" (o preparación). El área de staging es donde seleccionas los cambios específicos que formarán parte del próximo commit.

git commit -m "Mensaje descriptivo": Guarda permanentemente los cambios que están en el área de staging en el historial del repositorio local. El mensaje debe ser claro y resumir el propósito del cambio.

3. Sincronización y Colaboración Remota
Estos son los comandos clave para la colaboración, asegurando que todos los miembros del equipo trabajen con la versión más reciente del código.

git pull origin <nombre-rama>: Es el comando más utilizado para actualizar tu copia local. Realiza dos acciones: primero, descarga los cambios del repositorio remoto (fetch), y luego los fusiona (merge) automáticamente con tu rama actual. Esto te asegura tener el trabajo más reciente de tus compañeros.

git fetch origin <nombre-rama>: Descarga los cambios del repositorio remoto, pero a diferencia de pull, no los fusiona automáticamente con tu rama de trabajo. Los cambios se guardan localmente en una rama remota oculta (ej. origin/main), permitiéndote inspeccionarlos antes de fusionar.

git merge origin/<nombre-rama>: Combina los cambios de la rama remota especificada (obtenida con fetch) con tu rama local actual. Este es el paso manual que sigue a git fetch.

4. Gestión de Ramas (Branches)
Las ramas permiten a los desarrolladores trabajar en nuevas características o correcciones de forma aislada, evitando interferir con el código principal o de producción (main o master).

git branch <nombre-rama>: Crea una nueva rama local.

git checkout <nombre-rama>: Cambia tu entorno de trabajo a la rama especificada.

git checkout -b <nombre-rama>: Crea una nueva rama y, automáticamente, cambia a ella.