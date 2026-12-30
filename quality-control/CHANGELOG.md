# QC Validator — histórico de versões / version history

## 2026.12.30 — 2026-12-30

- **Fala em outra língua**: o app agora reconhece também uma fala sozinha em outra língua no meio do filme, a partir de 1,2 s.
- **Falas que só a legenda forçada traduz**: saem num aviso só, em vez de um "Fala sem legenda" para cada uma.
- Cada filme é ouvido de novo na primeira análise com esta versão, e a etapa que confere a língua das falas ficou um pouco mais longa.
- *__Speech in another language__: the app now also recognises a single line in another language in the middle of the film, from 1.2 s.*
- *__Lines that only the forced subtitle translates__: they come out as one notice, instead of one "Speech without a subtitle" for each.*
- *Each film is listened to again in the first analysis with this version, and the step that checks the language of each line takes a little longer.*

## 2026.12.29-3 — 2026-12-29

- **Fala em japonês, chinês, tailandês e coreano**: a checagem de fala sem legenda ficou mais precisa. As falas separadas por uma pausa são divididas no lugar certo, palavras em letra latina no meio da frase não se partem, e falas de duas letras passam a contar.
- Cada filme é ouvido de novo na primeira análise com esta versão.
- *__Speech in Japanese, Chinese, Thai and Korean__: the check for lines without a subtitle is more precise. Lines separated by a pause are split in the right place, words in Latin letters inside a sentence stay whole, and two-character lines now count.*
- *Each film is listened to again in the first analysis with this version.*

## 2026.12.29-2 — 2026-12-29

- **Tempos da fala**: cada fala volta ao ponto do filme em que foi dita, mesmo quando a transcrição junta várias. Com isso, o app acha atrasos e falas sem legenda que antes passavam em filmes com muitas pausas. Cada filme é ouvido de novo na primeira análise.
- **Atraso da legenda**: a medida é afinada pelo início das falas, e o aviso começa em 0,4 s.
- **Fala sem legenda**: encostar na legenda da fala vizinha não conta mais como ter legenda.
- **Aviso novo**: quando o app ouve poucas falas para uma legenda cheia, ele diz que quase não houve comparação.
- **Textos na tela**: se a leitura do filme parar no meio, ela é refeita; se falhar, sai como não medida.
- O loudness medido só onde há fala pode mudar um pouco, porque o silêncio deixou de contar como fala.
- *__Speech timing__: each line goes back to the point in the film where it was said, even when the transcription joins several. The app now finds delays and lines without subtitles that it used to miss in films with many pauses. Each film is listened to again in the first analysis.*
- *__Subtitle delay__: the measurement is refined with the start of each line, and the notice starts at 0.4 s.*
- *__Lines without a subtitle__: touching the subtitle of the next line no longer counts as having one.*
- *__New notice__: when the app hears few lines for a full subtitle file, it says that there was almost no comparison.*
- *__On-screen text__: if reading the film stops midway, it is done again; if that fails, it is shown as not measured.*
- *Loudness measured only where there is speech may change a little, since silence no longer counts as speech.*

## 2026.12.29 — 2026-12-29

- **Leitura de texto na tela**: se o leitor parar no meio, com o Mac muito carregado, o app tenta de novo e, se não conseguir, avisa que não mediu. Antes, nomes dos créditos podiam aparecer como removidos.
- **Listas em grego ou hebraico**: lista de créditos ou de cartelas só nessas escritas sai como Atenção, dizendo que não foi conferida. Antes, não havia aviso.
- **Legenda que falta numa versão com par de línguas**: em PT-JA, por exemplo, é sempre Erro, mesmo que o título do filme comece com uma palavra igual à língua.
- **Título que começa com um código de língua**: EN_Passant_PT-BR é lido como português.
- *__On-screen text reading__: if the reader stops midway on a very busy Mac, the app tries again and, if that fails, says it was not measured. Before, names in the credits could show up as removed.*
- *__Lists in Greek or Hebrew__: a credits or cards list written only in those scripts now gives a Warning that it was not checked. Before, there was no notice.*
- *__Missing subtitles in a version with a language pair__: PT-JA, for instance, is always an Error, even when the film title starts with a word that matches the language.*
- *__Title that starts with a language code__: EN_Passant_PT-BR is read as Portuguese.*

## 2026.12.28-4 — 2026-12-28

- **Legenda queimada em outros alfabetos**: o app compara o texto lido na imagem com a SRT também em russo, ucraniano, japonês, chinês, coreano, árabe, tailandês e hindi. Grego e hebraico o macOS não lê, e o app avisa que não conferiu.
- **Limites de leitura por língua**: japonês, chinês, coreano, tailandês e hindi têm seus próprios limites de caracteres por segundo e por linha, também na legenda para surdos.
- **SRT em codificação antiga**: fora de UTF-8, o app usa a codificação da língua que está no nome do arquivo, como Big5, Shift JIS ou a do Windows em russo.
- **EN-UK no nome**: sem legenda na imagem, sai como Atenção, porque UK pode ser ucraniano ou Reino Unido.
- Na primeira análise de uma entrega antiga, os textos da imagem são lidos de novo.
- **Certificado**: volta a ser gerado no app instalado; na versão anterior, falhava.
- **Língua no nome do arquivo**: palavras do título como "de", "da", "no" e "ar" não são mais lidas como língua. Se a sua matriz já estava confirmada com essas versões na linha errada, elas passam para a linha certa e podem mostrar versões faltando: confira a matriz.
- **PDF em outros alfabetos**: japonês, chinês, coreano, tailandês, hindi, árabe, hebraico, georgiano e armênio saem certos nos relatórios.
- **Loudness de MP4 com timecode**: a cópia corrigida é criada e mantém o timecode.
- **Planilha de versões**: aceita o idioma por extenso, como "Português".
- *__Burned-in subtitles in other alphabets__: the app now also compares the text read in the picture with the SRT in Russian, Ukrainian, Japanese, Chinese, Korean, Arabic, Thai and Hindi. macOS can't read Greek or Hebrew, and the app says the text was not checked.*
- *__Reading limits per language__: Japanese, Chinese, Korean, Thai and Hindi have their own limits for characters per second and per line, also in subtitles for the deaf.*
- *__SRT in an old encoding__: outside UTF-8, the app uses the encoding of the language in the file name, such as Big5, Shift JIS or the Windows one for Russian.*
- *__EN-UK in the name__: with no subtitles in the picture it is a Warning, since UK can mean Ukrainian or United Kingdom.*
- *The first analysis of an old delivery reads the picture text again.*
- *__Certificate__: it is created again in the installed app; in the previous version it failed.*
- *__Language in the file name__: title words such as "de", "da", "no" and "ar" are no longer read as a language. If your matrix was already confirmed with those versions on the wrong row, they move to the right one and may show missing versions: check the matrix.*
- *__PDF in other alphabets__: Japanese, Chinese, Korean, Thai, Hindi, Arabic, Hebrew, Georgian and Armenian come out right in the reports.*
- *__Loudness of MP4 with timecode__: the corrected copy is created and keeps the timecode.*
- *__Version sheet__: the language can be written in full, such as "Português".*

## 2026.12.28-3 — 2026-12-28

- **PSE, perto do limite**: aviso novo (Atenção) para flashes de luz ou de vermelho que ficam logo abaixo do limite, porque o laudo oficial pode reprovar. A procura também não perde mais o vermelho misturado com o que está em volta.
- **Legenda queimada numa versão sem legenda**: o app agora lê o texto antes de acusar. Imagem mais clara na parte de baixo, como fogo, reflexo ou efeito refeito, não vira mais Erro.
- **Atraso de dublagem**: também é achado quando a transcrição junta várias falas num trecho só.
- *__PSE, close to the limit__: new Warning for light or red flashes just under the limit, since the official report may fail them. The search also no longer misses red mixed with what is around it.*
- *__Burned-in subtitles in a version without subtitles__: the app now reads the text before reporting. A brighter bottom of the picture, such as fire, a reflection or a redone effect, is no longer an Error.*
- *__Late dub__: also found when the transcription joins several lines in one section.*

## 2026.12.28-2 — 2026-12-28

- **Wipe A/B e comparação com outra montagem**: o ponto de cada corte agora é achado comparando as imagens dos dois arquivos, no quadro certo, também em DCP. Antes podia cair segundos fora do lugar, com o wipe no trecho errado do master e diferença de imagem que não existe.
- **Sincronismo com outra montagem**: a medida do som em cada trecho podia errar até 40 ms.
- Em análise feita antes desta versão, analise de novo a entrega.
- *__A/B wipe and comparison when the edit differs__: the point of each cut is now found by comparing the pictures of both files, on the right frame, for DCPs too. Before, it could land seconds away, with the wipe on the wrong stretch of the master and a picture difference that is not there.*
- *__Sync when the edit differs__: the sound measurement in each stretch could be off by up to 40 ms.*
- *For an analysis made before this version, analyse the delivery again.*

## 2026.12.28 — 2026-12-28

