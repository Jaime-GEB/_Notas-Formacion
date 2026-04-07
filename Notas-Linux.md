# **Linux Essentials CNA**

## Sintaxis de los comandos en Linux

`comando <opciones> [argumentos]`

## Lista de comandos basicos

* `cd` -> cambiar de directorio, el argumento del comando define el directorio al que quieres cambiar:

  * `~` -> home/sysadmin
  * `..` -> directorio anterior
  * `.` -> directorio actual
  * `/` -> root
* `ls` -> lista de informacion sobre los archivos en el directorio
* `pwd` ->  Print Working Directory, muestra el directorio actual
* `su` -> suplantar usuario temporalmente, por defecto a root
* `sudo` -> permite ejecutar un comando suplantando al usuario, por defecto a root
* `chmod` -> Permite modificar los permisos de un archivo, solo lo puede usar root o el propietario del archivo

  * Sintaxis: chmod `<para quien cambian los permisos><accion que realizar>` `<permisos a cambiar> [ruta]`
  * Para quien cambian los permisos : `u`-> propietario, `g`-> grupo al que pertenece el propietario, `o` -> otros,  `a` -> todos
  * Acciones a realizar: `+`->añadir permiso, `-` -> eliminar permiso, `=` -> especificar permiso
  * Permisos a cambiar: `r` -> read, `w` -> write, `x` -> execute
* `cat` -> permite leer archivos perqueños
* `cp` -> permite copiar archivos con origen y destino como argumentos
* `dd` -> permite copiar archivos o incluso particiones enteras del disco a nivel de bits
* `mv` -> permite mover archivos con origen y destino como argumentos
* `rm` -> permite eliminar archivos con origen como argumento
* `grep/egrep` -> permite filtrar en el contenido de un archivo segun el patron indicado

  * egrep `<opciones>(patron)[ruta]`
  * Estos son los simbolos que puedes usar para describir el patron:
    * `.` -> caracter individual
    * `[]` -> caracter especificado
    * `[^]` -> negativa de caracter especificado
    * `*` -> cero o mas del caracter anterior
    * `^` -> si es el primer caracter del patron el patron debera estar al comienzo de la linea
    * `$` -> si es el ultimo caracter del patron el patron debera estar al final de la linea
    * `+` -> 1 o mas del patron anterior
    * `?` -> opcinal
    * `{}` -> especificar min, max o coincidencias exactas
    * `|` -> alternancia, es decir un "or"
    * `()` -> se usa para crear grupos de caracteres
* `shutdown` -> apagado seguro del sistema
* `date` -> devuelve la fecha y la hora del sistema
* `cal`-> devuelve el calendario del año introducido
* `ifconfig` -> devuelve informacion sobre la configuracion de red
* `iwconfig` -> devuelve informacion sobre la configuracion de red inalambrica
* `ping` -> se usa para verificar la conectividad entre dos dispositivos
* `traceroute` -> muestra la ruta seguida por los paquetes hasta llegar la destinatario
* `ps` -> visualizacion de procesos (tipo TaskManager)
* `apt-get` -> instalador de paquetes de linux
* `apt-cache` -> para buscar entre los paquetes disponibles
* `passwd` -> actualizar la contraseña de un usuario
* `echo` -> muestra en pantalla los argumentos, usando `echo file-1>file-2` puedes copiar el texto de "file-1" a "file-2" sobreescribiendo el texto de "file-2", paar que no se sobreescriba usa `>>`
* `alias` -> permite guardar comandos con un alias para su ejecucion rapida. Sintaxis: `alias [nombre del alias]="comando <opciones> [argumentos]"`
