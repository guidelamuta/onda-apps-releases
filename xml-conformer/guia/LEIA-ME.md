# XML Conformer

**Converte timelines do Premiere, Final Cut, Avid, Resolve e EDL num XML que o DaVinci Resolve importa sem errar escala, velocidade e transições.**

*macOS 14 (Sonoma) ou mais novo · Mac com chip Apple*

Aceita timelines do **Premiere Pro** (XML FCP7 ou o próprio projeto **.prproj**), do **Final Cut
Pro** (FCPXML ou .fcpxmld), do **Avid Media Composer** (AAF), do **DaVinci Resolve** (timeline
**.drt**) e **EDL CMX3600**. Junto com o XML vem um relatório com as configurações que o projeto do
Resolve precisa ter e a lista do que conferir. Com o botão **Abrir no Resolve**, o app já importa
tudo no projeto aberto. A interface é em português e inglês (**Ajustes… ⌘,** → Idioma / Language).

---

## Instalar

1. Abra o `.dmg` e arraste o **XML Conformer** para a pasta **Applications**. Se já houver uma
   versão lá, escolha **Substituir**.
2. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
   No macOS 14 ou anterior, basta clicar com o botão direito no app → **Abrir** → **Abrir**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/XML Conformer.app"
   ```

## Atualizações

O app procura uma versão nova uma vez por dia. Quando encontra, mostra o que mudou e pergunta se
pode instalar; ele se atualiza e abre de novo sozinho. Para procurar na hora: menu
**XML Conformer → Verificar atualizações…**. Para ligar ou desligar a procura automática:
**XML Conformer → Ajustes…** (⌘,).

---

## Como usar

1. Na página **Arquivos** (⌘1), arraste os arquivos para a janela (ou para o ícone do app no Dock) ou clique em **Adicionar…** (⌘O). Vale timeline XML, projeto .prproj, FCPXML, AAF, .drt do Resolve ou EDL; opcionalmente o .txt do Premiere e o vídeo exportado da sequência, para conferir a conversão (veja abaixo).
   - A fila mostra o tipo de cada arquivo, os detalhes (FPS, resolução, TC de início) e, depois de converter, o **Estado** (✓ Pronto, com avisos ou ✕ Erro).
   - **Recentes** e Arquivo → Abrir recente trazem de volta as últimas timelines. Delete (ou ⌘⌫) tira da fila o que estiver selecionado; **Limpar** esvazia.
   - O **Registro**, embaixo da fila, é uma seção recolhível com o passo a passo (erros em vermelho, avisos em laranja); abre sozinho quando dá erro.
2. Os ajustes ficam nas outras páginas da barra lateral (⌘2 a ⌘7 no menu Ver). Cada item da barra mostra embaixo do nome o estado ou o ajuste principal da página ("3 na fila · 42 %", "3840×2160 · 24 fps", "pasta: CARTÃO_A", "5 pts + OCR"), então dá para ver o que está ligado sem abrir cada página:
   - **Conversão:** onde salvar, sequência, Input Scaling do Resolve e escala do Premiere.
   - **Formato de saída:** resolução, janela no offline, máscaras e FPS.
   - **Brutas:** pasta com os originais de câmera.
   - **Conferência:** pontos por clipe, 100% dos quadros, reconstruir enquadramento e OCR.
   - **Arquivos gerados:** marcadores, áudio, EDL e formatos do relatório.
   - **Resultado:** uma linha por timeline convertida, com clipes, velocidade, enquadramento, transições e o que conferir. Dois cliques abrem o relatório.
   No cabeçalho fica a **Predefinição**: as marcadas com ★ vêm com o app (Padrão, DCP 24 fps, Conferência completa); **Salvar…** guarda os ajustes atuais com um nome e **Apagar** tira uma sua. Ela guarda formato, FPS, conferência e arquivos gerados, mas não as pastas. Quando os ajustes não batem com nenhuma predefinição, a caixa mostra **Customizada**, e cada campo que ficou diferente da última predefinição ganha um ponto azul ao lado; se voltarem a bater com uma, o nome dela volta.
   A linha “Vai gerar”, no rodapé, resume o que está ligado sem precisar abrir cada página. O padrão do Input Scaling é "Scale entire image to fit". O app grava os ajustes a cada mudança (em `~/Library/Application Support/XML Conformer/`, o mesmo arquivo das versões anteriores) e sempre abre como você deixou: ajustes, pastas, predefinições, recentes e a página. Em **Ajustes… ⌘,** também dá para ligar o aviso do sistema quando a conversão termina com o app em segundo plano e abrir o Finder no fim.
3. Clique em **Converter** (⌘↩). O rodapé mostra a etapa, a porcentagem e o tempo que falta, e o ícone do Dock mostra a porcentagem (e um ✓ se terminar com o app em segundo plano). Durante a conversão o botão vira **Cancelar** (⌘.): para na hora, encerra os ffmpeg em andamento e mantém o que já foi gravado (a timeline em andamento não é gravada). Ao lado da origem (ou na pasta escolhida) aparecem:
   - `<nome>_RESOLVE.xml`, que é o arquivo a importar no Resolve;
   - `<nome>_RESOLVE_relatorio.html` / `.json` / `.txt`, com as configurações do projeto, o passo a passo da importação e a lista do que conferir.
   Se dois arquivos da fila (ou duas sequências) têm o mesmo nome e a mesma pasta de saída, o segundo sai como `<nome> 2_RESOLVE…`.
   Ao terminar, o rodapé oferece o próximo passo: **Abrir no Resolve**, **Abrir relatório** e **Mostrar no Finder**. Com o BetterInfo instalado, **Ver as mídias no BetterInfo** abre a ficha técnica de cada mídia da timeline (acima de 20 arquivos, pergunta antes). Se der erro, o Registro abre sozinho, rolado até o erro. Uma resolução ou janela digitada errada aparece em laranja embaixo do campo, antes de converter.
4. Clique em **Abrir no Resolve** (⇧⌘R, também no rodapé, na página Resultado e no menu de contexto da linha), ou faça à mão seguindo o passo a passo do relatório: configurações do projeto e depois File > Import > Timeline.

### Abrir no Resolve

Importa o XML gerado no projeto aberto do DaVinci Resolve, já com as configurações certas. Precisa do Resolve aberto com **Preferences > System > General > External scripting using: Local**.

- **Projeto sem timelines:** o app ajusta resolução, FPS, Input Scaling e **Mixed frame rate format = Final Cut Pro 7** antes de importar.
- **Projeto com timelines no mesmo FPS:** a timeline entra com configuração própria (resolução e Input Scaling do XML); a resolução do projeto volta ao que era. Nome repetido ganha “ 2”, “ 3”…
- **Projeto em outro FPS:** o Resolve não deixa mudar o FPS de um projeto com timelines, e a montagem sairia errada. O app pergunta se pode criar um projeto novo com o nome da timeline (salva o atual antes).
- **Mídia sem acesso:** o Resolve descarta, na importação por script, os clipes cuja mídia não existe (eles não ficam offline). Por isso o app lista as mídias que faltam e pergunta antes:
  - **Procurar numa pasta…** procura os arquivos pelo nome, nas subpastas também. Com dois de mesmo nome (o C0001.MP4 de cada cartão), fica o que está nas mesmas pastas de cima que o original (cartão, rolo). Duas cópias iguais do mesmo arquivo (mesmo tamanho e conteúdo) valem qualquer uma; arquivos diferentes sem como saber qual é o certo não são religados, e o registro avisa. O XML gerado não muda: o Resolve recebe uma cópia com os caminhos achados.
  - Projeto juntado pelo **Project Manager** do Premiere: as cópias recortadas ganham outro nome (`X.mov.mov`, `X.mov_001.mov`) e outro TC, e a busca pelo nome não as acha. Quando a busca só encontra essas cópias, o app oferece **Converter de novo e abrir**: põe a pasta como **Pasta das brutas**, converte de novo (ela liga cada clipe à cópia certa pelo TC) e abre no Resolve.
  - **Importar sem eles:** esses clipes ficam de fora, e o registro diz quais.
- **Renderizando:** se o Resolve estiver renderizando, o app não mexe em nada e pede para tentar depois.
- **Projeto nunca salvo** (o “Untitled Project” do Resolve recém-aberto): o app importa, mas não salva (o Resolve pediria um nome numa janela); o registro lembra de salvar.

Depois de importar, o app ainda:

- **Liga o flip e o frame blending** nos clipes que pedem (o XML não leva o flip). Isso vale também para o flip que a conferência achou no export.
- **Troca as transições que o XML não leva:** Push, Slide (e Split) e Morph Cut vão no XML como Cross Dissolve e, depois de importar, viram Push, Slide, Split e Smooth Cut do Resolve, com a mesma duração e o mesmo lugar em relação ao corte. A direção é a padrão do Resolve: confira no Inspector. O Zoom não tem equivalente no Resolve e continua como Cross Dissolve.
- **Põe marcadores coloridos** na timeline:
  - **vermelho:** a imagem não bate com o export;
  - **amarelo:** item para conferir;
  - **roxo:** título ou gerador;
  - **ciano:** transição aproximada (Zoom e outras sem equivalente viram Cross Dissolve; Push, Slide e Morph Cut só quando o Resolve não aceitou a troca).
  
  Um marcador da montagem original não é trocado: o novo vai para o quadro seguinte.
- **Põe Pixel Aspect Ratio 1.33** nas mídias HDV 24p (.m2t), que o Resolve lê como 1.778 (imagem achatada).
- **Confere a origem** de cada clipe no Resolve. Um clipe que entrou no quadro errado ganha um marcador vermelho. Mídia que o Resolve lê em outro FPS (o HDV 24p entra a 29,97) fica de fora dessa conta.

Com o export de referência na conversão, também (cada um se desliga na seção **Ao abrir no Resolve** da página Resultado):

- **Export numa trilha de referência:** o export entra numa trilha “REF export” no topo, em modo **Difference** e desligada. Ligue a trilha: onde a montagem bate com o export a imagem fica preta, e o que não bate aparece claro.
- **Cobrir títulos com o export:** onde havia título ou gerador, o trecho do export entra numa trilha “Títulos (export)”. A timeline já sai completa para rever; troque pelos títulos do Resolve depois.
- **Conferir no Resolve:** o app tira um quadro de cada clipe do próprio Resolve e compara com o export (até 400 pontos, longe de transições e títulos). O rodapé mostra o andamento e o **Cancelar** para a conferência; a timeline importada fica. Um ponto deslocado ganha um marcador vermelho com o slip a fazer, e um parecido mas não igual (enquadramento, cor, efeito) ganha um amarelo. Nesse tempo o Resolve vai para a página Edit e a agulha anda sozinha.

O export só vale se a timeline continuar igual a ele: com FPS ou resolução de saída diferentes, essas três coisas ficam de fora e o registro avisa.

**Soltar no ícone do Dock:** com a fila vazia, soltar uma timeline no ícone do app (ou usar o “Abrir com” do Finder) converte com os ajustes atuais e, se sair uma timeline só, já abre no Resolve. Com a fila ocupada, o arquivo só entra na fila. Desligue em **Ajustes**.

### Projeto do Premiere (.prproj), timeline do Resolve (.drt) e EDL

Esses formatos entram na lista como qualquer timeline.

- **Projeto do Premiere (.prproj).**
  - Cada sequência do projeto vira uma timeline. As que só aparecem aninhadas dentro de outras ficam de fora.
  - O projeto guarda o que o XML perde:
    - a escala e a posição reais, sem adivinhar "Scale to Frame Size";
    - flip;
    - a velocidade exata;
    - o pixel aspect e o tamanho do original quando a montagem foi em proxy;
    - o nome dos efeitos que não passam (Warp Stabilizer, Transform…).
  - Conferido contra o XML exportado do mesmo projeto (427 clipes): posição, escala, rotação, velocidade e TC batem em mais de 99%.
- **Timeline do Resolve (.drt).**
  - Lê cortes, origem, TC, transições, velocidade (rampa, reverso e congelado), zoom, posição, rotação e crop.
  - O .drt não guarda a resolução da timeline: vale a da mídia que mais fica na tela, e o relatório avisa.
  - **Resolve 21.2:** pontos entre quadros vêm como “inteiro|fração” (mídia em outro FPS, velocidade), e o programa lê os dois formatos. A opacidade do clipe e os fades de entrada e saída viram opacidade com keyframes no XML. Uma opção do Transform que deve ser flip horizontal vira aviso para conferir.
  - **HDV no .drt:** o zoom 1,333 que vem no .drt era só a compensação do pixel aspect lido errado. Ele vira pixel aspect 1,33 com zoom 1,0. A origem do HDV vinda do .drt depende de como aquele Resolve leu o arquivo, então confira.
  - Conferido com .drt exportados pelo próprio Resolve e com um projeto real (133 clipes no TC exato; os HDV estavam a 29,97 naquele projeto).
- **Várias sequências:** um projeto, AAF ou FCPXML com várias sequências converte todas. Para escolher, escreva parte do nome em **Sequência** (no Terminal, `--sequencia`). Um nome exato vale sozinho.
- **EDL CMX3600.**
  - Lê cortes, dissolves e velocidade (M2).
  - O FPS sai dos timecodes, a não ser que você escolha um em FPS de saída.
  - A EDL não leva escala nem caminho, então use a Pasta das brutas para ligar às mídias.
  - O TC de origem é lido no FPS da EDL, então confira a mídia que estiver em outra taxa.

### Escala do Premiere

O XML do Premiere não diz se o clipe está com **Scale to Frame Size** (escala relativa ao quadro) ou em **pixel nativo**. Quando o movimento não foi mexido, ele nem grava a escala. Caso real: mídia HD de iPhone numa sequência UHD vinha pela metade.

No modo **Automático**, o app decide clipe a clipe:
- usa a leitura que faz a imagem cobrir o quadro;
- quando as duas cobrem (ou nenhuma), usa a regra que a própria sequência mostra.

O relatório mostra a decisão de cada clipe. Se precisar, force "Pixel nativo" ou "Scale to Frame Size" nas opções.

### XML do Premiere + .txt "FCP Translation Results"

Ao exportar o XML, o Premiere grava junto um `.txt` chamado "FCP Translation Results <data>". É a única fonte do que ele **não exportou**: flip, burn-in, efeitos, transições trocadas.

**Adicione os dois juntos na conversão** (botão Adicionar ou arrastando para o ícone):
- O `.txt` é pareado com o XML da mesma pasta. Se for um XML e um `.txt` só, eles são pareados mesmo em pastas diferentes.
- Ao adicionar um XML, o app já põe na lista o `.txt` da mesma exportação, se ele estiver na pasta.
- Cada item não exportado vira uma linha em "Itens para conferir" e um marcador na timeline.
- Sem o `.txt`, o log e o relatório avisam.

### Conferir com o export de referência (vídeo do Premiere)

Ponha na lista, junto do XML, o vídeo da sequência exportado pelo Premiere (.mp4/.mov, do início da sequência; pode ser 1920×1080 mesmo com a sequência UHD). Se o vídeo tiver o mesmo nome do XML, ele entra sozinho; tire-o da lista para pular a conferência.

- Cada clipe de vídeo é comparado com o export em até 3 pontos: a mídia original, com a escala, a posição, a rotação e o crop do XML, contra o quadro do export.
- O programa procura ±30 quadros e testa a imagem espelhada.
- Acha **flip** que o XML não levou e **origem deslocada no tempo**, e diz o "slip" em quadros da mídia.
- Cada achado vira um marcador amarelo na timeline ("Export: flip", "Export: tempo") e uma linha em "Itens para conferir".
- O relatório ganha a seção "Conferência com o export de referência", com a lista dos clipes que não bateram.
- Clipes cobertos por outra camada, dentro de transição, com opacidade ou sem mídia acessível aparecem como "não comparado".
- A busca começa em ±4 quadros e só abre para ±30 quando o resultado não está claro. Numa timeline de 98 clipes leva uns 40 segundos.
- Stills (PNG/JPG) também são comparados: um still com máscara no Premiere (que o XML não leva) aparece como “não bate”.

Testado com rampa, reverso, congelado e clipes com dissolve (os pontos dentro da transição ficam de fora). A comparação usa imagens pequenas em tons de cinza e correlação normalizada, então a correção de cor do offline não atrapalha. Vídeo de iPhone (taxa variável) é buscado pelo número do quadro, como o Resolve faz.

### FPS de entrada e de saída

Ao adicionar uma timeline, a janela mostra o FPS, a resolução, o TC de início e a duração dela, e avisa se há mídia em outro FPS.

Em **FPS de saída** dá para escolher 23,976 / 24 / 25 / 29,97 / 30 / 47,952 / 48 / 50 / 59,94 / 60. São dois modos:

- **Quadro a quadro** (mesmos quadros, a duração muda):
  - Cada quadro da timeline mostra o mesmo quadro de origem, e os cortes caem nos mesmos números de quadro. É o caso de 23,976 → 24 para DCP (0,1% mais curto) e de 24 → 25 para PAL.
  - No Resolve as velocidades ficam em 100,1% / 104,2%, com os quadros exatos.
  - O áudio acompanha e muda de tom: refaça no Fairlight.
- **Manter a duração:** os cortes vão para o quadro mais próximo no novo FPS e a mídia continua em tempo real. Exemplo: versão 29,97 de um corte 23,976.

O TC de início não muda. Os dois modos foram conferidos no Resolve (24 → 25, lendo o quadro gravado na imagem) com velocidade constante, rampa, reverso, congelado e mídia 25p/30p.

### Timecode queimado no export (OCR)

Ligue **Ler timecode queimado (OCR)** quando o export de referência tiver burn-in. O programa lê os TCs da imagem com o reconhecimento de texto do macOS, o Vision, que vem dentro do app:

- **TC da timeline:** acha sozinho onde o export começa, mesmo com slate ou contagem antes, ou quando é só um trecho. A conferência de imagem passa a usar esse início.
- **TC de origem:** em cada clipe, o TC lido é comparado com o que o XML diz para aquele quadro.
  - Se a diferença é constante, o clipe vira "origem deslocada", com o slip em quadros.
  - Se o TC nem é desse clipe, vira "TC de outro clipe": burn-in de outra trilha ou mídia trocada.
- Cada achado vira um marcador roxo na timeline e uma linha em "Itens para conferir".
- O relatório ganha a seção "Timecode queimado no export".

A comparação é feita com o XML como ele veio, antes do relink e dos ajustes para o Resolve, porque o burn-in mostra o que o programa de origem mostrava.

### EDL CMX3600

Ligue **EDL CMX3600** na linha do relatório. Sai uma EDL por trilha de vídeo, ao lado do XML, no mesmo padrão que o próprio Resolve exporta:

- **Eventos:** corte, dissolve, fade de/para preto (BL).
- **Velocidade:** M2 em fps da timeline, com reverso e congelado.
- **Comentários:** FROM CLIP NAME e SOURCE FILE.
- **Rampas:** vão como a velocidade média; para elas, use o XML.

Conferido importando a EDL no Resolve, com o quadro gravado na imagem: velocidade constante, 50%, 200%, reverso, congelado e mídia 25p/30p no quadro certo.

### Reconstruir enquadramento pelo export

Ligue **Reconstruir enquadramento** (no Terminal, `--reenquadrar`), junto com o vídeo de referência. Serve para os clipes que não batem com o export porque o XML ou o .drt não levou o enquadramento: Transform, punch-in, push-in, estabilização.

- O programa mede, contra o quadro do export, o zoom e a posição que fazem a mídia bater e grava esses valores no clipe.
- A medição usa correlação normalizada via FFT, que testa todas as posições de uma vez para cada zoom. Ela é feita em dois pontos do clipe.
- Se o zoom muda entre os dois pontos, vira animação (push).
- Quando o tempo também está errado, o programa procura ±4 quadros de origem junto.
- Cada clipe ajustado vira um marcador verde e uma linha no relatório, para conferir.
- PIP e split screen não são reconstruídos e continuam como aviso.
- Se um ponto bate e o outro mostra outra imagem, o enquadramento não é aplicado e vira aviso, porque o export diverge ali (outra versão do corte, plano trocado).
- Conferido no Resolve, renderizando e comparando com o export: punch-ins a 0,994–0,995 e push-in a 0,93–0,975.
- Com **100% dos quadros** ligado junto, a conferência completa roda depois da reconstrução, já com o zoom e a posição novos. Em clipes animados, a grade acompanha a animação.

Num projeto real, o programa achou sozinho os mesmos valores medidos à mão: punch-ins de zoom 1,07 (correlação de 0,35 para 0,88) e 1,10 (de 0,65 para 0,93), e um push-in de 1,02 para 1,10.

### 100% dos quadros

Ligue **100% dos quadros**, ao lado dos pontos por clipe, para comparar **todos** os quadros de cada clipe com o export, e não só alguns pontos.

- Cada quadro é comparado com a origem esperada e com os vizinhos. O relatório diz a porcentagem de quadros exatos de cada clipe e os **trechos** em que a origem anda deslocada, com o slip de cada um. Exemplo: um quadro pulado, ou taxa variável num trecho.
- Mídia em outro FPS (29,97 numa timeline 23,976) tem cadência: quando o quadro esperado cai entre dois, qualquer um dos dois conta como exato.
- É bem mais lento: decodifica a mídia inteira dos trechos usados. Numa timeline de 25.880 quadros, leva uns 3 minutos.

### Pontos por clipe na conferência

Em **Conferência com o export** escolha em quantos pontos de cada clipe a conversão é comparada com o vídeo de referência. O padrão é 3, e o máximo é 20. Mais pontos pegam deslocamentos que mudam dentro do clipe e dão veredito mais seguro em planos parados, mas demoram mais.

### Pasta das brutas (relink para os originais de câmera, inclusive RAW)

Em **Pasta das brutas**, aponte a pasta com os originais de câmera (pode ter subpastas). O XML sai apontando para eles em vez dos proxies/offline.

- **Formatos:** R3D, BRAW, ARRIRAW (.arx/.ari), Canon RAW (.crm), Nikon N-RAW (.nev), MXF, MOV, MP4.
  - R3D vai pelo `_001.R3D`, e o Resolve junta as partes.
  - ARRIRAW, que é um arquivo por quadro, vai pelo primeiro quadro, e o Resolve monta a sequência.
- **Como acha:** pelo nome do clipe, do arquivo ou do reel, sem “_proxy” e sem o “_001” do R3D. Com mais de um candidato, vale o que cobre o timecode do proxy e depois o formato de câmera.
- **Timecode:** se o bruto começa em outro TC, a origem é ajustada. O TC é lido de MXF/MOV/MP4 e, no ARRIRAW, do número do quadro.
- **Resolução:** com a resolução do bruto lida (MXF/MOV/ARRIRAW), a escala é convertida e o enquadramento fica igual. Proporção diferente do proxy vira aviso.
- **R3D e BRAW:** o programa não abre esses arquivos, então ficam com o TC e a resolução do proxy, que é o normal em dailies feitos do próprio bruto. Como o Zoom é relativo à imagem encaixada, o enquadramento se mantém quando a proporção é a mesma.
- **Áudio:** continua no arquivo do XML quando ele existe, porque o RAW não tem o som do offline. Quando o arquivo do XML sumiu e o achado não é RAW (mídia coletada ou movida), o áudio vai junto.
- **Relatório:** a seção “Brutas” lista o que foi trocado, o que não foi achado e os TCs ajustados.
- **Conferência com o export:** quando o bruto é RAW, ela usa o proxy, porque o ffmpeg não decodifica RAW.

Conferido no Resolve 21.1:
- **R3D:** os 119 clipes comparáveis ficaram no mesmo quadro de origem que o XML do próprio Resolve.
- **ARRIRAW (3424×2202):** os 166 clipes entram online, no quadro certo da sequência e com o Zoom igual.

### Resolução de saída (offline com máscara → janela final)

Em **Resolução de saída**, escolha um preset ou digite a resolução: UHD, DCI 4K Full, Flat ou Scope, os equivalentes 2K, UHD 2.39/1.85 ou Personalizada.

- A área dentro da máscara do offline (a "janela") passa a ocupar o quadro inteiro.
- Escala, posição, âncora e keyframes de cada clipe são recalculados para manter exatamente o mesmo enquadramento.
- **Janela no offline**: vazio usa a proporção da saída, centralizada (o caso de uma máscara 2.39 ou 1.85 comum). Se a máscara for diferente, digite o tamanho dela em pixels do offline, por exemplo `1920x804`.
- **Remover camadas de máscara/letterbox**: tira da timeline os clipes com nome tipo letterbox, mask, máscara, matte, janela ou blanking, e também a máscara do Avid. O relatório lista o que foi tirado.

Exemplo: um offline 1920×1080 com máscara 2.39 vai para DCI Scope 4096×1716. Conferido no Resolve, a imagem bate com a janela do offline (diferença de 0,01% da largura).

## O que o Resolve erra sozinho e o conformador corrige

Tudo abaixo foi conferido no Resolve 21.1, quadro a quadro, com mídia de teste que tem o número do quadro gravado na imagem.

| Problema na importação direta | Correção |
|---|---|
| Mídia com resolução diferente da timeline (UHD numa timeline HD): o Premiere grava a escala relativa ao pixel nativo, e o Resolve aplica essa escala por cima do Input Scaling. Um clipe a 50% vira imagem pela metade. | O Zoom é recalculado para o modo de Input Scaling escolhido. |
| Transições do Premiere sem nome FCP7 (Dip to Black, Film Dissolve, Morph Cut…) viram uma transição vazia "Final Cut Pro 7". | Cada uma é traduzida para a equivalente do Resolve, e o relatório avisa quando é aproximada. |
| O Resolve não importa Push, Slide nem Zoom por XML, com nenhum nome FCP7. | No XML vão como Cross Dissolve, e o relatório marca cada uma para trocar no Resolve. Morph Cut também: troque por Smooth Cut. |
| Rampas de velocidade de FCPXML entram com a origem errada (no teste, 23 quadros antes). | São reescritas como rampa FCP7, que o Resolve lê certo. |
| Mídia 25p/30p numa timeline 24p: o Resolve lê `in`/`out` na base de tempo da sequência (no teste, um 30p começou 8 quadros adiantado). | O in/out é escrito na base de tempo da timeline. |
| Posição horizontal de mídia com proporção diferente da timeline (3:2 ou 4:3 em HD, 16:9 em Scope): o Pan do Resolve não é em pixels da timeline, e sim proporcional à imagem (0,745 px por unidade com 16:9 em Scope). | O Pan é escrito já convertido. |
| Clipe colado numa transição (Premiere grava start/end = −1): o in/out vale até a borda da transição, não até o corte. Lido no corte, a origem saía adiantada (28 quadros num caso real) e o clipe de antes ganhava uma velocidade falsa de 148%. | O in/out é medido a partir da borda da transição, e a duração de origem sai da duração na timeline. |
| Posição de mídia com resolução diferente da sequência (HD numa sequência UHD): o Premiere grava o Center relativo ao tamanho da mídia, não da sequência. Lido pela sequência, a posição saía em dobro (achado pela conferência com o export). | A posição e a âncora são convertidas pelo tamanho da mídia. |
| Vídeo de iPhone (29,97 com taxa variável): o Premiere grava a taxa como "29", e a origem e a velocidade saíam deslocadas. | A taxa é lida como 29,97, que é como o Resolve lê o arquivo. |
| Vídeo de iPhone (taxa variável, ou 30 fps que o Premiere grava como 29,97): o Premiere acha o quadro de origem pelo tempo e o Resolve pelo número do quadro. Num caso real, 10 clipes ficavam 1–2 quadros fora (imagem dupla na sobreposição a 50%). | O programa lê o tempo de cada quadro do arquivo e desloca a origem para o quadro que o Premiere mostra, sem mudar a velocidade. Conferido contra o export: todos os clipes batem. Precisa da mídia acessível; `--sem-correcao-iphone` desliga. |
| Reverso começava 1 quadro antes e o congelado "andava" (−2%). | O gráfico de velocidade é escrito num formato que o Resolve lê exato. |
| Caminho com “#” (pasta “A#001”, comum em cartões de câmera): o Premiere não escapa o “#” no XML e o caminho era cortado ali. | O caminho é lido inteiro. |
| Clipe do Premiere com velocidade constante: o XML traz duas origens, o `graphdict` (arredondado no domínio da velocidade) e o `pproTicksIn` (exato). Lido pelo graphdict, a origem saía 1 a 3 quadros adiantada (200% +1, 300% +2, 350% +3). | A origem vem dos ticks. Conferido contra o projeto (.prproj) de onde o XML saiu. |
| Clipe do Premiere em reverso: os ticks vêm contados a partir do fim da mídia. | A origem começa em duração − 1 − ticks e desce. Conferido contra o export do Premiere. |
| Sequência aninhada usada em mais de um lugar: o XML repete a mesma sequência, e o reenquadramento e as correções do Premiere eram aplicados uma vez por uso (escala × 4 em vez de × 2 ao ir para UHD). | Cada sequência aninhada é ajustada uma vez só. |
| Mídia coletada pelo Project Manager do Premiere (“Collect Files”/“Consolidate”): cópias aparadas com nomes `nome.mov.mov`, `nome.mov_001.mov`…, cada uma com o seu timecode. Nem o XML nem o .drt acham. | Com a Pasta das brutas apontada para a pasta coletada, cada clipe vai para a cópia que cobre o seu trecho pelo timecode, e a origem é recalculada (num caso real, 178 clipes online no Resolve). |
| HDV 24p (.m2t, pulldown 2:3 em 60i): o Resolve lê a 29,97, conta 2 quadros a mais no início, mostra o TC como 00:00:00:00 e lê o pixel aspect como 1.778 (imagem achatada a 75%). | A origem vai +2 e o TC é ajustado. O XML não leva o Pixel Aspect Ratio: o **Abrir no Resolve** põe 1.33 nessas mídias sozinho; importando o XML à mão, ponha em Clip Attributes (o relatório lembra). Conferido contra o export: quadro exato, correlação 0,999–1,0. |
| Escala não uniforme do Premiere (Scale Width ≠ Height) vem como o efeito “Distort” (aspect) e era ignorada; HDV tratado como pixel quadrado e esticado à mão (133,33% × 100%) saía com zoom de 33%. | O aspect vira escala não uniforme; quando a proporção da escala é o pixel aspect da mídia, ela volta a 100% × 100%. |

Já chegam certos: velocidade constante, rampa, reverso, congelado, keyframes de escala e posição, posição, rotação, âncora, crop, opacidade e dissolves.

## Limites atuais

- **Títulos, gráficos e efeitos** (Essential Graphics, Lumetri, plugins) não passam. Cada um vira um marcador na timeline e uma linha no relatório.
- **Avid**:
  - O FrameFlex/Reformat e o Resize/PIP/3D Warp são convertidos por aproximação, porque as unidades do Avid não são documentadas. Esses clipes aparecem em "Itens para conferir".
  - A máscara (blanking) e as legendas SubCap entram como aviso: use Output Blanking no Resolve e exporte as legendas à parte.
  - Mídia gerenciada (MXF): o relink pelos originais de câmera é feito pelo nome de fita/clipe e pelo timecode.
- **Final Cut**: multicam usa o ângulo ativo (de imagem e de som), e compound clips vão como sequência aninhada.
- **Velocidade em sequência aninhada ou compound clip** não passa no XML: o clipe vai a 100% com aviso, para refazer no Resolve.
- **Vídeo de iPhone**: a origem é corrigida com um deslocamento por clipe. Num clipe muito longo de taxa variável, o meio e a ponta podem diferir 1 quadro entre si; a conferência com o export aponta se sobrar algum.
- **Posição do Premiere com mídia de outra resolução**: a conversão pelo tamanho da mídia foi medida num clipe encaixado (Scale to Frame Size). Clipe em pixel nativo com posição ainda não foi conferido; a conferência com o export mostra se bate.
- **Rampas suaves (bezier)** são amostradas quadro a quadro. A curva fica igual, mas o Resolve mostra muitos pontos. Tirar pontos não vale: o Resolve escolhe o quadro da mídia por centésimos de quadro, e uma curva com menos pontos (a menos de 1/20 de quadro da original) já mostrou outro quadro num caso de teste.

Para calibrar o que ainda é aproximado, o mais útil é exportar uma sequência curta de teste em cada programa e comparar com o original:
- **Premiere:** uma rampa com bezier, um "Scale to Frame Size", um flip, um Dip to White e um Morph Cut.
- **Avid:** um FrameFlex, um Resize e um 3D Warp com posição e crop, e um Timewarp.

## Pelo Terminal

O app aceita estes argumentos (automação):

```
open -a "XML Conformer" --args --lang pt|en --add <arquivos…> --convert
```

O motor de conversão também roda sozinho a partir do código-fonte:

```
python3 xml_conformer.py --cli timeline.xml ["FCP Translation Results ….txt"] [export.mp4] [--brutas pasta] [--ocr] [--edl] [--pontos 3] [--todos-quadros] [--reenquadrar] [--sequencia nome] [--fps-saida 24 --fps-modo quadro|duracao] [-o pasta] [--escala-premiere auto|native|fit]
        [--resolucao "DCI 4K Scope 4096×1716" | --resolucao 3840x2160] [--janela 1920x804] [--manter-mascaras]