- **Wipe A/B com outra montagem**: a comparação com o master no player acompanha os cortes, com o deslocamento de cada trecho. No que a versão tem a mais (intervalo comercial, cena acrescentada), o master espera parado e retoma no quadro certo. Em análise feita antes desta versão, analise de novo a entrega.
- *__A/B wipe when the edit differs__: the comparison with the master in the player follows the cuts, with each stretch's own offset. Where the version has extra picture (commercial break, added scene), the master waits and resumes on the right frame. For an analysis made before this version, analyse the delivery again.*

## 2026.12.27-2 — 2026-12-27

- **Atmos dentro do IMF (IAB)**: o app agora lê esse som e mostra canais do leito, objetos, loudness num render 5.1 e o sync com o outro som do pacote. O loudness do Atmos em ADM também ficou mais perto do da Dolby (margem de ±0,5 LU).
- **Montagem diferente do master**: quando a versão tem cena ou preto a mais ou a menos no meio, o relatório diz em que pontos e quantos frames, e compara o resto trecho a trecho.
- **Legenda traduzida fora do lugar**: comparada com a fala pelo sentido das frases, nas línguas de alfabeto latino, sem internet (macOS 14 ou mais novo; no 13, só a legenda em inglês).
- **Dublagem reconhecida pela língua ouvida**: funciona também quando o nome do arquivo traz uma língua só (FILME_EN).
- **Regras de formato do preset também no master**: codec, resolução, frame rate e som pedidos pelo destino passam a valer para o master, inclusive nos presets prontos (Netflix, Disney, Prime Video, Apple TV). Ele só fica de fora quando é a referência de outra versão que cumpre o pedido ou quando o codec pedido é outro.
- **Regras novas do preset**: TC do começo do filme e claquete, resolução mínima, legenda sem formatação, caracteres no nome do arquivo (ligada no Prime Video e no Apple TV) e quadro preto no começo e no fim (ligada no Apple TV).
- **Marcadores do Avid**: não se cruzam mais, e os do mesmo frame viram um só.
- *__Atmos inside an IMF (IAB)__: the app now reads this sound and shows bed channels, objects, loudness in a 5.1 render and sync against the package's other sound. Loudness for Atmos in ADM is also closer to Dolby's (±0.5 LU margin).*
- *__Different edit from the master__: when a version has a scene or black added or missing in the middle, the report says where and how many frames, and compares the rest stretch by stretch.*
- *__Translated subtitles out of place__: compared with the speech by the meaning of the sentences, in Latin-script languages, with no internet (macOS 14 or newer; on 13, English subtitles only).*
- *__Dubs recognised by the language heard__: also works when the file name has a single language (FILM_EN).*
- *__The preset's format rules now cover the master too__: the codec, resolution, frame rate and sound the destination asks for also apply to the master, including in the built-in presets (Netflix, Disney, Prime Video, Apple TV). It is left out only when it is the reference for another version that meets the request, or when the codec asked for is a different one.*
- *__New preset rules__: film start timecode and slate, minimum resolution, subtitles without formatting, characters in the file name (on in Prime Video and Apple TV) and a black frame at the start and end (on in Apple TV).*
- *__Avid markers__: they no longer overlap, and those on the same frame become one.*

## 2026.12.27 — 2026-12-27

- **Imagem congelada**: plano parado que foi mesmo filmado não sai mais como congelado; cartela de texto sobre preto aparece só como Info.
- **Notas do cliente**: lê também o relatório de controle de qualidade em XLSX (as linhas informativas vêm desmarcadas) e os marcadores do Avid com acentos.
- **Legenda que conta de 01:00:00 num vídeo que começa em 00:00:00**: tem aviso próprio, a sincronia é medida certo e a cópia corrigida sai sem a hora a mais.
- **Cópia corrigida da legenda**: aceita o marcador em 00:00:00 no começo do arquivo.
- **Dropbox em disco externo**: arquivo que está só na nuvem não aparece mais como vazio.
- *__Frozen picture__: a still shot that was really filmed is no longer reported as frozen; a text card on black shows only as Info.*
- *__Client notes__: also reads quality control reports in XLSX (informational rows come unticked) and Avid markers with accents.*
- *__Subtitles that count from 01:00:00 for a video that starts at 00:00:00__: they get their own warning, sync is measured correctly and the corrected copy comes out without the extra hour.*
- *__Corrected subtitle copy__: accepts the marker at 00:00:00 at the start of the file.*
- *__Dropbox on an external drive__: a file that is only in the cloud no longer shows as empty.*

## 2026.12.26 — 2026-12-26

- **DCP com vários rolos**: a imagem e o som de todos os rolos são medidos e tocam no player como um filme só. Se falta o arquivo de um rolo ou ele tem outro formato, só um é medido e o app avisa.
- **Notas do cliente**: importe a lista de comentários (marcadores do Resolve, Premiere e Avid, CSV do Frame.io, planilha, texto, DOCX ou PDF) e cada nota vai para o seu timecode.
- **Pedido de correção (PDF)**: só os pontos marcados como Arrumar, por arquivo, com TC, nota e frame, para mandar a quem vai corrigir.
- **Legenda fora de sincronia (SRT e WebVTT)**: o botão da varinha gera uma cópia com os tempos corrigidos; texto, itálico e posição não mudam. Confira a cópia no player.
- *__DCPs with several reels__: the picture and sound of every reel are measured and play in the player as one film. If a reel's file is missing or has another format, only one is measured and the app says so.*
- *__Client notes__: import the list of comments (Resolve, Premiere and Avid markers, Frame.io CSV, spreadsheet, text, DOCX or PDF) and each note goes to its timecode.*
- *__Correction request (PDF)__: only the points marked Fix, by file, with TC, note and frame, to send to whoever will correct them.*
- *__Out-of-sync subtitles (SRT and WebVTT)__: the wand button makes a copy with corrected times; text, italics and position don't change. Check the copy in the player.*

## 2026.12.25-2 — 2026-12-25

- **Quadro exato**: ir para um TC ou abrir um achado mostra o quadro certo, também em 29,97 e 59,94, e a imagem da nota é a do quadro na tela.
- **Decisões protegidas**: se o qc.json não puder ser lido, o app avisa, não grava por cima nem gera relatório sem as decisões. “Voltar ao automático” não apaga mais a conferência visual nem os valores editados, que acompanham arquivos renomeados e novas rodadas.
- **Hash da entrega**: o arquivo de hash que veio com a entrega nunca é trocado, e o app avisa se não bate. **Conferir a cópia** lê mais formatos (SHA-256, listas do Windows) e diz o que não conseguiu ler.
- **Corrigir tags** mantém as legendas e recusa a cópia se alguma faixa se perderia. Cancelar a correção de loudness não deixa arquivo pela metade.
- **Relatórios**: o certificado lista só o que foi conferido, notas longas saem inteiras no PDF e os quadros são da versão atual do arquivo.
- **DCP com vários rolos**: mede o primeiro e avisa que os outros não foram medidos.
- Vídeos de até 1 minuto alinham certo com o master, ou o app diz que não deu. Arquivo que acaba antes do que deveria e imagem parada até o fim agora aparecem.
- Atmos em WAV float é medido corretamente, o silêncio do filme é encontrado mesmo com Libras no canal 15, e WebVTT sem hora e TTML em timecode saem com o tempo certo.
- Leitura ou medida que falha gera aviso e é refeita na próxima análise, em vez de contar como conferida.
- O app pergunta antes de fechar durante relatórios, cópias e troca de tags.
- Salvar ou apagar uma predefinição não remove mais arquivos que você colocou ou editou na pasta Presets. A predefinição apagada no app vai para o Lixo, e duas com nomes parecidos (“A/B” e “A-B”) não se substituem mais.
- Cancelar ou fechar o app encerra todos os programas auxiliares, e trabalhos longos usam menos memória.
- *__Exact frame__: going to a TC or opening a finding shows the right frame, including 29.97 and 59.94, and the note's image is the frame on screen.*
- *__Protected decisions__: if qc.json can't be read, the app warns you, never overwrites it and makes no report without your decisions. “Back to automatic” no longer erases the visual check or edited values, which also follow renamed files and new rounds.*
- *__Delivery hashes__: a hash file that came with the delivery is never replaced, and a mismatch gives a warning. __Check the copy__ reads more formats (SHA-256, Windows lists) and says what it couldn't read.*
- *__Fixing tags__ keeps subtitles and refuses the copy if any track would be lost. Cancelling a loudness fix leaves no partial file.*
- *__Reports__: the certificate lists only what was checked, long notes print in full and frames come from the current file version.*
- *__DCPs with several reels__: measures the first reel and tells you the others were not measured.*
- *Videos up to 1 minute align correctly with the master, or the app says they can't be aligned. Files that end early and a picture still until the end now show.*
- *Atmos in float WAV is measured correctly, film silence is found even with sign language on channel 15, and WebVTT without hours and timecode-based TTML get the right timing.*
- *A reading or measurement that fails gives a warning and is redone in the next analysis, instead of counting as checked.*
- *The app asks before closing during reports, copies and tag changes.*
- *Saving or deleting a preset no longer removes files you added or edited in the Presets folder. Presets deleted in the app go to the Trash, and two with similar names (“A/B” and “A-B”) no longer replace each other.*
- *Cancelling or closing the app stops all helper programs, and long jobs use less memory.*
- Da 2026.12.25 / *From 2026.12.25*:
- **Loudness do Atmos**: o app mede o ADM (WAV) num render 5.1 aproximado, com margem de ±1 LU. É uma estimativa e nunca vira Erro: confirme no Dolby Atmos Renderer.
- **PSE**: agora pega vermelho saturado escuro piscando.
- **Ampliação**: acha mais masters ampliados de uma resolução menor.
- Correção: a leitura de texto na imagem e o player usam muito menos memória em filmes longos.
- *__Atmos loudness__: the app measures the ADM (WAV) on an approximate 5.1 render, with a ±1 LU margin. It is an estimate and never an Error: confirm it in the Dolby Atmos Renderer.*
- *__PSE__: now catches flashing dark saturated red.*
- *__Upscaling__: finds more masters upscaled from a lower resolution.*
- *Fix: on-screen text reading and the player use much less memory on long films.*

