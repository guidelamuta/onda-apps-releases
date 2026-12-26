# DCP-o-matic Player Patcher — histórico de versões / version history

## 2026.12.25-2 — 2026-12-25

- Instalar, atualizar e restaurar ficaram mais seguros: o Player só é trocado depois de testado. Se algo falhar ou você cancelar antes da troca, o anterior continua no lugar.
- O app reconhece e conserta um Player que ficou pela metade.
- **Libras**: a imagem certa aparece logo ao entrar num novo rolo, acompanha sem atraso ao arrastar o tempo, e trechos com intérprete parado em fundo escuro não são mais tratados como vazios.
- A navegação volta a funcionar depois de carregar a KDM.
- “Só a audiodescrição” lembrada não deixa mais mudo um filme que não informa os canais.
- Corrigida uma possível queda ao fechar o Player.
- *Installing, updating and restoring are safer: the Player is replaced only after it is tested. If something fails or you cancel before the swap, the previous one stays in place.*
- *The app detects and repairs a Player left half installed.*
- *__Sign language__: the right video shows as soon as a new reel starts, keeps up when you drag the timeline, and parts with a still interpreter on a dark background are no longer treated as empty.*
- *Navigation works again after the KDM is loaded.*
- *A remembered “audio description only” no longer mutes a film that doesn't identify its channels.*
- *Fixed a possible crash when quitting the Player.*
- Da 2026.12.25 / *From 2026.12.25*:
- No Player, o menu Acessibilidade ganhou **Tamanho da janela de Libras** (1/4, 1/3 ou 1/2 da altura da tela) e **Primeiro trecho com Libras** (⌥⌘↑) e **Último trecho com Libras** (⌥⌘↓).
- O Player agora abre como você o deixou: a audiodescrição e o HI no mesmo modo, e a janela de Libras aberta se ela estava aberta.
- In the Player, the Accessibility menu gains **Sign language window size** (1/4, 1/3 or 1/2 of the screen height) and **First part with sign language** (⌥⌘↑) and **Last part with sign language** (⌥⌘↓).
- The Player now opens the way you left it: audio description and HI in the same mode, and the sign language window open if it was open.

## 2026.12.25 — 2026-12-25

- No Player, o menu Acessibilidade ganhou **Tamanho da janela de Libras** (1/4, 1/3 ou 1/2 da altura da tela) e **Primeiro trecho com Libras** (⌥⌘↑) e **Último trecho com Libras** (⌥⌘↓).
- O Player agora abre como você o deixou: a audiodescrição e o HI no mesmo modo, e a janela de Libras aberta se ela estava aberta.
- In the Player, the Accessibility menu gains **Sign language window size** (1/4, 1/3 or 1/2 of the screen height) and **First part with sign language** (⌥⌘↑) and **Last part with sign language** (⌥⌘↓).
- The Player now opens the way you left it: audio description and HI in the same mode, and the sign language window open if it was open.

## 2026.12.24-2 — 2026-12-24

- **Player para macOS 26 ou anterior:** esta edição do DCP-o-matic Player passou pela bateria de testes completa pela primeira vez, rodando como Intel num Mac com Apple Silicon. Nada precisou mudar no plugin
- **Licenças e guia:** corrigido o nome do arquivo que traz o código-fonte do plugin. Ele vai dentro do "…-source.zip" de cada versão
- Esta é a **2026.12.24-2**, a segunda de 24 de dezembro de 2026.
- ***Player for macOS 26 or earlier:** this edition of the DCP-o-matic Player went through the full test set for the first time, running as Intel on an Apple Silicon Mac. Nothing had to change in the plugin*
- ***Licences and guide:** corrected the name of the file that carries the plugin's source code. It is inside each release's "…-source.zip"*
- *This is **2026.12.24-2**, the second one from December 24, 2026.*

## 2026.12.24 — 2026-12-24

- No Player, o menu Acessibilidade ganhou **Salvar quadro da Libras…** (⇧⌥⌘S): grava em PNG o quadro do intérprete que está na tela, com o título do filme e o tempo no nome do arquivo
- Testado também com o Player beta 2.19.4 e com um DCP de dois rolos (a navegação pela Libras funciona entre rolos)
- Esta é a **2026.12.24**, de 24 de dezembro de 2026.
- *In the Player, the Accessibility menu gains **Save sign language frame…** (⇧⌥⌘S): saves the interpreter frame on screen as a PNG, with the film title and the time in the file name*
- *Also tested with the Player 2.19.4 beta and with a two-reel DCP (sign language navigation works across reels)*
- *This is **2026.12.24**, from December 24, 2026.*