```

## Onde ficam os arquivos

O que o app guarda fica em **Documentos/XML Conformer**, fácil de achar, mudar ou apagar:

- **Presets:** as suas predefinições, um arquivo .json cada. Dá para copiar para outro Mac ou apagar no Finder (o app lê a pasta ao abrir).

Os programas baixados (o FFmpeg) ficam em `~/Library/Application Support/Onda Apps/Componentes`, porque servem a todos os Onda Apps. Em **Ajustes › Arquivos** você mostra ou apaga essas pastas.

Se você já tinha predefinições numa versão anterior, o app as traz para a pasta nova sozinho. Na primeira vez que ele usa Documentos, o macOS pode pedir permissão: clique em **Permitir**.

## Requisitos

- Mac com chip Apple e macOS 14 (Sonoma) ou mais novo.
- **Na primeira abertura**, o app baixa o FFmpeg (uma vez só, cerca de 27 MB; precisa de internet).
  Ele fica numa pasta comum aos Onda Apps, então os outros apps já o encontram.
- **Abrir no Resolve**: DaVinci Resolve aberto, com **Preferences > System > General > External
  scripting using: Local**.

## Licenças e privacidade

O app é software livre, sob a GNU Affero General Public License versão 3 ou (a seu critério) qualquer versão posterior: você pode usá-lo, estudá-lo, modificá-lo e redistribuí-lo nos termos dessa licença. O código-fonte de cada versão vai publicado junto dela, em https://github.com/guidelamuta/onda-apps-releases/releases (arquivo "…-source.zip"), e o texto da licença está em **Ajuda → Licenças**.

O app inclui software de terceiros, cada um com a sua licença; a lista e os textos completos estão em **Ajuda → Licenças**. O FFmpeg é baixado à parte, na primeira abertura, com a pasta de licenças; o código-fonte dele está publicado em https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes.

O app não coleta nem envia dados pessoais nem os seus arquivos. Ele só se conecta à internet para procurar atualizações e baixar componentes no GitHub.

## Termos de uso e marcas

O app é gratuito e fornecido como está, sem garantia de nenhum tipo, expressa ou implícita; o uso é por
conta e risco de quem usa. Os relatórios e conferências que ele gera são apoio técnico: não substituem o
QC da plataforma de destino nem a revisão de quem entrega, e a conferência final de cada entrega é de
responsabilidade de quem a faz. Use o app só com material que você tem o direito de usar.

Os nomes de empresas, produtos e formatos citados neste guia e no app pertencem aos seus donos e aparecem
só para dizer com o que o app trabalha. O app é um projeto independente, sem afiliação, certificação ou
endosso desses donos.

## Apoie

Gostou do app? Você pode apoiar o desenvolvimento com um café: https://buymeacoffee.com/guidelamuta (também em **Ajuda → Apoiar com um café**). É opcional: o app é e continua gratuito.
