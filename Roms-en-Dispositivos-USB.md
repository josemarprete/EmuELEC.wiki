EmuELEC permite usar sus ROMS desde PenDrives o Discos Duros USB.

Se recomienda que el dispositivo USB este en formato NTFS, pero tambien deberia funcionar sin problemas en formato FAT32 y EXT4.

**Aviso: Esto hará que reconozca los juegos del USB, pero no los que tengas en la SD donde tienes instalado EmuELEC. Ya que no se puede leer ambos directorios al mismo tiempo.**

Para hacer esto, simplemente tienes que crear un directorio o carpeta en la raiz de tu dispositivo llamado "roms". En su interior, crea un fichero (no carpeta) llamado "emuelecroms" (¡SIN EXTENSION!)

Luego de esto, tendras que crear las carpetas de los diferentes sistemas dentro del directorio "roms". En este enlace, tienes los nombres correctos de cada directorio: https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Plataformas-soportadas-y-su-correcto-directorio-de-ROMS

Finalmente, te tendra que quedar algo como a continuacion:

```
USB/  
   /roms
    /roms/nes
    /roms/snes
    /roms/genesis
    ...(Todos los sistemas, etc)
    /roms/emuelecroms
```

A continuacion, conecta tu USB y reinicia EmulationStation desde su menu.