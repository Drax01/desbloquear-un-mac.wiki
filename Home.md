Welcome to the desbloquear-un-mac wiki!

Autor: José Daniel Cardona Nogueira

# 1. Restablecer MAC por linea de comandos

## Introducción

Si por algún motivo no su mac no inicia o se le olvido su contraseña usted puede restablecer el archivo ".applesetupdone" que se realiza con el siguiente procedimiento:

## Reiniciar MAC e iniciar un interprete de comandos

Apagamos  el mac, vamos a tener presionado las teclas "Command + S" unos 5 segundos y soltamos:
![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/1%20teclado.jpg?raw=true)
imagen: [https://blog.cosasmolonas.com/como-limpiar-teclado-mac/](https://blog.cosasmolonas.com/como-limpiar-teclado-mac/)

Si no funciona, vuelva a repetir el procedimiento pero mantenga presionado las teclas por mas de 5 segundos, en otros mac puede cambiar la forma de ingresar, puede intentar con "Command + F" o "Command + R".

Una  vez nos muestra una pantalla negra con letras blancas para poder ingresar comandos, digitamos las siguientes lineas:

mount -uw (enter)

rm/var/db/.applesetupdone (enter)

shutdown -h now (enter)

![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/2%20monitor.jpg?raw=true)
imagen: [http://appledigg.com/t/how-to-reset-forgotten-macos-sierra-password/823](http://appledigg.com/t/how-to-reset-forgotten-macos-sierra-password/823)

El equipo se reiniciara y arrancara la pantalla inicial de configuración del primer arranque de MAC:

![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/3%20inicio.png?raw=true)

ya de ahí en adelante continúan con la configuración siguiendo el paso a paso que les indica el instalador:

![](https://github.com/Drax01/Drax01-hacer-un-script-de-instalacion-ubuntu/blob/master/4%20configuracion.png?raw=true)

y listo, quedo restablecido el MAC al valor de fabrica, lo bueno de este procedimiento es que no pierde la información que tenida guardado antes de restablecer el MAC, se puede posteriormente acceder a las anteriores cuentas creadas, solo debe resetear las contraseñas e iniciar sesión de la anterior cuenta con la nueva contraseña. 
