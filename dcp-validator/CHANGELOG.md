# DCP Validator — histórico de versões / version history

## 2026.12.28 — 2026-12-28

- Guia e exemplos revistos. Os testes do DCP e o relatório não mudaram.
- *Guide and examples revised. The DCP checks and the report did not change.*

## 2026.12.25-5 — 2026-12-25

- Acusa imagem, som ou legenda criptografados sem a chave no CPL, e o contrário.
- Confere o tamanho da imagem em todos os rolos, não só no primeiro, e reconhece pela própria imagem se o DCP é 2D ou 3D.
- **Conferir cópia**: atalhos (links) não contam mais como cópia idêntica.
- Arquivo do DCP que ficou fora do PKL agora é erro, em vez de o pacote ser tratado como VF.
- O PDF sai mesmo com listas de erros muito longas, e um formato que falha não impede os outros.
- O que não pôde ser conferido não aparece mais como OK.
- Menos alarmes falsos: nomes com acento, XML com aspas simples e legendas em vietnamita, hindi ou esloveno.
- Salvar ou apagar uma predefinição não remove mais arquivos que você colocou ou editou na pasta Presets. A predefinição apagada no app vai para o Lixo, e duas com nomes parecidos (“A/B” e “A-B”) não se substituem mais.
- Cancelar ou fechar o app encerra todos os programas auxiliares, e trabalhos longos usam menos memória.
- *Reports encrypted picture, sound or subtitles with no key in the CPL, and the opposite.*
- *Checks the picture size in every reel, not only the first, and detects 2D or 3D from the picture itself.*
- *__Verify copy__: shortcuts (links) no longer count as an identical copy.*
- *A DCP file missing from the PKL is now an error, instead of the package being treated as a VF.*
- *The PDF is created even with very long error lists, and one failing format no longer blocks the others.*
- *Anything that could not be checked is no longer shown as OK.*
- *Fewer false alarms: accented file names, XML with single quotes, and Vietnamese, Hindi or Slovenian subtitles.*
- *Saving or deleting a preset no longer removes files you added or edited in the Presets folder. Presets deleted in the app go to the Trash, and two with similar names (“A/B” and “A-B”) no longer replace each other.*
- *Cancelling or closing the app stops all helper programs, and long jobs use less memory.*
- Da 2026.12.25-4 / *From 2026.12.25-4*:
- **Assinatura de KDM, CPL e PKL**: o app agora confere cada arquivo na forma de assinatura que ele declara. Quando não conhece a forma, avisa que a assinatura não foi conferida por inteiro, em vez de dizer que o conteúdo foi alterado.
- *__KDM, CPL and PKL signature__: the app now checks each file using the form of signature it declares. When it does not know the form, it warns that the signature was not fully checked instead of saying the content was changed.*
- Da 2026.12.25-3 / *From 2026.12.25-3*:
- **KDM**: corrigido um alarme falso. KDMs íntegras podiam aparecer como “o conteúdo foi alterado depois de assinado (o digest não confere)”. KDMs alteradas de verdade continuam acusadas. Se uma KDM recebeu esse erro numa versão anterior, confira de novo.
- *__KDM__: fixed a false alarm. Intact KDMs could be reported as changed after signing (digest mismatch). KDMs that were really altered are still reported. If a KDM got this error in an earlier version, check it again.*
- Da 2026.12.25-2 / *From 2026.12.25-2*:
- **Conferir cópia**: a pasta solta em cima de um campo entra nele, e trocar uma pasta apaga o resultado anterior.
- *__Verify copy__: a folder dropped on a field goes into it, and changing a folder clears the previous result.*
- Da 2026.12.25 / *From 2026.12.25*:
- **Conferir cópia** (⌘3): compara a pasta original com a cópia no HD de entrega, byte a byte, e grava um comprovante em PDF com o hash de cada arquivo. Só lê: nada muda nas duas pastas.
- **O que corrigir (e como)**: quando há erro ou aviso, o relatório começa pelos problemas, do mais grave para o menos grave, com o conserto em linguagem simples.
- **Tarjas na imagem** (informativo): mede a parte do quadro que tem imagem e compara com o nome do DCP e com o CPL.
- **Conteúdo dos canais** (informativo): canais com o mesmo som, L e R com a fase invertida, som agudo no LFE e voz fora do canal central.
- *__Verify copy__ (⌘3): compares the original folder with the copy on the delivery drive, byte by byte, and writes a PDF receipt with the hash of each file. It only reads: nothing changes in either folder.*
- *__What to fix (and how)__: when there is an error or a warning, the report starts with the problems, from most to least serious, with the fix in simple language.*
- *__Black bars in the picture__ (informative): measures the part of the frame that has picture and compares it with the DCP name and the CPL.*
- *__Channel content__ (informative): channels with the same sound, L and R with inverted phase, high-pitched sound in the LFE and voice outside the center channel.*

