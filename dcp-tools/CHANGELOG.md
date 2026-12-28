# DCP Tools — histórico de versões / version history

## 2026.12.27 — 2026-12-27

- **Legendas:** a opção "Legenda feita para" refaz os tempos de legendas marcadas para 25 ou 23,976 quadros/s, que escorregavam ao longo do filme. O relatório mostra onde a última legenda caía e onde cai agora.
- **Deslocar:** nas Legendas, na Libras e na Audiodescrição, um campo adianta ou atrasa tudo, em segundos ou em horas:minutos:segundos:quadros. Serve para tirar claquete e contagem ou para esperar o começo do filme.
- **Conferir, Ir para:** clique no tempo da barra, digite o ponto e tecle Enter.
- **Conferir, tela cheia:** no botão ao lado da barra ou na tecla F, com a Libras e a legenda por cima. F ou Esc saem.
- **Conferir:** a duração aparece e a trilha arrasta assim que o vídeo abre, sem precisar tocar antes.
- *__Subtitles__: the "Subtitle made for" option redoes the times of subtitles made for 25 or 23.976 fps, which used to drift over the film. The report shows where the last subtitle was and where it is now.*
- *__Offset__: in Subtitles, Sign language and Audio description, a field advances or delays everything, in seconds or hours:minutes:seconds:frames. Use it to cut a slate and countdown or to wait for the start of the film.*
- *__Check, Go to__: click the time on the bar, type the point and press Enter.*
- *__Check, full screen__: use the button next to the bar or the F key, with the sign language window and the subtitle on top. F or Esc leave.*
- *__Check__: the length shows and the track can be dragged as soon as the video opens, without playing it first.*

## 2026.12.25-2 — 2026-12-25

- **Libras**: vídeo de celular gravado em pé e vídeo de pixel não quadrado saem na proporção certa. Sem forçar 24 fps, a janela não escorrega mais em relação ao filme.
- **Libras e audiodescrição**: arquivo cortado ou incompleto é recusado com uma mensagem clara, em vez de gerar um WAV mais curto. Cancelar não estraga mais o arquivo anterior.
- **Legendas**: as que estavam no topo, no centro ou de lado continuam lá, e o itálico vale em todas as linhas.
- **Legendas**: o ajuste dos 4 segundos iniciais não empurra mais as que já estavam certas. Se não couber, o relatório diz quais mudaram.
- **.stl e .scc**: início do programa mais confiável, com aviso para conferir a sincronia.
- **Verificar** avisa quando a Libras acaba antes do WAV, **Conferir** vai ao ponto certo da legenda, e refazer o closed caption pergunta antes de substituir os rolos.
- Salvar ou apagar uma predefinição não remove mais arquivos que você colocou ou editou na pasta Presets. A predefinição apagada no app vai para o Lixo, e duas com nomes parecidos (“A/B” e “A-B”) não se substituem mais.
- Cancelar ou fechar o app encerra todos os programas auxiliares, e trabalhos longos usam menos memória.
- *__Sign language__: portrait phone video and non-square-pixel video keep the right proportions. Without forcing 24 fps, the window no longer drifts against the film.*
- *__Sign language and audio description__: truncated or incomplete files are refused with a clear message instead of producing a shorter WAV. Cancelling no longer damages the previous file.*
- *__Subtitles__ placed at the top, center or side stay there, and italics apply to every line.*
- *__Subtitles__: the 4-second opening rule no longer pushes the ones that were already right. If they don't fit, the report says which ones changed.*
- *__.stl and .scc__: more reliable programme start, with a warning to check the sync.*
- *__Verify__ warns when the sign language ends before the WAV, __Check__ jumps to the exact subtitle start, and redoing closed captions asks before replacing the reels.*
- *Saving or deleting a preset no longer removes files you added or edited in the Presets folder. Presets deleted in the app go to the Trash, and two with similar names (“A/B” and “A-B”) no longer replace each other.*
- *Cancelling or closing the app stops all helper programs, and long jobs use less memory.*
- Da 2026.12.25 / *From 2026.12.25*:
- **Conferir**: avisa quando a Libras tem duração diferente do filme ou quando há legendas depois do fim dele, sinais de outra versão do corte.
- **Anterior** e **Próxima** levam ao começo da legenda de antes ou de depois.
- **Teclado no player**: espaço toca e pausa, as setas andam um quadro e, com ⇧, um segundo.
- *__Check__: warns when the sign language video runs a different length from the film, or when subtitles start after it ends, signs of another cut.*
- *__Previous__ and __Next__ jump to the start of the subtitle before or after.*
- *__Player keyboard__: space plays and pauses, the arrows move one frame and, with ⇧, one second.*