## 2026.12.17 — 2026-12-17

- No Player, o menu Acessibilidade ganhou:
  - **Deficiência auditiva (HI):** desligado, mixado ao som do filme ou só a trilha HI (⌥⌘7/8/9);
  - **nível da audiodescrição** no trecho atual, no menu e num medidor no pé da janela de Libras;
  - **posição da janela de Libras:** os quatro cantos da tela do Player, ou tela cheia no outro monitor (⇧⌥⌘F);
  - **navegação pela Libras:** próximo trecho com Libras (⌥⌘→), anterior (⌥⌘←) e próximo trecho sem Libras (⇧⌥⌘→).
- Depois de instalar ou restaurar, o app abre o Player escondido para conferir que ele abre, e avisa na hora se não abrir.
- Restaurar o Player beta 2.19.3 original agora deixa um Player que abre. O pacote oficial dessa versão não abre sem o caminho das bibliotecas, então o app acrescenta esse caminho.
- Testado com o Player estável 2.18.53 e o beta 2.19.3: Libras, audiodescrição, HI, medidor, navegação, posição da janela, DCP criptografado com e sem KDM e restauração.
- Esta é a **2026.12.17**, de 17 de dezembro de 2026.
- *In the Player, the Accessibility menu gains:*
  - ***Hearing impaired (HI):** off, mixed with the film sound or the HI track only (⌥⌘7/8/9);*
  - *the **audio description level** at the current point, in the menu and on a meter at the bottom of the sign language window;*
  - ***sign language window position:** the four corners of the Player's screen, or full screen on the other display (⇧⌥⌘F);*
  - ***sign language navigation:** next part with sign language (⌥⌘→), previous (⌥⌘←) and next part without sign language (⇧⌥⌘→).*
- *After installing or restoring, the app opens the Player hidden to check that it opens, and tells you right away if it doesn't.*
- *Restoring the original Player 2.19.3 beta now leaves a Player that opens. The official package for that version doesn't open without the library path, so the app adds that path.*
- *Tested with Player 2.18.53 (stable) and 2.19.3 (beta): sign language, audio description, HI, meter, navigation, window position, encrypted DCP with and without KDM, and restore.*
- *This is **2026.12.17**, from December 17, 2026.*

## 2026.12.16 — 2026-12-16

- O Player beta 2.19.3 agora abre depois do patch. O pacote oficial dessa versão saiu com um defeito: uma biblioteca procura outra sem dizer onde, e o Player não abre nem sem o patch. O Patcher completa esse caminho ao instalar. Quem já instalou o 2.19.3 recebe a correção ao rodar o Patcher de novo.
- Testado com o Player estável 2.18.53 e o beta 2.19.3: Libras, audiodescrição e DCP criptografado com KDM.
- Esta é a **2026.12.16**, de 16 de dezembro de 2026.
- *The Player 2.19.3 beta now opens after patching. The official package for that version shipped with a defect: one library looks for another without saying where, so the Player doesn't open even without the patch. The Patcher adds that path when it installs. Anyone who already installed 2.19.3 gets the fix by running the Patcher again.*
- *Tested with Player 2.18.53 (stable) and 2.19.3 (beta): sign language, audio description and encrypted DCP with KDM.*
- *This is **2026.12.16**, from December 16, 2026.*

## 2026.12.9-2 — 2026-12-09

- **Licença AGPL-3**: o app (o instalador) passa da GNU GPL 3 para a GNU Affero GPL versão 3 ou posterior. Continua software livre e gratuito, com o código-fonte nesta mesma página (arquivo …-source.zip). A diferença: quem oferecer uma versão modificada como serviço pela rede também precisa abrir o código.
- O plugin instalado no Player continua GPL 2 ou posterior, como o DCP-o-matic.
- Esta é a **2026.12.9-2**, de 9 de dezembro de 2026.
- ***AGPL-3 licence**: the app (the installer) moves from the GNU GPL 3 to the GNU Affero GPL version 3 or later. It remains free software, free of charge, with the source code on this same page (…-source.zip file). The difference: anyone who offers a modified version as a service over a network must also open the code.*
- *The plugin installed in the Player remains GPL 2 or later, like DCP-o-matic.*
- *This is **2026.12.9-2**, from December 9, 2026.*

## 2026.12.9 — 2026-12-09