## 2026.12.25-4 — 2026-12-25

- **Assinatura de KDM, CPL e PKL**: o app agora confere cada arquivo na forma de assinatura que ele declara. Quando não conhece a forma, avisa que a assinatura não foi conferida por inteiro, em vez de dizer que o conteúdo foi alterado.
- *__KDM, CPL and PKL signature__: the app now checks each file using the form of signature it declares. When it does not know the form, it warns that the signature was not fully checked instead of saying the content was changed.*
- Da 2026.12.25-3 / *From 2026.12.25-3*:
- **KDM**: corrigido um alarme falso. KDMs íntegras podiam aparecer como “o conteúdo foi alterado depois de assinado (o digest não confere)”. KDMs alteradas de verdade continuam acusadas. Se uma KDM recebeu esse erro numa versão anterior, confira de novo.
- *__KDM__: fixed a false alarm. Intact KDMs could be reported as changed after signing (digest mismatch). KDMs that were really altered are still reported. If a KDM got this error in an earlier version, check it again.*
- Da 2026.12.25-2 / *From 2026.12.25-2*:
- **Conferir cópia**: a pasta solta em cima de um campo entra nele, e trocar uma pasta apaga o resultado anterior.
- *__Verify copy__: a folder dropped on a field goes into it, and changing a folder clears the previous result.*
- Da 2026.12.25 / *From 2026.12.25*:
- **Conferir cópia** (⌘3): compara a pasta original com a cópia no HD de entrega, byte a byte, e grava um comprovante em PDF com o hash de cada arquivo. Só lê: nada muda nas duas pastas.
- **O que corrigir (e como)**: quando há erro ou aviso, o relatório começa pelos problemas, do mais grave para o menos grave, com o conserto em linguagem simples.
- **Tarjas na imagem** (informativo): mede a parte do quadro que tem imagem e compara com o nome do DCP e com o CPL.
- **Conteúdo dos canais** (informativo): canais com o mesmo som, L e R com a fase invertida, som agudo no LFE e voz fora do canal central.
- *__Verify copy__ (⌘3): compares the original folder with the copy on the delivery drive, byte by byte, and writes a PDF receipt with the hash of each file. It only reads: nothing changes in either folder.*
- *__What to fix (and how)__: when there is an error or a warning, the report starts with the problems, from most to least serious, with the fix in simple language.*
- *__Black bars in the picture__ (informative): measures the part of the frame that has picture and compares it with the DCP name and the CPL.*
- *__Channel content__ (informative): channels with the same sound, L and R with inverted phase, high-pitched sound in the LFE and voice outside the center channel.*

## 2026.12.25-3 — 2026-12-25

