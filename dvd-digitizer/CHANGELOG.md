# DVD Digitizer — histórico de versões / version history

## 2026.12.28 — 2026-12-28

- Guia: exemplos de nomes de arquivo mais claros. O app funciona como na versão anterior.
- *Guide: clearer file name examples. The app works as in the previous version.*

## 2026.12.25-2 — 2026-12-25

- **Discos riscados**: imagem e som continuam em sincronia depois do trecho ruim, e o aviso volta nas próximas conversões do mesmo disco. Se você converteu um disco riscado numa versão anterior, confira a sincronia.
- **Filmes NTSC** gravados em 24 quadros com marcação de pulldown saem em 23,976, sem quadros repetidos. Títulos NTSC “progressivos” pedem nova análise.
- Nenhum trecho fica de fora quando o disco tem partes sem capítulo.
- Capítulos separados podem ser juntados num arquivo só, sem imagem congelada, e os tempos de títulos e capítulos NTSC foram corrigidos.
- Cópia incompleta do disco é recusada com um aviso claro.
- **Salvar imagem do disco**: o cancelamento responde em trechos danificados, e a cópia desiste depois de 1 hora de tentativas.
- Cancelar não deixa arquivos soltos, e o app só diz que a qualidade está sem alertas quando ela foi conferida em todos os arquivos.
- Salvar ou apagar uma predefinição não remove mais arquivos que você colocou ou editou na pasta Presets. A predefinição apagada no app vai para o Lixo, e duas com nomes parecidos (“A/B” e “A-B”) não se substituem mais.
- *__Scratched discs__: picture and sound stay in sync after the damaged part, and the warning returns in later conversions of the same disc. If you converted a scratched disc with an earlier version, check the sync.*
- *__NTSC films__ stored as 24 frames with pulldown flags come out at 23.976, with no repeated frames. “Progressive” NTSC titles need a new analysis.*
- *Nothing is left out when a disc has parts without a chapter.*
- *Separate chapters can be joined in one file without a frozen picture, and NTSC title and chapter times were corrected.*
- *An incomplete disc copy is refused with a clear message.*
- *__Save Disc Image__: cancel responds in damaged areas, and the copy gives up after 1 hour of tries.*
- *Cancelling leaves no stray files, and the app only says the quality check is clean when it ran on every file.*
- *Saving or deleting a preset no longer removes files you added or edited in the Presets folder. Presets deleted in the app go to the Trash, and two with similar names (“A/B” and “A-B”) no longer replace each other.*
- Da 2026.12.25 / *From 2026.12.25*:
- **Imagem do disco (.iso)**: Arquivo → Salvar imagem do disco copia o DVD do drive inteiro, com menus e extras, com um SHA-256 ao lado. Os setores ilegíveis ficam listados num arquivo de texto.
- **Legenda oculta (CC)**: o app acha a legenda da "linha 21" dos DVDs NTSC e a coloca no arquivo ou num .srt, sem reconhecimento de texto.
- **Legendas forçadas**: as trilhas que o disco marca como forçadas saem marcadas no MP4 e no MKV. **Falas forçadas à parte** separa as falas forçadas de uma trilha mista.
- O Finder oferece "Abrir com" também para .img, .cdr e .udf.
- Correção: conversões e masters grandes usam muito menos memória, principalmente ao calcular o SHA-256.
- *__Disc image (.iso)__: File → Save Disc Image copies the whole DVD in the drive, menus and extras included, with a SHA-256 beside it. Unreadable sectors are listed in a text file.*
- *__Closed captions (CC)__: the app finds the "line 21" captions of NTSC DVDs and puts them in the file or in an .srt, with no text recognition.*
- *__Forced subtitles__: tracks the disc marks as forced come out flagged in MP4 and MKV. __Forced lines apart__ separates the forced lines of a mixed track.*
- *The Finder also offers "Open With" for .img, .cdr and .udf.*
- *Fix: large conversions and masters use much less memory, mainly when computing the SHA-256.*

## 2026.12.25 — 2026-12-25