## 2026.12.25 — 2026-12-25

- **Conferir**: avisa quando a Libras tem duração diferente do filme ou quando há legendas depois do fim dele, sinais de outra versão do corte.
- **Anterior** e **Próxima** levam ao começo da legenda de antes ou de depois.
- **Teclado no player**: espaço toca e pausa, as setas andam um quadro e, com ⇧, um segundo.
- *__Check__: warns when the sign language video runs a different length from the film, or when subtitles start after it ends, signs of another cut.*
- *__Previous__ and __Next__ jump to the start of the subtitle before or after.*
- *__Player keyboard__: space plays and pauses, the arrows move one frame and, with ⇧, one second.*

## 2026.12.24-2 — 2026-12-24

- **Conferir, erro na audiodescrição:** a linha do arquivo agora diz o motivo (por exemplo, "Esse arquivo não tem nenhuma faixa de áudio"), em vez de só mandar ver o registro
- **Conferir, Libras com audiodescrição e sem filme:** a narração toca inteira. Antes era cortada no fim da janela de Libras
- Esta é a **2026.12.24-2**, a segunda de 24 de dezembro de 2026.
- ***Check, audio description error:** the file's row now says why (for example, that the file has no audio track), instead of only pointing to the log*
- ***Check, sign language with audio description and no film:** the narration plays in full. Before, it was cut at the end of the sign language window*
- *This is **2026.12.24-2**, the second one from December 24, 2026.*

## 2026.12.24 — 2026-12-24

- **Verificar aceita WAV pronto:** o de Libras é conferido pela ISDCF Doc 13 (formato, blocos de 2 s e o vídeo de dentro) e o de audiodescrição pelo formato e pelo nível (avisa de clipe e de arquivo quase mudo)
- **Conferir com audiodescrição:** ouça a narração junto com o filme, só a narração ou só o filme, e veja se ela cai nas pausas dos diálogos. Avisa quando a narração e o filme têm durações diferentes
- Esta é a **2026.12.24**, de 24 de dezembro de 2026.
- *Verify accepts finished WAVs: sign language WAVs are checked against ISDCF Doc 13 (format, 2-second blocks and the video inside), and audio description WAVs by format and level (it warns about clipping and nearly silent files)*
- *Check with audio description: listen to the narration with the film, the narration alone or the film alone, and see whether it falls in the dialogue pauses. It warns when the narration and the film have different lengths*
- *This is **2026.12.24**, from December 24, 2026.*

## 2026.12.17-3 — 2026-12-17

- **A página Pacote saiu.** Libras, closed caption e audiodescrição continuam, cada um na sua página.
- **Audiodescrição:** o áudio da narração vira o WAV do canal 8 (VI-N), mono, 48 kHz, 24 bits. O som não é processado; o app só mede loudness, true peak e LRA.
- **Verificar:** confere um XML de legenda que veio de fora com as regras do verificador do DCP-o-matic e o esquema XML, e manda corrigir no Legendas com um clique.
- **Conferir:** o filme com a janela de Libras no canto e a legenda desenhada por cima, quadro a quadro.
- **Legendas** lê também .ass, .scc, .stl e o XML de outro DCP.
- Pastas inteiras e arquivos soltos no Dock vão sozinhos para a página certa.
- **Correções desta versão:**
  - SCC em timecode não-drop começando em 01:00:00:00 saía 3,6 s atrasado. Agora o SCC usa o tempo nominal, como o STL, e bate com o DCP em 24 fps de um filme telecinado.
  - XML de legenda em ISO-8859-1 ou Windows-1252 perdia os acentos, e XML indentado dava contagem de caracteres errada no Verificar.
  - "Corrigir" num XML do rolo 2 em diante mantém o rolo e o tempo das primeiras legendas.
  - .ass mantém itálico, negrito e cor na segunda linha; legendas roll-up do SCC não criam mais um trecho curtinho entre as frases.