## 2026.12.25 — 2026-12-25

- **Loudness do Atmos**: o app mede o ADM (WAV) num render 5.1 aproximado, com margem de ±1 LU. É uma estimativa e nunca vira Erro: confirme no Dolby Atmos Renderer.
- **PSE**: agora pega vermelho saturado escuro piscando.
- **Ampliação**: acha mais masters ampliados de uma resolução menor.
- Correção: a leitura de texto na imagem e o player usam muito menos memória em filmes longos.
- *__Atmos loudness__: the app measures the ADM (WAV) on an approximate 5.1 render, with a ±1 LU margin. It is an estimate and never an Error: confirm it in the Dolby Atmos Renderer.*
- *__PSE__: now catches flashing dark saturated red.*
- *__Upscaling__: finds more masters upscaled from a lower resolution.*
- *Fix: on-screen text reading and the player use much less memory on long films.*

## 2026.12.24-4 — 2026-12-24

- IMF com o Photon: os erros dele entram no relatório só com a mensagem, sem o texto técnico do Java, sem o caminho da pasta do Mac e sem repetição.
- Os guias dizem qual versão do Photon usar e onde pôr os arquivos dele. O Photon e o Java são opcionais e não vêm no app.
- Quarta versão do dia; o resto é igual à 2026.12.24-3.
- *IMF with Photon: its errors go into the report as the message only, without Java's technical text, the Mac's folder path or repeats.*
- *The guides say which Photon version to use and where to put its files. Photon and Java are optional and don't come with the app.*
- *Fourth release of the day; everything else is the same as 2026.12.24-3.*

## 2026.12.24-3 — 2026-12-24

- **Cor do DCP contra o master:** acusa DCP sem a conversão para XYZ, com níveis errados, com gama fora do normal ou com a cor diferente da do master
- **Gerar ASC MHL:** na página Relatório, grava a lista de hashes no padrão da ASC dentro da entrega, só quando você pede e depois de mostrar onde. Pedir de novo confere tudo contra a primeira vez
- **Copiar mensagem:** nos Achados, um texto pronto para e-mail ou WhatsApp com o que está como Arrumar ou Informar, em português ou inglês, por arquivo e com o TC
- **Histórico por cliente ou fornecedor:** os erros que mais se repetem entre as entregas. Fica só neste Mac, fora dos relatórios e da pasta da entrega, e pode ser desligado
- **IMF por dentro:** loudness e canal mudo de cada faixa de som e, contra o master da mesma duração, a imagem e o sincronismo. O IAB (Atmos) não é lido
- **Legenda queimada fora da área segura:** apontada sozinha, com o TC (o DCP não entra)
- **Master ampliado:** avisa, como Info, quando um 4K parece feito de HD
- **PSE em DCP e em sequência de imagens,** e menos alarme falso em movimento rápido. Continua sendo uma pré-análise: confirme no Harding ou em outra ferramenta homologada
- **Wipe A/B** também com DCP, MXF e sequência de imagens
- Uma nota aguda curta no stem de música não é mais apontada como tom de 1 kHz
- Esta é a **2026.12.24-3**, a terceira de 24 de dezembro de 2026.
- ***DCP color against the master:** flags a DCP without the XYZ conversion, with wrong levels, unusual gamma or color different from the master*
- ***Make ASC MHL:** on the Report page, writes the hash list in the ASC standard inside the delivery, only when you ask and after showing where. Asking again checks everything against the first time*
- ***Copy message:** in Findings, ready-made text for e-mail or WhatsApp with everything marked Fix or Tell client, in Portuguese or English, by file and with TC*
- ***History per client or vendor:** the errors that come up most across deliveries. It stays on this Mac, out of the reports and the delivery folder, and can be turned off*
- ***Inside the IMF:** loudness and silent channels of each sound track and, against a master of the same duration, picture and sync. IAB (Atmos) is not read*
- ***Burned-in subtitles outside the safe area:** flagged automatically, with TC (DCPs are left out)*
- ***Upscaled master:** an Info note when a 4K looks made from HD*
- ***PSE on DCPs and image sequences,** and fewer false alarms on fast movement. It is still a pre-check: confirm with Harding or another approved tool*
- ***A/B wipe** now with DCP, MXF and image sequences too*
- *A short high note in the music stem is no longer flagged as a 1 kHz tone*
- *This is **2026.12.24-3**, the third one from December 24, 2026.*

## 2026.12.24-2 — 2026-12-24

- **Medições para o QCTools:** corrigidas. O arquivo saía num formato que o QCTools não lê (abriria sem gráficos e com tudo no tempo zero). As exportações antigas são refeitas ao gerar de novo. Conferido pelas regras do código do QCTools, ainda não no programa
- **PSE (flashes):** quando um arquivo BT.2020 não diz se é PQ ou HLG, o relatório avisa que a medição foi feita como SDR
- **Guia:** o PSE mede só o master em vídeo; sequência de imagens e DCP não entram
- Esta é a **2026.12.24-2**, a segunda de 24 de dezembro de 2026.
- ***Measurements for QCTools:** fixed. The file came out in a form QCTools does not read (it would open with no graphs and everything at time zero). Old exports are redone when you generate again. Checked against the rules in the QCTools source code, not yet in the program itself*
- ***PSE (flashes):** when a BT.2020 file does not say whether it is PQ or HLG, the report says it was measured as SDR*
- ***Guide:** PSE measures the video master only; image sequences and DCPs are not included*
- *This is **2026.12.24-2**, the second one from December 24, 2026.*

## 2026.12.24 — 2026-12-24

- **Epilepsia fotossensível:** a pré-conferência agora acha também o flash em que uma parte da tela acende enquanto a outra apaga; antes só usava o brilho médio do quadro e perdia esses trechos (continua sem substituir o laudo oficial)
- **Nitidez contra o master:** quando a versão começa em outro ponto, a comparação é feita plano a plano; some o alarme falso de "imagem mais borrada" em versões com a cabeça diferente
- Esta é a **2026.12.24**, de 24 de dezembro de 2026.
- *Photosensitive epilepsy: the pre-check now also finds flashes where one part of the screen lights up while another goes dark; it used to rely on the average brightness of the frame and missed them (it still does not replace the official report)*
- *Sharpness against the master: when a version starts at a different point, the comparison is made shot by shot; this removes the false "blurrier picture" alarm in versions with a different head*
- *This is **2026.12.24**, from December 24, 2026.*

## 2026.12.23 — 2026-12-23

