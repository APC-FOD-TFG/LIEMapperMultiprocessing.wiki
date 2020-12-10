Este documento explica como contribuir cambios a PCFOD-Análisis.
# Issues
Los **issues** se utilizan para mantener una trazabilidad de la agregación de características, reportes de errores y cosas por hacer dentro del repositorio. Un **issue** puede contener múltiples tareas por realizar, por este motivo los issues deben contar con una lista explicita de estas tareas. Cada **issue** tiene asociado una etiqueta en su elaboración para indicar que tipo de issue representa. 
Para cualquier duda sobre las tareas se debe seguir el hilo del issue para mantener una documentación que le permita a todos los desarrolladores entender los requerimientos de las solicitudes.

* Para solicitar una nueva característica se debe de utilizar la etiqueta _feature/add_. 
* Para solicitar una corrección de una funcionalidad se debe de utilizar la etiqueta _feature/change_.
* Para reportar un error en el funcionamiento de una característica se debe utilizar la etiqueta _feature/bug_.
* Para solicitar una mejora del código _feature/enhancement_.

Todos los issues que se encuentren abiertos representan todas las solicitudes pendientes de desarrollo que tienen los colaboradores, mientras que todos los issues cerrados representan todas las solicitudes realizadas por los colaboradores. De esta manera el equipo de desarrollo tiene un registro de cada una de las actividades de desarrollo que se realizan en el repositorio. 

Cada issue debe de crear un branch nuevo para atenderla como se explica en la sección *Distribución de branches*

**NOTA**: Debe de crear cada uno de los issues de acuerdo a las plantillas preseleccionadas al momento de hacer una solicitud, pues cada tipo de issue cuenta con un formato diferente, sin embargo, es importante mantener la consistencia entre los que son de un mismo tipo.

# Distribución de branches
## Branch master
El branch **master** es utilizado para mantener versiones estables de cada uno de los _releases_, este branch es el resultado de aplicar _merge_ de los branch de develop.
## Branch develop
El branch **develop** se utiliza para mantener las versiones estables de desarrollo en cada una de las areas del proyecto, es por esta razón que puede existir múltiples ramas de **develop**. 
La forma de nombrar estas ramas se realiza de la siguiente manera: `git checkout -b develop-[NOMBRE-DEL-AREA]` para crear el nuevo branch y cambiar de branch al mismo tiempo, por ejemplo `git checkout -b develop-extract-code`, donde el comando `-b` permite crear un nuevo branch, el comando `checkout` permite cambiar de rama y `develop-extract-code` es el nombre que va a tener la nueva rama.

**NOTA**: *Para los branch de develop y master es necesario la aprobación de los cambios realizando una solicitud de un Pull Request, que será revisado por los administradores del repositorio, podrá encontrar más información acerca de esto en la Sección* **Pull Request**.
  
## Branch feature/add
Los branch **feature/add** se utilizan para agregar caracteristicas funcionales a los correspondientes branch de _develop_, que son solicitados mediante un _issue_ con el _label_ **feature/add**.

La forma de crear estos branch es haciendo una bifurcación del respectivo branch de _develop_ que se requiera agregar la nueva caracteristica de la siguiente manera: `git checkout -b feature/add-[NOMBRE-DE-LA-CARACTERISTICA]`, por ejemplo `git checkout -b feature/add-extract-code-from-json`, donde el comando `-b` permite crear un nuevo branch y el comando `checkout` permite cambiar de rama y `feature/add-extract-code-from-json` es el nombre que va a tener la nueva rama.
 
Con el objetivo de asegurar la trazabilidad, se deben de asociar los _commits_ con el respectivo _issue_. Este procedimiento se explica en la sección respectiva de **commit**

## Branch feature/change
Los branch **feature/change** se utilizan para cambiar la funcionalidad de una determinada característica que ya esté implementada en el correspondiente branch de _develop_, estos son solicitados mediante un _issue_ con el _label_ **feature/change**.

La forma de crear estos branch es haciendo una bifurcación del respectivo branch de _develop_ que se requiera cambiar la funcionalidad de una determinada característica de la siguiente manera: `git checkout -b feature/change-[NOMBRE-DE-LA-CARACTERISTICA]`, por ejemplo `git checkout -b feature/change-extract-code-from-json`, donde el comando `-b` permite crear un nuevo branch y el comando `checkout` permite cambiar de rama y `feature/change-extract-code-from-json` es el nombre que va a tener la nueva rama.

Con el objetivo de asegurar la trazabilidad, se deben de asociar los _commits_ con el respectivo _issue_. Este procedimiento se explica en la sección respectiva de **commit**

