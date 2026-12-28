# XML Conformer — histórico de versões / version history

## 2026.12.28 — 2026-12-28

- Guia revisto: exemplos mais curtos. A conversão não mudou.
- *Guide revised: shorter examples. The conversion did not change.*

## 2026.12.25-2 — 2026-12-25

- Dois arquivos ou sequências com o mesmo nome não se sobrescrevem mais: o segundo sai como “nome 2”. O arquivo original nunca é regravado.
- **Final Cut**: clipes sincronizados entram só no trecho usado; multicam com vários clipes, som de outro ângulo e áudio destacado saem certos. O que não dá para converter aparece no relatório, em vez de sumir.
- **AAF**: clipes de mesmo nome em cartões diferentes não se misturam, e o som medido em amostras sai na posição certa.
- Timecode drop frame certo em EDL, .drt, projeto do Premiere e brutas.
- Velocidade em sequência aninhada agora gera aviso para refazer no Resolve.
- “Converter de novo e abrir” não muda mais a sua Pasta das brutas, e as predefinições não se perdem se o arquivo de preferências faltar.
- Salvar ou apagar uma predefinição não remove mais arquivos que você colocou ou editou na pasta Presets. A predefinição apagada no app vai para o Lixo, e duas com nomes parecidos (“A/B” e “A-B”) não se substituem mais.
- Cancelar ou fechar o app encerra todos os programas auxiliares, e trabalhos longos usam menos memória.
- *Two files or sequences with the same name no longer overwrite each other: the second is saved as “name 2”. The original file is never overwritten.*
- *__Final Cut__: synchronized clips bring in only the part used; multicams spanning several clips, sound from another angle and detached audio come out right. Items that can't be converted are listed in the report instead of disappearing.*
- *__AAF__: clips with the same name on different cards are no longer mixed up, and sound measured in samples lands in the right place.*
- *Correct drop-frame timecode in EDL, .drt, Premiere projects and camera originals.*
- *Speed changes on nested sequences now give a warning to redo them in Resolve.*
- *“Convert again and open” no longer changes your Originals folder, and presets are kept if the preferences file is missing.*
- *Saving or deleting a preset no longer removes files you added or edited in the Presets folder. Presets deleted in the app go to the Trash, and two with similar names (“A/B” and “A-B”) no longer replace each other.*
- *Cancelling or closing the app stops all helper programs, and long jobs use less memory.*
- Da 2026.12.25 / *From 2026.12.25*:
- **Abrir no Resolve**: Push, Slide, Split e Morph Cut, que o XML só leva como Cross Dissolve, viram a transição equivalente do Resolve depois de importar. Se o Resolve recusar, fica o Cross Dissolve com um marcador ciano.
- **Projetos do Project Manager**: quando as mídias que faltam só existem como cópias recortadas, o app oferece converter de novo com a pasta certa e abrir no Resolve.
- *__Open in Resolve__: Push, Slide, Split and Morph Cut, which the XML only carries as Cross Dissolve, become Resolve's matching transition after the import. If Resolve refuses, the Cross Dissolve stays with a cyan marker.*
- *__Project Manager projects__: when the missing media only exists as trimmed copies, the app offers to convert again with the right folder and open it in Resolve.*

## 2026.12.25 — 2026-12-25

- **Abrir no Resolve**: Push, Slide, Split e Morph Cut, que o XML só leva como Cross Dissolve, viram a transição equivalente do Resolve depois de importar. Se o Resolve recusar, fica o Cross Dissolve com um marcador ciano.
- **Projetos do Project Manager**: quando as mídias que faltam só existem como cópias recortadas, o app oferece converter de novo com a pasta certa e abrir no Resolve.
- *__Open in Resolve__: Push, Slide, Split and Morph Cut, which the XML only carries as Cross Dissolve, become Resolve's matching transition after the import. If Resolve refuses, the Cross Dissolve stays with a cyan marker.*
- *__Project Manager projects__: when the missing media only exists as trimmed copies, the app offers to convert again with the right folder and open it in Resolve.*

## 2026.12.24-2 — 2026-12-24

