# Preguntas y respuestas comunes

## ¿En que dispositivos funciona Emuelec?
Aqui indicamos los dispositivos que soporta EmuELEC: https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Dispositivos-soportados

## ¿Cómo se instala?
Aqui tienes una [pequeña guia de como instalarlo.](https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Instalaci%C3%B3n-y-Actualizaciones)

## ¿Cómo puedo usar roms desde un medio externo?
[Aqui](https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Roms-en-Dispositivos-USB)

## ¿Qué emuladores o plataformas soporta?
[Aqui](https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Plataformas-soportadas-y-su-correcto-directorio-de-ROMS) Eso si, respeta el nombre de las "ROM Path", o de lo contrario, no se mostraran los juegos en el menu principal.

## ¿Cómo puedo cambiar de resolución, ya que mi televisión se queda en negro y no da imagen?
Este problema, tiene fácil solución, desde el menú de EmuElec, desde EmulaStation. Pero si tiene un monitor, tv CRT u otro dispositivo que necesite configurarse antes de arrancar. Tendrás que hacer lo siguiente: En la raíz de la tarjeta o SD o Pendrive, en la partición EmuELEC. Tendrás que crear un fichero llamado "EE_VIDEO_MODE" y dentro de este, puedes agregar su resolución. Por ejemplo, si estuvieras utilizando una televisión CRT, tendrías que añadir "576cvbs" o "480cvbs". Entonces guardamos los cambios y reiniciamos. Ahora el sistema, tendría que iniciar con los parámetros especificados en el fichero.

**Aviso:** Tenga en cuenta que, si cambia de HDMI a CVBS tendrás que cambiar la entrada de su televisor, para que coincida con la configuración que estas utilizando. También asegúrate que el televisor sea compatible con esta resolución.

## ¿Cómo scrapeo las Roms?
La respuesta [aqui](https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/How-to-Scrape-Roms). (En Ingles)

## ¿Cómo añado videos e imágenes locales a mis ROMS?
Las imágenes y los videos deben ubicarse en la carpeta en la misma carpeta que la ROM y con el mismo nombre, pero poniéndole al final del nombre "-image" para las imágenes o "-video" para los videos. Así que tomando como ejemplo un juego de snes (En este caso el SuperMario):

**Para las imágenes:** Tendríamos que crear una carpeta dentro de la ruta de la ROM llamada "images" (storage/roms/snes/images). En este directorio, meteríamos el archivo y lo renombraríamos a "SuperMario-image.jpg

**Para los videos:** Tendríamos que crear una carpeta dentro de la ruta de la ROM llamada "videos"(/Storage/roms/snes/videos) y su interior "SuperMario-video.mp4.

No olvides activar los ajustes, desde el menu de EmuElec. Ya que sino, no se mostraran.

## He seguido la guía para meter ROMS mediante medios externos (SD o pendrive o HDD), pero mis juegos no aparecen ¿Qué puedo hacer?
Algunos dispositivos son realmente rápidos para arrancar y el sistema no tiene el tiempo suficiente para montarlos. Simplemente reinicia desde el menú de EmuELEC con la opción "Restart Emulastation". Si las ROMS están en las rutas correctas, ya deberían aparecer en el menú.

## ¿Cómo puedo reproducir música de fondo?
Para poder reproducirla, los ficheros de audio deben estar en formato .mp3 o .ogg y estar en el directorio (/storage/roms/BGM). A continuación, desde el menú principal en la configuración de audio, tendremos que habilitar "Fronted Music".

## ¿Por que no me funciona X juego?
Puede haber diferentes razones, por la que no funcione.

Lo mas probable que falten las BIOS o que no sean correctas. Por lo que al intentar iniciar un juego, EmuELEC te mostrara una advertencia que los ficheros de las BIOS FALTAN o que las BIOS que usas no han sido probadas (por lo que no se sabe si funcionan). Esta información, también la podemos encontrar en `Menú->CONFIGURACIÓN DE JUEGOS -> BIOS FALTANTES`. Por razones legales, no podemos proporcionar EmuELEC con las BIOS ni proporcionártelas. Por lo que las tendrás que buscar por ti mismo.

Sino obtienes ninguna advertencia referente a las BIOS al iniciar un juego, es posible que este sucediendo otra cosa. La mayoría de veces, podrás obtener un log. Para hacerlo, vaya a `Scripts/Configuración` y presione `08-SEND LOGS`. Esto cargara los registros y le devolverá una URL, que podrás compartir en Discord. Ten en cuenta, que sino compartes un LOG, se nos complicara poder ayudarte.