- **Correção importante:** quando a análise de um arquivo falhava, o relatório ainda podia dizer "0 erros". Agora a falha aparece como erro
- **Som:** quedas e estalos, 5.1 e 2.0 na mesma faixa de 8 canais, diferenças de codec e bits entre versões e loudness de 5.1 ou 2.0 entregues em WAVs mono
- **Fala:** diálogo baixo demais contra música e efeitos, loudness só do diálogo, audiodescrição por cima da fala e sincronia labial medida pela boca
- **Legendas:** completa e forçada trocadas, números, datas e horas diferentes entre idiomas, legendas fora do lugar, tradução comparada com o original e legenda queimada colorida
- **Créditos:** conferência contra a lista oficial, cartelas obrigatórias e sua ordem, e o que mudou desde a última rodada
- **Imagem:** flashes e padrões de risco para epilepsia fotossensível (pré-conferência, não substitui o laudo oficial), degraus de cor (banding), telecine 3:2 por campos e quadros pulados com regularidade
- **HDR, Atmos e IMF:** metadados HDR10, XML de Dolby Vision, Atmos em ADM BWF e DAMF (o loudness é o declarado, não medido) e pacote IMF com hashes, durações e idiomas (imagem e som dentro do IMF não são medidos)
- **Ler documento…:** lê a especificação ou o edital e propõe os valores do preset, cada um com a página e a frase de onde veio
- Presets novos: Prime Video, Apple TV e TV aberta do Brasil
- **Assinar…:** assina o PDF com um certificado digital do Acesso às Chaves
- Exportação opcional das medições por frame para o QCTools
- Menos alarmes falsos em flashes, créditos, stems, legendas repetidas, WAVs mono por canal e no idioma de faixas só com música
- Esta é a **2026.12.23**, de 23 de dezembro de 2026.
- *Important fix: when the analysis of a file failed, the report could still say "0 errors". The failure now shows as an error*
- *Sound: dropouts and clicks, 5.1 and 2.0 in the same 8-channel track, codec and bit-depth differences between versions, and loudness of 5.1 or 2.0 delivered as mono WAVs*
- *Speech: dialogue too low against music and effects, dialogue-only loudness, audio description over speech, and lip sync measured from the mouth*
- *Subtitles: full and forced swapped, numbers, dates and times that differ between languages, subtitles out of place, translation compared with the original, and coloured burned-in subtitles*
- *Credits: checked against the official list, mandatory cards and their order, and what changed since the last round*
- *Picture: flashes and patterns that are a risk for photosensitive epilepsy (a pre-check, not a replacement for the official report), banding, field-based 3:2 telecine and regularly skipped frames*
- *HDR, Atmos and IMF: HDR10 metadata, Dolby Vision XML, Atmos in ADM BWF and DAMF (loudness is the declared value, not measured) and IMF packages with hashes, durations and languages (picture and sound inside the IMF are not measured)*
- *Read document…: reads the specification or tender and proposes the preset values, each with the page and sentence it came from*
- *New presets: Prime Video, Apple TV and Brazilian broadcast TV*
- *Sign…: signs the PDF with a digital certificate from Keychain Access*
- *Optional export of per-frame measurements for QCTools*
- *Fewer false alarms in flashes, credits, stems, duplicated subtitles, per-channel mono WAVs and the language of music-only tracks*
- *This is **2026.12.23**, from December 23, 2026.*

## 2026.12.22 — 2026-12-22

- **Cópias corrigidas, sem mexer no original:** loudness (só ganho, até o true peak), níveis e gamut, proporção de pixel e ordem de campo. Ficam em `_QC/copias`.
- **Formatos novos:** legendas EBU STL, SCC e TTML/IMSC, closed caption embutido (CEA-608/708), MXF de TV (XDCAM HD422 e AS-11) e KDM dos DCPs.
- **Imagem:** TC e marca d'água queimados, claquete, barras e tom na cabeça, textless no fim do master, cadência, gamut, pixel travado e perda de qualidade contra o master (SSIM/PSNR).
- **Fala:** idioma de cada faixa, M&E e sync da dublagem pela fala; legenda contra a fala e contra os cortes.
- **Entrega:** importar a planilha do cliente, regras da casa por cliente, política de arquivo do destino, perfil ★ Cinema nacional, fila de entregas e pasta vigiada.
- **Relatórios:** visual novo com versão em HTML, Ficha de Análise Técnica no formato do laudo da Cinemateca, certificado verificável (impressão digital, QR e manifesto), achados em JSON e XML, e valor medido que pode ser editado à mão.
- **Player:** ferramentas de conferência visual (forma de onda e vetor, medidores, quatro cantos, cortina A/B, áreas seguras).
- Esta é a **2026.12.22**, de 22 de dezembro de 2026.
- ***Corrected copies, never touching the original:** loudness (gain only, up to the true peak), levels and gamut, pixel aspect and field order. They go to `_QC/copias`.*
- ***New formats:** EBU STL, SCC and TTML/IMSC subtitles, embedded closed captions (CEA-608/708), TV MXF (XDCAM HD422 and AS-11) and the KDMs of DCPs.*
- ***Picture:** burned-in TC and watermark, slate, bars and tone at the head, textless at the end of the master, cadence, gamut, stuck pixel and quality loss against the master (SSIM/PSNR).*
- ***Speech:** language of each track, M&E and dub sync by the speech; subtitles against the speech and against the cuts.*
- ***Delivery:** import the client's spreadsheet, house rules per client, the destination's file policy, a ★ national cinema profile, a delivery queue and a watched folder.*
- ***Reports:** new look with an HTML version, a technical analysis sheet in the format of the Cinemateca report, a verifiable certificate (fingerprint, QR and manifest), findings in JSON and XML, and measured values you can edit by hand.*
- ***Player:** visual checking tools (waveform and vectorscope, meters, four corners, A/B wipe, safe areas).*
- *This is **2026.12.22**, from December 22, 2026.*

## 2026.12.18 — 2026-12-18

- **Sync da legenda pela fala:** acha a legenda feita para outro frame rate (deriva ao longo do filme) e os trechos deslocados, com o TC de cada um.
- **Legenda forçada:** acha as falas e os textos na tela em outra língua e confere se a forçada cobre o que a legenda completa traduz, sem contar músicas nem o que já vem legendado na imagem.
- **Entrelaçamento** lido na própria imagem, em três pontos do filme, e não só na marcação do arquivo.
- **Audiodescrição:** confere se a faixa traz só a narração, se a narração passa do fim do filme e onde ela cai por cima das falas. Confere também o fim da legenda LSE.
- A lista "O que ainda falta" agora é organizada por tema, com a dificuldade de cada item.
- Esta é a **2026.12.18**, de 18 de dezembro de 2026.
- ***Subtitle sync against the speech:** finds a subtitle made for another frame rate (drift along the film) and stretches that are shifted, with the TC of each one.*
- ***Forced subtitles:** finds speech and on-screen text in another language and checks that the forced file covers what the full subtitle translates, leaving out songs and anything already subtitled in the picture.*
- ***Interlacing** read from the picture itself, at three points of the film, not only from the file's tag.*
- ***Audio description:** checks that the track holds only the narration, whether the narration runs past the end of the film and where it falls over dialogue. It also checks the end of the SDH subtitle.*
- *The "What's still missing" list is now organised by theme, with the effort of each item.*
- *This is **2026.12.18**, from December 18, 2026.*

## 2026.12.17-2 — 2026-12-17

- **Comparar rodadas:** quando a entrega volta corrigida, o app compara com a análise anterior e mostra o que foi corrigido, o que continua sem correção e o que é novo. Acha o mesmo problema mesmo que ele tenha andado um pouco no tempo, ou que o arquivo tenha voltado como nova versão (_v02, rev…). As decisões vão junto. "Comparar com a rodada anterior…" lê a análise de outra pasta sem mudar nada nela. O relatório traz a rodada e a coluna "Antes".
- **Versões esperadas:** na página Entrega, uma grade de idiomas × formatos de cada filme. Marque o que não foi pedido, acrescente idiomas e formatos e confirme a grade: uma versão que falta vira Erro ("Versão faltando") e o que não foi pedido sai da lista e do relatório.
- Arquivo que já está no cache não espera mais o disco.
- Esta é a **2026.12.17-2**, de 17 de dezembro de 2026.
- ***Compare rounds:** when the delivery comes back fixed, the app compares it with the previous analysis and shows what was fixed, what is still not fixed and what is new. It finds the same problem even if it moved a little in time, or if the file came back as a new version (_v02, rev…). Decisions carry over. "Compare with the previous round…" reads the analysis from another folder without changing anything there. The report shows the round and a "Before" column.*
- ***Expected versions:** on the Delivery page, a grid of languages × formats for each film. Mark what wasn't ordered, add languages and formats and confirm the grid: a missing version becomes an Error ("Missing version"), and what wasn't ordered leaves the list and the report.*
- *A file that is already in the cache no longer waits for the drive.*
- *This is **2026.12.17-2**, from December 17, 2026.*

## 2026.12.17 — 2026-12-17

- **Uma leitura pesada por vez em cada disco:** arquivos grandes de taxa alta (ProRes de master, DCP) e sequências DPX/EXR leem o disco sozinhos, porque duas leituras grandes no mesmo RAID se atrapalham e ficam bem mais lentas. Arquivos leves (H.264, WAV, legendas) continuam dois por disco, e discos diferentes trabalham juntos.
- A fila vale também entre duas análises abertas ao mesmo tempo e na conferência de cópia. Enquanto espera, o arquivo mostra "esperando o disco".
- Esta é a **2026.12.17**, de 17 de dezembro de 2026.
- ***One heavy read at a time per drive:** large high-bitrate files (ProRes masters, DCPs) and DPX/EXR sequences read the drive alone, because two large reads on the same RAID get in each other's way and become much slower. Light files (H.264, WAV, subtitles) still go two per drive, and different drives work together.*
- *The queue also holds between two analyses open at the same time and in the copy check. While it waits, the file shows "waiting for the drive".*
- *This is **2026.12.17**, from December 17, 2026.*

## 2026.12.16-3 — 2026-12-16

