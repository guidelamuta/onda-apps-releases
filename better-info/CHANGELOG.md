# BetterInfo — histórico de versões / version history

## 2026.12.27 — 2026-12-27

- **Preto e silêncio:** letreiros, logos, créditos e cenas escuras não contam mais como preto. Agora só é preto o quadro sem nada aceso, também em sequências EXR.
- O preto dos arquivos já analisados é medido de novo na próxima análise. Loudness e checksum guardados continuam valendo.
- Sair do app no meio de uma medição encerra também o FFmpeg, que antes continuava rodando até o fim do filme.
- *__Black and silence:__ titles, logos, credits and dark scenes no longer count as black. Only a frame with nothing lit is black now, in EXR sequences too.*
- *The black of files analysed before is measured again in the next analysis. Saved loudness and checksums still hold.*
- *Quitting the app in the middle of a measurement also stops FFmpeg, which used to keep running to the end of the film.*

## 2026.12.25-3 — 2026-12-25

- **Arquivo cortado ou danificado**: preto, silêncio e loudness avisam até onde o arquivo foi lido.
- Um quadro de sobra antes ou depois do preto agora aparece, e também um último quadro preto.
- Som mais longo que a imagem não atrapalha mais o “Imagem sai”.
- **Sequências**: quadros vazios não param a análise, e os que faltam contam no timecode.
- MOV entrelaçado não recebe mais o aviso de arquivo para internet.
- Abrir de novo um arquivo que mudou faz o app relê-lo.
- Os resultados guardados de preto e silêncio precisam ser analisados de novo.
- *__Cut or damaged file__: black, silence and loudness say how far the file was read.*
- *A leftover frame before or after black now shows, and so does a single black last frame.*
- *Sound longer than the picture no longer affects “Picture out”.*
- *__Sequences__: empty frames don't stop the analysis, and missing ones count in the timecode.*
- *Interlaced MOVs no longer get the web-file warning.*
- *Opening a changed file again re-reads it.*
- *Saved black and silence results must be analysed again.*
- Da 2026.12.25-2 / *From 2026.12.25-2*:
- **Sequência de imagens** (DPX, EXR, TIFF, JPEG 2000, PNG, JPEG): a pasta de quadros numerados vira uma linha só, com o tamanho e a duração da sequência inteira. Avisa quais quadros faltam e quais estão vazios; o frame rate pode ser escolhido quando os arquivos não informam.
- **Checksum**: MD5 e SHA-256 na Ficha, na tabela, no CSV e no relatório. Em **Comparar**, diz se o conteúdo dos arquivos é idêntico.
- **Área útil** em Preto e silêncio: o tamanho da imagem sem as barras pretas (“1920 × 804 · 2,39:1”), a largura de cada barra e se o filme muda de formato no meio.
- Abrir pastas grandes não prende mais a janela.
- *__Image sequences__ (DPX, EXR, TIFF, JPEG 2000, PNG, JPEG): a folder of numbered frames becomes a single row, with the size and duration of the whole sequence. It warns which frames are missing or empty; the frame rate can be chosen when the files don't tell it.*
- *__Checksum__: MD5 and SHA-256 on the Sheet, in the table, the CSV and the report. __Compare__ tells whether the files' content is identical.*
- *__Picture area__ in Black and silence: the size of the picture without the black bars (“1920 × 804 · 2.39:1”), the width of each bar and whether the film changes format midway.*
- *Opening large folders no longer blocks the window.*
- Da 2026.12.25 / *From 2026.12.25*:
- DCP: some o falso aviso de áudio atrasado que aparecia quando a imagem e o som tinham timecodes internos diferentes. O sincronismo vem da CPL.
- DCP: os canais de audiodescrição (VI-N) e de som para deficientes auditivos (HI) aparecem com nome, não mais com um código.
- DCP: closed caption aparece com esse nome, com o idioma e sem o código SMPTE.
- Ficha: áudio com mais de 8 canais cabe no cartão, em linhas de 8; antes o cartão saía da janela.
- - DCP: no more false warning of delayed audio when picture and sound carried different internal timecodes. Sync comes from the CPL.*
- - DCP: the visually impaired narration (VI-N) and hearing impaired (HI) channels are shown by name, no longer as a code.*
- - DCP: closed captions are shown under that name, with their language and without the SMPTE code.*
- - Sheet: audio with more than 8 channels fits its card, in rows of 8; before, the card ran out of the window.*

## 2026.12.25-2 — 2026-12-25