## ¿Cuál es el usuario y la contraseña, para acceder mediante SSH?
El usuario es "root" y la contraseña es "emuelec". Tambien puedes usar aplicaciones como "WinSCP" o "Filezilla", para introducir ROMS a su dispositivo.

## ¿Bluetooth? 
La respuesta la tienes [aquí](https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Bluetooth-(Espa%C3%B1ol))

## Tengo un mando de PS3, pero no me funciona ¿Que puedo hacer?
Léete esta [guía](https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Usando-Mandos-de-PS3-mediante-Bluetooth)

## No tengo sonido en la version independiente de PPSSPP
Para solventarlo, tienes que ir al menu de PPSPP y en la seccion de audio, desactivar la opcion "Switch on new audio device"

## Mi TV esta siempre en modo HDR cuando utilizo EmuELEC ¿cómo puedo resolverlo?
A: si su televisor no tiene opción para deshabilitar el HDR intente esto:

Edite el archivo `/storage/.config/autostart.sh` (o ConfigFiles/autostart.sh si usa samba/network shares) y añada esto en la línea 10: 

```
echo 0 > /sys/module/am_vecm/parameters/hdr_mode
echo 1 > /sys/module/am_vecm/parameters/sdr_mode
```
Reinicie y el HDR debería estas deshabilitado, si esto no corrigió el problema intenta cambiar el 0 por 1 o 2 hasta encontrar la combinación que funcione en su televisor.

## ¿Como puedo jugar con OpenBOR?
La respuesta, la tienes [aquí](https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/OpenBOR-(Espa%C3%B1ol))

## EmuELEC se me ve verde ¿Como lo puedo solucionar?
En algunos dispositivos, por algún problema de incompatibilidad se visualiza de color verde EmuELEC. Para solventarlo:
1. Conectamos nuestra SD/USB donde tengamos instalado EmuELEC.
2. Buscamos el fichero config.ini en la raíz de nuestra SD/USB y los abrimos con el bloc de notas o el notepad++(mejor este ultimo)
3. Buscamos la linea **"# use_rgb_to_yuv=0"** y le quitamos el **"#"**.
4. Guardamos los cambios y probamos en nuestro tvbox, si ya se visualiza correctamente.

## No me funciona el Bluetooth
El bluetooth, puede que no te funcione por algunos de estos dos motivos:
1. Que el Bluetooth de tu dispositivo, no sea compatible con EmuELEC
2. Que el Bluetooth este apagado, en las ultima versiones de EmuELEC, podemos encenderlo o apagarlo cuando deseemos. Por lo que puede que le hayas desactivado sin querer. Para comprobarlo, nos vamos a los **Ajustes de EmulationStation-> EmuELEC Setting -> Enable Bluetooth**. Si esta activo esta encendido, sino apagado. Si sigue sin funcionar, seguramente tu bluetooth no se compatible con EmuELEC.

## ¿Que versión uso en mi OGA Clon (RK2020, RGB10 o RG351P) o en mi TVBox con EmuELEC modificado (SuperConsole)?
Como comentamos [aquí](https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Preguntas-comunes#en-que-dispositivos-funciona-emuelec). **No ofrecemos soporte a estos dispositivos.** Ya que **incumplen las licencias y las leyes de derechos de autor**, al venderse con roms y bios preinstaladas. Por lo que sinos solicitas soporte para estos dispositivos, se le negara.

## ¿Donde puedo encontrar EmuELEC preconfigurado con roms y bios?
Nosotros no damos soporte a este tipo de imagenes ni la recomendamos, ya que ofrece contenido con derechos de autor y tambien nosotros no sabemos que modifica el creador de estas imagenes, por lo que si tienes un fallo no sabriamos si es error de EmuELEC o por una modificacion que haya realizado el creador de la imagen. Por lo tanto, si usas una imagen preconfigurada y nos solicitas ayuda para solventar un problema de esta imagen, se le negara.

## No me funciona el emulador NDS
Posiblemente no te funcione el emulador de NDS en EmuELEC, porque de serie no viene instalado. Para instalarlo necesitas estar conectado a internet. Después irte a la sección "Scripts" de EmuELEC y presionar a la opción "Install Drastic". Esto procederá a instalar el emulador de NDS "Drastic2 en tu dispositivo y ya posteriormente podrás ejecutar los juegos de NDS, sin problemas.