- **Pop de sincronia nos rolos:** em entrega por rolos, o app acha o pop de cabeça e o de cauda de cada rolo e confere se estão em todos, na mesma posição e no mesmo nível. Com a imagem do rolo, confere também o pop contra o flash do "2" da ponta e diz quantos quadros o som está fora de sync.
- Em arquivo de rolo, o pop na ponta agora conta como normal (Info), e não mais como Atenção.
- Esta é a **2026.12.16-3**, de 16 de dezembro de 2026.
- ***Reel sync pop:** in a reel delivery, the app finds each reel's head and tail pop and checks that they are in every reel, at the same position and the same level. With the reel's picture, it also checks the pop against the leader's "2" flash and says how many frames the sound is out of sync.*
- *In a reel file, the pop on the leader now counts as normal (Info), no longer as a warning.*
- *This is **2026.12.16-3**, from December 16, 2026.*

## 2026.12.16-2 — 2026-12-16

- **Stems × printmaster (null test):** diálogo, música, efeitos e os outros stems somados têm de dar o printmaster, canal a canal. Quando a soma não fecha, o app diz o motivo: stem com a fase invertida, stem que não está no printmaster, stem com outro nível, stem fora de sync, printmaster com outro nível ou com latência de plug-in, ou um stem faltando.
- Aceita um WAV por stem (5.1, 2.0…) ou um WAV mono por canal (…_DX_L.wav, …_DX_R.wav…).
- Os stems não entram mais na conferência do 2.0 contra o 5.1 reduzido.
- Esta é a **2026.12.16-2**, de 16 de dezembro de 2026.
- ***Stems × printmaster (null test):** dialogue, music, effects and the other stems summed must give the printmaster, channel by channel. When the sum doesn't match, the app says why: a stem with inverted phase, a stem that isn't in the printmaster, a stem at another level, a stem out of sync, a printmaster at another level or with plug-in latency, or a missing stem.*
- *Takes one WAV per stem (5.1, 2.0…) or one mono WAV per channel (…_DX_L.wav, …_DX_R.wav…).*
- *Stems are no longer included in the 2.0 vs downmixed 5.1 check.*
- *This is **2026.12.16-2**, from December 16, 2026.*

## 2026.12.16 — 2026-12-16

- **Versões em outro frame rate (24↔25):** o app reconhece a versão acelerada ou desacelerada, confere a duração pela razão, o pitch do som e as legendas SRT na velocidade certa.
- **Textless quadro a quadro:** compara a versão com texto e a textless quadro a quadro e mostra onde há letreiros; avisa se a textless parece idêntica à versão com texto.
- **Downmix 2.0:** confere se o 2.0 bate com o 5.1 reduzido (Lo/Ro ou Lt/Rt), com fase e sync.
- **Legendas do DCP:** compara as legendas e o CCAP do DCP com as SRTs da entrega, pelo idioma.
- **Disney:** metas de loudness da Disney, 5.1 e acima −27 LKFS pelo diálogo, 2.0 −24 no programa (±0,4); cada faixa vale pelo seu número de canais.
- **Sequências DPX** conferidas quadro a quadro.
- **Reanalisar este arquivo** no menu de contexto, para refazer só um arquivo trocado.
- Arquivo renomeado mantém o papel, o master e as decisões; o aviso de projeto não salvo diz qual pasta está sem permissão.
- Abas novas: Renomear (⌘6) e Relatório (⌘7). Correção no menu Ver.
- Esta é a **2026.12.16**, de 16 de dezembro de 2026.
- ***Versions at another frame rate (24↔25):** the app recognises a sped-up or slowed-down version and checks its duration by the ratio, the sound's pitch and the SRT subtitles at the right speed.*
- ***Textless frame by frame:** compares the texted and textless versions frame by frame and shows where there are titles; warns if the textless looks identical to the texted version.*
- ***2.0 downmix:** checks that the 2.0 matches the downmixed 5.1 (Lo/Ro or Lt/Rt), with phase and sync.*
- ***DCP subtitles:** compares the DCP's subtitles and CCAP with the delivery's SRTs, by language.*
- ***Disney:** Disney loudness targets, 5.1 and up −27 LKFS on dialogue, 2.0 −24 programme (±0.4); each track is judged by its channel count.*
- ***DPX sequences** checked frame by frame.*
- ***Reanalyse this file** in the context menu, to redo only a replaced file.*
- *A renamed file keeps its role, master and decisions; the unsaved-project warning names the folder it has no permission for.*
- *New tabs: Rename (⌘6) and Report (⌘7). Fix in the View menu.*
- *This is **2026.12.16**, from December 16, 2026.*

## 2026.12.15 — 2026-12-15

- **Ver no BetterInfo** no menu do botão direito de um arquivo de mídia e na lista de etiquetas de cor (aparece quando o BetterInfo está instalado).
- Texto que faltava em inglês ("{0} bits").
- Esta é a **2026.12.15**, de 15 de dezembro de 2026.
- ***Show in BetterInfo** in a media file's right-click menu and in the colour tag list (shown when BetterInfo is installed).*
- *A missing English text ("{0} bits").*
- *This is **2026.12.15**, from December 15, 2026.*

## 2026.12.11-2 — 2026-12-11

- **Loudness**: EBU R128 (2023) e DPP agora são destinos separados; CST-RT-040 ganhou o limite de LRA 20; AGCOM e "Disney 2.0" saíram (sem alvo na fonte).
- **Alvos medidos pelo diálogo** (Netflix, Disney, ATSC) aparecem com * e, fora do alvo, viram Atenção, porque o app mede o programa inteiro. True peak acima do limite continua Erro.
- **Níveis de vídeo** pela EBU R103: 5–246 em 8 bits, contando acima de 1 % do quadro.
- **HDR sem metadado**: só para PQ (HDR10) e como Atenção; HLG não leva metadado estático.
- **Legenda para surdos (SDH)** conferida a 20 CPS, como nos guias da Netflix.
- Textos corrigidos: dual mono, idioma das faixas e Libras no DCP (ISDCF Doc 13).
- DPX: códigos que faltavam da ST 268:2014.
- Esta é a **2026.12.11-2**, de 11 de dezembro de 2026.
- ***Loudness**: EBU R128 (2023) and DPP are now separate destinations; CST-RT-040 gains its LRA 20 limit; AGCOM and "Disney 2.0" removed (no target in the source).*
- ***Dialogue-measured targets** (Netflix, Disney, ATSC) are marked * and, when missed, give Attention, because the app measures the whole programme. True peak above the limit stays an Error.*
- ***Video levels** follow EBU R103: 5–246 in 8-bit, counted above 1% of the frame.*
- ***HDR without metadata**: PQ (HDR10) only, as Attention; HLG carries no static metadata.*
- ***SDH subtitles** checked at 20 CPS, as in Netflix's guides.*
- *Wording fixed: dual mono, track language and sign language in the DCP (ISDCF Doc 13).*
- *DPX: missing ST 268:2014 codes added.*
- *This is **2026.12.11-2**, from December 11, 2026.*

## 2026.12.11 — 2026-12-11

- **Pop de sincronia**: o bipe de 1 kHz de um quadro na cabeça ou na cauda do som agora é encontrado e registrado.
- **Som trocado**: canais fora de ordem são apontados em qualquer combinação, não só nas trocas mais comuns.
- **AD-mix**: a audiodescrição mixada é conferida em sincronia com o master, procurando até ±10 s.
- **DCP**: lê o resultado do relatório do DCP Validator ao lado do DCP (Com erros vira erro) e aponta relatório de outro CPL; o código da legenda no nome ISDCF diz se ela vem queimada (minúscula) ou como faixa no CPL (maiúscula); bitrate entre 230 e 250 Mbit/s vira atenção.
- **Lixo**: pastas e arquivos ocultos que iriam junto na cópia, como a pasta .sync do Resilio, aparecem como lixo.
- Plano muito escuro, com algum ponto claro, vira Info em vez de preto.
- Sem o FFmpeg, a análise para com uma mensagem clara; um arquivo que some durante a análise não derruba as outras; a correção das tags de cor só substitui o arquivo depois de conferida.
- Esta é a **2026.12.11**, de 11 de dezembro de 2026.
- ***Sync pop**: the one-frame 1 kHz beep at the head or tail of the sound is now found and recorded.*
- ***Swapped sound**: out-of-order channels are flagged in any combination, not only the most common swaps.*
- ***AD-mix**: the mixed audio description is checked for sync against the master, searching up to ±10 s.*
- ***DCP**: reads the result of the DCP Validator report next to the DCP (With errors becomes an error) and flags a report from another CPL; the subtitle code in the ISDCF name says whether it is burned in (lowercase) or a track in the CPL (uppercase); bitrate between 230 and 250 Mbit/s becomes attention.*
- ***Junk**: hidden folders and files that would go along in the copy, such as Resilio's .sync folder, show up as junk.*
- *A very dark shot with some bright point becomes Info instead of black.*
- *Without FFmpeg the analysis stops with a clear message; a file that disappears during the analysis does not bring down the others; the colour-tag fix only replaces the file after it is checked.*
- *This is **2026.12.11**, from December 11, 2026.*