- Esta é a **2026.12.17-3**, de 17 de dezembro de 2026.
- ***The Package page is gone.** Sign language, closed caption and audio description stay, each on its own page.*
- ***Audio description:** the narration audio becomes the channel 8 (VI-N) WAV, mono, 48 kHz, 24-bit. The sound is not processed; the app only measures loudness, true peak and LRA.*
- ***Verify:** checks a subtitle XML from elsewhere against the DCP-o-matic verifier's rules and the XML schema, and sends it to Subtitles to fix with one click.*
- ***Check:** the film with the sign language window in the corner and the subtitle drawn on top, frame by frame.*
- ***Subtitles** also reads .ass, .scc, .stl and another DCP's XML.*
- *Whole folders and loose files dropped on the Dock go to the right page by themselves.*
- ***Fixes in this version:***
  - *SCC in non-drop timecode starting at 01:00:00:00 came out 3.6 s late. SCC now uses nominal time, like STL, and matches the 24 fps DCP of a telecined film.*
  - *Subtitle XML in ISO-8859-1 or Windows-1252 lost its accents, and indented XML gave a wrong character count in Verify.*
  - *"Fix" on an XML from reel 2 onwards keeps the reel and the timing of the first subtitles.*
  - *.ass keeps italic, bold and colour on the second line; SCC roll-up captions no longer create a tiny cue between sentences.*
- *This is **2026.12.17-3**, from December 17, 2026.*

## 2026.12.17-2 — 2026-12-17

- **Audiodescrição:** o áudio da narração vira o WAV do canal 8 (VI-N), mono, 48 kHz, 24 bits. O som não é processado; o app só mede loudness, true peak e LRA.
- **Verificar:** confere um XML de legenda que veio de fora com as regras do verificador do DCP-o-matic e o esquema XML, e manda corrigir no Legendas com um clique.
- **Conferir:** o filme com a janela de Libras no canto e a legenda desenhada por cima, quadro a quadro.
- **Pacote:** Libras, closed caption e audiodescrição numa pasta, conferidos, com relatório de acessibilidade em PDF.
- **Legendas** lê também .ass, .scc, .stl e o XML de outro DCP.
- Pastas inteiras e arquivos soltos no Dock vão sozinhos para a página certa.
- **Correções desta versão:**
  - SCC em timecode não-drop começando em 01:00:00:00 saía 3,6 s atrasado. Agora o SCC usa o tempo nominal, como o STL, e bate com o DCP em 24 fps de um filme telecinado.
  - XML de legenda em ISO-8859-1 ou Windows-1252 perdia os acentos, e XML indentado dava contagem de caracteres errada no Verificar.
  - "Corrigir" num XML do rolo 2 em diante mantém o rolo e o tempo das primeiras legendas.
  - .ass mantém itálico, negrito e cor na segunda linha; legendas roll-up do SCC não criam mais um trecho curtinho entre as frases.
  - O Pacote não reaproveita as próprias saídas quando a mesma pasta é solta de novo.
- Esta é a **2026.12.17-2**, de 17 de dezembro de 2026.
- ***Audio description:** the narration audio becomes the channel 8 (VI-N) WAV, mono, 48 kHz, 24-bit. The sound is not processed; the app only measures loudness, true peak and LRA.*
- ***Verify:** checks a subtitle XML from elsewhere against the DCP-o-matic verifier's rules and the XML schema, and sends it to Subtitles to fix with one click.*
- ***Check:** the film with the sign language window in the corner and the subtitle drawn on top, frame by frame.*
- ***Package:** sign language, closed caption and audio description in one folder, checked, with an accessibility report in PDF.*
- ***Subtitles** also reads .ass, .scc, .stl and another DCP's XML.*
- *Whole folders and loose files dropped on the Dock go to the right page by themselves.*
- ***Fixes in this version:***
  - *SCC in non-drop timecode starting at 01:00:00:00 came out 3.6 s late. SCC now uses nominal time, like STL, and matches the 24 fps DCP of a telecined film.*
  - *Subtitle XML in ISO-8859-1 or Windows-1252 lost its accents, and indented XML gave a wrong character count in Verify.*
  - *"Fix" on an XML from reel 2 onwards keeps the reel and the timing of the first subtitles.*
  - *.ass keeps italic, bold and colour on the second line; SCC roll-up captions no longer create a tiny cue between sentences.*
  - *Package no longer reuses its own outputs when the same folder is dropped again.*
- *This is **2026.12.17-2**, from December 17, 2026.*

