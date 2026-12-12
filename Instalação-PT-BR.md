[English](How-to-Install) | **Português (Brasil)**

# Como instalar

## 1. Baixe a imagem
Pegue a imagem na [página de versões](https://github.com/josemarprete/EmuELEC-amlogic-no/releases):

| Imagem | Para usar em |
| --- | --- |
| `Generic` | **TV boxes** com S905X2, S905Y2, S905X3, S905X4, S905Y4, S905W2, S922X ou S928X |
| `Khadas_VIM1S` | Khadas VIM1S |
| `Khadas_VIM4` | Khadas VIM4 |
| `Odroid_C4` | Odroid C4 |
| `Odroid_N2` | Odroid N2 / N2+ |
| `Radxa_Zero` | Radxa Zero |
| `Radxa_Zero2` | Radxa Zero 2 |
| `Alta` | Libre Computer Alta |
| `Solitude` | Libre Computer Solitude |

## 2. Grave a imagem
Use um cartão SD ou pendrive rápido, de pelo menos 8 GB. Grave o arquivo `.img.gz` com o [Raspberry Pi Imager](https://www.raspberrypi.com/software/) ou um programa parecido. Isso apaga tudo no cartão ou pendrive.

## 3. Escolha o device tree (somente na imagem `Generic`)
Pule este passo se usar a imagem de uma placa específica.

1. Abra a partição `EMUELEC` no computador.
2. Na pasta `device_trees`, encontre o arquivo do seu aparelho. O começo do nome é a família do chip:

| Chip | Arquivos que começam com |
| --- | --- |
| S905X2 / S905Y2 | `g12a_` |
| S922X / A311D | `g12b_` |
| S905X3 / S905D3 | `sm1_` |
| S905X4 | `sc2_` |
| S905Y4 / S905W2 | `s4_` |
| S928X | `s5_` |
| A311D2 | `t7_` |

3. Escolha de acordo com a quantidade **real** de RAM (`2g`, `4g`). Se a box tiver rede gigabit e houver um arquivo `1gbit`, use esse. Se houver um arquivo com o nome da sua box, use ele.
4. Copie o arquivo para a raiz da partição e renomeie para `dtb.img`.

O Windows pode esconder as extensões e deixar o nome como `dtb.img.img`. Ative **Extensões de nomes de arquivos** no Explorador de Arquivos para conferir.

**Não use um device tree de outra versão ou de outro sistema.**

Se não souber qual é o chip, execute em um aplicativo de terminal no Android: `cat /proc/device-tree/amlogic-dt-id`

A lista completa de arquivos está em [How to install](How-to-Install#device-tree-files-in-the-generic-image).

## 4. Primeira inicialização
1. Coloque o cartão ou pendrive na box.
2. Na primeira vez, é preciso fazer a box iniciar por ele. Segure o botão **reset** enquanto liga a energia. Ele costuma ficar escondido dentro do conector AV ou embaixo da box, então use um palito. Se não houver botão, use um aplicativo Android como o Reboot to LibreELEC, ou execute `reboot update` em um aplicativo de terminal.
3. Espere o sistema se redimensionar e reiniciar. Em cartões lentos, isso pode levar vários minutos.
4. Configure o controle quando for pedido.

**Tela preta?** Tente outro arquivo de device tree. **Abriu o Android?** Verifique se a imagem foi gravada corretamente e se o botão reset foi pressionado.

## 5. Coloque seus jogos
Copie os jogos para a pasta de cada sistema na partição `EEROMS`. Veja os [sistemas suportados e suas pastas](Supported-Platforms-And--Correct-Rom-Path) e os [arquivos de BIOS](Bios), em inglês. Sistemas com a pasta vazia ficam ocultos.

A `EEROMS` é formatada em exFAT. Para usar outro sistema de arquivos, crie um arquivo chamado `ee_fstype` na partição `EMUELEC` **antes da primeira inicialização**, contendo `vfat`, `ntfs`, `ext4`, `exfat` ou `no` (sem partição separada).