## 2026.12.9-5 — 2026-12-09

- **Entrega em grupos**: som, AD e legendas aparecem dentro do conteúdo a que pertencem (pelo rolo, pelo tipo ou pela duração), e o resto fica em Som, Legendas, Documentos, Outros e Lixo. Para mudar, arraste o arquivo ou use o menu do botão direito.
- **A análise segue os grupos**: cada legenda, AD, Libras e WAV é conferido contra o conteúdo dele, e a Fala compara cada legenda com a fala do seu próprio conteúdo.
- Esta é a **2026.12.9-5**, de 9 de dezembro de 2026.
- ***Delivery in groups**: sound, AD and subtitles show up inside the content they belong to (by reel, type or duration), and the rest sits in Sound, Subtitles, Documents, Other and Junk. To change it, drag the file or use the right-click menu.*
- ***The analysis follows the groups**: each subtitle, AD, sign-language and WAV file is checked against its own content, and Speech compares each subtitle with the speech of its own content.*
- *This is **2026.12.9-5**, from December 9, 2026.*

## 2026.12.9-4 — 2026-12-09

- **Sequências DPX, EXR e TIFF** agora são reconhecidas como master (antes iam para "Outros arquivos"). O som das comparações vem do arquivo com som do mesmo conteúdo, e o player e os frames dos relatórios abrem a sequência.
- Esta é a **2026.12.9-4**, de 9 de dezembro de 2026.
- ***DPX, EXR and TIFF sequences** are now recognised as the master (before, they went to "Other files"). The sound for the comparisons comes from the file with sound of the same content, and the player and the report frames open the sequence.*
- *This is **2026.12.9-4**, from December 9, 2026.*

## 2026.12.9-3 — 2026-12-09

- **Whisper**: antes de baixar o componente (536,5 MB, uma vez só), o app pergunta. Com "Agora não", a análise segue sem a Fala até você abrir o app de novo.
- **Atraso da legenda medido pela fala**: acerta também com diálogo denso (antes podia não acusar um atraso real), desconta o tempo que a legenda fica na tela depois da fala e ignora legendas de som ([música], [porta fecha]). O achado mostra o deslocamento no sentido certo e a porcentagem da fala coberta antes e depois.
- Esta é a **2026.12.9-3**, de 9 de dezembro de 2026.
- ***Whisper**: before downloading the component (536.5 MB, once), the app asks. With "Not now", the analysis carries on without Speech until you open the app again.*
- ***Subtitle delay measured from the speech**: it now also gets dense dialogue right (before, it could miss a real delay), discounts the time a subtitle stays on screen after the line, and ignores sound subtitles ([music], [door closes]). The finding shows the shift in the right direction and the share of speech covered before and after.*
- *This is **2026.12.9-3**, from December 9, 2026.*

## 2026.12.9-2 — 2026-12-09

- **Fala (Whisper)**: grupo novo e opcional. O app ouve o som do master no próprio Mac, sem enviar nada para fora, e aponta fala sem legenda, legenda sem fala, o atraso da legenda medido pela fala e o idioma falado diferente do nome. Na primeira vez, oferece baixar o componente Whisper (≈ 540 MB); "Agora não" segue sem a Fala.
- **Sequência DPX** vira um item só (corrige o travamento ao abrir DPX de um servidor): quadros faltando, cabeçalho, tags de cor e som do rolo; AD e Libras conferidas por rolo.
- **Preset ★ Cinemateca Brasileira** (depósito legal): matriz, DCP, acessibilidade, legendas, pastas, nomes e suporte.
- **Presets**: bitrate mínimo, mídia em FAT32 e capacidade do pen drive ou HD; um .md5 por pasta.
- **Grade das legendas queimadas** por versão: o mesmo instante em todas as versões e DCPs, com o idioma lido da imagem, na página Achados e em PDF.
- **Atualizar a lista (⌘R)**: mostra o que entrou, saiu ou mudou desde a análise e reanalisa só isso. Uma análise interrompida continua de onde parou. ⌘S salva o projeto, e o app avisa ao fechar se algo não foi gravado.
- **Revisão**: lista de achados com filtro por área; em janela estreita, ela fica embaixo do player.
- **Listagem de arquivos** (PDF + TXT) para mandar junto do material, editável no app: descrição por item, esconder itens, seções e título.
- **Som**: avisa stems repetidos (o mesmo áudio com nomes diferentes) e stems só com silêncio.
- **Licença AGPL-3**: o app passa da GNU GPL 3 para a GNU Affero GPL versão 3 ou posterior. Continua software livre e gratuito, com o código-fonte nesta mesma página (arquivo …-source.zip). A diferença: quem oferecer uma versão modificada como serviço pela rede também precisa abrir o código.
- Esta é a **2026.12.9-2**, de 9 de dezembro de 2026.
- ***Speech (Whisper)**: a new, optional group. The app listens to the master's sound on this Mac, sending nothing anywhere, and flags speech without a subtitle, subtitles without speech, the subtitle delay measured from the speech, and a spoken language that differs from the name. The first time, it offers to download the Whisper component (≈ 540 MB); "Not now" carries on without Speech.*
- *A **DPX sequence** is now a single item (fixes the freeze when opening DPX from a server): missing frames, header, colour tags and reel sound; AD and sign language checked per reel.*
- ***★ Cinemateca Brasileira preset** (legal deposit): master, DCP, accessibility, subtitles, folders, names and media.*
- ***Presets**: minimum bitrate, FAT32 media and the capacity of the flash drive or disk; one .md5 per folder.*
- ***Burned-in subtitle grid** per version: the same instant in every version and DCP, with the language read from the picture, on the Findings page and as a PDF.*
- ***Refresh the list (⌘R)**: shows what came in, went out or changed since the analysis and re-analyses only that. An interrupted analysis resumes where it stopped. ⌘S saves the project, and the app warns on closing if something was not saved.*
- ***Review**: findings list with an area filter; in a narrow window it sits below the player.*
- ***File listing** (PDF + TXT) to send along with the material, editable in the app: a description per item, hidden items, sections and title.*
- ***Sound**: flags repeated stems (the same audio under different names) and silent-only stems.*
- ***AGPL-3 licence**: the app moves from the GNU GPL 3 to the GNU Affero GPL version 3 or later. It remains free software, free of charge, with the source code on this same page (…-source.zip file). The difference: anyone who offers a modified version as a service over a network must also open the code.*
- *This is **2026.12.9-2**, from December 9, 2026.*

## 2026.12.9 — 2026-12-09

- **Software livre (GPL-3)**: o app agora é software livre, sob a GNU GPL versão 3 ou posterior. O código-fonte desta versão está nesta mesma página (arquivo …-source.zip).
- O item do menu Ajuda agora se chama **Licenças**: mostra a licença do app e as dos componentes de terceiros.
- Ir a um achado abre o player pausado no quadro do achado; ao tocar, o laço com pré-roll continua.
- "O que ainda falta…" ganhou: atualizar a lista de arquivos da entrega, salvar o projeto do QC, aviso de projeto não salvo e lista de achados com filtros embaixo do player.
- Esta é a **2026.12.9**, de 9 de dezembro de 2026.
- ***Free software (GPL-3)**: the app is now free software, under the GNU GPL version 3 or later. This version's source code is on this same page (…-source.zip file).*
- *The Help menu item is now called **Licences**: it shows the app's licence and those of the third-party components.*
- *Going to a finding opens the player paused on the finding's frame; when you play, the pre-roll loop continues.*
- *"What's still missing…" now lists: refresh the delivery's file list, save the QC project, unsaved-project warning and a filterable findings list below the player.*
- *This is **2026.12.9**, from December 9, 2026.*

## 2026.12.8-4 — 2026-12-08

