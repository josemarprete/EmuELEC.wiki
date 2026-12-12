> **Fork no oficial:** en este fork el formato predeterminado de `EEROMS` es `exfat`, no `fat32`. Para usar FAT32, escribe `vfat` en `ee_fstype`.

Desde la versión 4.2 de EmuELEC se implemento una nueva opción, que nos permite elegir entre 4 sistemas de ficheros para la partición de EEROMS: `fat32`(predeterminado),`ntfs` `ext4` y `extfat`. Eso si, el formato de esta partición la tendremos que definir antes del primer arranque del sistema. Para ello, tenemos que crear un fichero en la raíz de la SD o pendrive llamado `ee-fstype`(Sin ninguna extensión). Si el fichero no existe, por defecto la partición `EEROMS` se formateara en `fat32`. Pero si existe y tiene escrito `ntfs`, `ext4` o `extfat`, la partición se formateara en ese formato que hayamos escrito.

## Aclaraciones y recomendaciones:
- Esta opción, solo se puede utilizar en el primer arranque de EmuELEC
- Si te funciona todo correctamente con FAT32, no recomendamos cambiarlo.
- Usar ExFat, en lugar de NTFS. Cuando sea posible.
- Si usa Linux, EXT4 podría ser la mejor opcion.
- Esta función aun es experimental y puede que tengan errores.
- Si quieres NTFS,  leete la advertencia del ultimo punto

## Instrucciones
Aviso: Si quieres usar FAT32. Omite el el paso 3 y 4.
1. Prepara una SD/Pendrive con la imagen correspondiente para tu dispositivo.
2. Inmediatamente sin quitar la SD/Pendrive, accedemos a la partición EMUELEC
3. Creamos un fichero llamado `ee_fstype` (Sin ninguna extensión).
4. Lo editamos y escribimos el formato que deseamos `ntfs`, `exfat` o `ext4`. Posteriormente guardamos los cambios.
5. Introducimos en la partición EMUELEC los ficheros que necesite nuestros dispositivo (dtb, ee_default.txt, etc)
6. Insertamos la SD/Pendrive en el dispositivo y si todo 

## Advertencia del sistema de ficheros NTFS
Se intento hacer todas las pruebas posibles con la nueva función `ee_fstype`. Pero aun puede haber errores y en donde mas posibilidades hay que los haya, es en el sistema de ficheros `NTFS`, ya que ha sido el mas problemático. Por ello le sugerimos que use antes `FAT32` o `EXTFAT`, ya que ambos funcionan sin problema en ordenadores con Windows y MAC. Ademas `NTFS` puede tener problemas con la carpeta de actualizaciones de EmuELEC, por ello recomendamos usar este sistema de ficheros como ultimo recurso.