- **KDM**: corrigido um alarme falso. KDMs íntegras podiam aparecer como “o conteúdo foi alterado depois de assinado (o digest não confere)”. KDMs alteradas de verdade continuam acusadas. Se uma KDM recebeu esse erro numa versão anterior, confira de novo.
- *__KDM__: fixed a false alarm. Intact KDMs could be reported as changed after signing (digest mismatch). KDMs that were really altered are still reported. If a KDM got this error in an earlier version, check it again.*
- Da 2026.12.25-2 / *From 2026.12.25-2*:
- **Conferir cópia**: a pasta solta em cima de um campo entra nele, e trocar uma pasta apaga o resultado anterior.
- *__Verify copy__: a folder dropped on a field goes into it, and changing a folder clears the previous result.*
- Da 2026.12.25 / *From 2026.12.25*:
- **Conferir cópia** (⌘3): compara a pasta original com a cópia no HD de entrega, byte a byte, e grava um comprovante em PDF com o hash de cada arquivo. Só lê: nada muda nas duas pastas.
- **O que corrigir (e como)**: quando há erro ou aviso, o relatório começa pelos problemas, do mais grave para o menos grave, com o conserto em linguagem simples.
- **Tarjas na imagem** (informativo): mede a parte do quadro que tem imagem e compara com o nome do DCP e com o CPL.
- **Conteúdo dos canais** (informativo): canais com o mesmo som, L e R com a fase invertida, som agudo no LFE e voz fora do canal central.
- *__Verify copy__ (⌘3): compares the original folder with the copy on the delivery drive, byte by byte, and writes a PDF receipt with the hash of each file. It only reads: nothing changes in either folder.*
- *__What to fix (and how)__: when there is an error or a warning, the report starts with the problems, from most to least serious, with the fix in simple language.*
- *__Black bars in the picture__ (informative): measures the part of the frame that has picture and compares it with the DCP name and the CPL.*
- *__Channel content__ (informative): channels with the same sound, L and R with inverted phase, high-pitched sound in the LFE and voice outside the center channel.*

## 2026.12.25-2 — 2026-12-25

- **Conferir cópia**: a pasta solta em cima de um campo entra nele, e trocar uma pasta apaga o resultado anterior.
- *__Verify copy__: a folder dropped on a field goes into it, and changing a folder clears the previous result.*
- Da 2026.12.25 / *From 2026.12.25*:
- **Conferir cópia** (⌘3): compara a pasta original com a cópia no HD de entrega, byte a byte, e grava um comprovante em PDF com o hash de cada arquivo. Só lê: nada muda nas duas pastas.
- **O que corrigir (e como)**: quando há erro ou aviso, o relatório começa pelos problemas, do mais grave para o menos grave, com o conserto em linguagem simples.
- **Tarjas na imagem** (informativo): mede a parte do quadro que tem imagem e compara com o nome do DCP e com o CPL.
- **Conteúdo dos canais** (informativo): canais com o mesmo som, L e R com a fase invertida, som agudo no LFE e voz fora do canal central.
- *__Verify copy__ (⌘3): compares the original folder with the copy on the delivery drive, byte by byte, and writes a PDF receipt with the hash of each file. It only reads: nothing changes in either folder.*
- *__What to fix (and how)__: when there is an error or a warning, the report starts with the problems, from most to least serious, with the fix in simple language.*
- *__Black bars in the picture__ (informative): measures the part of the frame that has picture and compares it with the DCP name and the CPL.*
- *__Channel content__ (informative): channels with the same sound, L and R with inverted phase, high-pitched sound in the LFE and voice outside the center channel.*

## 2026.12.25 — 2026-12-25

