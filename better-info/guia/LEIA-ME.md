# BetterInfo

**A ficha técnica de qualquer arquivo de mídia, do jeito de quem finaliza.**

*macOS 13 ou mais novo · Mac com Apple Silicon*

O BetterInfo lê vídeos, áudios, legendas e pacotes (DCP e IMF) com a MediaInfoLib e mostra o que importa
na finalização em palavras simples: codec e perfil (ProRes 422 HQ, H.265 Main 10…), resolução, frame rate
exato (23,976 = 24000/1001), varredura, amostragem, cor (Rec.709, Rec.2020 PQ…), HDR, timecode e rolo,
o mapa de áudio canal por canal e as legendas. Embaixo de tudo continua o MediaInfo completo, campo por
campo, e o texto clássico para copiar.

Ele também lê vários arquivos de uma vez numa tabela, trata uma sequência de imagens (DPX, EXR, TIFF…) como um
item só, compara arquivos lado a lado, mede o loudness (EBU R128), calcula checksum e salva a ficha em PDF, HTML, CSV, JSON ou texto.

---

## Instalar

1. Abra o `.dmg` e arraste o **BetterInfo** para a pasta **Applications**. Se já houver uma
   versão lá, escolha **Substituir**.
2. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
   No macOS 14 ou anterior, basta clicar com o botão direito no app → **Abrir** → **Abrir**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/BetterInfo.app"
   ```

Para medir loudness (e ver quadros de MXF e MKV), o app baixa o FFmpeg comum dos Onda Apps na primeira
vez que precisar (uma vez só, cerca de 27 MB). Para ler as fichas ele não precisa de nada.

## Atualizações

O BetterInfo procura versões novas sozinho, uma vez por dia, e avisa quando houver uma. Para
procurar na hora, use **BetterInfo → Verificar atualizações…**. A versão aparece ao lado do nome,
no alto da janela.

---

## Como usar

Arraste arquivos ou pastas para a janela, para o ícone no Dock, ou use **⌘O**. Pastas são vasculhadas
atrás de arquivos de mídia; uma pasta de DCP ou de IMF é lida pela CPL, com os
rolos juntados: a Ficha mostra a duração do programa e quantos rolos há, e avisa se eles não são iguais entre si
(a Árvore e o Texto mostram cada arquivo do pacote). A janela tem quatro páginas na
barra lateral (⌘1 a ⌘4), na ordem do trabalho:

1. **Arquivos:** a tabela, um arquivo por linha. Em **Colunas** você escolhe o que aparece (codec,
   resolução, fps, cor, timecode, áudio, loudness…). Dois cliques abrem a ficha; ⌘ e ⇧ escolhem vários.
   Clique no título de uma coluna para **ordenar** (outro clique inverte, o terceiro volta à ordem de
   entrada). O **filtro** mostra só os arquivos com todas as palavras, no nome ou na ficha: `prores 25 fps`,
   `1920x1080`, `rec.709`. Embaixo aparecem a duração e o tamanho somados.
2. **Ficha:** um arquivo em três vistas (⌥⌘1 a ⌥⌘3):
   - **Resumo:** quadros do arquivo, observações (frame rate variável, vídeo sem etiqueta de cor, áudio
     mais curto que o vídeo, áudio fora de 48 kHz…) e os cartões: Arquivo, Timecode, Vídeo, HDR, Mapa
     de áudio, cada faixa de áudio com os canais (L R C LFE Ls Rs), Legendas, Capítulos e Loudness.
     O menu **Campos** escolhe as linhas que aparecem nos cartões (o relatório segue a mesma escolha);
     botão direito numa linha → **Ocultar este campo**. **Voltar ao padrão** mostra tudo de novo.
     Clique num dos **quadros** para vê-lo grande, com o timecode; ← e → passam para os outros.
     **Copiar resumo curto** (⌥⌘C, também no botão direito da lista de Arquivos) copia o nome e uma linha
     como “ProRes 422 HQ · 1920×1080 · 23,976p · PCM 5.1 · 00:00:03,003 · TC 01:00:00:00”, pronta para
     colar num e-mail ou numa planilha; com vários arquivos escolhidos, uma linha para cada.
   - **Árvore:** todos os campos do MediaInfo, uma seção por faixa, que abre e fecha com um clique
     (**Abrir tudo** / **Fechar tudo**). A busca filtra e destaca. **Completo** mostra todos os
     parâmetros. Botão direito num campo copia o valor.
   - **Texto:** o texto clássico do MediaInfo, uma seção por faixa, para copiar inteiro, por seção ou
     como JSON.
3. **Comparar:** dois ou mais arquivos lado a lado (os escolhidos na tabela, ou todos), com as diferenças
   em laranja. **Resumo** compara os cartões; **Todos os campos**, o MediaInfo inteiro. **Só as
   diferenças** esconde o que é igual.
4. **Relatório:** salva a ficha em PDF ou HTML e os dados em CSV, JSON ou texto.

**Salvar relatório…** (⌘↩), no canto de baixo, salva o PDF de qualquer página.

## Sequências de imagens

Uma pasta com quadros numerados (DPX, EXR, TIFF, JPEG 2000, PNG ou JPEG) entra como **uma linha só**, com o nome
`cena_[0086400-0086423].dpx`: tamanho e duração da sequência inteira, e um aviso com os números que **faltam** no meio e
com os quadros vazios (0 bytes). Bastam 5 imagens numeradas (12 em PNG e JPEG, para não confundir com fotos). Uma imagem
aberta sozinha continua sendo uma imagem.

- **Frame rate:** se os arquivos informam, vale o deles. Se não, escolha na Ficha (ou no botão direito da lista, para
  várias de uma vez); a última escolha vale para as próximas. A duração conta só os quadros que existem.
- **Timecode:** aparece quando está gravado nos quadros DPX ou EXR. Os quadros que faltam contam no timecode dos quadros e do preto.
- **Separar as imagens**, na Ficha, põe cada imagem numa linha, para quando não são quadros de um filme.
- A Árvore e o Texto mostram o primeiro quadro.

## Botão direito no Finder

Com o app em **Applications**, clique com o botão direito num vídeo (ou numa pasta) no Finder e escolha
**Ações Rápidas → Ver no BetterInfo** (em algumas versões do macOS fica em **Serviços**). Se não aparecer,
ligue em **Ajustes do Sistema → Teclado → Atalhos de Teclado → Serviços → Arquivos e Pastas**.


## Loudness

**Medir loudness** (⌘L, ou o botão no cartão Loudness) mede integrado (LUFS), faixa de loudness (LRA) e
true peak (dBTP) de cada faixa de áudio, pela EBU R128 / ITU-R BS.1770. Quando o áudio vem em faixas mono
separadas (2 ou 6), o app mede também o programa junto, como estéreo ou 5.1 (L R C LFE Ls Rs).

## Preto e silêncio

**Procurar preto e silêncio** (⌘B, ou **Analisar** no cartão Preto e silêncio) passa o arquivo pelo FFmpeg e
mostra, em timecode do próprio arquivo:
- **Imagem entra** e **Imagem sai**: o primeiro e o último quadro com imagem (depois do preto da cabeça e
  antes do preto do rabo). Um quadro de sobra antes ou depois do preto conta como imagem;
- **Preto no meio**: quadros pretos dentro do programa, a partir de 1 quadro (⚠︎). Só conta como preto o quadro sem nada
  aceso: letreiro, logo, crédito, cena escura ou timecode gravado na imagem são imagem;
- **Silêncio**: trechos com todas as faixas abaixo de −60 dBFS por meio segundo ou mais;
- **Área útil**: o tamanho da imagem sem as barras pretas, como “1920 × 804 · 2,39:1”, e a largura de cada barra. Se o
  filme muda de formato no meio, mostra também o outro tamanho.

Se o arquivo acaba antes da duração que ele informa (cópia cortada ou arquivo danificado), aparece **Análise parcial**, com
o ponto até onde foi lido. O loudness avisa do mesmo jeito.

O resultado entra no relatório (PDF, HTML, JSON) e pode virar coluna da tabela e do CSV.

## Checksum

**Calcular checksum** (⇧⌘K, ou **Calcular** no cartão Checksum) lê o arquivo inteiro e dá o **MD5** e o **SHA-256**: duas
cópias idênticas têm os mesmos códigos. Em **Comparar**, o botão **Calcular checksum** diz se o conteúdo dos arquivos é
idêntico. Os códigos entram no relatório e podem ser colunas da tabela e do CSV. Numa sequência de imagens, valem para
todos os quadros juntos, em ordem. Em DCP e IMF, abra os arquivos MXF do pacote.

## Medições guardadas

O loudness e o preto e silêncio ficam guardados: ao abrir o mesmo arquivo de novo, o resultado já aparece, com
a data da medição. Mudar o arquivo de pasta não perde nada; se ele for salvo de novo ou renomeado, é preciso medir outra vez.
Para reler um arquivo que mudou e já está na lista, abra-o de novo.
O checksum também fica guardado, mas só para o arquivo naquele lugar: uma cópia em outra pasta ou disco é sempre lida.

## Pelo Terminal

O mesmo app funciona sem janela:

```
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --summary arquivo.mov
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --json arquivos…
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --csv pasta/*.mxf > tabela.csv
```

Aceita arquivos e pastas: uma pasta de DCP ou IMF é lida pela CPL, como na janela; outras pastas são vasculhadas
atrás de arquivos de mídia. `--text` dá o texto do MediaInfo (`--complete` com todos os campos), `--lang en` sai em inglês.

## Onde ficam os arquivos

- **FFmpeg** (loudness): na pasta comum dos Onda Apps, `~/Library/Application Support/Onda Apps/Componentes`.
  Os Ajustes mostram e apagam.
- **Medições:** em `Documentos/BetterInfo/Measurements`, um arquivo pequeno por mídia. Pode apagar quando quiser.
- Relatórios e exportações vão para onde você escolher (ou para a pasta de saída dos Ajustes).

## Requisitos

- macOS 13 ou mais novo, Mac com Apple Silicon.
- Internet só para as atualizações e para baixar o FFmpeg na primeira medição de loudness.

## Licenças e privacidade

O app é software livre, sob a GNU Affero General Public License versão 3 ou (a seu critério) qualquer versão
posterior: você pode usá-lo, estudá-lo, modificá-lo e redistribuí-lo nos termos dessa licença. O
código-fonte de cada versão vai publicado junto dela, em
https://github.com/guidelamuta/onda-apps-releases/releases (arquivo "…-source.zip"), e o texto da licença
está em **Ajuda → Licenças**.

A leitura é feita pela MediaInfoLib (MediaArea.net SARL, licença BSD 2-Clause) e pela ZenLib (licença zlib),
compiladas dentro do app. O BetterInfo não coleta nem envia dados: os arquivos são lidos só no seu Mac. Ele
só acessa a internet para procurar atualizações e baixar o FFmpeg (no GitHub). As licenças dos componentes
estão em **Ajuda → Licenças**.

## Termos de uso e marcas

O app é gratuito e fornecido como está, sem garantia de nenhum tipo, expressa ou implícita; o uso é por
conta e risco de quem usa. Use o app só com material que você tem o direito de usar.

MediaInfo é marca da MediaArea.net SARL. O BetterInfo é um programa independente que usa a MediaInfoLib;
não é feito, endossado nem mantido pela MediaArea. ProRes é marca da Apple; Dolby, da Dolby Laboratories.

## Apoie

Gostou do app? Você pode apoiar o desenvolvimento com um café: https://buymeacoffee.com/guidelamuta (também em **Ajuda → Apoiar com um café**). É opcional: o app é e continua gratuito.