- "O que ainda falta…" (menu Ajuda) organizado por dificuldade e, dentro de cada uma, por utilidade: Mais útil, Útil e De vez em quando, com a contagem de cada grupo.
- Novos itens planejados: Whisper (sync de legenda pela fala, falas × legenda, idioma das faixas), Txt × Textless quadro a quadro, sequências DPX, mídia de entrega FAT32 e .md5 por pasta, bitrate mínimo do edital, versões 24 × 25 e stems repetidos.
- A etiqueta "planejado" não quebra mais em duas linhas.
- Esta é a **2026.12.8-4**, a quarta versão do dia 8 de dezembro de 2026. Ela também traz o que veio nas anteriores do dia:
- O aviso de imagem mais borrada que o master passa a valer a partir de 5 % (era 25 %); ajustável em Presets › Qualidade da imagem.
- **Presets com valores**: cada grupo de verificação ganhou "Valores", com os limites ajustáveis (loudness exigido, true peak, LRA, croma, macroblocos, borrão, silêncio, CPS e caracteres por linha) e os valores fixos de cada teste, para comparar os presets.
- Não existe mais "alvo" separado: Netflix, TV aberta BR, EBU e os outros destinos são presets ★ com os valores daquele destino. Os presets salvos na 2026.12.8 são convertidos sozinhos.
- Saturação ignora fundo de chroma key (por exemplo, a janela de Libras em verde).
- **Interruptores**: todo liga/desliga agora é um interruptor pequeno, igual em todos os apps.
- O app se chama QC Validator (era Quality Control); quem atualiza por dentro do app continua com o arquivo "Quality Control.app" em Aplicativos e pode renomeá-lo no Finder.
- *"What's still missing…" (Help menu) is now organised by difficulty and, within each, by usefulness: Most useful, Useful and Occasionally, with a count for each group.*
- *New planned items: Whisper (subtitle sync from speech, speech × subtitles, track language), Txt × Textless frame by frame, DPX sequences, FAT32 delivery media and per-folder .md5, funding-rule minimum bitrate, 24 × 25 versions and repeated stems.*
- *The "planned" tag no longer wraps onto two lines.*
- *This is **2026.12.8-4**, the fourth release of December 8, 2026. It also includes what came in the day's earlier releases:*
- *The blurrier-than-master warning now starts at 5% (was 25%); adjustable in Presets › Picture quality.*
- ***Presets with values**: each check group now has "Values", with adjustable limits (required loudness, true peak, LRA, chroma, macroblocking, blur, silence, CPS and characters per line) and each test's fixed values, so presets can be compared.*
- *No more separate "target": Netflix, Brazil free-to-air TV, EBU and the other destinations are ★ presets carrying that destination's values. Presets saved in 2026.12.8 are converted automatically.*
- *Saturation ignores chroma-key backgrounds (for example, a green sign-language plate).*
- ***Switches**: every on/off option is now a small switch, the same in every app.*
- *The app is called QC Validator (formerly Quality Control); if you update from inside the app, the file stays "Quality Control.app" in Applications and you can rename it in the Finder.*

## 2026.12.8-3 — 2026-12-08

- O aviso de imagem mais borrada que o master passa a valer a partir de 5 % (era 25 %); ajustável em Presets › Qualidade da imagem.
- Esta é a **2026.12.8-3**, a terceira versão do dia 8 de dezembro de 2026. Ela também traz o que veio na 2026.12.8-2:
- **Presets com valores**: cada grupo de verificação ganhou "Valores", com os limites ajustáveis (loudness exigido, true peak, LRA, croma, macroblocos, borrão, silêncio, CPS e caracteres por linha) e os valores fixos de cada teste, para comparar os presets.
- Não existe mais "alvo" separado: Netflix, TV aberta BR, EBU e os outros destinos são presets ★ com os valores daquele destino. Os presets salvos na 2026.12.8 são convertidos sozinhos.
- Saturação ignora fundo de chroma key (por exemplo, a janela de Libras em verde).
- **Interruptores**: todo liga/desliga agora é um interruptor pequeno, igual em todos os apps.
- O app se chama QC Validator (era Quality Control); quem atualiza por dentro do app continua com o arquivo "Quality Control.app" em Aplicativos e pode renomeá-lo no Finder.
- *The blurrier-than-master warning now starts at 5% (was 25%); adjustable in Presets › Picture quality.*
- *This is **2026.12.8-3**, the third release of December 8, 2026. It also includes what came in 2026.12.8-2:*
- ***Presets with values**: each check group now has "Values", with adjustable limits (required loudness, true peak, LRA, chroma, macroblocking, blur, silence, CPS and characters per line) and each test's fixed values, so presets can be compared.*
- *No more separate "target": Netflix, Brazil free-to-air TV, EBU and the other destinations are ★ presets carrying that destination's values. Presets saved in 2026.12.8 are converted automatically.*
- *Saturation ignores chroma-key backgrounds (for example, a green sign-language plate).*
- ***Switches**: every on/off option is now a small switch, the same in every app.*
- *The app is called QC Validator (formerly Quality Control); if you update from inside the app, the file stays "Quality Control.app" in Applications and you can rename it in the Finder.*

## 2026.12.8-2 — 2026-12-08

- **Presets com valores**: cada grupo de verificação ganhou "Valores", com os limites ajustáveis (loudness exigido, true peak, LRA, croma, macroblocos, borrão, silêncio, CPS e caracteres por linha) e os valores fixos de cada teste, para comparar os presets.
- Não existe mais "alvo" separado: Netflix, TV aberta BR, EBU e os outros destinos são presets ★ com os valores daquele destino. Os presets salvos na 2026.12.8 são convertidos sozinhos.
- Saturação ignora fundo de chroma key (por exemplo, a janela de Libras em verde).
- **Interruptores**: todo liga/desliga agora é um interruptor pequeno, igual em todos os apps.
- Esta é a **2026.12.8-2**, a segunda versão do dia 8 de dezembro de 2026. O app se chama QC Validator (era Quality Control); quem atualiza por dentro do app continua com o arquivo "Quality Control.app" em Aplicativos e pode renomeá-lo no Finder.
- ***Presets with values**: each check group now has "Values", with adjustable limits (required loudness, true peak, LRA, chroma, macroblocking, blur, silence, CPS and characters per line) and each test's fixed values, so presets can be compared.*
- *No more separate "target": Netflix, Brazil free-to-air TV, EBU and the other destinations are ★ presets carrying that destination's values. Presets saved in 2026.12.8 are converted automatically.*
- *Saturation ignores chroma-key backgrounds (for example, a green sign-language plate).*
- ***Switches**: every on/off option is now a small switch, the same in every app.*
- *This is **2026.12.8-2**, the second release of December 8, 2026. The app is called QC Validator (formerly Quality Control); if you update from inside the app, the file stays "Quality Control.app" in Applications and you can rename it in the Finder.*

## 2026.12.8 — 2026-12-08

- **Novo nome: QC Validator** (era Quality Control), para combinar com o DCP Validator. Quem atualiza por dentro do app continua com o arquivo "Quality Control.app" na pasta Aplicativos: dá para renomear no Finder para "QC Validator" sem perder ajustes nem atualizações.
- A versão agora é a data da publicação: esta é a **2026.12.8**.
- Aba **Presets** (⌘2): escolha o que a análise testa e o que entra no relatório, em 14 grupos; o destino (Netflix, EBU, TV aberta BR…) é a primeira linha do preset.
- Imagem: novas checagens de blocagem, desfoque (contra o master), dropout, quadros repetidos, saturação e níveis fora do padrão.
- Dá para importar um arquivo solto, não só uma pasta de entrega.
- Os seus presets, a entrega de exemplo e a pasta do "QC só neste Mac" agora ficam em **Documentos/QC Validator**. Na primeira abertura o app traz sozinho o que já existia.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados, com botões para mostrar no Finder e apagar.
- Corrigido: um arquivo sem corte de cena interrompia a análise inteira.
- ***New name: QC Validator** (was Quality Control), to match DCP Validator. If you update from inside the app, the file in Applications stays "Quality Control.app": you can rename it to "QC Validator" in the Finder without losing settings or updates.*
- *The version is now the publish date: this one is **2026.12.8**.*
- ***Presets** tab (⌘2): choose what the analysis checks and what goes in the report, in 14 groups; the destination (Netflix, EBU, Brazilian broadcast TV…) is the preset's first line.*
- *Picture: new checks for blockiness, blur (against the master), dropouts, repeated frames, saturation and out-of-range levels.*
- *You can import a single file, not only a delivery folder.*
- *Your presets, the sample delivery and the "QC on this Mac only" folder are now kept in **Documents/QC Validator**. On first launch the app moves what already existed.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs, with buttons to show them in the Finder or delete them.*
- *Fixed: a file without scene cuts stopped the whole analysis.*

## 1.8 — 2026-12-07