- **Conferir cópia** (⌘3): compara a pasta original com a cópia no HD de entrega, byte a byte, e grava um comprovante em PDF com o hash de cada arquivo. Só lê: nada muda nas duas pastas.
- **O que corrigir (e como)**: quando há erro ou aviso, o relatório começa pelos problemas, do mais grave para o menos grave, com o conserto em linguagem simples.
- **Tarjas na imagem** (informativo): mede a parte do quadro que tem imagem e compara com o nome do DCP e com o CPL.
- **Conteúdo dos canais** (informativo): canais com o mesmo som, L e R com a fase invertida, som agudo no LFE e voz fora do canal central.
- *__Verify copy__ (⌘3): compares the original folder with the copy on the delivery drive, byte by byte, and writes a PDF receipt with the hash of each file. It only reads: nothing changes in either folder.*
- *__What to fix (and how)__: when there is an error or a warning, the report starts with the problems, from most to least serious, with the fix in simple language.*
- *__Black bars in the picture__ (informative): measures the part of the frame that has picture and compares it with the DCP name and the CPL.*
- *__Channel content__ (informative): channels with the same sound, L and R with inverted phase, high-pitched sound in the LFE and voice outside the center channel.*

## 2026.12.24-2 — 2026-12-24

- **Arquivo cortado, vazio ou trocado:** o relatório agora diz o motivo. Antes uma imagem cortada aparecia como "criptografada", e alguns testes de som davam OK sem ter lido o som
- **VOLINDEX:** aviso novo quando o arquivo falta (SMPTE ST 429-9). Um DCP sem ele ganha um aviso que antes não tinha
- **KDM na pasta do DCP:** não conta mais como arquivo sobrando
- **CPL ou PKL ausente:** a mensagem diz qual arquivo falta ou está vazio
- **Hash:** quando o arquivo bate com o PKL e só o CPL está errado, o texto diz isso
- **Verificador do DCP-o-matic:** o erro aparece completo, sem o caminho da pasta; se ele travar, o relatório avisa
- **PDF:** título de grupo não fica sozinho no pé da página
- Esta é a **2026.12.24-2**, a segunda de 24 de dezembro de 2026.
- ***Truncated, empty or swapped file:** the report now says why. Before, a truncated picture showed as "encrypted", and some sound tests said OK without having read the sound*
- ***VOLINDEX:** new warning when the file is missing (SMPTE ST 429-9). A DCP without it gets a warning it did not have before*
- ***KDM in the DCP folder:** no longer counts as an extra file*
- ***Missing CPL or PKL:** the message says which file is missing or empty*
- ***Hash:** when the file matches the PKL and only the CPL is wrong, the text says so*
- ***DCP-o-matic verifier:** its error shows in full, without the folder path; if it crashes, the report says so*
- ***PDF:** a group title is not left alone at the bottom of a page*
- *This is **2026.12.24-2**, the second one from December 24, 2026.*

## 2026.12.24 — 2026-12-24

- **KDM no relatório:** a validade, as chaves de cada faixa e a assinatura voltam a aparecer quando a KDM só tem observações; antes essas linhas sumiam
- **O que o DCP-o-matic vai dizer:** texto do veredito mais claro, conferido com o DCP-o-matic 2.18.51
- Esta é a **2026.12.24**, de 24 de dezembro de 2026.
- *KDM in the report: the validity window, the keys for each track and the signature show again when the KDM only has notes; those lines used to disappear*
- *What DCP-o-matic will say: clearer verdict text, checked with DCP-o-matic 2.18.51*
- *This is **2026.12.24**, from December 24, 2026.*

## 2026.12.17 — 2026-12-17