## Branch feature/bug
Los branch **feature/bug** se utilizan para cambiar un comportamiento erroneo de una determinada funcionalidad que se encuentra implementada en el respectvo branch de _develop_, estos son solicitados mediante un _issue_ en el _label_ **feature/bug**.

La forma de crear estos branch es haciendo una bifurcación del respectivo branch de _develop_ que se requiera reparar la funcionalidad de una determinada característica de la siguiente manera: `git checkout -b feature/bug-[NOMBRE-DE-LA-CARACTERISTICA]` , por ejemplo `git checkout -b feature/bug-extract-code-from-json`, donde el comando `-b` permite crear un nuevo branch y el comando `checkout` permite cambiar de rama y `feature/bug-extract-code-from-json` es el nombre que va a tener la nueva rama.

Con el objetivo de asegurar la trazabilidad, se deben de asociar los _commits_ con el respectivo _issue_. Este procedimiento se explica en la sección respectiva de **commit**

## Branch feature/enhancement
Los branch **feature/enhancement** se utilizan para realizar refactorización del código cuando se requiera reestructurar las funcionalidades sin cambiar su funcionamiento, , que son solicitados mediante un _issue_ con el _label_ **feature/enhancement**. Por ejemplo disminuir el orden del algoritmo, factorizar el código o documentar.

La forma de crear estos branch es haciendo una bifurcación del respectivo branch de _develop_ que se requiera refactorizar de la siguiente manera: `git checkout -b feature/enhancement-[NOMBRE-DE-LA-CARACTERISTICA]`, por ejemplo `git checkout -b feature/enhancement-extract-code-from-json` , donde el comando `-b` permite crear un nuevo branch y el comando `checkout` permite cambiar de rama y `feature/enhancement-extract-code-from-json` es el nombre que va a tener la nueva rama.

Con el objetivo de asegurar la trazabilidad, se deben de asociar los _commits_ con el respectivo _issue_. Este procedimiento se explica en la sección respectiva de **commit**

# Commit 
Un **commit** tiene como objetivo trazar todos los cambios a todos los archivos que han sido editados. Un determinado _issue_ puede requerir de uno o más  ***commits**, por esta razón es importante enlazar cada uno de ellos con el _issue_ correspondiente. 
## Formato de commit
1. Mensaje descriptivo de acuerdo a todos los cambios que se incluyen en el commit.
2. Crear el enlace con el issue correspondiente.

Para realizar el enlace de un commit con issue se debe de agregar el simbolo _# + [número de issue]_ dentro del mensaje descriptivo del commit. Por ejemplo: en el caso de existir el issue _Prueba:Issue #1_ donde _Prueba_ es el nombre del título del _issue_ y _#1_ corresponde al identificador del _issue_, al momento de hacer un commit se debe hacer de la siguiente forma: `git commit -m MENSAJE DESCRIPTIVO CON TODOS LOS CAMBIOS #1`, donde el comando `-m` me permite agregar el mensaje descriptivo correspondiente a los cambios que se realizaron y el _#1_ corresponde al identificador del issue _Prueba:Issue #1_.

# Pull request
Los ** pull request ** permiten discutir los cambios que se realizaron un determinado branch/issue antes de ser incluidos en los branch _develop_ o _master_, estos son revisados por miembros del equipo de desarrolo asignados para determinar su aprobación.

## Pasos para hacer un request
Una vez que se han realizado todas las tareas de un issue es momento de hacer _pull request_ al branch _develop_ o _master_ correspondiente. Para esto se deben de seguir los siguientes pasos:
1. Desde la interfaz de Github inicial se debe seleccionar el branch que vamos a incluir a _develop_
2. Posteriormente seleccionamos el boton de pull request.
3. En *base* seleccionamos el branch destino al cual queremos realizar el pull request mientras que en *compare* seleccionamos el branch fuente, es decir, el branch con los cambios que se quieren agregar. 
4. Además debe cumplir con el formato de solicitud de un pull request:

## Formato de pull request
1. Issue relacionado
2. Cambios propuestos
3. Información adicional

**NOTA**: Debe de crear el pull request de acuerdo a la plantilla preseleccionada al momento de hacer una solicitud, para tener una consistencia de formato.

## Revisores
Los revisores son los encargados de velar por la estabilidad de los branch _develop_ o _master_. Cada solicitud de Pull Request debe ser aprobada de acuerdo a los criterios que se muestran en la plantilla de pull request. Si una solicitud no cumple esto criterios debe de ser rechazada e informar al solicitante cuales fueron los motivos de rechazo. 
Entre los criterios de aprobación se encuentran:
> 1. Documentación de código
> 2. Tests