- **Procurar numa pasta:** duas cópias iguais do mesmo arquivo não contam mais como dúvida; o app usa uma delas
- **Cópias do Project Manager do Premiere:** quando só elas existem na pasta, o registro explica como converter de novo com a Pasta das brutas, que escolhe a cópia certa pelo timecode
- Esta é a **2026.12.24-2**, a segunda de 24 de dezembro de 2026.
- ***Search a Folder:** two identical copies of the same file no longer count as a doubt; the app uses one of them*
- ***Copies made by Premiere's Project Manager:** when only those exist in the folder, the log explains how to convert again with the Originals folder, which picks the right copy by timecode*
- *This is **2026.12.24-2**, the second one from December 24, 2026.*

## 2026.12.24 — 2026-12-24

- **Abrir no Resolve**, corrigido depois de novos testes (DaVinci Resolve 21.2.2):
  - **Resolve recém-aberto:** a importação travava num projeto que nunca foi salvo. Agora ela termina, e o registro lembra de salvar o projeto
  - **Conferência com o export:** apontava "slip de -2" onde não havia; agora usa o frame rate exato da timeline
  - **Mídia HDV 24p (.m2t):** não recebe mais marcadores vermelhos falsos e já entra com o Pixel Aspect Ratio certo (1.33), sem a imagem achatada
- **Guia:** como converter projetos juntados pelo Project Manager do Premiere, usando a Pasta das brutas
- Esta é a **2026.12.24**, de 24 de dezembro de 2026.
- ***Open in Resolve**, fixed after further testing (DaVinci Resolve 21.2.2):*
  - ***Freshly opened Resolve:** the import hung on a project that had never been saved. It now finishes, and the log reminds you to save the project*
  - ***Check against the export:** it reported "slip -2" where there was none; it now uses the timeline's exact frame rate*
  - ***HDV 24p media (.m2t):** no more false red markers, and it comes in with the right Pixel Aspect Ratio (1.33), without the squashed picture*
- ***Guide:** how to convert projects gathered by Premiere's Project Manager, using the Originals folder*
- *This is **2026.12.24**, from December 24, 2026.*

## 2026.12.17 — 2026-12-17

- **Abrir no Resolve** agora faz mais depois de importar (conferido no DaVinci Resolve 21.2.2):
  - **Export de referência numa trilha** "REF export", em modo Difference e desligada: ligue a trilha e o que não bater com o export aparece claro.
  - **Títulos cobertos com o export:** onde havia título ou gerador, o trecho do export entra numa trilha de cima, e a timeline já sai completa para rever.
  - **Conferência dentro do Resolve:** compara um quadro de cada clipe com o export e marca o que não bate, com o slip a fazer. Dá para cancelar sem perder a importação.
  - **Marcadores coloridos:** vermelho = não bate, amarelo = conferir, roxo = título, ciano = transição aproximada.
  - **Flip e frame blending** ligados no Resolve (o XML não leva o flip), e a origem de cada clipe conferida.