- **KDM**: aponte a KDM no campo novo **KDM** (ou arraste para o ícone do app, ou deixe na pasta do DCP) e o relatório diz se ela é deste CPL, se traz a chave de todas as faixas, se está dentro da janela de validade (e por quanto tempo), se a assinatura confere e para qual equipamento foi feita. Também avisa quando a sala pode recusar a KDM porque o ContentAuthenticator não é de um certificado que assina o CPL.
- **O que o DCP-o-matic vai dizer**: se o DCP-o-matic 2 estiver instalado, o app roda o verificador dele (leva um ou dois segundos) e mostra o veredito no relatório. Aponta os alarmes falsos conhecidos, como o de "mais de 32 caracteres" na closed caption com itálico, e onde o critério é diferente, como a closed caption sem LoadFont. Ajuda a responder quando um cliente manda o relatório do DCP-o-matic.
- **Posição da legenda na tela**: avisa quando uma linha sai da imagem, cai na tarja preta de uma imagem menor que o container (a máscara da sala pode cortar), fica colada na borda ou tem letra pequena demais (menos de 24 pt).
- **Libras**: confere também os blocos de 2 segundos e a cor 4:2:0 pedidos pelo ISDCF Doc 13, e avisa se há buracos entre os blocos.
- **Outras conferências**: os rótulos de canais do CPL têm de bater com os do MXF do som; e um JPEG 2000 2K com menos de 5 níveis de decomposição agora tem aviso, porque a norma aceita mas o DCP-o-matic recusa.
- **Testes automáticos**: um DCP de teste com um defeito de cada vez passa por todas as regras antes de cada versão, para nenhuma conferência parar de funcionar sem a gente ver.
- Esta é a **2026.12.17**, de 17 de dezembro de 2026.
- ***KDM**: point to the KDM in the new **KDM** field (or drop it on the app icon, or leave it in the DCP folder) and the report says whether it is for this CPL, whether it carries the key for every track, whether it is inside its validity window (and for how long), whether the signature checks out and which device it was made for. It also warns when the cinema may reject the KDM because the ContentAuthenticator is not from a certificate that signs the CPL.*
- ***What DCP-o-matic will say**: if DCP-o-matic 2 is installed, the app runs its verifier (it takes a second or two) and shows its verdict in the report. It points out the known false alarms, such as "more than 32 characters" in a closed caption with italics, and where the criterion differs, such as a closed caption without LoadFont. It helps you answer when a client sends DCP-o-matic's report.*
- ***Subtitle position on screen**: warns when a line goes outside the image, falls on the black bar of an image smaller than the container (the cinema's masking may cut it), sits right at the edge or uses a font that is too small (under 24 pt).*
- ***Sign language (Libras)**: also checks the 2-second blocks and the 4:2:0 colour required by ISDCF Doc 13, and warns about gaps between blocks.*
- ***Other checks**: the CPL channel labels must match the sound MXF; and a 2K JPEG 2000 with fewer than 5 decomposition levels now gets a warning, because the standard allows it but DCP-o-matic rejects it.*
- ***Automated tests**: a test DCP with one defect at a time goes through every rule before each release, so no check stops working without us noticing.*
- *This is **2026.12.17**, from December 17, 2026.*

## 2026.12.16 — 2026-12-16

- **Três conferências novas, as últimas que faltavam do verificador do DCP-o-matic (libdcp)**:
  - **Tamanho de cada tile-part do JPEG 2000**: cada componente de cor de um quadro pode ter no máximo 200 Mbit/s no frame rate do filme (1.041.666 bytes a 24 fps). Um quadro pode estar abaixo do limite total de 250 Mbit/s e ainda assim ter um componente grande demais, que alguns servidores não tocam. Usa o marcador TLM, então não precisa ler o quadro inteiro.
  - **ID dentro de cada MXF**: o ID gravado no arquivo de imagem, som ou legenda tem de ser o mesmo do ASSETMAP e do CPL. Pega MXFs trocados ou reaproveitados de outro DCP.
  - **Namespace do CPL e do PKL**: tem de ser o do padrão (SMPTE 429-7 e 429-8, ou Interop). O DaVinci Resolve, por exemplo, pode gravar o PKL com o namespace do IMF, que não é o do DCP.
- Esta é a **2026.12.16**, de 16 de dezembro de 2026.
- ***Three new checks, the last ones missing from the DCP-o-matic verifier (libdcp)**:*
  - ***JPEG 2000 tile-part size**: each colour component of a frame may have at most 200 Mbit/s at the film's frame rate (1,041,666 bytes at 24 fps). A frame can be under the 250 Mbit/s total limit and still have one component that is too large, which some servers won't play. It uses the TLM marker, so it doesn't need to read the whole frame.*
  - ***ID inside each MXF**: the ID stored in the picture, sound or subtitle file must be the same as in the ASSETMAP and the CPL. This catches MXFs swapped in or reused from another DCP.*
  - ***CPL and PKL namespace**: it must be the standard one (SMPTE 429-7 and 429-8, or Interop). DaVinci Resolve, for example, may write the PKL with the IMF namespace, which is not the DCP one.*
- *This is **2026.12.16**, from December 16, 2026.*

## 2026.12.11-2 — 2026-12-11

- **Linhas de legenda e closed caption contadas como aparecem na tela**: textos na mesma altura e ao mesmo tempo formam uma linha só e somam. Isso pega casos que antes passavam em branco, como duas falas lado a lado na mesma linha da closed caption passando de 32 caracteres. O relatório mostra o rolo, o tempo e o texto.
- **Alarme falso do DCP-o-matic**: o verificador do DCP-o-matic (libdcp) acusa “mais de 32 caracteres” em closed captions que estão certas. Quando uma linha tem um trecho com fonte diferente (um nome em itálico, por exemplo), ele deixa de tirar da conta o que já saiu da tela e vai somando as linhas seguintes. O DCP Validator agora avisa quando isso vai acontecer, como informação, sem mudar o resultado.
- **Segunda revisão das regras contra o libdcp**:
  - a regra dos 4 segundos da primeira legenda vale só para o primeiro rolo do filme (dava aviso falso quando o rolo 1 não tinha legenda);
  - o intervalo de 2 quadros também é conferido da última legenda de um rolo para a primeira do seguinte;
  - a duração do MXF da legenda é comparada com a duração do rolo (Bv2.1);
  - novos pontos conferidos: `<Text>` vazio, linhas da closed caption fora da ordem vertical ou com alinhamentos misturados, IssueDate da legenda com fuso, mais de um namespace no XML da legenda, closed caption sem LoadFont (aviso), MainMarkers com EntryPoint ou Duration, IDs repetidos no PKL, PKL sem AnnotationText;
  - criptografia parcial agora considera todas as faixas (legendas inclusive);
  - o perfil “SMPTE-RDD-52:2020-Bv2.0” também é aceito;
  - gravidades: área ativa inválida virou erro; faixas com durações diferentes no rolo viraram Bv2.1; idioma de closed caption diferente entre rolos virou aviso; legendas sobrepostas viraram informação.
- Esta é a **2026.12.11-2**, de 11 de dezembro de 2026.
- ***Subtitle and closed caption lines counted as they appear on screen**: texts at the same height at the same time form one line and add up. This catches cases that used to pass silently, such as two speakers side by side on one closed caption line going over 32 characters. The report shows the reel, the time and the text.*
- ***DCP-o-matic false alarm**: the DCP-o-matic verifier (libdcp) reports “more than 32 characters” on closed captions that are fine. When a line has a piece in a different font (an italic name, for example), it stops removing what already left the screen and keeps adding up the next lines. DCP Validator now notes when this will happen, as information, without changing the result.*
- ***Second review of the rules against libdcp**:*
  - *the 4-second rule for the first subtitle applies only to the first reel of the film (it gave a false warning when reel 1 had no subtitles);*
  - *the 2-frame gap is also checked from the last subtitle of a reel to the first of the next;*
  - *the subtitle MXF duration is compared with the reel duration (Bv2.1);*
  - *new checks: empty `<Text>`, closed caption lines out of vertical order or with mixed alignment, subtitle IssueDate with a time zone, more than one namespace in the subtitle XML, closed caption without LoadFont (warning), MainMarkers with EntryPoint or Duration, repeated IDs in the PKL, PKL without AnnotationText;*
  - *partial encryption now considers every track (subtitles included);*
  - *the “SMPTE-RDD-52:2020-Bv2.0” profile is also accepted;*
  - *severities: invalid active area is now an error; tracks with different durations in a reel are now Bv2.1; closed caption language differing between reels is now a warning; overlapping subtitles are now information.*
- *This is **2026.12.11-2**, from December 11, 2026.*

## 2026.12.11 — 2026-12-11

- **Revisão das normas**: a gravidade de cada regra agora segue o verificador do libdcp (a base do DCP-o-matic) e o ISDCF Doc 13. Menos alarmes falsos de Bv2.1 e mais pontos conferidos:
  - Bv2.1: container full (o Bv2.1 só aceita flat ou scope); frame rate por resolução (2K: 24, 25 ou 48; 4K: só 24); perfil “SMPTE-RDD-52:2020-Bv2.1” exato; legenda ou closed caption sem EntryPoint; ReleaseTerritory e a lista de idiomas de legenda (MainSubtitleLanguageList) conferidos.
  - Viraram erro: falta de ContentVersion, MainSoundConfiguration com número de canais errado, legenda sem LoadFont, faixa com menos de 1 segundo.
  - Viraram aviso (eram Bv2.1): FFOC/LFOC, tempos e linhas de legenda, AnnotationText diferente do título, closed caption acima de 256 KB.
  - Libras: vídeo fora de 480×640 ou de 24 fps é erro; acima de 1 Mbit/s avisa.
- **Nova recomendação**: avisa quando o CPL não traz ReleaseTerritory, Distributor ou Facility, ou quando o nome não traz o código do laboratório. Não muda o resultado: são campos opcionais.
- O Facility do CPL agora é lido (o app procurava o campo com o nome errado).
- Legendas SMPTE com StartTime diferente de zero não acusam mais legendas fora do rolo.
- **Correções**:
  - o relatório não quebra mais quando nenhum teste fica N/A;
  - um MXF truncado ou um CPL estragado vira erro no relatório em vez de parar a análise;
  - sem o FFmpeg, as miniaturas ficam puladas em vez de dar erro;
  - um PKL sem hash não acusa arquivo corrompido;
  - IDs repetidos no ASSETMAP agora são detectados;
  - a pasta vigiada não começa uma segunda análise ao mesmo tempo.
- Esta é a **2026.12.11**, de 11 de dezembro de 2026.
- ***Standards review**: each rule's severity now follows the libdcp verifier (the base of DCP-o-matic) and ISDCF Doc 13. Fewer false Bv2.1 alarms and more checks:*
  - *Bv2.1: full container (Bv2.1 only accepts flat or scope); frame rate by resolution (2K: 24, 25 or 48; 4K: only 24); exact “SMPTE-RDD-52:2020-Bv2.1” profile; subtitle or closed caption without EntryPoint; ReleaseTerritory and MainSubtitleLanguageList checked.*
  - *Now errors: missing ContentVersion, MainSoundConfiguration with the wrong channel count, subtitle without LoadFont, a track shorter than 1 second.*
  - *Now warnings (were Bv2.1): FFOC/LFOC, subtitle timing and lines, AnnotationText different from the title, closed captions over 256 KB.*
  - *Sign language: video other than 480×640 or 24 fps is an error; above 1 Mbit/s warns.*
- ***New recommendation**: warns when the CPL has no ReleaseTerritory, Distributor or Facility, or when the name has no facility code. It doesn't change the result: these fields are optional.*
- *The CPL's Facility is now read (the app looked for the wrong element name).*
- *SMPTE subtitles with a non-zero StartTime no longer report subtitles outside the reel.*
- ***Fixes**:*
  - *the report no longer breaks when no test is N/A;*
  - *a truncated MXF or a broken CPL becomes an error in the report instead of stopping the analysis;*
  - *without FFmpeg, thumbnails are skipped instead of failing;*
  - *a PKL without hashes no longer reports a corrupted file;*
  - *repeated IDs in the ASSETMAP are now detected;*
  - *the watched folder no longer starts a second analysis at the same time.*
- *This is **2026.12.11**, from December 11, 2026.*

## 2026.12.9-2 — 2026-12-09

- **Licença AGPL-3**: o app passa da GNU GPL 3 para a GNU Affero GPL versão 3 ou posterior. Continua software livre e gratuito, com o código-fonte nesta mesma página (arquivo …-source.zip). A diferença: quem oferecer uma versão modificada como serviço pela rede também precisa abrir o código.
- Esta é a **2026.12.9-2**, de 9 de dezembro de 2026.
- ***AGPL-3 licence**: the app moves from the GNU GPL 3 to the GNU Affero GPL version 3 or later. It remains free software, free of charge, with the source code on this same page (…-source.zip file). The difference: anyone who offers a modified version as a service over a network must also open the code.*
- *This is **2026.12.9-2**, from December 9, 2026.*

## 2026.12.9 — 2026-12-09

- **Software livre (GPL-3)**: o app agora é software livre, sob a GNU GPL versão 3 ou posterior. O código-fonte desta versão está nesta mesma página (arquivo …-source.zip).
- O item do menu Ajuda agora se chama **Licenças**: mostra a licença do app e as dos componentes de terceiros.
- Na interface em inglês, quatro avisos sobre os formatos do relatório apareciam em português; agora estão em inglês.
- Esta é a **2026.12.9**, de 9 de dezembro de 2026.
- ***Free software (GPL-3)**: the app is now free software, under the GNU GPL version 3 or later. This version's source code is on this same page (…-source.zip file).*
- *The Help menu item is now called **Licences**: it shows the app's licence and those of the third-party components.*
- *In the English interface, four messages about report formats showed in Portuguese; they are now in English.*
- *This is **2026.12.9**, from December 9, 2026.*

## 2026.12.8-2 — 2026-12-08

- **Interruptores**: todo liga/desliga agora é um interruptor pequeno, igual em todos os apps; clicar no texto ao lado também liga e desliga.
- A versão agora é a data da publicação: esta é a **2026.12.8-2**, a segunda do dia 8 de dezembro de 2026. As atualizações automáticas continuam iguais.
- As suas predefinições de testes (um arquivo .json cada) agora ficam em **Documentos/DCP Validator**, fáceis de achar, copiar ou apagar. Na primeira abertura o app traz sozinho os que você já tinha.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- ***Switches**: every on/off option is now a small switch, the same in every app; clicking the text next to it also turns it on or off.*
- *The version is now the publish date: this one is **2026.12.8-2**, the second of December 8, 2026. Automatic updates work as before.*
- *Your test presets (one .json file each) are now kept in **Documents/DCP Validator**, easy to find, copy or delete. On first launch the app moves the ones you already had.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 2026.12.8 — 2026-12-08

- A versão agora é a data da publicação: esta é a **2026.12.8**. Se sair outra no mesmo dia, ela vem como 2026.12.8-2. As atualizações automáticas continuam iguais.
- As suas predefinições de testes (um arquivo .json cada) agora ficam em **Documentos/DCP Validator**, fáceis de achar, copiar ou apagar. Na primeira abertura o app traz sozinho os que você já tinha.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- *The version is now the publish date: this one is **2026.12.8**. Another release on the same day would be 2026.12.8-2. Automatic updates work as before.*
- *Your test presets (one .json file each) are now kept in **Documents/DCP Validator**, easy to find, copy or delete. On first launch the app moves the ones you already had.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 2.0 — 2026-12-04

- Barra lateral: o título da página (como "Comparar relatórios") volta a aparecer inteiro; o atalho ⌘ só aparece ao passar o mouse quando cabe ao lado dele.
- *Sidebar: page titles (such as "Compare reports") show in full again; the ⌘ shortcut appears on hover only when it fits beside the title.*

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
- Relatórios (PDF, HTML e comparação) sem o crédito no rodapé: só o nome e a versão do app.
- *The app no longer carries a credit line in Finder info (Get Info).*
- *Reports (PDF, HTML and comparison) without the credit in the footer: just the app name and version.*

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
