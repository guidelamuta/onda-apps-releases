# DVD Digitizer

**Digitaliza e arquiva DVDs: MP4 para assistir ou master em ProRes/FFV1, com NTSC/PAL e 3:2 detectados sozinho.**

*macOS 14 (Sonoma) ou mais novo · Mac com chip Apple · motores opcionais: macOS 15*

Para DVDs caseiros ou não criptografados. Ele gera MP4 para assistir no dia a dia, ou um master
remasterizado (ProRes ou FFV1) com o stream original do disco, checksums e um registro de tudo o
que foi feito. Ele detecta sozinho NTSC ou PAL e o tipo real de imagem (filme com 3:2, vídeo
entrelaçado, progressivo ou misto) e escolhe o tratamento certo para cada um.

---

## Instalar

1. Abra o `.dmg` e arraste o **DVD Digitizer** para a pasta **Applications**. Se já houver uma
   versão lá, escolha **Substituir**.
2. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
   No macOS 14 ou anterior, basta clicar com o botão direito no app → **Abrir** → **Abrir**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/DVD Digitizer.app"
   ```

## Atualizações

O app procura uma versão nova uma vez por dia. Quando encontra, mostra o que mudou e pergunta se
pode instalar; ele se atualiza e abre de novo sozinho. Para procurar na hora: menu
**DVD Digitizer → Verificar atualizações…**. Para ligar ou desligar a procura automática:
**DVD Digitizer → Ajustes…** (⌘,).

---

## Como usar

1. Ponha o DVD no drive: ele aparece sozinho na barra lateral, uma página por disco. Também dá para
   arrastar uma pasta VIDEO_TS para a janela ou para o ícone do Dock, ou usar
   **Arquivo → Abrir pasta VIDEO_TS** (⌘O). Na primeira vez, o macOS pergunta se o app pode
   acessar o DVD. A bandeja do drive abre e fecha pelos botões **Abrir** e **Fechar** no rodapé da
   barra lateral (ou ⌘E e ⇧⌘E): com disco dentro, Abrir ejeta o disco. Imagens de disco **.iso**
   (e .img, .cdr, .udf) também abrem (⌘O, arrastando ou com Abrir com): o app monta a imagem só para leitura, sem
   aparecer no Finder, e desmonta ao sair. Uma fila salva com um disco de imagem monta a imagem
   de novo quando o app abre.
2. Escolha o título à esquerda e clique em **Analisar** (⌘R). A análise diz que tipo de imagem é.
3. Escolha a **Predefinição** (por exemplo **Master de arquivo**, ⌥⌘1) e clique em **Converter** (⌘↩),
   ou em **Pôr na fila** (⌘K) para converter vários títulos e discos de uma vez.

Toda opção tem um **ⓘ** explicando para que serve, e as avançadas ficam recolhidas. Durante o
trabalho, o ícone do Dock mostra a porcentagem.

## Prévia: antes e depois

**Prévia** (⌘Y) converte 10 s com os ajustes atuais e abre uma janela com uma **cortina**: o disco à
esquerda, o resultado à direita. Arraste a cortina para comparar. Os botões ‹ › (ou as setas) andam
um quadro, e o espaço toca e pausa. O campo **Início** escolhe de onde a prévia parte (tempo do
título), e os botões ±10 s andam pelo filme; **Prévia aqui** converte a partir daí, e **Prévia de
novo** refaz os mesmos 10 s com os ajustes atuais.

### Trechos com linhas

Se sobrarem linhas num momento (olhos, cabelo, bordas em movimento), pare nesse quadro e clique em
**Marcar linhas aqui** (M). Todos os quadros em volta são refeitos pelo QTGMC e limpos, na próxima
prévia e na conversão. As marcas também podem ser digitadas em **Imagem → Trechos marcados**, com o
tempo em que você viu as linhas num arquivo já convertido. Elas ficam guardadas por disco e título.
Um arquivo já convertido não é remendado: a marca vale para a próxima conversão. Precisa do motor
QTGMC.

## Predefinições

No cabeçalho do título (e no menu **Ver**, ⌥⌘1 a ⌥⌘9), em três grupos. As que precisam de um motor
que não está instalado aparecem em cinza.

| Predefinição | Para quê |
|---|---|
| **Master de arquivo** | ProRes 422 HQ na resolução do DVD, áudio original, legendas, stream original e cópia MP4. |
| **Arquivo sem perdas (FFV1)** | O mesmo conjunto em FFV1 (MKV), sem perda nenhuma: o padrão das cinematecas. |
| **Master remasterizado 1080p** | Ampliação natural com IA em ProRes 422 HQ, áudio original, stream original e cópia MP4. |
| **MP4 na melhor qualidade** | H.264 alto, pixels quadrados, todos os áudios em AAC. |
| **Para edição (ProRes 422)** | Pixels quadrados e áudio PCM: corta em qualquer quadro no Premiere, Resolve ou Final Cut. |
| **Pequeno e rápido** | H.265 no chip de mídia do Mac, arquivo pequeno. |
| **1080p · Apple SR (natural)** | Super-resolução da Apple, detalhe da IA 50%, com grão de filme fino: a mais natural. |
| **1080p · Real-ESRGAN geral** | Detalhe da IA 45%, limpeza 20%, com grão de filme fino. |
| **1080p · detalhe máximo (x4plus)** | Detalhe da IA 35%; cerca de 1,5 quadro/s (horas por longa). |
| **1080p · clássico (Lanczos, sem IA)** | Ampliação clássica: nada inventado. |

Os valores das ampliações foram medidos em filme de DVD (rosto em close, folhagem e paisagem): é o
ponto em que o ganho de detalhe já se vê (cerca de 1,3 a 1,4 vez uma ampliação Lanczos) sem perder a
fidelidade ao disco, com o grão perto do original e sem tremulação a mais. Com 100%, todos os modelos
deixavam a pele com cara de cera e a textura com cara de plástico.

## O que ele detecta

A análise (título inteiro, ou 24 trechos de 10 s no modo rápido) mede em cada quadro:

1. **Cadência 3:2**: um campo repetido a cada 5 indica pulldown, ou seja, filme 24p dentro de
   vídeo 29,97i.
2. **Intra × inter**: se os dois campos do quadro são do mesmo instante, a imagem é progressiva,
   mesmo que pareça "penteada".
3. **Campos deslocados**: o caso PAL 2:2 gravado um campo fora.
4. **Quadro inteiro repetido**: animação a 15 fps, slideshow.
5. **Ordem de campos** (TFF/BFF).

| Conteúdo | Saída |
|---|---|
| Filme com pulldown 3:2 (NTSC) | Inverse telecine → 23,976p |
| Filme progressivo com pulldown só marcado (NTSC) | Quadros originais → 23,976p |
| Vídeo entrelaçado NTSC / PAL | Desentrelaçado em double rate → 59,94p / 50p |
| Progressivo | Sem processamento (29,97 / 25) |
| Progressivo com campos deslocados (PAL) | Campos casados → 25p |
| Misto (filme, vídeo e progressivo) | Híbrido: cada trecho do seu jeito → 59,94p / 50p |

O modo pode ser trocado à mão no cartão **Imagem**.

**Análise inteira ou rápida.** *Título inteiro* mede todos os quadros e mostra uma linha do tempo
com os trechos de filme, vídeo e progressivo (passe o mouse para ver cada ponto); leva mais ou
menos 2 min a cada 20 min de vídeo, a velocidade do drive. *Rápida (24 × 10 s)* leva ~25 s. Só a
análise inteira permite o modo híbrido.

## Nome dos arquivos

Por padrão, o nome diz o que tem dentro, no estilo dos nomes de DCP: campos separados por `_`, em
maiúsculas, sem espaços nem acentos, com a data no fim. Exemplo:

`OSalDaTerra_T01_NTSC-IVTC-2398p_VFM-QTGMC_1080-169-ASR50G_H264_PT20-EN20-AC3_SUB-PT-EN_20261127.mp4`

| Campo | O que diz |
|---|---|
| `OSalDaTerra` | Nome do disco. |
| `T01` | Título; `T01-C05-08` quando são só alguns capítulos. |
| `NTSC-IVTC-2398p` | Padrão do disco, o que foi feito (`IVTC` filme reconstruído, `DEINT` desentrelaçado, `HYBRID` trecho a trecho, `FM` só casamento de campos, `ASIS` sem processamento) e a cadência de saída. |
| `VFM-QTGMC` | Motor: `VFM-QTGMC`, `QTGMC`, `BWDIF` ou `FIELDMATCH`. |
| `1080-169-ASR50G` | Linhas e proporção (`480ANA` = 720 de largura com a marca anamórfica). Na ampliação: `ASR` super-resolução da Apple, `RESR` Real-ESRGAN geral, `X4P` x4plus, com o detalhe da IA em %, `D` a limpeza em % e `G` o grão do filme; ou `LANCZOS`. |
| `H264` | Codec de vídeo: `H264`, `H265`, `PRORESHQ`, `PRORES422` ou `FFV1`. |
| `PT20-EN20-AC3` | Áudios: idioma e canais (`51`, `20`), e o formato (`AC3`, `DTS`, `PCM`, `AAC`, `ALAC`). |
| `SUB-PT-EN` | Legendas extraídas (`BURN-PT` quando gravada na imagem). |
| `20261127` | Data da conversão. |

A cópia de acesso tem o próprio nome (com `H264`, pixels quadrados e `AAC`); os outros arquivos do
conjunto usam o nome do master. Em **Saída › Nome dos arquivos** dá para escolher **Simples (disco
e título)**, o formato antigo; logo abaixo aparece o nome que a conversão vai gerar.

## Arquivamento (master remasterizado)

A predefinição **Master de arquivo** gera um conjunto completo para guardar:

| Arquivo | O que é |
|---|---|
| `… .mov` | **Master em ProRes 422 HQ** (10-bit 4:2:2): imagem remasterizada, na resolução nativa do DVD, com a proporção marcada. Áudio original, legendas em texto e capítulos. |
| `… .mp4` | **Cópia de acesso** em H.264, feita na mesma passada do master. |
| `… .original.mpg` | **Stream original do DVD**, cópia bit a bit do título, para reprocessar no futuro. |
| `… .PT-51.ac3` … | **Áudios soltos** (as marcadas como "Separado" em Áudio e legendas): cada trilha num arquivo próprio. |
| `… .xx.srt` / `… .idx/.sub` | Legendas em texto (reconhecidas pelo macOS) e as originais em imagem (VobSub). |
| `… .record.json` | **Registro**: disco, título, capítulos, análise, o que foi feito, controle de qualidade e versões das ferramentas. |
| `… .sha256` | **Checksums** de todos os arquivos. Para conferir anos depois: `shasum -a 256 -c "arquivo.sha256"`. |

- **Codec**: *ProRes 422 HQ* (o padrão da pós-produção; ~33 GB para um longa de 1h30 a 23,976p),
  *ProRes 422* (cerca de 2/3 do tamanho) ou *FFV1 em MKV* (sem perda nenhuma, o formato das
  cinematecas).
- **Áudio**: *Original do disco* (o AC-3/DTS sem recompressão), *PCM 24-bit* ou *AAC*.
- A seção **Arquivo** mostra o tamanho estimado de cada arquivo e o espaço livre na pasta de saída.
- **Volume da cópia de acesso**: *Como no disco*, *TV (−23 LUFS)* ou *Web e celular (−16 LUFS)*. O
  app mede cada trilha inteira e aplica um ganho único, para o filme manter a dinâmica, com um
  limitador nos picos. O master continua com o som do disco.

## Imagem do disco (.iso)

**Arquivo → Salvar imagem do disco (.iso)…** copia o DVD do drive inteiro, setor por setor, com
menus, extras e o sistema de arquivos: a cópia de preservação mais fiel, que abre no próprio app,
no VLC ou em qualquer programa de DVD. Ao lado sai um `.sha256` para conferir depois
(`shasum -a 256 -c "disco.iso.sha256"`). Um disco riscado é lido com cuidado, como na conversão: o
que fica ilegível vira zeros e a lista desses setores sai num `… .unreadable.txt` ao lado. Se quase
nada puder ser lido (proteção contra cópia que o Mac não abre, ou um disco muito danificado),
ou se as tentativas nas partes danificadas passarem de 1 hora, a cópia para e nenhuma imagem é salva. Só aparece para um disco no drive; uma pasta VIDEO_TS ou uma
imagem já são arquivos.

## Faixas pretas

**Tirar as faixas pretas** (em Imagem) mede as faixas pretas em cima e embaixo (filme widescreen
gravado em 4:3) ou dos lados, e corta, sem deformar a imagem. A medição olha o título inteiro e
fica com a faixa mais estreita, para nunca cortar imagem. Cenas escuras e fusões não contam, e uma
parte escura de um lado só (um céu à noite) não é tratada como faixa. Sem faixas, a imagem fica
inteira. Com legenda gravada na imagem, ou com as legendas originais do disco dentro do MKV, as
faixas ficam (a legenda pode estar nelas). O registro diz o tamanho final. Num master de arquivo que deve guardar o quadro do disco,
deixe desligado.

## Ângulos de câmera

Discos com vários ângulos (shows, making-of) mostram cada ângulo como um título próprio:
**Título 3 · ângulo 1**, **Título 3 · ângulo 2**. Cada um converte só a própria imagem e o próprio som, e o nome do arquivo
ganha `-A2`. Na primeira análise ou conversão de um ângulo, o app lê o mapa das partes desse ângulo
no disco, o que leva alguns segundos a mais. Se um risco impedir essa leitura, a conversão para e
avisa, em vez de sair com um pedaço faltando.

## Áudio e legendas

- **Áudio**: cada trilha do DVD aparece numa linha, com o idioma lido do disco (por exemplo
  "Português · AC-3 5.1") e dois interruptores: **No arquivo** (vai dentro do vídeo) e **Separado** (sai
  também num arquivo próprio). Dá para escolher uma a uma: por exemplo, só o português no vídeo e
  o inglês só separado. Sem nenhuma ligada em "No arquivo", o vídeo sai sem som.
- **O que cada formato aceita dentro do vídeo** (conferido com o macOS): com o áudio *Original*,
  o MP4 (H.264/H.265) não leva DTS nem MPEG, e o MOV (ProRes) não leva DTS; nesses casos o interruptor
  **No arquivo** fica em cinza, com o motivo na dica, e a trilha ainda pode sair **Separada** (ou
  use AAC/PCM). O MKV (FFV1) leva tudo. As legendas vão dentro de qualquer formato.
- **Legendas** (as do DVD são imagens): cada trilha numa linha, com três interruptores:
  - **No arquivo**: vai dentro do vídeo como trilha de texto selecionável (lida pelo reconhecimento
    de texto do macOS); no MKV também vai a original em imagem.
  - **Separado**: sai ao lado do vídeo como `.srt` e as originais `.idx/.sub`.
  - **Na imagem**: desenhada na própria imagem, com as cores do disco. Só uma por vez: ligar outra
    desliga a anterior.
  Os tempos foram conferidos contra o disco, com diferença menor que 1 quadro.
- **Legenda oculta (CC)**: muitos DVDs NTSC americanos trazem a legenda para surdos escondida
  dentro da própria imagem (a "linha 21"). O app procura por ela ao abrir o disco e, quando acha,
  mostra uma linha **Legenda oculta (CC)** na tabela. Ela já é texto: vai **No arquivo** como trilha
  selecionável e **Separada** como `… .cc.srt`, sem reconhecimento de texto. Não pode ir na imagem.
  Fica desligada até você ligar. Em discos que guardam a legenda por grupo de quadros, o horário
  pode adiantar até meio segundo.
- **Legendas forçadas**: são as falas que aparecem mesmo com a legenda desligada (uma placa, uma
  fala em outra língua). Uma trilha que o disco marca inteira como forçada aparece como
  "Inglês · forçada" e sai marcada assim no MP4 e no MKV (no MOV, só pelo nome da trilha), e o
  `.srt` separado termina em `.forced.srt`. Com **Falas forçadas à parte** ligado, quando uma trilha
  normal mistura falas forçadas, elas também saem numa trilha só delas, marcada como forçada, e
  num `… .forced.srt`.
- **Revisar legendas** (no rodapé depois de converter, ou **Arquivo → Revisar legendas…**): mostra
  cada legenda reconhecida ao lado da imagem original do disco, para corrigir o texto. O interruptor
  **Só as prováveis leituras erradas** deixa só as suspeitas. **Salvar** (⌘S) grava o `.srt`; o texto
  reconhecido antes fica guardado em `… .ocr.txt`. Vale para o `.srt` separado: as trilhas de texto
  dentro do vídeo não mudam.
- **Separado**: a trilha sai num arquivo próprio ao lado do vídeo,
  alinhado com a imagem, no formato escolhido: *Original* em `.ac3`, `.dts` ou `.mp2` sem
  recompressão (LPCM vira `.wav` 24-bit), *PCM* em `.wav` 24-bit, *AAC* em `.m4a`. O nome termina
  com o idioma e os canais, por exemplo `… .PT-51.ac3` e `… .EN-20.ac3`. Entram nos checksums e no
  registro.

## Controle de qualidade

Depois de cada conversão, o app varre todos os quadros e conta **quadros penteados** e **quadros
duplicados com movimento em volta** (sinal de judder). A lista mostra os tempos de cada ocorrência,
e **Ver quadros marcados** abre esses quadros para conferir a olho. Texturas finas horizontais
(água, xadrez, texto) podem gerar alarme falso. O arquivo só é mantido se a imagem tiver a duração
esperada e a mesma duração do som.

Com o [BetterInfo](https://github.com/guidelamuta/onda-apps-releases) instalado, o rodapé mostra também
**Ver no BetterInfo**, que abre a ficha técnica completa do arquivo convertido.

## Motores de alta qualidade (opcionais)

Sem eles, o app usa o FFmpeg. Com eles, a imagem fica melhor:

- **QTGMC**: o desentrelaçador de referência, com compensação de movimento. O app usa o EEDI3 para
  reconstruir as linhas que faltam (diagonais limpas, sem "escadinha") e o *source match*, que mantém
  as linhas originais do disco na saída em vez de redesenhá-las (medido: 41 → 44 dB de fidelidade).
- **Linhas só na cor**: em filme codificado como entrelaçado, cada campo guarda a sua cor e aparecem
  listras finas de cor em áreas escuras e saturadas; o app as remove sem tocar no brilho.
- **Quadros resgatados pela cadência**: quando o casamento de campos sai penteado mas o padrão 3:2
  em volta indica outro casamento limpo, o app usa esse: o quadro mantém todo o detalhe em vez de
  ser reconstruído a partir de um campo só.
- **Sem resto de entrelaçamento (restauro)**: no filme, além de reconstruir com o QTGMC os quadros
  inteiros que saem penteados, o app monta em todo quadro uma máscara de "pente com movimento" e
  reconstrói só esses pixels, no mesmo instante: um olho piscando ou uma cabeça virando ficam limpos
  mesmo quando o resto do quadro casou perfeito, e o que está parado fica intacto. A escolha do quadro
  repetido da 3:2 é medida no quadro original, e o vinverse ainda passa onde sobrar pente fraco.
- **Real-ESRGAN**: ampliação por IA para 1080p, no GPU.
- **Super-resolução da Apple** (macOS 26 ou mais novo): ampliação temporal, que mantém o detalhe
  estável entre quadros. O modelo é baixado uma vez pelo próprio macOS, com o botão
  **Baixar modelo**.
- **Ampliação "Natural"**: a IA entra só como tempero sobre uma ampliação fiel, e só no brilho (a
  cor continua a da ampliação fiel, sem manchas de cor); o detalhe tem um limite suave, para não
  criar halos nas bordas. **Detalhe da IA** controla quanto entra, e **Manter o grão do filme** põe
  um grão de filme fino no tamanho novo, na mesma intensidade do grão do disco (em vez do grão do DVD
  ampliado, que vira bolhas borradas). O valor pode ser arrastado ou digitado no campo ao lado (o
  mesmo vale para a **Limpeza da IA**). Abaixo do controle aparece o valor medido para o upscaler
  escolhido, com **Usar** para voltar a ele.

Para baixar os motores: **DVD Digitizer → Ajustes… → Motores → Baixar motores…**. O app baixa tudo
sozinho, num pacote só (cerca de 325 MB, uma vez), sem Homebrew nem Terminal. Precisa do macOS 15
ou mais novo. Quem já tinha baixado os motores numa versão anterior do app baixa o pacote novo uma vez
(o antigo é apagado sozinho).

Os motores são programas livres (VapourSynth, plugins, FFmpeg, PyTorch e outros), cada um com a sua
licença; a lista está no `LEIA-ME.md` e na pasta `LICENCAS/` do próprio pacote. O código-fonte das
partes GPL/LGPL está publicado ao lado dele, na mesma página de downloads (`dvd-engines-3-sources.zip`).

## Fila

- **Pôr na fila** guarda o título, os capítulos e os ajustes; **Iniciar fila** (⇧⌘↩) processa
  tudo. Um item com erro não para os outros.
- A fila fica salva ao fechar o app. Itens de um disco que não está no drive aparecem como
  "Coloque o disco · NOME" e voltam sozinhos quando o disco é inserido.
- **Ao mesmo tempo (1, 2 ou 3)**: quantos itens são convertidos juntos. O disco é lido por um item
  de cada vez.
- A análise inteira grava uma cópia local do título; a conversão usa essa cópia, então o disco é
  lido uma vez só e dá para trocar de disco com a fila andando.
- **Limpar fila** tira todos os itens (também os que esperam um disco), depois de pedir
  confirmação; **Limpar concluídos** tira só os que já terminaram. Os arquivos convertidos não são
  apagados.
- **Exportar relatório…** salva um CSV com o que foi feito em cada arquivo.
- **Tempo restante**: cada item mostra quanto falta, e a fila mostra o total. A estimativa aprende
  com as conversões anteriores feitas com os mesmos ajustes; antes disso, aparece só durante o
  trabalho. Ao terminar, o Mac avisa com uma notificação.
- **Abrir a bandeja depois da leitura** (ligado de fábrica): quando a fila já leu tudo o que precisa
  de um disco, a bandeja abre para você pôr o próximo. A conversão continua da cópia no Mac.

## Discos riscados

Se um trecho não pode ser lido, o app tenta de novo, setor por setor. O que continua ilegível é
preenchido com vazio, para o resto do título sair inteiro. A conversão termina com aviso, e o
registro diz perto de que tempo fica cada trecho ilegível e o tamanho dele. Nesses pontos a última
imagem boa fica parada e o som pode falhar; depois deles, imagem e som seguem em sincronia. A lista
fica guardada com a cópia local: o aviso volta nas próximas conversões e, com o disco no drive, o app
tenta ler de novo só o que faltou.

## Velocidade

H.264/H.265 e ProRes usam o codificador de vídeo do próprio Mac, quase sem CPU, e a cópia de
acesso sai na mesma passada do master. Num Mac com chip M3 Ultra, o ProRes HQ por hardware passa de
390 quadros por segundo em SD.

## Pelo Terminal

```
"/Applications/DVD Digitizer.app/Contents/MacOS/DVD Digitizer" --info "/Volumes/MEU_DVD"
"/Applications/DVD Digitizer.app/Contents/MacOS/DVD Digitizer" --analyze "/Volumes/MEU_DVD" 1
"/Applications/DVD Digitizer.app/Contents/MacOS/DVD Digitizer" --convert "/Volumes/MEU_DVD" 1 ~/Movies 60
```

No `--convert`, o último número limita a conversão a esse tanto de segundos. No lugar do disco
pode ir uma imagem `.iso`. O ângulo 2 de um título é o número dele mais 1000 (título 3, ângulo 2 = `1003`).
`--save-image "/Volumes/MEU_DVD" ~/Movies/MEU_DVD.iso` salva a imagem 1:1 do disco.

## Onde ficam os arquivos

Tudo o que o app guarda fica em **Documentos/DVD Digitizer**, fácil de achar, mudar ou apagar:

- **Presets:** os seus, um arquivo .json por preset. Dá para copiar para outro Mac ou apagar no Finder.
- **Cache:** as cópias locais dos discos, para converter de novo sem ler o drive. O tamanho aparece na barra lateral, com o botão **Limpar**.
- **QC:** os quadros que o controle de qualidade separou para você conferir.

Os programas baixados (FFmpeg e os motores de alta qualidade) ficam em `~/Library/Application Support/Onda Apps/Componentes`, porque são grandes e servem a todos os Onda Apps. Em **Ajustes › Arquivos** você mostra ou apaga essas pastas.

Se você já tinha presets numa versão anterior, o app os traz para a pasta nova sozinho. Na primeira vez que ele usa Documentos, o macOS pode pedir permissão: clique em **Permitir**.

## Requisitos

- Mac com chip Apple e macOS 14 (Sonoma) ou mais novo.
- **Na primeira abertura**, o app baixa o FFmpeg (uma vez só, cerca de 27 MB; precisa de internet).
  Ele fica numa pasta comum aos Onda Apps, então os outros apps já o encontram.
- Motores opcionais: macOS 15 ou mais novo (o app baixa). Super-resolução da Apple: macOS 26 ou mais novo.
- Só DVDs sem criptografia.

## Licenças e privacidade

O app é software livre, sob a GNU Affero General Public License versão 3 ou (a seu critério) qualquer versão posterior: você pode usá-lo, estudá-lo, modificá-lo e redistribuí-lo nos termos dessa licença. O código-fonte de cada versão vai publicado junto dela, em https://github.com/guidelamuta/onda-apps-releases/releases (arquivo "…-source.zip"), e o texto da licença está em **Ajuda → Licenças**.

O app inclui software de terceiros, cada um com a sua licença; a lista e os textos completos estão em **Ajuda → Licenças**. O FFmpeg é baixado à parte, na primeira abertura, com a pasta de licenças; o código-fonte dele está publicado em https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes.

Os motores de alta qualidade também são baixados à parte, com as licenças e o código-fonte publicados no mesmo lugar. O app só lê DVDs sem criptografia e não quebra proteção contra cópia: use-o só com discos que você tem o direito de copiar.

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
