# Rolling Creator — histórico de versões / version history

## 2026.12.27 — 2026-12-27

- **PSD danificado:** o app agora avisa quando a imagem de um PSD está cortada ou danificada e, quando dá, diz a partir de que linha. O aviso aparece ao abrir a arte, ao recarregar e no fim da geração. Antes, um arquivo assim abria sem erro, e os créditos podiam sair errados ou incompletos.
- O aviso não impede de gerar o arquivo. PSB e PSD com compactação ZIP não são conferidos.
- *__Damaged PSD:__ the app now warns you when the image in a PSD is cut short or damaged and, when it can, says from which row. The warning shows when the artwork is opened, when it is read again and once the file is made. Before, such a file opened without an error, and the credits could come out wrong or incomplete.*
- *The warning doesn't stop you from creating the file. PSB files and PSDs with ZIP packing are not checked.*

## 2026.12.25-2 — 2026-12-25

- Se a arte for salva durante a geração, o app para e avisa, sem misturar duas artes.
- Tempo fixo com quadros (4:00:24) agora vale também nas versões de outro frame rate.
- Mudar opções durante a geração não afeta as versões seguintes, e cancelar não esconde mais o problema de uma versão pronta.
- **Resolve**: o app diz por que usou uma trilha nova e avisa quando a duração do clipe não foi ajustada.
- Aviso quando a arte é alta demais para gerar.
- Fechar o app durante a geração não deixa arquivo pela metade.
- *If the artwork is saved while creating, the app stops and tells you, never mixing two artworks.*
- *A fixed length with frames (4:00:24) now also works in versions at another frame rate.*
- *Changing options while creating no longer affects the next versions, and cancelling no longer hides a finished version's problem.*
- *__Resolve__: the app says why it used a new track and warns when a clip's length was not adjusted.*
- *A warning when the artwork is too tall to create.*
- *Quitting while creating leaves no half-made file.*
- Da 2026.12.25 / *From 2026.12.25*:
- **Várias versões**: gere a mesma arte em outros formatos e frame rates de uma vez, cada uma conferida.
- **Resolve**: se os créditos já estão na timeline aberta, o app pergunta se você quer atualizar o clipe no lugar. A trilha, a posição e a cor continuam.
- **Tempo fixo**: o app diz quanto mudar na altura da arte para fechar no tempo exato, com velocidade inteira e sem sobra.
- Aviso quando a arte tem várias linhas de letra pequena demais para o quadro.
- *__Several versions__: create the same artwork in other formats and frame rates in one go, each one checked.*
- *__Resolve__: if the credits are already on the open timeline, the app asks whether to update the clip in place. Its track, position and grade stay.*
- *__Fixed duration__: the app says how much to change the artwork's height to fill the exact time, at a whole speed with nothing left over.*
- *A warning when the artwork has several lines of type too small for the frame.*

## 2026.12.25 — 2026-12-25

- **Várias versões**: gere a mesma arte em outros formatos e frame rates de uma vez, cada uma conferida.
- **Resolve**: se os créditos já estão na timeline aberta, o app pergunta se você quer atualizar o clipe no lugar. A trilha, a posição e a cor continuam.
- **Tempo fixo**: o app diz quanto mudar na altura da arte para fechar no tempo exato, com velocidade inteira e sem sobra.
- Aviso quando a arte tem várias linhas de letra pequena demais para o quadro.
- *__Several versions__: create the same artwork in other formats and frame rates in one go, each one checked.*
- *__Resolve__: if the credits are already on the open timeline, the app asks whether to update the clip in place. Its track, position and grade stay.*
- *__Fixed duration__: the app says how much to change the artwork's height to fill the exact time, at a whole speed with nothing left over.*
- *A warning when the artwork has several lines of type too small for the frame.*

## 2026.12.24-2 — 2026-12-24

- **Pausa curta:** quando a arte para na tela por menos de 1 segundo, o app avisa ao lado do campo, porque não dá tempo de ler. É só um aviso, não muda o vídeo
- **Barra de baixo:** mudar uma opção depois de gerar volta para "Vai gerar…"; antes continuava em "Pronto"
- **Arte salva por cima:** PSD e JPEG ainda sendo gravados esperam ficar completos. Se a arte nova não abre, o app avisa e mantém a anterior
- Esta é a **2026.12.24-2**, a segunda de 24 de dezembro de 2026.
- ***Short hold:** when the artwork stops on screen for less than 1 second, the app says so next to the field, since there is no time to read it. It is only a warning and does not change the video*
- ***Bottom bar:** changing an option after rendering goes back to what will be made; before, it kept saying it was done*
- ***Artwork saved again:** PSD and JPEG files still being written wait until they are complete. If the new artwork does not open, the app says so and keeps the previous one*
- *This is **2026.12.24-2**, the second one from December 24, 2026.*

