# Wiki do EmuELEC Amlogic-no

[English](Home) | **Português (Brasil)** | [Español](Inicio)

Esta é a wiki do [EmuELEC-amlogic-no](https://github.com/josemarprete/EmuELEC-amlogic-no/blob/amlogic-no/README.pt-BR.md), um **fork não oficial** do [EmuELEC](https://github.com/EmuELEC/EmuELEC). Ele não é afiliado à equipe do EmuELEC nem tem suporte dela. Por favor, não peça ajuda a eles sobre este fork.

## Comece aqui
* [Como instalar](Instalação-PT-BR)
* [Como atualizar](#atualização)
* [Salvar, carregar e sair pelo controle](Atalhos-do-controle-PT-BR)
* [Aparelhos testados](https://github.com/josemarprete/EmuELEC-amlogic-no/blob/amlogic-no/README.pt-BR.md#aparelhos-testados)
* [Problemas conhecidos](https://github.com/josemarprete/EmuELEC-amlogic-no/blob/amlogic-no/README.pt-BR.md#problemas-conhecidos)
* [O que este fork muda](https://github.com/josemarprete/EmuELEC-amlogic-no/blob/amlogic-no/README.pt-BR.md#o-que-foi-alterado-e-corrigido)

## Atualização
**Não use "Force Update" nem a atualização de sistema embutida.** Elas baixam versões oficiais do EmuELEC, não as deste fork.

Para passar para uma versão mais nova, grave a nova imagem:

1. Faça backup das configurações em **EmuELEC Settings → Danger Zone → Backup EmuELEC Configs**.
2. Copie os jogos, os saves e o arquivo de backup (`backup/ee_backup_config.tar.gz`) da partição `EEROMS` para o computador. **Gravar a nova imagem apaga tudo no cartão ou pendrive.**
3. Baixe a nova imagem na [página de versões](https://github.com/josemarprete/EmuELEC-amlogic-no/releases) e siga [Como instalar](Instalação-PT-BR).
4. Copie seus arquivos de volta. Para recuperar as configurações, coloque o arquivo de backup na mesma pasta e reinicie. Guarde uma cópia, porque ele é apagado depois de aplicado.

## Outras páginas
As demais páginas estão em inglês ou espanhol, no menu ao lado. Quase todas foram escritas pelos colaboradores da [wiki oficial do EmuELEC](https://github.com/EmuELEC/EmuELEC/wiki), e todo o crédito é deles. Algumas citam aparelhos para os quais este fork não tem imagem, como S905, S912 e Odroid Go Advance.

* [Sistemas suportados e pastas das ROMs](Supported-Platforms-And--Correct-Rom-Path) (inglês)
* [Arquivos de BIOS necessários](Bios) (inglês)
* [Perguntas comuns](Common-Questions---FAQ) (inglês)

## Precisa de ajuda?
Pergunte no [Discord](https://discord.com/invite/nUYf23cEZx). Informe o modelo da box, o chip, a RAM, o arquivo de device tree usado e os logs.

Para obter os logs, abra **Scripts / Setup** no EmulationStation e escolha **08 - send logs**. Ele envia os logs e mostra um link para você compartilhar.
