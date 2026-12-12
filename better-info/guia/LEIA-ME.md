# BetterInfo

**A ficha técnica de qualquer arquivo de mídia, do jeito de quem finaliza.**

*macOS 13 ou mais novo · Mac com Apple Silicon*

O BetterInfo lê vídeos, áudios, legendas e pacotes (DCP e IMF) com a MediaInfoLib e mostra o que importa
na finalização em palavras simples: codec e perfil (ProRes 422 HQ, H.265 Main 10…), resolução, frame rate
exato (23,976 = 24000/1001), varredura, amostragem, cor (Rec.709, Rec.2020 PQ…), HDR, timecode e rolo,
o mapa de áudio canal por canal e as legendas. Embaixo de tudo continua o MediaInfo completo, campo por
campo, e o texto clássico para copiar.

Ele também lê vários arquivos de uma vez numa tabela, compara arquivos lado a lado, confere contra uma
especificação de entrega, mede o loudness (EBU R128) e salva a ficha em PDF, HTML, CSV, JSON ou texto.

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
atrás de arquivos de mídia; uma pasta de DCP ou de IMF é lida pela CPL. A janela tem cinco páginas na
barra lateral (⌘1 a ⌘5), na ordem do trabalho:

1. **Arquivos:** a tabela, um arquivo por linha. Em **Colunas** você escolhe o que aparece (codec,
   resolução, fps, cor, timecode, áudio, loudness…). Dois cliques abrem a ficha; ⌘ e ⇧ escolhem vários.
2. **Ficha:** um arquivo em três vistas (⌥⌘1 a ⌥⌘3):
   - **Resumo:** quadros do arquivo, observações (frame rate variável, vídeo sem etiqueta de cor, áudio
     mais curto que o vídeo, áudio fora de 48 kHz…) e os cartões: Arquivo, Timecode, Vídeo, HDR, Mapa
     de áudio, cada faixa de áudio com os canais (L R C LFE Ls Rs), Legendas, Capítulos e Loudness.
   - **Árvore:** todos os campos do MediaInfo, com busca. **Completo** mostra todos os parâmetros.
     Botão direito num campo copia o valor ou cria uma regra de conferência com ele.
   - **Texto:** o texto clássico do MediaInfo (e o JSON), para copiar.
3. **Comparar:** dois ou mais arquivos lado a lado (os escolhidos na tabela, ou todos), com as diferenças
   em laranja. **Resumo** compara os cartões; **Todos os campos**, o MediaInfo inteiro. **Só as
   diferenças** esconde o que é igual.
4. **Conferir:** confere os arquivos contra uma especificação (veja abaixo).
5. **Relatório:** salva a ficha em PDF ou HTML e os dados em CSV, JSON ou texto.

**Salvar relatório…** (⌘↩), no canto de baixo, salva o PDF de qualquer página.

## Botão direito no Finder

Com o app em **Applications**, clique com o botão direito num vídeo (ou numa pasta) no Finder e escolha
**Ações Rápidas → Ver no BetterInfo** (em algumas versões do macOS fica em **Serviços**). Se não aparecer,
ligue em **Ajustes do Sistema → Teclado → Atalhos de Teclado → Serviços → Arquivos e Pastas**.

## Conferir

Uma especificação é uma lista de regras sobre os campos do MediaInfo: "Vídeo · Width igual a 1920",
"Áudio · SamplingRate igual a 48000", "Geral · Loudness_Integrated entre −24 e −22". Ligue **Conferir os
arquivos** e escolha uma predefinição:

- **★ ProRes 422 HQ 1080p 23,976**, **★ ProRes 4444**, **★ Web H.264 1080p**, **★ HDR10 UHD**,
  **★ XDCAM HD422 1080i 29,97**, **★ Som BWF 48 kHz / 24 bits**: o que o formato define.
- **★ Loudness EBU R128 (−23 LUFS)** e **★ Loudness ATSC A/85 (−24 LKFS)**: medem o loudness antes.

Mude, apague ou acrescente regras (ou crie pela Árvore) e clique em **Salvar…** para guardar a sua. Quando
as regras deixam de bater com a predefinição escolhida, ela aparece como **Customizada**. Cada regra é
**Erro** ou **Aviso** e confere **todas as faixas**, **a primeira** ou **alguma faixa** daquele tipo.

O resultado aparece na página Conferir, numa coluna da tabela, no alto do Resumo e no relatório.

## Loudness

**Medir loudness** (⌘L, ou o botão no cartão Loudness) mede integrado (LUFS), faixa de loudness (LRA) e
true peak (dBTP) de cada faixa de áudio, pela EBU R128 / ITU-R BS.1770. Quando o áudio vem em faixas mono
separadas (2 ou 6), o app mede também o programa junto, como estéreo ou 5.1 (L R C LFE Ls Rs); é essa
medida que a conferência usa.

## Pelo Terminal

O mesmo app funciona sem janela:

```
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --summary arquivo.mov
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --json arquivos…
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --csv pasta/*.mxf > tabela.csv
/Applications/BetterInfo.app/Contents/MacOS/BetterInfo --check "ProRes 422 HQ 1080p 23,976" arquivos…
```

Aceita arquivos e pastas: uma pasta de DCP ou IMF é lida pela CPL, como na janela; outras pastas são vasculhadas
atrás de arquivos de mídia. `--text` dá o texto do MediaInfo (`--complete` com todos os campos), `--lang en` sai em inglês. O
`--check` aceita o nome de uma predefinição ou um arquivo `.json` e sai com código 1 quando algum arquivo
tem erro, para usar em scripts.

## Onde ficam os arquivos

- **Predefinições de conferência:** `Documentos/BetterInfo/Presets`, uma por arquivo `.json` (dá para
  copiar, mandar para alguém e editar). **Abrir a pasta**, na página Conferir, abre ali.
- **FFmpeg** (loudness): na pasta comum dos Onda Apps, `~/Library/Application Support/Onda Apps/Componentes`.
  Os Ajustes mostram e apagam.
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