- **Sequência de imagens** (DPX, EXR, TIFF, JPEG 2000, PNG, JPEG): a pasta de quadros numerados vira uma linha só, com o tamanho e a duração da sequência inteira. Avisa quais quadros faltam e quais estão vazios; o frame rate pode ser escolhido quando os arquivos não informam.
- **Checksum**: MD5 e SHA-256 na Ficha, na tabela, no CSV e no relatório. Em **Comparar**, diz se o conteúdo dos arquivos é idêntico.
- **Área útil** em Preto e silêncio: o tamanho da imagem sem as barras pretas (“1920 × 804 · 2,39:1”), a largura de cada barra e se o filme muda de formato no meio.
- Abrir pastas grandes não prende mais a janela.
- *__Image sequences__ (DPX, EXR, TIFF, JPEG 2000, PNG, JPEG): a folder of numbered frames becomes a single row, with the size and duration of the whole sequence. It warns which frames are missing or empty; the frame rate can be chosen when the files don't tell it.*
- *__Checksum__: MD5 and SHA-256 on the Sheet, in the table, the CSV and the report. __Compare__ tells whether the files' content is identical.*
- *__Picture area__ in Black and silence: the size of the picture without the black bars (“1920 × 804 · 2.39:1”), the width of each bar and whether the film changes format midway.*
- *Opening large folders no longer blocks the window.*

## 2026.12.25 — 2026-12-25

- DCP: some o falso aviso de áudio atrasado que aparecia quando a imagem e o som tinham timecodes internos diferentes. O sincronismo vem da CPL.
- DCP: os canais de audiodescrição (VI-N) e de som para deficientes auditivos (HI) aparecem com nome, não mais com um código.
- DCP: closed caption aparece com esse nome, com o idioma e sem o código SMPTE.
- Ficha: áudio com mais de 8 canais cabe no cartão, em linhas de 8; antes o cartão saía da janela.
- - DCP: no more false warning of delayed audio when picture and sound carried different internal timecodes. Sync comes from the CPL.*
- - DCP: the visually impaired narration (VI-N) and hearing impaired (HI) channels are shown by name, no longer as a code.*
- - DCP: closed captions are shown under that name, with their language and without the SMPTE code.*
- - Sheet: audio with more than 8 channels fits its card, in rows of 8; before, the card ran out of the window.*

## 2026.12.24-2 — 2026-12-24

- **DCP e IMF com vários rolos:** aparecem como um programa só, com a duração certa. Antes cada rolo virava outro vídeo, e a duração era a do rolo mais longo
- **Ficha:** diz quantos rolos ou segmentos há e avisa se eles não forem iguais entre si
- **Tabela:** ⇧ + clique parte sempre da última linha clicada, como no Finder
- Esta é a **2026.12.24-2**, a segunda de 24 de dezembro de 2026.
- ***DCPs and IMFs with several reels:** they show as one programme, with the right length. Before, each reel became another video, and the length was that of the longest reel*
- ***Sheet:** says how many reels or segments there are and warns when they are not all alike*
- ***Table:** ⇧-click always starts from the last row clicked, as in Finder*
- *This is **2026.12.24-2**, the second one from December 24, 2026.*

## 2026.12.24 — 2026-12-24

- **Tabela de arquivos:** clique no título da coluna para ordenar, filtre por palavras (`prores 25 fps`, `1920x1080`) e veja a duração e o tamanho somados. Listas com centenas de arquivos ficaram rápidas
- **Medições guardadas:** loudness e preto e silêncio ficam salvos em Documentos/BetterInfo; ao abrir o mesmo arquivo de novo, o resultado já aparece, com a data. O macOS pode pedir acesso à pasta Documentos
- **Quadros ampliados:** clique num quadro da ficha para vê-lo grande, com o timecode; as setas passam para os outros
- **Timecode drop-frame** agora é exato (29,97 e 59,94)
- **Correções:** miniaturas que não carregavam ao passar direto de um vídeo a outro, exportação em JSON de arquivo mudo, quadro repetido em arquivos curtos e avisos falsos de cor e timecode em DCP
- Esta é a **2026.12.24**, de 24 de dezembro de 2026.
- ***File table:** click a column title to sort, filter by words (`prores 25 fps`, `1920x1080`) and see the total duration and size. Lists with hundreds of files are now fast*
- ***Saved measurements:** loudness and black and silence are kept in Documents/BetterInfo; open the same file again and the result is already there, with its date. macOS may ask for access to the Documents folder*
- ***Larger frames:** click a frame on the info page to see it large, with its timecode; the arrow keys move to the others*
- ***Drop-frame timecode** is now exact (29.97 and 59.94)*
- ***Fixes:** thumbnails that did not load when going straight from one video to another, JSON export of silent files, repeated frames in short files, and false colour and timecode warnings in DCPs*
- *This is **2026.12.24**, from December 24, 2026.*

## 2026.12.17 — 2026-12-17

- **Copiar resumo curto** (⌥⌘C): copia uma linha com o nome, o codec, a resolução, o frame rate, o áudio, a duração e o TC inicial, pronta para colar num e-mail ou numa planilha. Por exemplo: "Filme.mov — ProRes 422 HQ · 1920×1080 · 23,976p · PCM 5.1 · 01:32:10,005 · TC 01:00:00:00". Com vários arquivos escolhidos, sai uma linha por arquivo. Fica no menu, num botão no cabeçalho da Ficha e no botão direito da lista de Arquivos.
- Esta é a **2026.12.17**, de 17 de dezembro de 2026.
- ***Copy short summary** (⌥⌘C): copies one line with the name, codec, resolution, frame rate, audio, duration and start TC, ready to paste in an e-mail or a spreadsheet. For example: "Film.mov — ProRes 422 HQ · 1920×1080 · 23.976p · PCM 5.1 · 01:32:10.005 · TC 01:00:00:00". With several files selected, you get one line per file. It's in the menu, in a button on the Report header and in the right-click menu of the Files list.*
- *This is **2026.12.17**, from December 17, 2026.*

