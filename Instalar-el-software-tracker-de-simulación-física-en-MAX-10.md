Posiblemente también funcione en MAX 9.5.

Los pasos a seguir son:

Descargar Tracker de la página oficial. En el momento de escribir este truco la versión disponible es **Tracker-5.0.6** La web de referencia es [https://physlets.org/tracker/](https://physlets.org/tracker/) y tiene un bug que hace que falle el instalador pero se puede salvar el problema.

En línea de comandos:

> wget https://physlets.org/tracker/installers/download.php?file=Tracker-5.0.6-linux-64bit-installer.run

> sudo chmod 755 Tracker-5.0.6-linux-64bit-installer.run 

> sudo ./Tracker-5.0.6-linux-64bit-installer.run 

En este paso da un error. En el [GitHub de desarrollo de Tracker](https://github.com/OpenSourcePhysics/tracker/issues/15) que se haga esto:

> sudo cp /home/usuarioactual/.config/user-dirs.dirs /root/.config

Donde **usuarioactual** es el usuario que estés usando en ese momento en MAX y que pertenezca a sudoers. Lo normal es usar el usuario **madrid** cono lo que quedaría:

> sudo cp /home/madrid/.config/user-dirs.dirs /root/.config

Sin embargo a mí me dio error y tuve que hacer:

> sudo rm -rf /root/.config

Con lo que decidí hacerlo de manera gráfica:

> gksudo caja

Habilité Ver > Mostrar archivos ocultos y copie /home/madrid/.config/user-dirs.dirs en /root/.config

Se vuelve a lanzar el instalador:

> sudo ./Tracker-5.0.6-linux-64bit-installer.run 
 
Y ahora el proceso termina felizmente con Tracker instalado. :)