## 2026.12.24 — 2026-12-24

- **Arte salva por cima:** salvou a arte de novo com o mesmo nome? O app recarrega sozinho, mantém formato, velocidade, paradas e ajustes, e diz o que mudou na altura e na duração
- **Conferência do arquivo:** depois de gerar, o app lê o vídeo pronto e mede em cada frame se a arte está na linha certa. Se achar um erro, diz onde e não põe no Resolve. Dá para pular ou desligar
- Esta é a **2026.12.24**, de 24 de dezembro de 2026.
- *Artwork saved again: saved the artwork over the same file? The app reloads it by itself, keeps the format, speed, stops and adjustments, and tells you what changed in height and duration*
- *File check: after rendering, the app reads the finished video and measures on every frame whether the artwork is on the right line. If it finds an error, it tells you where and does not place it in Resolve. You can skip it or turn it off*
- *This is **2026.12.24**, from December 24, 2026.*

## 2026.12.17 — 2026-12-17

- **Arte em outra largura, por múltiplo exato:** arte de 2K num quadro 4K, de HD em UHD ou de 4K em 2K agora é ajustada à largura do quadro antes de rolar, com o movimento sempre em pixels inteiros. As paradas e os blocos acompanham a escala. Na página Arte, a opção "Ajustar à largura do quadro" vem ligada quando se aplica.
- **Aviso de traço fino:** traços horizontais de 1 px (serifas finas, fios) tremulam no entrelaçado ou numa tela menor. A página Arte avisa e diz a linha do primeiro.
- **Guias na prévia:** centro da tela, área segura de 90 % e linhas de corte 2.39.
- **Prévia em tela cheia** no tamanho e na velocidade reais, na segunda tela quando houver. Esc fecha, Espaço pausa, ← → anda um quadro. Avisa quando a frequência da tela não é múltipla do fps.
- Esta é a **2026.12.17**, de 17 de dezembro de 2026.
- ***Artwork at another width, by an exact multiple:** 2K art in a 4K frame, HD in UHD or 4K in 2K is now fitted to the frame width before it rolls, with motion always in whole pixels. Stops and blocks follow the scale. On the Art page, "Fit to frame width" is on when it applies.*
- ***Thin-stroke warning:** 1 px horizontal strokes (thin serifs, hairlines) twinkle when interlaced or on a smaller screen. The Art page warns and gives the row of the first one.*
- ***Guides on the preview:** screen centre, 90 % safe area and 2.39 crop lines.*
- ***Full-screen preview** at real size and speed, on a second screen when there is one. Esc closes, Space pauses, ← → steps a frame. It notes when the screen's refresh rate isn't a multiple of the fps.*
- *This is **2026.12.17**, from December 17, 2026.*

## 2026.12.9-4 — 2026-12-09

- **Licença AGPL-3**: o app passa da GNU GPL 3 para a GNU Affero GPL versão 3 ou posterior. Continua software livre e gratuito, com o código-fonte nesta mesma página (arquivo …-source.zip). A diferença: quem oferecer uma versão modificada como serviço pela rede também precisa abrir o código.
- Esta é a **2026.12.9-4**, de 9 de dezembro de 2026.
- ***AGPL-3 licence**: the app moves from the GNU GPL 3 to the GNU Affero GPL version 3 or later. It remains free software, free of charge, with the source code on this same page (…-source.zip file). The difference: anyone who offers a modified version as a service over a network must also open the code.*
- *This is **2026.12.9-4**, from December 9, 2026.*

## 2026.12.9-3 — 2026-12-09

- **Onde a parada cai**: na página Quadro, a parada no fim (e a do início, em "Já começa na tela") pode ser na borda, como antes, ou com o último (ou primeiro) bloco da arte no centro da tela. O app acha o bloco sozinho, e um ajuste em pixels faz o acerto fino; a prévia pula para o frame da parada a cada mudança.
- **Curva da parada**: Seca, Suave ou Bem suave. A rolagem desacelera um pixel inteiro por vez, então o texto continua sem tremer. O motion blur acompanha cada velocidade.
- As **pausas** no início e no fim saíram de Destino → Avançado e agora ficam na página Quadro, junto das paradas.
- **Correção**: sem pausa no fim, o último frame parava um passo antes da posição final. Agora o arquivo sempre termina com um frame na parada.
- Guias atualizados, com a seção nova "Paradas".
- Esta é a **2026.12.9-3**, de 9 de dezembro de 2026.
- ***Where the stop lands**: on the Frame page, the stop at the end (and the one at the start, in "Starts on screen") can sit on the edge, as before, or with the artwork's last (or first) block centred on screen. The app finds the block by itself, and a nudge in pixels fine-tunes it; the preview jumps to the stop frame on each change.*
- ***Stop curve**: Sharp, Gentle or Very gentle. The roll slows down one whole pixel at a time, so the text still never judders. Motion blur follows each speed.*
- *The **holds** at the start and at the end moved from Output → Advanced to the Frame page, next to the stops.*
- ***Fix**: without a hold at the end, the last frame stopped one step short of the end position. The file now always ends with one frame on the stop.*
- *Guides updated, with the new "Stops" section.*
- *This is **2026.12.9-3**, from December 9, 2026.*