- **Imagem do disco (.iso)**: Arquivo → Salvar imagem do disco copia o DVD do drive inteiro, com menus e extras, com um SHA-256 ao lado. Os setores ilegíveis ficam listados num arquivo de texto.
- **Legenda oculta (CC)**: o app acha a legenda da "linha 21" dos DVDs NTSC e a coloca no arquivo ou num .srt, sem reconhecimento de texto.
- **Legendas forçadas**: as trilhas que o disco marca como forçadas saem marcadas no MP4 e no MKV. **Falas forçadas à parte** separa as falas forçadas de uma trilha mista.
- O Finder oferece "Abrir com" também para .img, .cdr e .udf.
- Correção: conversões e masters grandes usam muito menos memória, principalmente ao calcular o SHA-256.
- *__Disc image (.iso)__: File → Save Disc Image copies the whole DVD in the drive, menus and extras included, with a SHA-256 beside it. Unreadable sectors are listed in a text file.*
- *__Closed captions (CC)__: the app finds the "line 21" captions of NTSC DVDs and puts them in the file or in an .srt, with no text recognition.*
- *__Forced subtitles__: tracks the disc marks as forced come out flagged in MP4 and MKV. __Forced lines apart__ separates the forced lines of a mixed track.*
- *The Finder also offers "Open With" for .img, .cdr and .udf.*
- *Fix: large conversions and masters use much less memory, mainly when computing the SHA-256.*

## 2026.12.24-2 — 2026-12-24

- **Abrir pelo Finder:** um .iso ou uma pasta de DVD aberta com o app fechado agora abre o disco; antes não abria nada
- **Fechar o app:** com uma imagem de disco aberta, o app podia travar ao fechar. Agora fecha na hora e solta a imagem
- **Ângulos de câmera:** todos aparecem com o número na lista ("Título 1 · ângulo 1", "Título 1 · ângulo 2"), e o registro do arquivo guarda qual é
- Esta é a **2026.12.24-2**, a segunda de 24 de dezembro de 2026.
- ***Opening from the Finder:** an .iso or a DVD folder opened while the app is closed now opens the disc; before, nothing opened*
- ***Quitting the app:** with a disc image open, the app could hang when quitting. It now quits at once and releases the image*
- ***Camera angles:** all of them show their number in the list ("Title 1 · angle 1", "Title 1 · angle 2"), and the file's record says which one it is*
- *This is **2026.12.24-2**, the second one from December 24, 2026.*

## 2026.12.24 — 2026-12-24

- **Imagens de disco:** abre arquivos .iso direto, sem precisar montar antes
- **Ângulos de câmera:** cada ângulo do DVD aparece como um título ("Título 3 · ângulo 2") e é convertido separado
- **Tirar as faixas pretas:** opção que mede as faixas de cima e de baixo (ou dos lados) e corta só elas, sem mudar a proporção da imagem. Vem desligada
- **Volume da cópia de acesso:** opção de levar o som para o padrão de TV (−23 LUFS) ou de web e celular (−16 LUFS). O master fica com o som do disco
- Testado em discos de teste gerados aqui; se um DVD comercial com ângulos ou tarjas sair errado, avise
- Esta é a **2026.12.24**, de 24 de dezembro de 2026.
- ***Disc images:** opens .iso files directly, no need to mount them first*
- ***Camera angles:** each angle of the DVD shows as a title ("Title 3 · angle 2") and is converted on its own*
- ***Remove black bars:** an option that measures the bars at the top and bottom (or the sides) and cuts only those, keeping the shape of the picture. Off by default*
- ***Access copy volume:** an option to bring the sound to the TV standard (−23 LUFS) or web and phones (−16 LUFS). The master keeps the disc's sound*
- *Tested on test discs made here; if a commercial DVD with angles or black bars comes out wrong, let us know*
- *This is **2026.12.24**, from December 24, 2026.*

## 2026.12.17 — 2026-12-17

- **Prévia antes e depois:** uma janela com cortina compara a imagem do disco com o resultado, no mesmo quadro, para conferir desentrelaçamento e limpeza antes de converter o título inteiro.
- **Trechos marcados:** marque trechos com linhas ou serrilhado e o app força o QTGMC e a limpeza só neles.
- **Revisar legendas:** as legendas lidas por OCR do DVD podem ser conferidas e corrigidas imagem por imagem antes de salvar.
- **Discos riscados:** o app relê setor por setor, pula o risco e volta a ler logo depois. O que não dá para ler é preenchido com zeros, e as notas dizem o tempo de cada trecho. Um disco ilegível para com erro em vez de gerar um arquivo vazio.
- **Bandeja:** pode abrir sozinha depois da leitura, só quando nenhum item da fila ainda precisa do disco.
- Tempo restante por item e da fila inteira.
- Esta é a **2026.12.17**, de 17 de dezembro de 2026.
- ***Before and after preview:** a window with a curtain compares the disc picture with the result on the same frame, to check deinterlacing and cleanup before converting the whole title.*
- ***Marked stretches:** mark stretches with combing or jaggies and the app forces QTGMC and cleanup only there.*
- ***Review subtitles:** subtitles read from the DVD by OCR can be checked and corrected image by image before saving.*
- ***Scratched discs:** the app re-reads sector by sector, skips the scratch and resumes reading right after. What can't be read is filled with zeros, and the notes give the time of each stretch. An unreadable disc stops with an error instead of producing an empty file.*
- ***Tray:** can open on its own after reading, only when no item in the queue still needs the disc.*
- *Remaining time per item and for the whole queue.*
- *This is **2026.12.17**, from December 17, 2026.*

