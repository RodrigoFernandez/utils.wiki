# utils: proyecto de herramientas para el trabajo

* **fecha_max_min_archivos.py** devuelve la fecha del archivo más viejo y del más nuevo del directorio actual (incluyendo los subdirectorios)
* **eliminarWars.py** elimina el archivos de extension .war del directorio pasado como parametro
* **vaciarLogs.py** vacia los archivos server.log y boot.log del directorio pasado como parametro
* **urlAplicacionHoy.py** genera la url de la aplicación con la direccion ip asignada a la maquina y lo copia en el porta papeles
* **cambiarADoDeploy.py** cambia la extension de los archivos .failed y .deployed por .dodeploy del directorio pasado como parametro
* **eliminarCore.py** usado para eliminar los directorios de versiones mas viejas (formato de las carpetas xxx.0.0.0) de la ruta pasada como parametro, se puede mejorar la elección de la carpeta que tiene que sobrevivir
* **ipLocal.py** muestra y copia en el porta papeles la dirección ip de la maquina
* **rutaUltimoCoreJar.py** muestra en pantalla y copia en el porta papeles la ruta de la utilma version del jar <prefijo>-x.x.x.jar en el directorio pasado como parametro
