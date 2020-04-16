Welcome to the clusterSpark wiki!

Esta aplicación nos va a servir para la creación de un Cluster de Servidores de Apache Spark.
Para ello realizaremos los siguientes pasos:
* Ejecutaremos el comando `vagrant up` en la carpeta donde tengamos el fichero _Vagrantfile_
* Esto lanzará la creación de 3 máquinas, 1 master 2 esclavos
* Una vez que estén las máquinas instaladas:
   * Haremos `ssh vagrant@192.168.100.101` para acceder a la máquina master (password vagrant)
   * Haremos `ssh vagrant@192.168.100.102` para acceder a la máquina master (password vagrant)
   * Haremos `ssh vagrant@192.168.100.103` para acceder a la máquina master (password vagrant)
   * si queremos actualizaremos las 3 máquinas mediante los comandos `sudo apt-get update && sudo apt-get upgrade -y`
   * Una vez hecho esto desde *master* generaremos una clave ssh para que ambos esclavos puedan acceder a la misma `ssh-keygen
ssh-copy-id vagrant@192.168.100.102
ssh-copy-id vagrant@192.168.100.103`