## 2026.12.15 — 2026-12-15

- Botão **Ver no BetterInfo**: abre a ficha técnica do arquivo convertido (aparece quando o BetterInfo está instalado).
- Esta é a **2026.12.15**, de 15 de dezembro de 2026.
- *A **Show in BetterInfo** button: opens the technical sheet of the converted file (shown when BetterInfo is installed).*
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
- Nome do arquivo: a opção agora se chama **Resumo do conteúdo**.
- A versão agora é a data da publicação: esta é a **2026.12.8-2**, a segunda do dia 8 de dezembro de 2026. As atualizações automáticas continuam iguais.
- Os seus presets (um arquivo .json cada), o cache das cópias dos discos e os quadros do controle de qualidade agora ficam em **Documentos/DVD Digitizer**, fáceis de achar, copiar ou apagar. Na primeira abertura o app traz sozinho os que você já tinha.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- ***Switches**: every on/off option is now a small switch, the same in every app; clicking the text next to it also turns it on or off.*
- *File name: the option is now called **Content summary**.*
- *The version is now the publish date: this one is **2026.12.8-2**, the second of December 8, 2026. Automatic updates work as before.*
- *Your presets (one .json file each), the disc copy cache and the quality-check frames are now kept in **Documents/DVD Digitizer**, easy to find, copy or delete. On first launch the app moves the ones you already had.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 2026.12.8 — 2026-12-08

- A versão agora é a data da publicação: esta é a **2026.12.8**. Se sair outra no mesmo dia, ela vem como 2026.12.8-2. As atualizações automáticas continuam iguais.
- Os seus presets (um arquivo .json cada), o cache das cópias dos discos e os quadros do controle de qualidade agora ficam em **Documentos/DVD Digitizer**, fáceis de achar, copiar ou apagar. Na primeira abertura o app traz sozinho os que você já tinha.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- *The version is now the publish date: this one is **2026.12.8**. Another release on the same day would be 2026.12.8-2. Automatic updates work as before.*
- *Your presets (one .json file each), the disc copy cache and the quality-check frames are now kept in **Documents/DVD Digitizer**, easy to find, copy or delete. On first launch the app moves the ones you already had.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 2.5 — 2026-12-04

- Legendas sem repetição: em discos que apontam todas as línguas de um título para a mesma faixa (comum em extras), a legenda aparece uma vez só, e some quando o título não tem legenda gravada de verdade.
- A tabela de legendas segue o mesmo layout da de áudio: uma língua por linha, com No arquivo, Separado e Na imagem em colunas alinhadas.
- Subtitles no longer repeat: on discs that point every language of a title at the same stream (common on extras), the subtitle shows once, and disappears when the title has no subtitle actually recorded.
- The subtitle table follows the same layout as the audio one: one language per line, with In the file, Separate and In the picture in aligned columns.

## 2.4 — 2026-12-04

- Botão "Limpar fila": tira todos os itens da fila (também os que esperam um disco), depois de pedir confirmação; os arquivos já convertidos não são apagados.
- Botões para abrir e fechar a bandeja do drive, no rodapé da barra lateral, na página de disco e no menu Arquivo (⌘E / ⇧⌘E). Com disco dentro, Abrir ejeta o disco; ficam desativados enquanto o app lê o disco.
- "Clear Queue" button: removes every item from the queue (also those waiting for a disc), after asking; files already converted are not deleted.
- Buttons to open and close the drive's tray, at the bottom of the sidebar, on the disc page and in the File menu (⌘E / ⇧⌘E). With a disc inside, Open ejects it; they are disabled while the app is reading the disc.
- Requisitos:** Mac com chip Apple · macOS 14 (Sonoma) ou mais novo. Motores opcionais: macOS 15. Super-resolução da Apple: macOS 26.
- Requirements:** Apple silicon Mac · macOS 14 (Sonoma) or later. Optional engines: macOS 15. Apple super resolution: macOS 26.

