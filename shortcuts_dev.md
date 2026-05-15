# Tabla de Comandos en Terminal Bash 

## General - Comanndos Bash -

|Comando|Qué hace|Ejemplo|
|--------|---------|---------|
|`rm -r nombre`| Eliminar directorio y su contenido| `rm -r Project_01`|
|`touch nombre.extension`| Crear un archivo y la extensión deseada| `touch README.md`|
|`mkdir nombre`| Crear un directorio| `mkdir Project_01`|
| `ls condicion*` | Lista archivos que empiezan por "condicion" | `ls curso*` |
| `ls ???*` | Lista archivos con 3 o más caracteres en el nombre | `ls ???*` |
| `tree ./directorio/-a/etc`|Listar elementos de directorio| `tree .`|
| `find . "nombre*"`| Buscar elementos por alguna caracteristica | find . -name "README*"|


## Git - Tabla Comandos Bash -



## Scoop - Tabla Comandos Bash -

|Comando|Qué hace|Ejemplo|
|--------|---------|---------|
|`scoop update`| Lanzar las actualizaciones pendientes|
|`scoop list`| Listar los registros en el fichero scoop.json|
|`scoop status`| Informar de estado y versiones de los paquetes|
|`scoop install nombre` | Instala un programa | `scoop install git` |
|`scoop uninstall nombre` | Desinstala un programa | `scoop uninstall git` |
|`scoop update nombre` | Actualiza un programa | `scoop update git` |
|`scoop update *` | Actualiza todo lo instalado | `scoop update *` |