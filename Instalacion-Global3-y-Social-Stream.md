# Instalación Global3 y Social Stream 

> Pasos para instalar global3 y Social Stream en una instalación limpia de Ubuntu. 

 1. <a href="#requisitos">Requisitos previos </a>
 2. <a href="#instalacion_desarrollo">Instalación para desarrollo</a>
     1. <a href="#base_datos">Base de datos con MySQL</a>
     2. <a href="#servidor_desarrollo">Servidor de desarrollo</a>

**********************************************************************


## <a name="requisitos">Requisitos previos</a>

Máquina con Ubuntu instalado y conexión a internet.

Instalamos ruby y git:

<table cellspacing="10" frame="border"><tr><td><b>
 sudo apt-get install ruby git-core
</b></td></tr></table>

&nbsp;    

## <a name="instalacion_desarrollo">Instalación para desarrollo</a>

En primer lugar bajamos el código del Global3 y Social stream.

Para acceder al repositorio via git es necesario generar un par de claves pública-privada. Para ello ejecutamos:

<table cellspacing="10" frame="border"><tr><td><b>
  ssh-keygen
</b></td></tr></table>

y aceptamos el nombre por defecto que propone y no introducimos contraseña, pues habría que introducirla siempre que se actúa contra el repositorio.  
 En /home/USUARIO/.ssh se han creado un par de ficheros: id_rsa y id_rsa.pub. 
Ahora tenemos que añadir la clave publica (contenida en id_rsa.pub) a nuestra cuenta de Github.  
En nuestra cuenta: Configuración > Llaves publicas SSH > Agregar otra llave pública  
Para más información podemos consultar la guía de github <a href="http://help.github.com/linux-key-setup/ "> Generating SSH keys (Linux) </a>.  
Para comprobar que se ha agregado correctamente:  
<table cellspacing="10" frame="border"><tr><td><b>
  ssh git@github.com
</b></td></tr></table>
Si se ha añadido correctamente, nos responderá con un mensaje "You've successfully authenticated".  

&nbsp;    


Para descargar el codigo fuente del git nos colocamos en el directorio en el que queramos tener el Global3/Social Stream y ejecutamos el comando
<table cellspacing="10" frame="border"><tr><td><b>
  git clone https://github.com/ging/global3.git
</b></td></tr></table>


Para instalar los paquetes necesarios podemos emplear el siguiente script de instalacion:
<table cellspacing="10" frame="border"><tr><td><b>
  <a href="https://github.com/ging/social_stream/blob/master/bin/social_stream">https://github.com/ging/social_stream/blob/master/bin/social_stream</a>
</b></td></tr></table>


Ahora instalamos el bundle:
<table cellspacing="10" frame="border"><tr><td><b>
  bundle installer
</b></td></tr></table>

Para tener permisos de lectura/escritura en el repositorio de Social Stream:
<table cellspacing="10" frame="border"><tr><td><b>
  <p>cd vendor/plugins/social_stream/ </p> 
 <p>Y editamos el fichero <i>".git/config"</i>  modificando la siguiente linea:</p>
 <p>url = git@github.com:ging/social_stream.git</p>
</b></td></tr></table>

&nbsp;    

##<a name="base_datos">Base de datos con MySQL</a>

En primer lugar, instalamos mysql y la librería para Ruby.

<table cellspacing="5" frame="border"><tr><td><b>
  sudo apt-get install mysql-server libdbd-mysql-ruby
</b></td></tr></table>
 
Entramos en mysql:

<table cellspacing="5" frame="border"><tr><td><b>
  mysql -u root -p (pedirá la passwd de root que tenemos en la base de datos)
</b></td></tr></table>

Para crear la base de datos de desarrollo (global3_development)

<table cellspacing="5" frame="border"><tr><td><b>
   create database global3_development;
</b></td></tr></table>

Si no usamos el usuario root debemos de dar permisos para el usuario que accederá a la base de datos, sustituyendo user por tu usuario:

<table cellspacing="5" frame="border"><tr><td><b>
   <p> grant all privileges on global3_development.* </p>
   <p> to "user"@"localhost" </p>
   <p> identified by "" </p>
   <p> with grant option; </p>
</b></td></tr></table>

Salimos de mysql

<table cellspacing="5" frame="border"><tr><td><b>
   quit;
</b></td></tr></table>
 
Copiamos el fichero /config/database.yml.example a config/database.yml  y lo editamos para ajustarlo a nuestra configuración,  
database: global3_development y fijamos user al usuario que tengamos configurado (root o nuestro usuario).

&nbsp;  

##<a name="servidor_desarrollo">Servidor de desarrollo</a>

Primero poblamos la base de datos, y aplicamos migraciones:
<table cellspacing="5" frame="border"><tr><td><b>
   rake db:populate:reload 
</b></td></tr> <tr><td><b>  
   rake db:migrate
</b></td></tr></table>


Arrancamos el servidor ejecutando, por ejemplo:
<table cellspacing="5" frame="border"><tr><td><b>
   rails server mongrel
</b></td></tr></table>

Probamos que funciona con un navegador (Firefox) abrimos <a href="http://localhost:3000">http://localhost:3000</a>.  

También puede resultar de utilidad consultar la siguiente pagina de <a href="http://wiki-isabel.dit.upm.es/wiki/Consejos_de_desarrollo_del_VCC">Consejos de desarrollo del VCC</a>, cuyos consejos son también recomendables
para el desarrollo de Global3 y Social Stream.




