- **Mídia que falta:** "Procurar numa pasta…" acha os arquivos antes de importar, comparando também as pastas de cima (cartão, rolo); quando há dois arquivos iguais, pergunta em vez de adivinhar.
- **Soltar no ícone do Dock** com a fila vazia converte e já abre no Resolve (desliga em Ajustes).
- Abrir um arquivo pelo Dock ou pelo Finder não abre mais uma segunda janela.
- Esta é a **2026.12.17**, de 17 de dezembro de 2026.
- ***Open in Resolve** now does more after importing (checked in DaVinci Resolve 21.2.2):*
  - ***Reference export on a track** "REF export", in Difference mode and disabled: enable the track and whatever doesn't match the export shows up bright.*
  - ***Titles covered with the export:** where there was a title or generator, that stretch of the export goes on a track above, so the timeline comes out complete for review.*
  - ***Check inside Resolve:** compares one frame of each clip with the export and marks what doesn't match, with the slip to make. You can cancel it without losing the import.*
  - ***Colored markers:** red = doesn't match, yellow = check, purple = title, cyan = approximated transition.*
  - ***Flip and frame blending** turned on in Resolve (the XML doesn't carry flip), and each clip's source is checked.*
- ***Missing media:** "Search a Folder…" finds the files before importing, also comparing the folders above (card, reel); when there are two identical files, it asks instead of guessing.*
- ***Dropping on the Dock icon** with an empty queue converts and opens in Resolve (turn it off in Settings).*
- *Opening a file from the Dock or the Finder no longer opens a second window.*
- *This is **2026.12.17**, from December 17, 2026.*

## 2026.12.16 — 2026-12-16

- **Abrir no Resolve, Input Scaling:** "Scale full frame with crop" e "Center crop with no resizing" agora chegam certos ao projeto e à timeline do Resolve (antes, o primeiro não era aplicado e o segundo virava o primeiro).
- **Abrir no Resolve, mídia sem acesso:** o Resolve descarta, na importação por script, os clipes cuja mídia não existe (eles não ficam offline). Agora o app lista as mídias que faltam e pergunta antes de importar; se importar mesmo assim, o registro diz quais ficaram de fora.
- Conferido no DaVinci Resolve 21.2.2.
- Esta é a **2026.12.16**, de 16 de dezembro de 2026.
- ***Open in Resolve, Input Scaling:** "Scale full frame with crop" and "Center crop with no resizing" now reach the Resolve project and timeline correctly (before, the first was not applied and the second became the first).*
- ***Open in Resolve, media not reachable:** when importing by script, Resolve drops clips whose media doesn't exist (they don't come in offline). The app now lists the missing media and asks before importing; if you import anyway, the log names what was left out.*
- *Checked in DaVinci Resolve 21.2.2.*
- *This is **2026.12.16**, from December 16, 2026.*

## 2026.12.15 — 2026-12-15

- **Ver as mídias no BetterInfo**: abre a ficha técnica das mídias da timeline convertida; acima de 20 arquivos, pergunta antes (aparece quando o BetterInfo está instalado).
- Esta é a **2026.12.15**, de 15 de dezembro de 2026.
- ***Show the media in BetterInfo**: opens the technical sheet of the converted timeline's media; above 20 files it asks first (shown when BetterInfo is installed).*
- *This is **2026.12.15**, from December 15, 2026.*

## 2026.12.9-2 — 2026-12-09

- **Licença AGPL-3**: o app passa da GNU GPL 3 para a GNU Affero GPL versão 3 ou posterior. Continua software livre e gratuito, com o código-fonte nesta mesma página (arquivo …-source.zip). A diferença: quem oferecer uma versão modificada como serviço pela rede também precisa abrir o código.
- Esta é a **2026.12.9-2**, de 9 de dezembro de 2026.
- ***AGPL-3 licence**: the app moves from the GNU GPL 3 to the GNU Affero GPL version 3 or later. It remains free software, free of charge, with the source code on this same page (…-source.zip file). The difference: anyone who offers a modified version as a service over a network must also open the code.*
- *This is **2026.12.9-2**, from December 9, 2026.*

## 2026.12.9 — 2026-12-09

- **Software livre (GPL-3)**: o app agora é software livre, sob a GNU GPL versão 3 ou posterior. O código-fonte desta versão está nesta mesma página (arquivo …-source.zip).
- O item do menu Ajuda agora se chama **Licenças**: mostra a licença do app e as dos componentes de terceiros.
- Esta é a **2026.12.9**, de 9 de dezembro de 2026.
- ***Free software (GPL-3)**: the app is now free software, under the GNU GPL version 3 or later. This version's source code is on this same page (…-source.zip file).*
- *The Help menu item is now called **Licences**: it shows the app's licence and those of the third-party components.*
- *This is **2026.12.9**, from December 9, 2026.*

## 2026.12.8-2 — 2026-12-08

