# DCP Tools

**Prepara a acessibilidade do DCP: a janela de Libras no canal 15 (ISDCF Doc 13) e legendas .srt/.vtt em XML SMPTE.**

*macOS 13 (Ventura) ou mais novo · Mac com chip Apple*

Duas tarefas chatas de acessibilidade em DCP, sem decorar parâmetro de linha de comando. Na barra
lateral da janela ficam as ferramentas:

- **Libras** — pega o vídeo da janela de Libras e devolve o WAV que entra no canal 15 do som, do
  jeito que a norma ISDCF pede.
- **Legendas** — pega uma legenda `.srt` ou `.vtt`, arruma os tempos e as quebras de linha, e gera
  o XML de legenda do DCP.
- **Conferir** — assiste, quadro a quadro, a um WAV de Libras (canal 15) ou a um vídeo VP9 já
  convertido.

O FFmpeg é baixado sozinho na primeira abertura. A interface é em português e inglês (**DCP Tools → Ajustes…** (⌘,)
→ Idioma / Language), e vale também para os relatórios `.txt` gerados.

---

## Instalar

1. Abra o `.dmg` e arraste o **DCP Tools** para a pasta **Applications**. Se já houver uma
   versão lá, escolha **Substituir**.
2. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
   No macOS 14 ou anterior, basta clicar com o botão direito no app → **Abrir** → **Abrir**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/DCP Tools.app"
   ```

A primeira abertura depois de instalar demora alguns segundos (o macOS examina o motor uma vez; o
pé da barra lateral mostra "Preparando o motor…").

## Atualizações

O app procura uma versão nova uma vez por dia. Quando encontra, mostra o que mudou e pergunta se
pode instalar; ele se atualiza e abre de novo sozinho. Para procurar na hora: menu
**DCP Tools → Verificar atualizações…**. Para ligar ou desligar a procura automática:
**DCP Tools → Ajustes…** (⌘,).

---

## Como usar

1. Escolha a ferramenta na barra lateral: **Libras** (⌘1) ou **Legendas** (⌘2).
2. Ponha os arquivos na lista: arraste do Finder para qualquer ponto da janela (vídeo vai para
   Libras, `.srt`/`.vtt` para Legendas, sozinho), use **Adicionar…** (⌘O) ou **Recentes**, ou
   solte no ícone do Dock.
3. Clique em **Converter** (⌘↩). Os arquivos são convertidos um depois do outro, com as mesmas
   opções, e cada linha mostra o estado (na fila, convertendo 40 %, ✓ pronto, ✕ erro). Um arquivo
   com problema não para os outros.

As saídas vão para a pasta de **Salvar em** (vazio = a pasta padrão dos Ajustes, ou ao lado de cada
arquivo) com nome automático; **dois cliques numa linha** deixam escolher outro nome só para ela.

Cada campo tem um **ⓘ** do lado que explica para que serve, e as opções avançadas ficam
recolhidas. Durante a conversão, **Converter** vira **Cancelar** (⌘.); o rodapé mostra quanto
falta e o ícone do Dock mostra a porcentagem.

**Atalhos:** ⌘1 Libras · ⌘2 Legendas · ⌘O Adicionar · ⌘↩ Converter · ⌘. Cancelar · ⌘, Ajustes ·
⌥⌘L registro completo.

## Predefinições

No cabeçalho, **Predefinição → Salvar…** guarda todos os ajustes da página (ex.: "Closed caption do
cliente X") para reaplicar depois. Se um ajuste deixar de bater com as predefinições, a lista mostra
**Customizada**, e **Voltar para a predefinição** desfaz.

As marcadas com **★** vêm com o app, seguem as normas atuais e não podem ser apagadas. Elas ajustam
só o que a norma define — **idioma, quadros por segundo, título e aparência continuam como estão**.

| Predefinição | O que fica |
|---|---|
| ★ Padrão DCP — Legenda (SMPTE Bv2.1) | SMPTE ST 428-7:2014 · legenda comum · 2 linhas × 42 caracteres |
| ★ Padrão DCP — Open Caption (SMPTE Bv2.1) | idem, como Open Caption (`-OCAP`) |
| ★ Padrão DCP — Closed Caption (SMPTE Bv2.1) | Closed Caption (`-CCAP`) · 3 linhas × 32 caracteres · nunca gravada no vídeo |
| ★ Padrão ISDCF Doc 13 (Libras) | blocos de 2 s · VP9 576 kbps · 24 fps · 480×640 · guia de metadados |

Nas três de legenda: duração mínima de 15 quadros, folga de 2 quadros, nenhuma legenda antes de
4 s, nada de duas legendas na tela ao mesmo tempo e até 20 caracteres por segundo — as regras do
perfil **SMPTE RDD 52:2020 (Bv2.1)**, as mesmas que o verificador do DCP-o-matic confere.

## Libras

Recodifica o vídeo em VP9 no tamanho 480×640 a 24 fps, corta em pedaços de 2 segundos e embute
tudo dentro de um WAV de 48 kHz / 24 bits / mono. Esse WAV vai no **canal 15** de um Main Sound de
16 canais. Do lado do WAV sai também um `.txt` com os trechos prontos para colar na CPL, o rótulo
MCA do canal e a dica de como configurar a KDM. Vídeo com canal alfa (ex.: ProRes 4444) pode
entrar direto: a parte transparente vira preto.

**Fundo verde (chroma key).** Ligue *Recortar fundo verde (chroma key) e centralizar o intérprete*
quando o vídeo foi gravado em fundo verde ou azul — por exemplo um 1920×1080 com o intérprete num
canto. O app lê a cor do fundo nas bordas, recorta o fundo (fica preto), descobre a área por onde
o intérprete se move no vídeo inteiro e recorta em volta dela, centralizada na janela 480×640. O
enquadramento é fixo — não fica seguindo o intérprete.

- **Sensibilidade do recorte** (1 a 50, padrão 15): suba se sobrar verde nas bordas; desça se
  roupa, cabelo ou mãos começarem a sumir.
- **Cor do fundo**: `auto` (padrão) ou a cor em hexadecimal, como `00B140`.

A **Prévia do enquadramento** mostra o vídeo já encaixado na janela 480×640 — antes de converter
(**Gerar do vídeo**) ou a partir do WAV pronto (**Do resultado**, que roda sozinho ao terminar).
Confira sempre antes de converter. Embaixo do vídeo fica a barra do player: tocar/pausar (ou clique
no vídeo), um quadro para trás/frente, voltar ao início, a trilha para arrastar até o ponto e o
tempo em minutos:segundos:quadros (24 fps).

Velocidade: num Mac com chip M3 Ultra, ~35–45× o tempo real em 1080p (um longa de 2 h em uns 3
minutos). Base: ISDCF Document 13, *Sign Language Video Encoding for Digital Cinema*.

### Fechar no DCP-o-matic

1. Aba **DCP** → **Channels = 16**.
2. Aba **DCP** → **Sign language video language** = o código da língua (ex.: `bzs`).
3. **Add file(s)…** → adicione o WAV como som.
4. Aba **Audio** → ligue o **canal 1** do arquivo à coluna **Sign** (canal 15). Não ligue mais
   nada nessa coluna.
5. **Gain = 0 dB**, sem fade in / fade out (desmarque *Use same fades as video*), sem
   processadores de áudio.
6. Projeto a **48 kHz** (padrão) — não ative 96 kHz.

Assim os samples passam intactos e o vídeo VP9 embutido não é alterado. O passo a passo também vai
no `.txt` gerado ao lado do WAV.

## Legendas

Você aponta o `.srt` (ou `.vtt`), escolhe o formato de saída e o app:

- encaixa os tempos na grade de quadros do filme;
- garante uma duração mínima e uma folga mínima entre legendas;
- nunca deixa duas legendas na tela ao mesmo tempo;
- garante que nenhuma legenda comece antes de 4 s (só as do começo são movidas);
- **garante** os limites de linha: se uma fala não cabe, ela vira duas legendas seguidas, com o
  tempo repartido, mantendo itálico, negrito e cor;
- avisa (ou estica o tempo) quando a legenda está rápida demais para ler.

No fim sai o XML e um relatório em texto listando **tudo** o que foi mexido e o que vale revisar.

- **Formato de saída:** *SMPTE ST 428-7:2014* para DCPs de hoje; *2010* ou *Interop* só se o
  laboratório pedir.
- **Tipo de legenda:** legenda comum, *Open Caption* (na tela para todo mundo) ou *Closed
  Caption* (só no aparelho da poltrona; até 3 linhas de 32 caracteres). Isso muda o sufixo no nome
  do arquivo (`-OCAP`, `-OPNCAP` ou `-CCAP`) e o marcador da faixa no CPL.

O XML já sai alinhado com o que o **DCP-o-matic verifica** (SMPTE Bv2.1).

No **Closed Caption**, cada linha sai num trecho de texto só: linha toda em itálico continua em
itálico, mas formatação em parte da linha (uma palavra em itálico, por exemplo) é retirada. É de
propósito: o verificador do DCP-o-matic tem um erro de contagem que, com dois trechos na mesma linha,
acusa "mais de 32 caracteres numa linha de closed caption" sem existir. Na legenda aberta a
formatação fica, e o relatório avisa quando esse alarme falso pode aparecer.

### Closed caption de longa-metragem: divisão em rolos

A norma limita o XML do closed caption a **256 KB por rolo**. Quando a conversão passa disso, o app
pergunta se quer **dividir em rolos** (recomendado). Os arquivos de rolo vão para uma subpasta;
adicione **todos de uma vez, na ordem** no DCP-o-matic — cada legenda cai no TC original, e as
emendas são os pontos de corte dos rolos (**DCP → Reels… → Reel mode: Custom**, com os TCs que
saem na tela e no relatório). Os cortes caem sempre num intervalo sem legenda e num segundo par.

### Fechar no DCP-o-matic

1. **Add file(s)…** → escolha o `.xml`.
2. Aba **Timed text** → marque **Use as** e escolha **open subtitles** (legenda comum e Open
   Caption) ou **closed captions** (Closed Caption; aí crie/escolha um *Track* com o idioma).
3. Em **Fonts…** aponte o arquivo de fonte; em **Appearance…** ajuste cor/contorno, se quiser.
4. Defina o **Language** da faixa.

O DCP-o-matic relê a legenda e gera o MXF na hora de fechar o DCP, então o resultado sai conforme.

## Conferir

Para assistir a um arquivo **já convertido**: arraste para a aba **Conferir** (ou **Abrir…**) o WAV
de Libras do canal 15 ou um vídeo VP9 (`.mkv`/`.webm`). O app monta uma cópia em H.264 só para
assistir (o player do macOS não toca VP9) — o arquivo original não muda. A mesma barra do player
da prévia permite achar o ponto exato, quadro a quadro. Um WAV aberto pelo Finder ou solto no
ícone do Dock vai direto para esta aba.

---

## Pelo Terminal

As duas ferramentas também rodam a partir do código-fonte, sem janela:

```
python3 slvs.py   encode  janela.mp4  -o janela_ch15.wav  -l bzs
python3 slvs.py   encode  verde.mp4   -o janela_ch15.wav  -l bzs --chroma
python3 dcpsub.py convert legenda.srt -o legenda.xml --standard smpte2014 --rate 24 --type ccap --lang pt-BR
```

## Onde ficam os arquivos

O que o app guarda fica em **Documentos/DCP Tools**, fácil de achar, mudar ou apagar:

- **Presets/Libras** e **Presets/Legendas:** as suas predefinições, um arquivo .json cada. Dá para copiar para outro Mac ou apagar no Finder; o app relê a pasta quando volta para a frente.

Os programas baixados (o FFmpeg) ficam em `~/Library/Application Support/Onda Apps/Componentes`, porque servem a todos os Onda Apps. Em **Ajustes › Arquivos** você mostra ou apaga essas pastas.

Se você já tinha predefinições numa versão anterior, o app as traz para a pasta nova sozinho. Na primeira vez que ele usa Documentos, o macOS pode pedir permissão: clique em **Permitir**.

## Requisitos

- Mac com chip Apple e macOS 13 (Ventura) ou mais novo.
- **Na primeira abertura**, o app baixa o FFmpeg (uma vez só, cerca de 27 MB; precisa de internet).
  Ele fica numa pasta comum aos Onda Apps, então os outros apps já o encontram.

Referências: ISDCF Document 13 · ISDCF, open e closed captions · esquema SMPTE ST 428-7 (2014).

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