## 2026.12.17 — 2026-12-17

- DCP Tools 2026.12.17
- **Audiodescrição:** o áudio da narração vira o WAV do canal 8 (VI-N), mono, 48 kHz, 24 bits. O som não é processado; o app só mede loudness, true peak e LRA.
- **Verificar:** confere um XML de legenda que veio de fora com as regras do verificador do DCP-o-matic e o esquema XML, e manda corrigir no Legendas com um clique.
- **Conferir:** o filme com a janela de Libras no canto e a legenda desenhada por cima, quadro a quadro.
- **Pacote:** Libras, closed caption e audiodescrição numa pasta, conferidos, com relatório de acessibilidade em PDF.
- **Legendas** lê também .ass, .scc, .stl e o XML de outro DCP.
- Pastas inteiras e arquivos soltos no Dock vão sozinhos para a página certa.

## 2026.12.11 — 2026-12-11

- **Closed caption sem o alarme falso do DCP-o-matic**: cada linha sai num só trecho de texto. Com uma palavra em itálico no meio da linha, o verificador do DCP-o-matic acusava “mais de 32 caracteres numa linha” sem existir (erro de contagem dele). Linha toda em itálico continua em itálico; formatação só em parte da linha é retirada, e o relatório diz quantas linhas mudaram.
- **Legenda e open caption**: a formatação fica, e o relatório ganha uma seção de observações quando esse alarme falso pode aparecer.
- **Libras fora da norma avisa na lista**: com “Forçar 24 fps” ou “Ajustar para 480×640” desligados e o vídeo fora desse formato, ou blocos diferentes de 2 s, a linha fica “Com avisos” (ISDCF Doc 13) e o registro abre.
- **Normas conferidas a cada versão**: o XML gerado é testado contra as regras do verificador do DCP-o-matic e os esquemas SMPTE ST 428-7 e Interop, e a Libras contra o ISDCF Doc 13.
- Esta é a **2026.12.11**, de 11 de dezembro de 2026.
- ***Closed captions without DCP-o-matic's false alarm**: every line is written as a single run of text. With one italic word mid-line, the DCP-o-matic verifier reported “more than 32 characters in a line” when there weren't (a counting error in the verifier). A line that is all italic stays italic; formatting on only part of a line is removed, and the report says how many lines changed.*
- ***Subtitles and open captions**: formatting is kept, and the report gets a notes section when that false alarm may show up.*
- ***Off-spec sign language is flagged in the list**: with “Force 24 fps” or “Fit to 480×640” off and the video outside that format, or chunks other than 2 s, the row shows “With warnings” (ISDCF Doc 13) and the log opens.*
- ***Standards checked on every version**: the generated XML is tested against the DCP-o-matic verifier's rules and the SMPTE ST 428-7 and Interop schemas, and the sign language track against ISDCF Doc 13.*
- *This is **2026.12.11**, from December 11, 2026.*

## 2026.12.9-2 — 2026-12-09

- **Licença AGPL-3**: o app passa da GNU GPL 3 para a GNU Affero GPL versão 3 ou posterior. Continua software livre e gratuito, com o código-fonte nesta mesma página (arquivo …-source.zip). A diferença: quem oferecer uma versão modificada como serviço pela rede também precisa abrir o código.
- Esta é a **2026.12.9-2**, de 9 de dezembro de 2026.
- ***AGPL-3 licence**: the app moves from the GNU GPL 3 to the GNU Affero GPL version 3 or later. It remains free software, free of charge, with the source code on this same page (…-source.zip file). The difference: anyone who offers a modified version as a service over a network must also open the code.*
- *This is **2026.12.9-2**, from December 9, 2026.*

## 2026.12.9 — 2026-12-09

- **Software livre (GPL-3)**: o app agora é software livre, sob a GNU GPL versão 3 ou posterior. O código-fonte desta versão está nesta mesma página (arquivo …-source.zip).
- O item do menu Ajuda agora se chama **Licenças**: mostra a licença do app e as dos componentes de terceiros.
- Na interface em inglês, três dicas das legendas apareciam em português; agora estão em inglês.
- Esta é a **2026.12.9**, de 9 de dezembro de 2026.
- ***Free software (GPL-3)**: the app is now free software, under the GNU GPL version 3 or later. This version's source code is on this same page (…-source.zip file).*
- *The Help menu item is now called **Licences**: it shows the app's licence and those of the third-party components.*
- *In the English interface, three subtitle tooltips showed in Portuguese; they are now in English.*
- *This is **2026.12.9**, from December 9, 2026.*