- **Interruptores**: todo liga/desliga agora é um interruptor pequeno, igual em todos os apps; clicar no texto ao lado também liga e desliga.
- A versão agora é a data da publicação: esta é a **2026.12.8-2**, a segunda do dia 8 de dezembro de 2026. As atualizações automáticas continuam iguais.
- As suas predefinições (um arquivo .json cada) agora ficam em **Documentos/XML Conformer**, fáceis de achar, copiar ou apagar. Na primeira abertura o app traz sozinho os que você já tinha.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- ***Switches**: every on/off option is now a small switch, the same in every app; clicking the text next to it also turns it on or off.*
- *The version is now the publish date: this one is **2026.12.8-2**, the second of December 8, 2026. Automatic updates work as before.*
- *Your presets (one .json file each) are now kept in **Documents/XML Conformer**, easy to find, copy or delete. On first launch the app moves the ones you already had.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 2026.12.8 — 2026-12-08

- A versão agora é a data da publicação: esta é a **2026.12.8**. Se sair outra no mesmo dia, ela vem como 2026.12.8-2. As atualizações automáticas continuam iguais.
- As suas predefinições (um arquivo .json cada) agora ficam em **Documentos/XML Conformer**, fáceis de achar, copiar ou apagar. Na primeira abertura o app traz sozinho os que você já tinha.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- *The version is now the publish date: this one is **2026.12.8**. Another release on the same day would be 2026.12.8-2. Automatic updates work as before.*
- *Your presets (one .json file each) are now kept in **Documents/XML Conformer**, easy to find, copy or delete. On first launch the app moves the ones you already had.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 1.9 — 2026-12-04

- Guia com a seção "Termos de uso e marcas": o app é gratuito e fornecido como está, sem garantia, e os relatórios são conferência técnica de apoio.
- Barra lateral: o atalho (⌘1, ⌘2…) que aparece ao passar o mouse não faz mais o subtítulo da página mudar de linha.
- Licenças de terceiros (Ajuda → Licenças de terceiros) sem frase de crédito da Onda no cabeçalho.
- *The guide has a "Terms of use and trademarks" section: the app is free and provided as is, without warranty, and its reports are supporting technical checks.*
- *Sidebar: the shortcut (⌘1, ⌘2…) shown on hover no longer makes the page subtitle re-wrap.*
- *Third-party licences (Help → Third-Party Licences) without the Onda credit line in the header.*

## 1.8 — 2026-12-03

- Ícone novo, no estilo do macOS 27 Golden Gate: fundo com brilho de vidro e cores mais fáceis de distinguir no Dock.
- *New icon in the macOS 27 Golden Gate style: glassy background and colors that are easier to tell apart in the Dock.*

## 1.7 — 2026-12-02

- O app não traz mais texto de crédito nas informações do Finder (Obter Informações).
- Relatório (HTML e JSON) sem o crédito: o rodapé traz só o nome e a versão do app.
- *The app no longer carries a credit line in Finder info (Get Info).*
- *Report (HTML and JSON) without the credit: the footer shows just the app name and version.*

## 1.6 — 2026-12-02

- No rodapé da barra lateral, o link para apoiar com um café (Buy Me a Coffee) no lugar do crédito; o Sobre não tem mais a linha de crédito.
- *The sidebar footer shows the Buy Me a Coffee link instead of the credit line; About no longer has the credit line.*

## 1.5 — 2026-12-02

- Apoiar com um café (Buy Me a Coffee) no menu Ajuda e no Sobre.
- *Support with a coffee (Buy Me a Coffee) in the Help menu and About.*

## 1.4 — 2026-12-02

- Ajuda → Licenças de terceiros; guias com requisitos de macOS e seção Licenças e privacidade.
- *Help → Third-Party Licences; guides with macOS requirements and a Licences and privacy section.*

## 1.3 — 2026-11-27

- FFmpeg compilado pela Onda a partir do código-fonte oficial (publicado ao lado).
- *FFmpeg built by Onda from the official source (published alongside).*

## 1.2 — 2026-11-27

- Janela de download revisada; ajustes de privacidade no app publicado.
- *Revised download window; privacy clean-up in the published app.*

## 1.1 — 2026-11-27

- App menor: o FFmpeg é baixado uma vez, na primeira abertura.
- *Smaller app: FFmpeg is downloaded once, on first launch.*

## 1.0 — 2026-11-27

- Primeira versão online, com atualização automática.
- *First online version, with automatic updates.*
