# QC Validator

**Confere entregas de cinema e TV, aponta erros e pontos de atenção e gera o relatório e o certificado de validação em PDF.**

*macOS 13 (Ventura) ou mais novo · Mac com chip Apple*

Você solta a pasta da entrega (master, versões, DCPs, som, legendas). O app reconhece cada arquivo,
escolhe o master e compara tudo com ele e entre si: duração, frame rate, timecode, cor, canais,
preto, congelamento, flash frame, níveis, loudness, true peak, fase, sync, ganho, legenda queimada e
arquivos de legenda. Ele não prende a entrega a um padrão rígido: aponta **erros** e **pontos de
atenção**, e você decide cada um (arrumar, informar ao cliente ou intencional). Quando não sobra nada
aberto, a entrega está **validada** e o certificado é liberado.

Tudo roda no seu Mac: nenhum arquivo é enviado para fora. A única conexão é a procura de atualizações.

---

## Instalar

1. Abra o `.dmg` e arraste o **QC Validator** para a pasta **Applications**. Se já houver uma
   versão lá, escolha **Substituir**.
2. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
   No macOS 14 ou anterior, basta clicar com o botão direito no app → **Abrir** → **Abrir**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/QC Validator.app"
   ```

Na primeira abertura o app baixa o FFmpeg comum dos apps da Onda (uma vez só por Mac).

## Atualizações

O app procura uma versão nova uma vez por dia. Quando encontra, mostra o que mudou e pergunta se
pode instalar; ele se atualiza e abre de novo sozinho. Para procurar na hora: menu
**QC Validator → Verificar atualizações…**. Para ligar ou desligar a procura automática:
**QC Validator → Ajustes…** (⌘,).

O app se chamava **Quality Control** até a versão 1.8. Quem atualiza por dentro do app recebe o
QC Validator, mas o arquivo continua com o nome antigo em Aplicativos. Se quiser, renomeie no
Finder para **QC Validator**: os ajustes e as atualizações continuam funcionando.

---

## Como usar

1. **Ajustes (⌘,), uma vez só:** o nome e a logo da sua empresa, quem revisa e os ambientes de imagem
   e de som. Eles vão no cabeçalho de todos os relatórios.
2. **Entrega (⌘1):** arraste a pasta da entrega para o cartão tracejado (ou ⌘O). Confira o
   inventário: a ★ marca o master, referência das comparações, e cada arquivo tem um papel (versão,
   DCP, Libras, som, legenda…) que dá para mudar. Com o botão direito num arquivo, **Reanalisar este
   arquivo** lê só ele de novo, sem o cache. Uma sequência DPX/EXR/TIFF é o master do conteúdo
   dela (o app lê todos os quadros: cabeçalho, tamanho e MD5 de cada um); o som das comparações vem do ProRes (ou outro arquivo com som) do mesmo conteúdo. Som,
   audiodescrição e legendas aparecem dentro do conteúdo a que pertencem (pelo rolo no nome ou na pasta,
   pelo tipo FTR/TLR do nome ou pela duração); o resto fica em Som, Legendas, Documentos, Outros e Lixo.
   Para corrigir, arraste a linha para outro conteúdo ou categoria, ou use *Mover para o conteúdo* e
   *Mudar a categoria* no menu do botão direito. A análise segue esses grupos: cada legenda é conferida
   contra o conteúdo dela (duração, fala, legenda queimada), a AD e a Libras contra o seu, e o WAV separado
   só contra o conteúdo em que está. Também dá para abrir **um arquivo só** (botão
   *Abrir um arquivo só…* ou soltando o arquivo na janela): o app analisa só ele, sem master.
   Abaixo de cada conteúdo, a **matriz de versões esperadas** cruza idioma × formato (h264 2K, h264 HD,
   DCP 2K…) do que chegou, tirando o master de referência. Clique numa célula vazia para marcar a versão
   como **não pedida**; acrescente um idioma ou formato pedido que não veio; e ligue **Matriz confirmada**.
   Sem confirmar, cada célula vazia é Atenção ("Possível versão faltando"). Confirmada, é Erro ("Versão
   faltando"). A não pedida sai da lista de achados na hora. Clique em **Analisar** (⌘↩).
3. **Presets (⌘2):** escolha o que a análise testa, com que valores, e o que sai no relatório. Cada
   grupo de verificações tem dois interruptores, **Testar** e **No relatório**. Em **Valores** você
   ajusta os limites do grupo (loudness e true peak exigidos, croma máximo, macroblocos, borrão,
   silêncio, CPS e caracteres por linha, bitrate mínimo e mídia de entrega do edital — FAT32 e capacidade do
   pen ou HD…) e lê os valores fixos, que não mudam. Os presets com ★ vêm
   com o app: Completo, Rápido, Só arquivo e formato e um por destino (Netflix, EBU, TV aberta BR,
   Onda…), que já trazem o loudness exigido e as regras daquele destino. Não existe "alvo" à parte: o
   destino é o próprio preset. Mude o que quiser e use **Salvar…** para guardar o seu em
   `Documentos/QC Validator/Presets`, um arquivo por preset.
4. **Achados (⌘3):** cada achado tem nível (**Erro**, **Atenção**, **Info**), arquivo, TC, o que é e
   por que importa. Decida: **Arrumar**, **Informar** (ao cliente) ou **Intencional**, com uma nota
   se quiser. O ▶︎ abre o achado no player. Decisão que se repete em toda entrega (por exemplo o DCP
   3 dB abaixo, de propósito)? Marque como Intencional e clique no marcador: vira **regra da casa** e,
   nas próximas análises, esse tipo de achado já chega como Intencional. A lista fica nos Ajustes.
   Pelo teclado: ↑ ↓ escolhem o achado e **1**, **2** e **3** decidem (Arrumar, Informar, Intencional),
   pulando para o próximo. Alerta que não vale (falso positivo, arquivo que não é da entrega)? Apague
   pela lixeira; **Restaurar apagados** traz de volta. O botão direito, nos achados e nos arquivos,
   tem Mostrar no Finder, Copiar TC, Copiar caminho, Decidir e o resto. Com o BetterInfo instalado,
   **Ver no BetterInfo** abre a ficha técnica completa de um arquivo de mídia.
5. **Revisão (⌘4):** o player abre pausado no arquivo e no frame do achado; ao tocar, o trecho fica em laço, começando 2 s antes.
   Revise, decida e passe ao próximo com ⌥→. Aperte **M** para anotar o que só o olho e o ouvido
   pegam: a nota fica presa ao TC (ou ao trecho entre I e O), com o frame, e entra na lista de achados.
   A lista ao lado mostra os achados do arquivo, com filtros (Erro, Atenção, Info, notas; abertos ou
   decididos); o clique leva direto ao TC. **Áreas seguras** mostra as guias de ação (93 %) e título
   (90 %), e **Fora da faixa** pinta de vermelho, com o player parado, os pixels fora da faixa legal.
6. Arrumou alguma coisa? **Reanalisar**. O app só lê de novo o que mudou e mantém as decisões. Veja
   **Rodadas** logo abaixo.
7. **Tags de cor (⌘5):** depois da análise, a página já vem com os vídeos da entrega; os SDR com a tag
   errada (por exemplo 1-2-1) são padronizados em 1-1-1 sem recodificar. Também funciona sozinha, sem
   entrega nem análise (veja abaixo).
8. **Renomear (⌘6):** nomes fora do padrão, com a sugestão; renomeia em lote e desfaz (veja abaixo).
9. **Relatório (⌘7):** escolha o que gerar e clique em **Gerar relatórios**.

### Rodadas

Quando o fornecedor manda a entrega corrigida, o app compara a rodada nova com a anterior e mostra, no
cartão **Rodada 2 × rodada 1** da página Achados:

- **corrigidos:** o que estava na rodada anterior e sumiu. O que sumiu sem ter sido marcado para arrumar
  aparece como "sem pedido";
- **pedidos e não corrigidos:** o que estava marcado **Arrumar** e continua lá, com a marca "não corrigido"
  na lista;
- **novos:** o que não existia antes;
- **arquivos:** os trocados, os novos, os removidos e as novas versões (o mesmo nome com outro _v02 ou outra
  data).

Clique num número para ver só aqueles na lista; o filtro **Rodada** faz o mesmo. As decisões e notas vão
junto com o achado, mesmo que ele tenha andado até 1 s (uma legenda reexportada) ou que o arquivo tenha
voltado com outro número de versão.

Há dois jeitos de chegar lá:

- **Mesma pasta:** troque os arquivos e clique em **Reanalisar**. A rodada só avança se algum arquivo mudou;
  reanalisar sem mudar nada (outro preset, por exemplo) mantém a rodada.
- **Pasta nova:** analise a pasta nova e clique em **Comparar com a rodada anterior…** no resumo da página
  Achados. Escolha a pasta da entrega anterior (ou a _QC dela); a anterior não é alterada.

O relatório de erros abre com o resumo da rodada, marca cada achado novo ou não corrigido e lista os
corrigidos com a decisão de antes. O CSV ganha a coluna "rodada".

Para experimentar sem ter uma entrega à mão: **Ajuda › Abrir a entrega de exemplo** gera uma entrega
sintética de 40 s, com erros conhecidos, e abre no app. Com os avisos ligados nos Ajustes, o macOS avisa
quando a análise e os relatórios terminam.

### Onde fica o projeto de QC

Na própria pasta da entrega, em `_QC/`: `analise.json` (medições e achados), `qc.json` (decisões,
notas, cabeçalho), `checksums.md5`, `frames/` e `relatorios/`. Se a entrega está numa pasta sincronizada
(Dropbox, iCloud), o `_QC/` sincroniza junto. Para clientes que proíbem nuvem, ligue **Guardar o QC só
neste Mac** no cartão *Projeto de QC* da página Entrega. O projeto vai para uma pasta com o nome da
entrega dentro de `Documentos/QC Validator/` (ou da pasta escolhida em **Pasta deste Mac**), e o que já
existia é movido. Se a sua pasta Documentos sincroniza com o iCloud, o app avisa: escolha outra pasta.

O player toca direto do arquivo, sem prévia: ProRes e H.264/HEVC pelo próprio macOS, e DCP, MXF e MKV
decodificados enquanto tocam (o DCP 4K em meia resolução, 2K; em 2× e 4×, em 1K). O frame das notas sai
sempre do original, em resolução cheia. A análise lê até dois arquivos leves (H.264, WAV) por disco
ao mesmo tempo; arquivo pesado (master ProRes, DCP, DPX) lê o disco sozinho, porque duas leituras grandes no
mesmo RAID ficam várias vezes mais lentas. Versões em discos diferentes são lidas juntas. A fila vale também
entre a análise e a conferência de cópia e entre duas análises abertas ao mesmo tempo; o arquivo que está na fila
aparece como "esperando o disco".

### Teclas da Revisão

| Tecla | Faz |
|---|---|
| Espaço | toca / pausa |
| J · K · L | volta · pausa · avança (cada toque acelera) |
| ← → | um frame |
| ⇧← ⇧→ | um segundo |
| ⌥← ⌥→ | achado anterior / próximo |
| I · O | marca entrada / saída |
| M | nova nota no TC |
| Esc | limpa entrada, saída e laço |

## Tags de cor (1-1-1)

As tags de cor dizem aos players como mostrar a imagem: primárias, transferência e matriz, no formato
"1-1-1" (Rec.709). Um arquivo **1-2-1** tem a transferência sem tag, e o QuickTime e outros players o
mostram com o gamma diferente (mais claro ou mais lavado).

A página **Tags de cor** lê a tag de cada MOV/MP4 que você soltar (arquivos ou pastas, com ou sem
entrega aberta) e padroniza os SDR em 1-1-1:

- **Sem recodificar:** a imagem não muda (os frames continuam idênticos). A tag é trocada no vídeo
  (H.264, HEVC, ProRes) e no contêiner (caixa `colr` do MOV/MP4).
- **Conferido:** antes de valer, o app confere frames, faixas de som e TC, e lê de volta o 1-1-1. Se algo
  não bater, nada muda.
- **Onde fica:** uma cópia ao lado, com o sufixo `_709`, ou no lugar do original, que vai para a Lixeira.
- Arquivos HDR ficam de fora (1-1-1 é só para SDR).

Depois da análise, a página já abre com os vídeos da entrega, e o botão nos achados de tag de cor leva para ela.

## Renomear

A página **Renomear** lista os nomes fora do padrão da entrega, com a sugestão do app ao lado:

- **QBP → PT:** fora do DCP o código é PT (QBP é código ISDCF, só para nome de DCP).
- **Espaço, acento e símbolo:** saem (plataformas e laboratórios pedem só A–Z, 0–9, `_ - .`).
- **Versão sem tipo, idioma nem resolução:** o app monta o nome pela leitura técnica, no padrão das outras
  versões (TÍTULO_FTR_ASPECTO_IDIOMA-LEGENDA_SOM_RES_CODEC). Vem desmarcada, com "confira": ajuste o idioma e a legenda.

Edite o nome se quiser, marque e clique **Renomear**. Papel, master, conteúdo e decisões vão para o nome novo, e
as medições não são refeitas. **Desfazer o último lote** volta os nomes. Nada dentro de DCP é renomeado (o CPL
aponta os arquivos pelo nome), nem os quadros de sequência.

## Relatórios

Tudo vai para `_QC/relatorios/`, em português ou em inglês (independente do idioma da janela):

- **Relatório de erros** (PDF): os pontos abertos primeiro, depois os informados ao cliente e os
  intencionais, com TC, nível, descrição, nota e frame de evidência. Junto saem um **CSV** e, em
  `relatorios/marcadores/`, os **marcadores** de cada arquivo para o DaVinci Resolve (EDL: *Timeline ›
  Importar › Marcadores da timeline*), o Premiere (XML: *Arquivo › Importar*) e o Avid (TXT: *Marcadores ›
  Importar*).
- **Relatório para o cliente** (PDF): só os pontos marcados como Informar, com TC, nota e frame.
- **Certificado de validação técnica** (PDF): só quando a entrega está validada. Lista os arquivos
  com MD5, as observações informadas ao cliente, o que foi conferido e o que ficou de fora.
- **Anexos**: ficha técnica (com bitrate, GOP, gráfico do bitrate e os hashes) e loudness (com as
  referências de mercado como comparação).
- **Storyboard** (PDF): um frame por plano do master, com o TC.
- **Capítulos**: os capítulos que o arquivo já tem ou, sem eles, pontos sugeridos em cortes de cena a cada
  10 min, com TC (`chapters.txt` e `.xml`) e uma imagem de cada.
- **Legendas queimadas por versão** (PDF): a mesma legenda em 4 instantes em todas as versões e DCPs, com o
  idioma que o OCR leu; o que não bate sai marcado "a conferir". A mesma grade fica na página Achados.
- **Achados em JSON e XML**, para planilhas e outros sistemas.
- **Arquivos de hash** (opção): um `.md5` no formato md5sum ao lado de cada vídeo, som e legenda, como
  pedem editais e acervos, e também `.sha1` e `.xxhash` se ligados. No DCP, ao lado da pasta, com os
  MXF e XML (nada é gravado dentro do DCP).
- **Fala (Whisper)**: o app ouve o som do master no próprio Mac, sem rede, e aponta fala sem legenda (com o
  texto ouvido), legenda atrasada ou adiantada (atraso medido), legenda sem fala perto e som em outro idioma.
  Também acha a legenda feita para outro frame rate, que vai escorregando ao longo do filme (SRT de 25 ou de
  23,976 num filme de 24: diz de qual fps veio e quanto erra no fim; Erro a partir de 1 s, Atenção abaixo, e
  nada abaixo de 0,5 s, como num curta de 10 min em 23,976), e o trecho fora do lugar quando o resto
  está certo (legenda de outro corte), com o TC de onde começa e termina. Trechos curtos (menos de uns 3 min) ou
  com menos de 1,5 s de diferença ficam abaixo da precisão do Whisper.
  O app também acha as falas em outra língua (o inglês ou o francês de uma cena de um filme brasileiro) e as
  mostra com o texto na língua original. Fala estrangeira sem legenda forçada nem legenda queimada no master é
  Erro na forçada que não a cobre quando a legenda completa na língua do filme tem uma legenda ali (se nem a
  completa traduz a letra da música, o rádio ao fundo ou a camiseta, a forçada também não precisa); sem legenda
  completa na língua do filme, é Atenção. Entrega sem legenda forçada é uma Atenção. A forçada com o mesmo erro
  de tempo da completa (outro fps, atraso) é conferida já corrigida, com uma Atenção; e uma forçada que
  cai em fala na língua do filme (a legenda completa entregue como forçada) é Atenção. A língua da transcrição
  vem do nome do master (PT-XX → português); sem ela, o Whisper escolhe sozinho.
  Os textos na tela entram na mesma conta: o app lê a imagem do master (2 quadros por segundo, OCR do macOS) e
  acha cartelas, placas, cartas e mensagens de celular em outra língua. Texto estrangeiro sem legenda forçada nem
  tradução queimada no master entra na mesma regra das falas. Créditos, logos, TC de janela, nomes próprios,
  textos curtos ("STOP") e os na língua do filme ficam de fora. A leitura roda junto com o Whisper e leva uns
  6 min num longa 4K na 1ª análise (depois fica guardada).
  Na 1ª análise com o grupo Fala, o app pergunta se pode baixar o componente Whisper (≈ 540 MB, uma vez só);
  "Agora não" pula a Fala até você abrir o app de novo.
- **★ Cinemateca Brasileira (depósito legal)**: confere a entrega contra o manual de depósito legal (2025):
  matriz em sequência DPX/EXR/TIFF por rolo (ou MKV FFV1 para TV), contêiner DCI, 24 fps, start picture
  86400 × rolo, WAV 48/96 kHz 24 bits, DCP SMPTE sem criptografia 5.1/7.1 de 150 a 250 Mbit/s, AD mono,
  Libras MXF/ProRes sem alfa, legendas SRT/XML por rolo, pastas e nomes no padrão e disco até 80 %.
- **Atualizar a lista (⌘R) e continuar depois**: o projeto se grava sozinho em `_QC/`. Ao reabrir ou atualizar,
  o app mostra o que entrou, saiu ou mudou desde a análise; a reanálise só lê esses arquivos e mantém as
  decisões. Arquivo renomeado ou movido (mesmo tamanho e data) é reconhecido: papel, master e decisões vão para o
  nome novo e as medições não são refeitas. Análise interrompida continua de onde parou. ⌘S grava na hora; se não der para gravar, o app avisa ao fechar.
- **Listagem de arquivos** (PDF e TXT): a árvore de pastas da entrega com o que é cada arquivo — DCP OV/VF e o que
  é ativável, legendas queimadas ou limpo, codec, som e canais, rolo, acessibilidade — para mandar junto do
  material. Em **Editar listagem…** dá para corrigir a descrição de cada item, esconder o que não vai e
  separar "arquivos de exibição" e "para armazenamento"; as edições ficam no projeto. O TXT também se edita.
- **Hash por pasta** (opção): um `.md5` dentro de cada pasta de 1º nível, com tudo o que ela tem (inclusive
  documentos e quadros DPX), como pedem editais que querem um por mídia (HD1, HD2, pen). O que está solto na
  raiz vai para `<entrega>.md5`. Os dois de hash são os únicos itens que gravam fora de `_QC`.

**Conferir a cópia:** depois de copiar a entrega para o HD do cliente (ou ao receber uma), o botão
*Conferir* recalcula cada arquivo e compara com os `.md5`, `.sha1` e `.xxhash` que estão na pasta, com o
ASC MHL e com os hashes da análise. O resultado sai na tela e num `.txt` em `_QC/relatorios/`.

O certificado diz o que o app conferiu e não substitui o QC da plataforma de destino nem laudos
exigidos por norma.

## O que o app confere

| Área | Verificações |
|---|---|
| Inventário | sequências DPX/EXR quadro a quadro (quadro faltando, vazio ou cortado, cabeçalho ou tamanho que muda, total de quadros dos rolos contra o master), arquivos vazios, só na nuvem, que não abrem, duplicados (mesmo tamanho), regravados depois, nomes fora do padrão, versões que parecem faltar, lixo (temporários, cópias e ocultos que iriam junto na cópia, como a pasta .sync do Resilio e o .VolumeIcon.icns) |
| Formato | contêiner × essência (extensão que não bate com o formato, MP4 com extensão .mov, frames do cabeçalho contra os contados, frame rate variável, trilha de imagem ou som desativada), idioma marcado nas faixas de som contra o nome, GOP longo, bitrate bem abaixo das versões irmãs, duração e frames contra o master, frame rate (23,976 × 24 é registrado, não é erro), TC inicial, TC inválido, conflitante ou não contínuo, resolução, proporção, entrelaçamento (lido na imagem, não só na tag: imagem entrelaçada sem tag ou marcada como progressiva é Erro quando as três amostras, a 25, 50 e 75 % do filme, concordam, e Atenção quando só uma parte é entrelaçada, como um trecho de arquivo num documentário; tag entrelaçada com imagem progressiva é só Info), tags de cor (ausentes, diferentes, contraditórias), HDR sem metadado, canais de áudio, áudio mais curto ou mais longo que o vídeo |
| Imagem | Textless quadro a quadro contra o master com texto (onde difere: texto é Info com os trechos; imagem diferente, quadro isolado trocado ou corrompido e Textless igual ao master são Erro; cor diferente é Atenção), preto e congelamento de 2 s ou mais (plano muito escuro, com algum ponto claro, vira Info), flash frame, flicker (brilho pulsando frame a frame), níveis fora da faixa da EBU R103 (5–246 em 8 bits, até 1 % do quadro), área ativa, bordas pretas de scale errado (preto nos quatro lados, filete na borda, barras desiguais, proporção fora do padrão) |
| Som | loudness integrado (ITU-R BS.1770; com alvo medido pelo diálogo, como Netflix, Disney e ATSC, ficar fora dele é Atenção e não Erro, porque o app mede o programa inteiro), LRA, true peak, canal mudo, LFE mudo, fase invertida, silêncio, tom de 1 kHz esquecido no programa, pop de sincronia (bipe de 1 kHz de um quadro) na cabeça ou na cauda, dual mono, DC offset, stems repetidos (dois arquivos com o mesmo áudio bit a bit e nomes diferentes, mesmo com cabeçalho diferente); som em arquivo separado (WAV) contra a faixa do master com os mesmos canais: ganho, canais (trocados em par ou em qualquer ordem, como L←R, R←C, C←L) e sync |
| Comparação com o master | frames a mais ou a menos na cabeça e na cauda, imagem diferente, legenda queimada (medida pela fração de branco na faixa de baixo e contada contra a SRT: faltando, sobrando ou numa versão sem legenda), idioma da legenda queimada (lida pelo OCR do macOS e comparada com cada SRT), sync, ganho, canais trocados, loudness diferente entre versões irmãs, área ativa diferente |
| Legendas (SRT, WebVTT) | codificação, sobreposição, legenda fora do filme, legibilidade (CPS, linhas, duração), guia de estilo por idioma (referência Netflix: CPS, 42 caracteres, 5/6 s a 7 s, 2 frames entre legendas), erros de digitação (corretor do macOS), nomes próprios escritos diferente entre idiomas, legenda para surdos (LSE/SDH) sem descrição de sons ou sem identificação de quem fala |
| DCP (bitrate) | pico de bitrate de imagem acima de 250 Mbit/s (erro) ou entre 230 e 250 Mbit/s (atenção, como no DCP Validator) |
| DCP | Interop, criptografia, contêiner fora do DCI, relatório do DCP Validator ausente, mais antigo ou de outro CPL (UUID diferente no JSON), resultado do relatório (Com erros vira erro), legenda pelo nome ISDCF (minúscula = queimada na imagem, maiúscula = faixa no CPL), canais 5.1 contra o master, AD no canal 8 e Libras no canal 15 (nomeados e com sinal), nível da AD contra o WAV entregue |
| DCP (legenda e CCAP) | legenda e CCAP de dentro do DCP (Interop ou SMPTE, por rolo) contra a SRT do mesmo idioma da entrega (CCAP contra a LSE/SDH): deslocamento fixo, eventos faltando ou sobrando e texto diferente são Erro; entrada ou saída diferente em mais de 1 quadro é Atenção; legenda criptografada fica sem conferir (Info) |
| Outro frame rate (24 ↔ 25) | versão em 25 fps de um master 24 ou 23,976 entra na família dele pela contagem de quadros. Aceleração (mesmos quadros) é Info; mantendo a duração (quadros repetidos) é Atenção; som não acelerado é Erro; tom do som acelerado sem correção (+0,71 semitom) é Atenção, tom preservado é Info; SRT da versão com evento fora do quadro da SRT do master é Atenção, e sem SRT própria, Info |
| 2.0 × 5.1 | cada faixa 2.0 da família (nos vídeos e em WAV separado; M&E, AD e Libras ficam de fora) contra o 5.1 reduzido, na forma de onda: canal com fase invertida, L e R trocados, diálogo do central faltando e 2.0 deslocado são Erro; downmix Lo/Ro ou Lt/Rt certo e mixagem estéreo própria são Info |
| Stems × printmaster | null test: os stems da família (DX, MX, FX, Foley, BG, narração; M&E só quando não há MX e FX), em WAV intercalado ou um WAV mono por canal (…_DX_L.wav), somados contra o printmaster no mesmo formato, canal a canal e sem reamostrar. Stem com fase invertida, stem que não está no printmaster, stem com outro nível, stem ou printmaster deslocado e soma que não fecha (stem faltando) são Erro; diferença pequena sem explicação (processamento no master) é Atenção; soma certa é Info |
| Pop de sincronia nos rolos | entrega em 2+ rolos: o pop de cabeça (2-pop) e de cauda de cada arquivo de som de rolo, procurado nos 12 s de cada ponta e medido ao milissegundo. Pop fora da posição dos outros rolos (1 quadro ou mais) e som fora de sync com o flash do "2" na imagem do mesmo rolo são Erro; pop faltando num rolo, pop com outro nível (ganho do rolo) e deslocamento menor que um quadro são Atenção; pops iguais em todos os rolos são Info |
| Acessibilidade | Libras e audiodescrição com duração ou frame rate diferentes do master, Libras com alpha, AD-mix fora de sync com o master (procura até ±10 s); na faixa só da narração da AD: narração depois do fim do filme (Atenção: pode ser uma cabeça na faixa de AD que o master não tem) e faixa que na verdade é a AD-mix (Info); LSE que acaba mais de 1 min antes do som do filme, como créditos com música sem legenda (Atenção); com o grupo Fala, a lista das narrações que caem em cima de fala clara, palavra a palavra pelo Whisper, com o texto da narração e o da fala (Info, para ouvir no player: multidão e conversa de fundo são aceitáveis, e sem a faixa só do diálogo o app não separa a fala principal do fundo) |

Pretos, congelamentos e silêncios que já estão no master no mesmo ponto são do filme: o app aponta
só no master e, nas versões, só o que for diferente.

**O que fica de fora:** o laudo de PSE (flashes e padrões) exige ferramenta homologada; a validação
do pacote DCP é feita no DCP Validator; tradução e conteúdo editorial ficam para a revisão no player (a
ortografia o app só aponta erros de digitação prováveis).

## Créditos e avisos

- Os códigos dos achados seguem a ideia do QC Vocabulary da MovieLabs; as descrições são nossas.
  Parte das verificações se inspira no catálogo de QC da EBU ([QC.EBU.IO](https://qc.ebu.io), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- Nomes de empresas e produtos citados (Netflix, Disney, Dolby, Harding, DaVinci Resolve…) pertencem aos seus
  donos e aparecem só como referência. O QC Validator não é afiliado a eles.

## Onde ficam os arquivos

O QC de cada entrega fica junto dela, na pasta `_QC` (ou em `_QC/<arquivo>` quando você analisa um arquivo só). O resto que o app guarda fica em **Documentos/QC Validator**, fácil de achar, mudar ou apagar:

- **Presets:** os seus presets de verificação, um arquivo .json cada. Dá para copiar para outro Mac ou apagar no Finder (o app lê a pasta ao abrir a aba Presets).
- **Projetos:** o QC das entregas com "Guardar o QC só neste Mac" ligado. Dá para escolher outra pasta no card do projeto; evite pastas do iCloud ou do Dropbox, que levariam o QC para a nuvem.
- **Entrega de exemplo:** a que o app cria em Ajuda › Abrir a entrega de exemplo.

Os programas baixados (o FFmpeg) ficam em `~/Library/Application Support/Onda Apps/Componentes`, porque servem a todos os Onda Apps. Em **Ajustes › Arquivos** você mostra ou apaga essas pastas.

Na primeira vez que o app usa Documentos, o macOS pode pedir permissão: clique em **Permitir**.

## Requisitos

- macOS 13 (Ventura) ou mais novo, Mac com chip Apple (M1 ou mais novo).
- Internet só na primeira abertura (FFmpeg) e para as atualizações.

## Licenças e privacidade

O app é software livre, sob a GNU Affero General Public License versão 3 ou (a seu critério) qualquer versão posterior: você pode usá-lo, estudá-lo, modificá-lo e redistribuí-lo nos termos dessa licença. O código-fonte de cada versão vai publicado junto dela, em https://github.com/guidelamuta/onda-apps-releases/releases (arquivo "…-source.zip"), e o texto da licença está em **Ajuda → Licenças**.

O app inclui software de terceiros, cada um com a sua licença (Sparkle, ReportLab, xxHash, PyInstaller, Python); a
lista e os textos completos estão em **Ajuda → Licenças**. O FFmpeg é baixado à parte, na
primeira abertura, com a pasta de licenças; o código-fonte dele está publicado em
https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes.

O QC Validator não coleta nem envia dados pessoais nem os seus arquivos: a análise, o player e os
relatórios rodam no seu Mac (a leitura das legendas queimadas usa o OCR do próprio macOS, sem rede). Ele só se conecta à internet para procurar atualizações e baixar o FFmpeg
(no GitHub).

## Termos de uso e marcas

O app é gratuito e fornecido como está, sem garantia de nenhum tipo, expressa ou implícita; o uso é por conta
e risco de quem usa. Os relatórios, o certificado e as conferências que ele gera são apoio técnico: não
substituem o QC da plataforma de destino nem a revisão de quem entrega, e a conferência final de cada entrega
é de responsabilidade de quem a faz. Use o app só com material que você tem o direito de usar. As marcas
citadas seguem o aviso de não afiliação em **Créditos e avisos**.

## Apoie

Gostou do app? Você pode apoiar o desenvolvimento com um café: https://buymeacoffee.com/guidelamuta (também em **Ajuda → Apoiar com um café**). É opcional: o app é e continua gratuito.