## 2.3 — 2026-12-03

- Ícone novo, no estilo do macOS 27 Golden Gate: fundo com brilho de vidro e cores mais fáceis de distinguir no Dock.
- *New icon in the macOS 27 Golden Gate style: glassy background and colors that are easier to tell apart in the Dock.*

## 2.2 — 2026-12-02

- O app não traz mais texto de crédito nas informações do Finder (Obter Informações).
- *The app no longer carries a credit line in Finder info (Get Info).*

## 2.1 — 2026-12-02

- Desentrelaçamento mais fiel: o QTGMC reconstrói as linhas com o EEDI3 (diagonais limpas, sem "escadinha") e com o source match, que mantém as linhas originais do disco (fidelidade de 41 para 44 dB).
- Filme sem linhas na cor: listras finas de cor em áreas escuras e saturadas (de filme codificado como entrelaçado) são removidas sem tocar no brilho.
- Quadros resgatados pela cadência 3:2: quando o casamento de campos sai penteado mas o padrão em volta indica um casamento limpo, o app usa esse e o quadro mantém todo o detalhe.
- Ampliação com IA mais natural: a IA só mexe no brilho (sem manchas de cor), o detalhe tem limite suave (sem halos) e o grão é de filme fino no tamanho novo, na intensidade do grão do disco.
- More faithful deinterlacing: QTGMC rebuilds the lines with EEDI3 (clean diagonals, no staircase) and source matching, which keeps the disc's own lines (fidelity from 41 to 44 dB).
- Film without colour lines: fine colour stripes on dark and saturated areas (from film encoded as interlaced) are removed without touching brightness.
- Frames rescued by the 3:2 cadence: when field matching comes out combed but the surrounding pattern points to a clean match, the app uses it and the frame keeps all its detail.
- More natural AI upscaling: the AI only touches brightness (no colour smears), the detail is soft-limited (no halos) and the grain is fine film grain at the new size, as strong as the disc's own.
- Requisitos:** Mac com chip Apple · macOS 14 (Sonoma) ou mais novo. Motores opcionais: macOS 15. Super-resolução da Apple: macOS 26.
- Requirements:** Apple silicon Mac · macOS 14 (Sonoma) or later. Optional engines: macOS 15. Apple super resolution: macOS 26.

## 2.0 — 2026-12-02

- Apoiar com um café (Buy Me a Coffee) no menu Ajuda e no Sobre.
- *Support with a coffee (Buy Me a Coffee) in the Help menu and About.*

## 1.9 — 2026-12-02

- Ajuda → Licenças de terceiros; guias com requisitos de macOS e seção Licenças e privacidade.
- *Help → Third-Party Licences; guides with macOS requirements and a Licences and privacy section.*

## 1.8 — 2026-12-01

- Reparo de pente pixel a pixel no filme.
- *Pixel-by-pixel comb repair on film.*

## 1.7 — 2026-11-28

- Legendas faixa a faixa e compatibilidade por formato.
- *Subtitles track by track and per-format compatibility.*

## 1.6 — 2026-11-28

- Sem resto de pente no filme; áudios faixa a faixa.
- *No leftover combing on film; audio track by track.*

## 1.5 — 2026-11-27

- Nome dos arquivos no estilo DCP e áudios soltos.
- *DCP-style file names and separate audio files.*

## 1.4 — 2026-11-27

- Predefinições por upscaler e valores digitáveis.
- *Presets per upscaler and typed values.*

## 1.3 — 2026-11-27

- FFmpeg compilado pela Onda; motores 3, com licenças e código-fonte publicados ao lado.
- *FFmpeg built by Onda; engines package 3, with licences and source published alongside.*

## 1.2 — 2026-11-27

- Motores menores, botão Cancelar no download; com os motores, IVTC com VFM + QTGMC e controle de qualidade.
- *Smaller engines, Cancel button on download; with the engines, IVTC with VFM + QTGMC and quality check.*

## 1.1 — 2026-11-27

- FFmpeg baixado na primeira abertura; motores QTGMC/Real-ESRGAN baixados pelo app, sem Homebrew.
- *FFmpeg downloaded on first launch; QTGMC/Real-ESRGAN engines downloaded by the app, without Homebrew.*

## 1.0 — 2026-11-27

- Primeira versão online, com atualização automática.
- *First online version, with automatic updates.*
