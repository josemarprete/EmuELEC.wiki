# ¿Que es EmuELEC versión Addon?
Es una versión para instalarla como si fuera un Addon en CoreELEC. **Y NO, este ADDON no funciona en KODI de Android, ni de Windows y etc. Solo funciona en CoreELEC.** Esta versión tiene ciertas limitaciones comparada con la versión Standolone de EmuELEC. Estas limitaciones, la podemos ver aquí: https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Diferencias-de-EmuELEC-Addon-VS-Standalone


# ¿Como lo instalo en CoreELEC?
Para instalarlo en CoreELEC, tenemos dos formas de hacerlo. Desde el repositorio de CoreELEC o manualmente descargandonos el .zip desde el github de EmuELEC.

## Método 1: Desde el Repositorio
Este es el método mas sencillo de los dos, al no tener que depender de ningún dispositivo externo y al ser menos pasos.
1. Nos vamos al tvbox con CoreELEC
2. Luego a **"Ajustes/Instalar desde repostorio/CoreELEC Add-ons/Add-ons de programas"**
3. Buscamos **EmuELEC Amlogic**, si usamos la versión normal de CoreELEC **o EmuELEC Amlogic-ng**, si usamos la NG.
4. Presionamos **"Instalar"** y esperamos a que termine el proceso. (Dura alrededor de 5 - 10min)
5. Y ya solo nos quedaría probar, si funciona correctamente.

## Método 2: Manualmente
1. Nos vamos al github del addon: https://github.com/EmuELEC/EmuELEC-Addon/releases/tag/v3.6
2. Descargamos la versión que se corresponda, a nuestra versión de CoreELEC. Si usamos la versión NG, usamos la NG y si usamos la normal, pues la que no pone NG.
3. Pasamos el fichero .zip al tvbox mediante ssh/samba o lo pasamos a un pendrive y lo conectamos al tvbox.
4. Nos vamos al Tvbox con CoreELEC.
5. Ya en CoreELEC, nos vamos a **"Ajustes/Addon/Instalar desde un archivo .zip"** y buscamos el fichero.
6. Presionamos al fichero .zip de EmuELEC y comenzara a instalarse. Esperamos 5 o 10min para que se instale el addon.
7. Probamos si todo funciona correctamente.

# Problemas Comunes:
## ERROR "WE CAN'T FIN ANY SYSTEMS"
Este error, suele ocurrir porque no has pasados los juegos al directorio correspondiente. Hay dos formas para jugar a tus juegos, metiendolos internamente al directorio /storage/roms o mediante un dispositivo externo como esta explicado aqui: https://github.com/josemarprete/EmuELEC-amlogic-no/wiki/Roms-en-Dispositivos-USB

## No puedo acceder a "/storage/roms"
Esto puede ser, porque el directorio real no se ha creado correctamente y por ello el acceso directo, no funciona. Para solventarlo, nos conectamos mediante ssh al tvbox y escribimos lo siguiente. (Varia si usamos la version normal o la NG).
 **Nota**: Sin las comillas.
- **Normal:** "mkdir /storage/.kodi/addons/script.emuelec.Amlogic.launcher/roms"
- **NG:** "mkdir /storage/.kodi/addons/script.emuelec.Amlogic-ng.launcher/roms"

Ya con esto el problema, estaría solventado