- **Software livre (GPL-3)**: o app (o instalador) agora é software livre, sob a GNU GPL versão 3 ou posterior. O código-fonte desta versão está nesta mesma página (arquivo …-source.zip). O plugin continua GPL 2 ou posterior, com o código no arquivo …-plugin-source.zip.
- O item do menu Ajuda agora se chama **Licenças**: mostra a licença do app e as dos componentes de terceiros.
- Esta é a **2026.12.9**, de 9 de dezembro de 2026.
- ***Free software (GPL-3)**: the app (the installer) is now free software, under the GNU GPL version 3 or later. This version's source code is on this same page (…-source.zip file). The plugin stays GPL 2 or later, with its code in the …-plugin-source.zip file.*
- *The Help menu item is now called **Licences**: it shows the app's licence and those of the third-party components.*
- *This is **2026.12.9**, from December 9, 2026.*

## 2026.12.8-2 — 2026-12-08

- **Interruptores**: todo liga/desliga agora é um interruptor pequeno, igual em todos os apps; clicar no texto ao lado também liga e desliga.
- A versão agora é a data da publicação: esta é a **2026.12.8-2**, a segunda do dia 8 de dezembro de 2026. As atualizações automáticas continuam iguais.
- **Ajustes › Arquivos**: mostra os programas baixados pelos Onda Apps, com botões para mostrar no Finder e apagar.
- ***Switches**: every on/off option is now a small switch, the same in every app; clicking the text next to it also turns it on or off.*
- *The version is now the publish date: this one is **2026.12.8-2**, the second of December 8, 2026. Automatic updates work as before.*
- ***Settings › Files**: shows the programs downloaded by the Onda Apps, with buttons to show them in the Finder or delete them.*

## 2026.12.8 — 2026-12-08

- A versão agora é a data da publicação: esta é a **2026.12.8**. Se sair outra no mesmo dia, ela vem como 2026.12.8-2. As atualizações automáticas continuam iguais.
- **Ajustes › Arquivos**: mostra os programas baixados pelos Onda Apps, com botões para mostrar no Finder e apagar.
- *The version is now the publish date: this one is **2026.12.8**. Another release on the same day would be 2026.12.8-2. Automatic updates work as before.*
- ***Settings › Files**: shows the programs downloaded by the Onda Apps, with buttons to show them in the Finder or delete them.*

## 1.7 — 2026-12-04

- Guia com a seção "Termos de uso e marcas": o app é gratuito e fornecido como está, sem garantia, e não é afiliado ao projeto DCP-o-matic.
- No Finder, o app aparece na categoria Vídeo.
- Licenças de terceiros (Ajuda → Licenças de terceiros) sem frase de crédito da Onda no cabeçalho.
- *The guide has a "Terms of use and trademarks" section: the app is free and provided as is, without warranty, and not affiliated with the DCP-o-matic project.*
- *In Finder, the app is listed in the Video category.*
- *Third-party licences (Help → Third-Party Licences) without the Onda credit line in the header.*

## 1.6 — 2026-12-03

- Ícone novo, no estilo do macOS 27 Golden Gate: fundo com brilho de vidro e cores mais fáceis de distinguir no Dock. O plugin não mudou.
- *New icon in the macOS 27 Golden Gate style: glassy background and colors that are easier to tell apart in the Dock. The plugin did not change.*

## 1.5 — 2026-12-02

- O app não traz mais texto de crédito nas informações do Finder (Obter Informações).
- *The app no longer carries a credit line in Finder info (Get Info).*

## 1.4 — 2026-12-02

- Na barra de baixo, o link para apoiar o DCP-o-matic (doação ao autor do Player) no lugar do crédito; o Sobre não tem mais a linha de crédito.
- *The bottom bar shows the link to support DCP-o-matic (a donation to the Player's author) instead of the credit line; About no longer has the credit line.*

## 1.3 — 2026-12-02

- Apoiar o DCP-o-matic (doação ao autor do Player) no fim do menu Ajuda e no Sobre.
- *Support DCP-o-matic (donation to the Player's author) at the end of the Help menu and in About.*

## 1.2 — 2026-12-02

- Ajuda → Licenças de terceiros; código-fonte do plugin GPL publicado com cada versão; aviso de não afiliação ao DCP-o-matic.
- *Help → Third-Party Licences; GPL plugin source published with each release; notice of non-affiliation with DCP-o-matic.*

## 1.1 — 2026-11-27

- Novo nome: DCP-o-matic Player Patcher (antes DCP-o-matic Patch Acessibilidade); aviso quando o plugin do Player fica antigo.
- *New name: DCP-o-matic Player Patcher (formerly DCP-o-matic Patch Acessibilidade); notice when the Player's plugin is out of date.*

## 1.0 — 2026-11-27

- Primeira versão online, com atualização automática.
- *First online version, with automatic updates.*