## 2026.12.15 — 2026-12-15

- Árvore com seções que abrem e fecham, e busca que destaca o que achou; o Texto também vem em seções.
- Menu Campos: escolha o que aparece no Resumo; o relatório segue a escolha.
- Preto e silêncio (⌘B): onde a imagem entra e sai, preto no meio do programa e trechos de silêncio, com timecode; no cartão, no PDF/HTML/JSON e em colunas do CSV.
- DCP e IMF: loudness e preto e silêncio pedem os arquivos MXF (a CPL sozinha não tem o áudio e a imagem).
- Corrigido: cancelar a medição de loudness num momento exato podia fechar o app.
- Esta é a **2026.12.15**, de 15 de dezembro de 2026.
- *Tree with sections that open and close, and a search that highlights what it finds; the Text also comes in sections.*
- *Fields menu: pick what shows in the Summary; the report follows the choice.*
- *Black and silence (⌘B): where the picture starts and ends, black inside the programme and silent stretches, with timecode; on the card, in PDF/HTML/JSON and as CSV columns.*
- *DCP and IMF: loudness and black and silence need the MXF files (the CPL alone has no audio or picture).*
- *Fixed: cancelling the loudness measurement at an exact moment could close the app.*
- *This is **2026.12.15**, from December 15, 2026.*

## 2026.12.12-2 — 2026-12-12

- A página Conferir saiu do app; o Comparar continua.
- Ficha mais compacta: cartões em colunas que se encaixam sem buracos, o detalhe na mesma linha do valor, quadros menores. Um arquivo comum cabe numa tela só.
- Relatório em PDF com uma página A4 por arquivo (mais o índice), com o loudness numa tabela.
- O idioma das faixas de áudio e legenda aparece em português ("Português", "Inglês").
- Corrigido: com vários arquivos lidos ao mesmo tempo, o texto completo do MediaInfo de um arquivo podia se misturar com o de outro (aparecia em "Todos os campos" do relatório).
- Esta é a **2026.12.12-2**, de 12 de dezembro de 2026.
- *The Check page was removed from the app; Compare stays.*
- *A more compact Sheet: cards in columns that fit together with no gaps, the detail on the same line as the value, smaller frames. A typical file fits on one screen.*
- *PDF report with one A4 page per file (plus the index), with loudness in a table.*
- *Audio and subtitle track languages show in the app's language.*
- *Fixed: when several files were read at once, one file's full MediaInfo text could mix with another's (it showed in the report's "All fields").*
- *This is **2026.12.12-2**, from December 12, 2026.*

## 2026.12.12 — 2026-12-12

- Primeira versão do BetterInfo: a ficha técnica de qualquer arquivo de mídia, lida pela MediaInfoLib.
- Resumo em linguagem de finalização (codec e perfil, frame rate exato, varredura, cor e HDR, timecode e rolo, mapa de áudio canal por canal, legendas), além da Árvore com todos os campos do MediaInfo e o texto clássico.
- Vários arquivos numa tabela com colunas à escolha; DCP e IMF lidos pela CPL.
- Comparar arquivos lado a lado, com as diferenças em destaque.
- Conferir contra uma especificação de entrega: 8 predefinições ★ (ProRes, Web, HDR10, XDCAM, BWF, EBU R128, ATSC A/85) e as suas próprias.
- Loudness EBU R128 (integrado, LRA, true peak), com o programa medido junto quando o áudio vem em faixas mono.
- Relatório em PDF, HTML, CSV, JSON ou texto.
- Botão direito no Finder: Ações Rápidas → Ver no BetterInfo. Também funciona pelo Terminal.
- Esta é a **2026.12.12**, de 12 de dezembro de 2026.
- *First release of BetterInfo: the technical sheet of any media file, read by MediaInfoLib.*
- *A summary in finishing terms (codec and profile, exact frame rate, scan, colour and HDR, timecode and reel, the audio map channel by channel, subtitles), plus the Tree with every MediaInfo field and the classic text.*
- *Many files in one table with the columns you pick; DCP and IMF read through the CPL.*
- *Compare files side by side, with the differences highlighted.*
- *Check against a delivery spec: 8 ★ presets (ProRes, Web, HDR10, XDCAM, BWF, EBU R128, ATSC A/85) and your own.*
- *EBU R128 loudness (integrated, LRA, true peak), with the programme measured together when the audio comes as mono tracks.*
- *Report as PDF, HTML, CSV, JSON or text.*
- *Right-click in Finder: Quick Actions → Show in BetterInfo. It also works from Terminal.*
- *This is **2026.12.12**, from December 12, 2026.*

