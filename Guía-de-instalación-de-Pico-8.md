Guía basada en la del usuario Chuck Smith (https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/PICO-8-Setup-Guide)


# Instrucciones:
1. Debemos fijarnos de que tenemos EmuELEC 3.9 o posterior en nuestro dispositivo.
2. Descargarnos la versión de raspberry de PICO-8: https://www.lexaloffle.com/pico-8.php
3. Descomprimir el fichero en /storage/roms/bios (Asegúrate de mantener la carpeta "pico-8" del archivo zip)
4. Reiniciar EmulationStation.

# Nota importante
Si planea ejecutar tus propios juegos, hay un bug en EmuELEC 3.9. Así que después de realizar el ultimo paso de las instrucciones (reiniciar EmulationStation). Modificamos el fichero **/emuelec/scripts/pico8.sh** y sustituimos la siguiente linea:

`CART=name=$(echo "${1}" | cut -f 1 -d '.')`  
por  
`CART=$(echo "${1}")`

Pero si solo esta interesando en Splore, no es necesario que modifiques ningún fichero.

- Pico-8 no se ejecuta como el resto de emuladores en EmuELEC. Lo único que necesitas, es Splore y este te llevara directamente a la consola de fantasía, donde podrás navegar, buscar y jugar directamente desde ella.
- Si tienes tus propios ficheros de PICO-8 en formato .p8 o .png, también puedes ponerlos en /storage/roms/pico-8/ y aparecerán en EmulationStation, donde podrás ejecutarlos.
- Si guardas un fichero .p8 de PICO-8 en tu PC, tendrás que jugar al juego antes de guardarlo, sino, no funcionara en EmuELEC.

# Opcional: Metadatos para Splore
Dado que la PICO-8 es una consola dinámica, no tiene una lista de juegos oficiales. Por lo que actualmente, no es posible extraer los metadatos para la PICO-8
1. Modificamos el fichero /storage/roms/pico-/gamelist.xml por lo siguiente (Si el fichero no existe, tendremos que crearlo):

2. Creamos el directorio /storage/roms/pico-8/images
```
<?xml version="1.0"?>
<gameList>
	<game>
		<path>./splore.p8</path>
		<name>splore</name>
		<desc>Splore is a graphical interface for exploring PICO-8 cartridges. You can use Splore to browse, search, and play cartridges published to the forum (BBS) directly over the Internet. You can also use Splore to navigate the cartridge storage area, with or without an Internet connection.

Select a cartridge to run it. To return to Splore from the running cart, press Start to pause the cart and display the pause menu, then select Exit to Splore.</desc>
		<image>./images/splore-image.png</image>
		<marquee>./images/splore-marquee.png</marquee>
		<thumbnail>./images/splore-thumb.png</thumbnail>
		<releasedate>20140101T000000</releasedate>
		<developer>Joseph White</developer>
		<publisher>Lexaloffle</publisher>
		<genre>Fantasy Console</genre>
		<lang>en</lang>
	</game>
</gameList>
```

3. [Descargamos el fichero ,zip](https://cdn.discordapp.com/attachments/570131631713550337/769995828303364106/pico8-meta.zip) del grupo de discord de EmuELEC y metemos sus ficheros en el directorio que creamos en el paso interior. El .zip debería contener los siguientes ficheros:
- splore-image.png
- splore-marquee.png
- splore-thumb.png
4. Vete a Configuración de juegos -> Actualizar lista de juegos, para que se muestren los nuevos metadatos para Splore.