## 2026.12.9-2 — 2026-12-09

- Os botões de Movimento não perdem mais o clique (a opção do meio às vezes não voltava).
- Nomes mais simples: Entra e sai, Entra e fica, Já começa na tela (com uma linha que explica a escolha); "pausa" no lugar de "parada".
- Motion blur opcional (desligado de início): rastro curto como o de uma câmera de cinema, só enquanto o texto anda.
- Fundo: o app lê a cor da borda da arte e usa na tela vazia do começo e do fim, sem emenda; dá para trocar a cor ou voltar ao preto.
- *Movement buttons no longer miss clicks (the middle option sometimes did not come back).*
- *Simpler names: In and out, In and hold, Starts on screen (with a line that explains the choice); "hold" everywhere.*
- *Optional motion blur (off by default): a short trail like a film camera's, only while the text moves.*
- *Background: the app reads the colour of the artwork's edge and uses it for the empty screen at the start and end, with no seam; you can change the colour or go back to black.*
- Esta é a 2026.12.9-2, de 9 de dezembro de 2026.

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
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- ***Switches**: every on/off option is now a small switch, the same in every app; clicking the text next to it also turns it on or off.*
- *The version is now the publish date: this one is **2026.12.8-2**, the second of December 8, 2026. Automatic updates work as before.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 2026.12.8 — 2026-12-08

- A versão agora é a data da publicação: esta é a **2026.12.8**. Se sair outra no mesmo dia, ela vem como 2026.12.8-2. As atualizações automáticas continuam iguais.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- *The version is now the publish date: this one is **2026.12.8**. Another release on the same day would be 2026.12.8-2. Automatic updates work as before.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 1.2 — 2026-12-04

- Guia com os termos de uso (gratuito, fornecido como está, sem garantia).
- Barra lateral com o espaço do atalho ⌘N sempre reservado, como nos outros Onda Apps.
- *Guide now includes the terms of use (free, provided as is, no warranty).*
- *Sidebar always reserves room for the ⌘N shortcut, as in the other Onda Apps.*

## 1.1 — 2026-12-03

- Guia atualizado: como abrir o app na primeira vez no macOS 15 ou mais novo (Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim) e onde fica o apoio no menu Ajuda.
- *Updated guide: how to open the app the first time on macOS 15 or later (System Settings → Privacy & Security → Open Anyway) and where support is in the Help menu.*

## 1.0.1 — 2026-12-03

- Ícone novo, no estilo atual dos Onda Apps (violeta, para não confundir com o verde do DCP Validator).
- *New icon, in the current Onda Apps style (violet, so it isn't confused with DCP Validator's green).*

## 1.0 — 2026-12-03

- Primeira versão. Transforma a arte dos créditos (uma imagem alta, em PNG, JPEG, TIFF ou PSD) num ProRes que já rola, sempre com um número inteiro de pixels por frame: o texto fica nítido e não treme.
- Batimento ideal: três sugestões prontas (Mais suave, Recomendado e Mais curto). Tempo fixo: digite a duração e escolha velocidade inteira com parada ou passos alternados.
- Prévia com a posição exata de cada frame. ProRes 422 HQ ou 4444 com alfa, em Rec. 709.
- Com o DaVinci Resolve Studio aberto, coloca o arquivo na timeline, no ponto da agulha, numa trilha nova.
- *First release. Turns the credits artwork (a tall PNG, JPEG, TIFF or PSD image) into a ProRes file that already rolls, always a whole number of pixels per frame: the text stays sharp and never judders.*
- *Ideal cadence: three ready choices (Smoothest, Recommended, Shortest). Fixed duration: type the length and choose a whole speed with a hold, or alternating steps.*
- *Preview with each frame's exact position. ProRes 422 HQ or 4444 with alpha, in Rec. 709.*
- *With DaVinci Resolve Studio open, places the file on the timeline, at the playhead, on a new track.*

