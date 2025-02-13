## Branching strategy: GitLab Flow
GitLab Flow ofrece una estrategia escalable y robusta para el branching, al dividir el proyecto en 3 ramas principales:
* La rama `master`, en la cual reside el código de producción.
* La rama `develop`, rama principal para el desarrollo del proyecto.
* Rama `features`, que son ramas creadas a partir de la rama develop, para la implementación y desarrollo de nuevas características.

Este enfoque permite a los equipos trabajar independientemente en cada una de las características a implementar, ya que cada una posee su propia rama, las cuales luego se juntan en la rama `develop` y son testeadas y reparadas para dejarlas listas para producción, evitando posibles errores en producción. De esta manera, el flujo de trabajo es mucho más estructurado y ordenado.

## Comando seleccionado: `git clone`
Este comando permite realizar una copia local de un repositorio remoto, es usado para poder trabajar localmente en un proyecto remoto. El comando se puede configurar para realizar la copia en una rama especifica (`--branch`).
Este comando permite el uso de 3 protocolos de URL: 
* SSH
* GIT
* HTTP(S)