## 2026.12.8-2 — 2026-12-08

- **Interruptores**: todo liga/desliga agora é um interruptor pequeno, igual em todos os apps; clicar no texto ao lado também liga e desliga.
- A versão agora é a data da publicação: esta é a **2026.12.8-2**, a segunda do dia 8 de dezembro de 2026. As atualizações automáticas continuam iguais.
- As suas predefinições (um arquivo .json cada, em Presets/Libras e Presets/Legendas) agora ficam em **Documentos/DCP Tools**, fáceis de achar, copiar ou apagar. Na primeira abertura o app traz sozinho os que você já tinha.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- ***Switches**: every on/off option is now a small switch, the same in every app; clicking the text next to it also turns it on or off.*
- *The version is now the publish date: this one is **2026.12.8-2**, the second of December 8, 2026. Automatic updates work as before.*
- *Your presets (one .json file each, in Presets/Libras and Presets/Legendas) are now kept in **Documents/DCP Tools**, easy to find, copy or delete. On first launch the app moves the ones you already had.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 2026.12.8 — 2026-12-08

- A versão agora é a data da publicação: esta é a **2026.12.8**. Se sair outra no mesmo dia, ela vem como 2026.12.8-2. As atualizações automáticas continuam iguais.
- As suas predefinições (um arquivo .json cada, em Presets/Libras e Presets/Legendas) agora ficam em **Documentos/DCP Tools**, fáceis de achar, copiar ou apagar. Na primeira abertura o app traz sozinho os que você já tinha.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- *The version is now the publish date: this one is **2026.12.8**. Another release on the same day would be 2026.12.8-2. Automatic updates work as before.*
- *Your presets (one .json file each, in Presets/Libras and Presets/Legendas) are now kept in **Documents/DCP Tools**, easy to find, copy or delete. On first launch the app moves the ones you already had.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 2.0 — 2026-12-04

- Guia com a seção "Termos de uso e marcas": o app é gratuito e fornecido como está, sem garantia, e os relatórios são conferência técnica de apoio.
- Barra lateral: o atalho (⌘1, ⌘2…) que aparece ao passar o mouse não faz mais o subtítulo da página mudar de linha.
- Licenças de terceiros (Ajuda → Licenças de terceiros) sem frase de crédito da Onda no cabeçalho.
- *The guide has a "Terms of use and trademarks" section: the app is free and provided as is, without warranty, and its reports are supporting technical checks.*
- *Sidebar: the shortcut (⌘1, ⌘2…) shown on hover no longer makes the page subtitle re-wrap.*
- *Third-party licences (Help → Third-Party Licences) without the Onda credit line in the header.*

## 1.9 — 2026-12-03

- Ícone novo, no estilo do macOS 27 Golden Gate: fundo com brilho de vidro e cores mais fáceis de distinguir no Dock. A mão agora faz o sinal de "Eu te amo" em Libras.
- *New icon in the macOS 27 Golden Gate style: glassy background and colors that are easier to tell apart in the Dock. The hand now makes the "I love you" sign in Libras (Brazilian Sign Language).*

## 1.8 — 2026-12-02

- O app não traz mais texto de crédito nas informações do Finder (Obter Informações).
- *The app no longer carries a credit line in Finder info (Get Info).*

## 1.7 — 2026-12-02

- No rodapé da barra lateral, o link para apoiar com um café (Buy Me a Coffee) no lugar do crédito; o Sobre não tem mais a linha de crédito.
- *The sidebar footer shows the Buy Me a Coffee link instead of the credit line; About no longer has the credit line.*

## 1.6 — 2026-12-02

- Apoiar com um café (Buy Me a Coffee) no menu Ajuda e no Sobre.
- *Support with a coffee (Buy Me a Coffee) in the Help menu and About.*

## 1.5 — 2026-12-02

- Ajuda → Licenças de terceiros; guias com requisitos de macOS e seção Licenças e privacidade.
- *Help → Third-Party Licences; guides with macOS requirements and a Licences and privacy section.*

## 1.4 — 2026-11-27

- Aba Conferir, barra do player nova, andamento numa linha.
- *Check tab, new player bar, progress on one line.*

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