- Novo: verificações de contêiner × essência (extensão que não bate com o formato, frames do cabeçalho × contados, frame rate variável, trilha desativada), idioma marcado nas faixas de som, tom de 1 kHz esquecido, dual mono, DC offset, flicker, bitrate e GOP.
- Novo nas legendas: guia de estilo por idioma (referência Netflix), erros de digitação pelo corretor do macOS, nomes próprios diferentes entre idiomas e legenda para surdos sem descrição de sons ou sem quem fala.
- Novo nos relatórios: relatório para o cliente (só o que é Informar), marcadores também para Premiere e Avid, storyboard, capítulos, achados em JSON e XML, SHA-1 e xxHash ao lado do MD5 e o botão Conferir a cópia (contra .md5, .sha1, .xxhash e ASC MHL).
- Novo na janela: decidir pelo teclado (1, 2 e 3), menu de contexto nos arquivos e achados, apagar e restaurar alertas, filtros na lista da Revisão, guias de área segura e mapa de pixels fora da faixa no player, aviso do macOS ao terminar e Ajuda › Abrir a entrega de exemplo.
- Tags de cor ficam só na página Tags de cor, que já abre com os vídeos da entrega depois da análise.
- *New: container vs essence checks (extension that doesn't match the format, header frames vs counted, variable frame rate, disabled track), sound track language tags, leftover 1 kHz tone, dual mono, DC offset, flicker, bitrate and GOP.*
- *New for subtitles: style guide per language (Netflix reference), typos via the macOS spell checker, proper names spelled differently across languages and SDH without sound descriptions or speakers.*
- *New in reports: a client report (only what is Tell client), markers for Premiere and Avid too, storyboard, chapters, findings as JSON and XML, SHA-1 and xxHash next to MD5 and a Check the copy button (against .md5, .sha1, .xxhash and ASC MHL).*
- *New in the window: decide with the keyboard (1, 2 and 3), context menus on files and findings, delete and restore alerts, filters in the Review list, safe-area guides and an out-of-range pixel map in the player, a macOS notification when done and Help › Open the sample delivery.*
- *Colour tags now live only on the Colour tags page, which opens with the delivery's videos after the analysis.*

## 1.7 — 2026-12-04

- Achados: o quadro de cima mostra, embaixo de Erros e Atenção, quantos ainda estão abertos ("7 abertos", "todos abertos", "todos decididos"); a barra de status diz "erros abertos · atenção aberta". Antes o quadro contava tudo e a barra só os abertos, sem dizer.
- *Findings: the top card now shows, under Errors and Warnings, how many are still open ("7 open", "all open", "all decided"); the status bar says "open errors · open warnings". Before, the card counted everything and the bar only the open ones, without saying so.*

## 1.6 — 2026-12-04

- Novo: idioma da legenda queimada lido pelo OCR do próprio macOS (sem rede) e comparado com o texto de cada SRT; aponta a versão com a legenda de outro idioma, inclusive quando as SRTs têm o mesmo tempo.
- Novo: a legenda queimada é medida pela fração de branco na faixa de baixo e contada contra a SRT, bem mais precisa que antes.
- Novo: DCP com audiodescrição no canal 8 e Libras no canal 15 conferidos pelo nome e pelo sinal; o nível da AD é comparado com o WAV entregue.
- Novo: regras da casa. Uma decisão que se repete (ex.: DCP 3 dB abaixo, de propósito) vira regra e o achado já chega como Intencional; a lista fica nos Ajustes.
- Novo: opção de gerar um .md5 ao lado de cada arquivo da entrega (formato md5sum; DCP ganha um .md5 ao lado da pasta).
- Novo: bordas pretas de scale errado (preto nos quatro lados, filete na borda, barras desiguais, proporção fora do padrão).
- Menos falsos positivos: nome ISDCF com closed caption, versão 2.0 de master 2.0 + 5.1, Libras (o intérprete não é comparado com a imagem do filme), silêncio na abertura em preto, créditos em 4K × 2K.
- Barra lateral sem itens crescendo ao passar o mouse; lista "O que falta" revisada; guias com Termos de uso.
- *New: burned-in subtitle language read by macOS's own OCR (offline) and compared with the text of each SRT; flags the version with a subtitle in another language, even when the SRTs share the same timing.*
- *New: burned-in subtitles are measured by the white fraction in the bottom band and counted against the SRT, much more precise than before.*
- *New: DCPs with audio description on channel 8 and sign language on channel 15 checked by name and by signal; the AD level is compared with the delivered WAV.*
- *New: house rules. A decision you repeat (e.g. the DCP 3 dB lower, on purpose) becomes a rule and the finding comes in already marked Intentional; the list is in Settings.*
- *New: option to write a .md5 next to each delivery file (md5sum format; a DCP gets one .md5 next to its folder).*
- *New: black borders from a wrong scale (black on all four sides, thin edge line, unequal bars, non-standard ratio).*
- *Fewer false positives: ISDCF names with closed captions, 2.0 versions of a 2.0 + 5.1 master, sign language (the interpreter is not compared with the film's picture), silence over a black opening, 4K vs 2K credits.*
- *Sidebar items no longer grow on hover; the "What's left" list was revised; guides now include Terms of use.*

## 1.5 — 2026-12-03

- Guias (LEIA-ME e README-EN) com as seções Licenças e privacidade e Apoie, no padrão dos Onda Apps.
- O aviso de não afiliação fala em nome do Quality Control.
- *Guides (LEIA-ME and README-EN) with the Licences and privacy and Support sections, following the Onda Apps standard.*
- *The non-affiliation notice is now in Quality Control's name.*

## 1.4 — 2026-12-03

- Novo: página Tags de cor, que padroniza arquivos SDR em 1-1-1 (Rec.709) sem recodificar — corrige o 1-2-1 que faz o QuickTime mostrar o gamma diferente. Funciona sozinha (solte arquivos MOV/MP4 ou pastas) ou a partir da entrega aberta; cópia ao lado com _709 ou no lugar do original (que vai para a Lixeira). Frames, som e TC são conferidos antes de valer.
- As páginas seguem a ordem do trabalho, com o Relatório por último.
- Ícone novo, no estilo atual dos Onda Apps.
- *New: Colour tags page, which sets SDR files to 1-1-1 (Rec.709) without re-encoding — fixing the 1-2-1 that makes QuickTime show a different gamma. Works on its own (drop MOV/MP4 files or folders) or from the open delivery; a copy next to it with _709 or in place of the original (which goes to the Trash). Frames, sound and TC are checked before it counts.*
- *Pages follow the order of the work, with Report last.*
- *New icon, in the current Onda Apps style.*

## 1.3 — 2026-12-03

- Novo: DCP, MXF e MKV tocam direto no player, sem esperar uma prévia. O DCP 4K toca em meia resolução (2K; em 2× e 4×, 1K) e o frame das notas sai do original, em resolução cheia.
- Novo: em vídeo, som e legenda que não são DCP, o app sugere trocar QBP (código ISDCF do português do Brasil, feito para nome de DCP) por PT no nome, com um botão para copiar o nome sugerido. QBP passa a contar como PT também no idioma do áudio.
- *New: DCP, MXF and MKV play straight in the player, without waiting for a preview. 4K DCPs play at half resolution (2K; at 2× and 4×, 1K) and note frames come from the original, at full resolution.*
- *New: in video, sound and subtitle files that are not DCPs, the app suggests replacing QBP (the ISDCF code for Brazilian Portuguese, meant for DCP names) with PT in the name, with a button to copy the suggested name. QBP now also counts as PT in the audio language.*

## 1.2 — 2026-12-03

- Novo: o som entregue em arquivo separado (WAV) é comparado com a faixa do master que tem os mesmos canais: ganho, nível por canal e sync. Pega, por exemplo, um 5.1 em WAV com ganho diferente do 5.1 embutido no master.
- True peak de 0,0 dBTP passa a contar como clipping; quando o arquivo tem várias faixas, o achado diz qual.
- O inventário ignora as pastas de metadados de NAS (como @eaDir do Synology) e as lixeiras.
- *New: sound delivered in a separate file (WAV) is compared with the master track that has the same channels: gain, per-channel level and sync. It catches, for example, a 5.1 WAV with a different gain from the 5.1 embedded in the master.*
- *A true peak of 0.0 dBTP now counts as clipping; when the file has several tracks, the finding says which one.*
- *The inventory ignores NAS metadata folders (such as Synology's @eaDir) and recycle bins.*

## 1.1 — 2026-12-02

- Novo: "Guardar o QC só neste Mac" (página Entrega, cartão Projeto de QC), para clientes que proíbem nuvem: o projeto sai da pasta da entrega e fica na pasta de suporte do app.
- Novo: aponta TC inválido, TCs diferentes entre as trilhas do mesmo arquivo e TC não contínuo.
- As prévias de DCP/MXF para o player são feitas em segundo plano logo depois da análise.
- A análise lê versões em discos diferentes ao mesmo tempo.
- Corrigido: "versão faltando" falsa quando o master é um DCP.
- Ícone novo (amarelo) e a lista "O que ainda falta" (menu Ajuda) organizada por dificuldade.
- *New: "Keep the QC on this Mac only" (Delivery page, QC project card), for clients who forbid cloud storage: the project leaves the delivery folder and stays in the app's support folder.*
- *New: flags invalid TC, different TCs between tracks of the same file and non-continuous TC.*
- *DCP/MXF previews for the player are made in the background right after the analysis.*
- *The analysis reads versions on different drives at the same time.*
- *Fixed: false "missing version" when the master is a DCP.*
- *New icon (yellow) and the "What's still missing" list (Help menu) organised by difficulty.*

## 1.0 — 2026-12-02

- Primeira versão: confere entregas de cinema e TV (master, versões, DCP, som e legendas), aponta erros e pontos de atenção e gera o relatório de erros e o certificado de validação em PDF.
- Player com timecode real: cada achado abre no TC certo e a tecla M cria notas com o frame.
- Relatórios com o nome e a logo da sua empresa (Ajustes), em português ou inglês, com CSV e marcadores do DaVinci Resolve.
- *First version: checks film and TV deliveries (master, versions, DCP, sound and subtitles), flags errors and attention points and produces the error report and the validation certificate as PDF.*
- *Player with real timecode: each finding opens at the right TC and the M key adds notes with the frame.*
- *Reports with your company's name and logo (Settings), in Portuguese or English, with CSV and DaVinci Resolve markers.*
