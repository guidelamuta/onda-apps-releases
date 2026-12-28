# DCP Validator

**Testa um DCP pronto com mais de 40 verificações e gera um relatório em PDF.**

*macOS 13 (Ventura) ou mais novo · Mac com chip Apple*

Você aponta a pasta de um DCP e ele confere integridade, assinatura digital, esquemas XML,
JPEG 2000 quadro a quadro, som, legendas, acessibilidade (Libras, audiodescrição, closed caption)
e o nome ISDCF. O relatório sai em PDF e, se quiser, também em HTML e JSON. Os esquemas oficiais
SMPTE/Interop vêm dentro do app, e o FFmpeg é baixado sozinho na primeira abertura.

A janela e o relatório podem ser em português ou em inglês, um independente do outro (por
exemplo, a janela em português e o relatório em inglês para mandar a uma distribuidora de fora).

---

## Instalar

1. Abra o `.dmg` e arraste o **DCP Validator** para a pasta **Applications**. Se já houver uma
   versão lá, escolha **Substituir**.
2. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
   No macOS 14 ou anterior, basta clicar com o botão direito no app → **Abrir** → **Abrir**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/DCP Validator.app"
   ```

## Atualizações

O app procura uma versão nova uma vez por dia. Quando encontra, mostra o que mudou e pergunta se
pode instalar; ele se atualiza e abre de novo sozinho. Para procurar na hora: menu
**DCP Validator → Verificar atualizações…**. Para ligar ou desligar a procura automática:
**DCP Validator → Ajustes…** (⌘,).

---

## Como usar

1. Na página **Analisar DCP**, arraste a pasta do DCP (com o `ASSETMAP`, o PKL e os `.mxf`) para
   o cartão tracejado, ou clique nele (⌘O). Também dá para soltar a pasta no ícone do Dock.
2. **Salvar em** vazio = o relatório fica **ao lado** da pasta de cada DCP, nunca dentro.
3. Escolha a **Predefinição** (ou os testes e formatos) e clique em **Gerar relatório** (⌘↩).

O arquivo sai com o resultado no nome:
`<nome do DCP> - DCP Validator (Aprovado).pdf` (ou *Com avisos* / *Com erros*). Em inglês:
*(Passed)*, *(With warnings)*, *(With errors)*.

Cada opção da janela tem um **ⓘ** do lado: passe o mouse em cima que ele explica. O idioma da
janela fica em **Ajustes…** (⌘,); o do relatório, em **Relatório → Idioma do relatório**.

Quanto tempo leva: com tudo ligado, praticamente **o tempo de ler o DCP inteiro do disco** (num
longa 4K de 2 h, uns 100 GB, uns 3 minutos num RAID a ~500 MB/s). Com *Hashes: só os pequenos* (ou
num VF), cerca de 1 minuto para o mesmo filme.

## Os testes

O resultado de cada teste é **OK**, **Aviso**, **Erro**, **Bv2.1** (regra do perfil
SMPTE-RDD-52 Bv2.1), **N/A** (não se aplica) ou **Pulado**. O relatório fica *Aprovado*,
*Com avisos* ou *Com erros* pelo pior resultado. As **Recomendações** ficam à parte e não
mudam o resultado.

| Grupo | Testes |
|---|---|
| Integridade | arquivos do pacote (faltando, vazios, sobrando, sem VOLINDEX), tamanho contra o PKL, **hash SHA-1** de cada arquivo contra o PKL e o CPL, CPL × PKL |
| Autenticidade | **assinatura digital** do CPL e do PKL (digest e RSA), cadeia de certificados, validade, dnQualifier, **KDM** (veja abaixo) |
| Conformidade | **esquema XML (XSD)** oficial, formato do XML, **JPEG 2000** — cabeçalho de todos os quadros pelas regras DCI (perfil, tile, 12 bits, CPRL, níveis, code-blocks, precincts, POC, TLM, tile-parts), decodificação de quadros, bitrate contra 250 Mbit/s, **buffers de áudio**, formato do som, **o que o DCP-o-matic vai dizer** (veja abaixo) |
| Composição | estrutura do CPL, durações e entry points, frame rate, marcadores (FFOC/LFOC/FFEC/FFMC), metadados Bv2.1, **extensões de metadados** pelo registro ISDCF (perfil RDD 52, perfil IAB, Libras, D-BOX, Dolby EDR, EPIQ) e **HDR do DCI**, idiomas RFC 5646, criptografia |
| Imagem | tamanho do container DCI, 3D, HDR (ST 2084), **tarjas na imagem** (informativo) |
| Som | canais declarados × com sinal, rótulos MCA do CPL × MXF, **posição de cada canal** pelo ISDCF Doc 4 / RDD 52, número par de canais (máx. 16), MCA só em SMPTE, níveis e clip, loudness (informativo), **conteúdo dos canais** (informativo) |
| Legendas | legenda em todos os rolos, idioma, tempos Bv2.1 (início ≥ 4 s, ≥ 15 quadros, intervalo ≥ 2 quadros, nada fora do rolo), linhas e caracteres, **posição na tela** (fora da imagem, na tarja preta, colada na borda, letra pequena), tamanho (CC ≤ 256 KB), fontes e imagens, **caracteres que existem na fonte** |
| Acessibilidade | audiodescrição (VI-N) com narração, faixa HI, **Libras (SLVS)** no canal 15 (480×640, 24 fps, VP9 4:2:0, blocos de 2 s) |
| Nome | convenção ISDCF e **nome × conteúdo** (resolução, proporção, áudio, idiomas, CCAP, 3D, padrão, OV/VF) |

Dois testes medem o conteúdo e são **informativos**: nunca mudam o resultado, porque o que eles
apontam pode ser uma escolha do filme.

- **Tarjas na imagem**: mede a parte do quadro que tem imagem de verdade e compara com a proporção do
  nome e com a área ativa do CPL (por exemplo, nome “F” com imagem 2,39:1). Avisa também de tarja nos
  quatro lados e de imagem fora do centro.
- **Conteúdo dos canais**: canais com o mesmo som, L e R com a fase invertida, som agudo no LFE e som na
  faixa da voz em L e R em vez do central.

O botão **Escolher testes…** liga e desliga testes um por um.

**Normas conferidas:** SMPTE ST 429-2/-7/-8/-9/-16 (DCP SMPTE), SMPTE RDD 52:2020 (perfil Bv2.1,
que incorpora os ISDCF Doc 4 e Doc 13), ISDCF Doc 4 (mapa de 16 canais), registro ISDCF de
extensões do CPL, DCI HDR Addendum 1.2.1, convenção de nomes ISDCF e Interop. O perfil
**Completo** já liga tudo o que essas normas pedem; o **Máximo** só acrescenta decodificar todos
os quadros. Não conferido: o ChannelAssignment UL do descritor de som e o conteúdo dos fluxos
IAB/Atmos.

## As opções da janela

No alto, a **Predefinição** liga e desliga tudo de uma vez: *Completo* (o recomendado para
conferir uma entrega), *Rápido* (menos de um minuto, sem ler o DCP inteiro), *Máximo* (decodifica
todos os quadros) e *Só VF*. Mexendo em qualquer opção, ela vira *Customizada*. As marcadas com ★
vêm com o app; *Salvar…* guarda as suas (só as opções de teste, nunca pasta ou idioma). Tudo fica
guardado para a próxima vez.

**Cartão Testes**

- **Hashes**: todos os arquivos, só os pequenos (XML, legendas, fontes) ou não conferir.
- **Disco**: RAID/SSD lê dois arquivos ao mesmo tempo; HD comum ou HD USB de entrega, um por vez.
- **XML**: assinaturas e certificados; esquemas XSD.
- **JPEG 2000**: cabeçalho de todos os quadros mesmo sem hash; decodificar uma amostra (30 a 500
  quadros por rolo), todos os quadros ou nenhum.
- **Bv2.1**: *Exigir* (padrão), *Só informar* (aparece, mas não muda o resultado — para festivais
  e salas que não pedem Bv2.1) ou *Ignorar*.
- **Bitrate**: avisar acima de 230 Mbit/s.
- **Imagem**: miniaturas (3 a 12 por rolo), também nos marcadores, com a legenda desenhada por cima.
- **Som**: níveis e atividade dos canais; loudness.
- **Libras**: procurar no canal 15 e quantos quadros mostrar.
- **Legendas**: fontes e caracteres.

**Seção Relatório**

- Formatos (PDF, HTML, JSON), resultado no nome do arquivo e substituir o relatório anterior.
- **Tema do PDF**: *Claro* (para imprimir) ou *Escuro* (para ler na tela). O HTML segue o modo
  claro/escuro do Mac ou do navegador.
- *Só os problemas*: a tabela mostra só o que deu erro ou aviso. *Descrição de cada teste*: a
  explicação embaixo de cada nome (por padrão ela vai numa lista no fim).
- **Seções**: liga e desliga cada parte do relatório; *Só o essencial* deixa o básico.
- **Conferido por** e **Comentário**: aparecem nas informações gerais.
- **Idioma do relatório**: *Português* ou *English* — vale para o PDF, o HTML, o JSON e o nome do
  arquivo. Gerar em outro idioma não apaga o relatório no idioma anterior.

**Seção Depois de terminar**

- Abrir o relatório, mostrar no Finder, notificação do macOS e som.
- Impedir que o Mac durma durante a análise.
- Resumo do lote em planilha (CSV), quando a pasta tem vários DCPs.
- **Pasta vigiada**: com ela ligada e a janela aberta, todo DCP novo que terminar de ser copiado
  para essa pasta é analisado sozinho.

## Atalhos

- ⌘O escolhe a pasta do DCP, ⌘↩ gera o relatório (ou compara, ou confere a cópia, conforme a página),
  ⌘. cancela, ⇧⌘O abre o último relatório, ⌘1/⌘2/⌘3 trocam de página.
- **Arquivo → Abrir recente** e o campo *Pasta do DCP* trazem as últimas pastas analisadas.
- Enquanto analisa, o ícone do Dock mostra a porcentagem; com o app em segundo plano, um “✓”
  avisa que terminou.
- **Comparar relatórios** (⌘2): escolha o relatório JSON de antes e o de depois de uma correção;
  sai um HTML só com o que mudou. Para ter o JSON, ligue *JSON* em Relatório → Formatos.

## Conferir a cópia no HD de entrega

Na página **Conferir cópia** (⌘3), aponte a pasta **original** e a **cópia** e clique em **Conferir**
(⌘↩). O app lê os dois lados inteiros, compara byte a byte e grava um **comprovante em PDF** com o hash
de cada arquivo, ao lado da pasta original (ou em *Salvar em*). Ele só lê: nada muda nas duas pastas.

- Dá para **arrastar** as pastas: solte cada uma em cima do seu campo ou, fora dos campos, primeiro o
  original e depois a cópia.
- Na cópia, dá para apontar o **HD inteiro**: o app usa a pasta de mesmo nome dentro dele.
- O resultado é *Idêntica*, *Diferente* (com a lista do que falta, sobra ou mudou) ou *Idêntica, com
  ressalva*, quando a cópia está certa, mas o próprio original já não confere com o hash do PKL.
- **Atalhos (links)** não são seguidos: se uma pasta é só um atalho, ou se o arquivo da cópia é um atalho
  para o próprio original, o resultado é *Não conferida por inteiro*. Pasta vazia que faltou é só citada.
- **Antes de conferir, ejete o HD e ligue de novo.** Logo depois de copiar, o Mac pode responder com o
  que ainda está na memória, e não com o que foi gravado no disco.
- O comprovante mostra só o nome das pastas e dos discos, sem o caminho completo.

## VF (version file)

Um VF só traz o que mudou — normalmente legendas, às vezes um som novo — e usa a imagem e o som de
um OV. Pelas normas, o nome e o CPL de um VF descrevem a **composição inteira**. Por isso:

- O app **procura o OV sozinho** nas pastas ao lado do VF (e um nível abaixo). Se ele estiver em
  outro lugar, aponte no campo **OV (para VF)**. Achando, o que mora no OV é testado como parte do
  VF, e o relatório diz qual OV foi usado.
- Com o OV, ele confere também se o **hash** de cada faixa do VF bate com o PKL do OV e se os dois
  são do **mesmo padrão** (SMPTE × Interop).
- Sem o OV, o que depende dele aparece como “está no OV, que não foi encontrado” — nunca como
  erro. Com a predefinição **Só VF**, esses testes saem da tabela.
- Num lote com vários VFs do mesmo OV, o OV é lido **uma vez só**.

## Vários DCPs de uma vez

Ao apontar uma pasta com vários DCPs, o app mostra a lista e pergunta:

- **Um relatório para cada DCP** — cada um com o seu PDF, ao lado da pasta de cada DCP.
- **Um relatório só, com todos os DCPs** — começa com o **resumo do lote** (o pior resultado,
  quantos aprovados, com avisos e com erros, com link para cada um) e depois traz o relatório
  completo de cada DCP, cada um numa página nova. Nome:
  `Relatório do lote DCP Validator <data hora> (Aprovado).pdf`.

## O que corrigir

Quando há erro ou aviso, o relatório traz logo no começo **O que corrigir (e como)**: cada problema, do
mais grave para o menos grave, com o conserto em linguagem simples, pronto para mandar a quem fez o DCP.
Embaixo, **Vale conferir** lista o que os testes informativos acharam. Num DCP sem nada a apontar, essa
parte não aparece. Ela pode ser desligada em Relatório → Seções.

## O que mais vem no relatório

- Composição: IDs, duração em TC e quadros, rolos, faixas, marcadores, nome ISDCF decodificado.
- Imagem: parâmetros do code stream J2K, bitrate quadro a quadro com gráfico e miniaturas com a
  legenda desenhada por cima.
- Som: mapa de canais, pico/RMS, loudness e um mapa de atividade de cada canal no filme.
- Legendas: fontes, primeira e última legenda, quadros com a legenda na imagem.
- Libras: onde o intérprete aparece (linha do tempo) e alguns quadros.
- Integridade: tabela de hashes, assinaturas, certificados e validação de esquema.
- Lista de arquivos e snapshot da pasta.

DCP criptografado funciona: o que precisa de KDM aparece como *N/A*, e o resto é testado
normalmente.

## KDM

Aponte a KDM no campo **KDM** (o `.xml`, ou uma pasta com várias), arraste-a para o ícone do app
ou deixe-a dentro da pasta do DCP, que ela entra sozinha. O teste **Chave (KDM)** diz:

- se ela é **deste CPL** (num lote, as KDMs de outros DCPs só são lembradas);
- se traz a **chave de todas as faixas** criptografadas, com o tipo certo;
- a **janela de validade**: válida agora (e por quanto tempo), ainda não começou ou já venceu;
- se a **assinatura** confere e se o ContentAuthenticator é de um certificado que assina o CPL
  (se não for, a sala pode recusar);
- **para qual equipamento** foi feita (o nome do certificado de destino) e a marca forense.

As chaves em si vêm cifradas para o equipamento da sala, então ninguém além dele consegue abri-las.

## O que o DCP-o-matic vai dizer

Se o DCP-o-matic 2 estiver instalado no Mac, o app roda o verificador dele (a libdcp, que muitas
distribuidoras usam) e mostra o veredito no teste **O que o DCP-o-matic vai dizer**. Leva um ou dois
segundos, porque roda sem hashes e sem ler os quadros (o DCP Validator já confere os dois). Ele
aponta:

- os **alarmes falsos conhecidos**, como o de “mais de 32 caracteres” na closed caption quando há
  itálico no texto (é um erro de contagem da libdcp);
- onde o DCP Validator tem **outro critério**, como a closed caption sem LoadFont (toca normalmente,
  mas o DCP-o-matic marca como erro).

Ajuda a responder quando um cliente ou laboratório manda o relatório do DCP-o-matic.

## Pelo Terminal

```
"/Applications/DCP Validator.app/Contents/MacOS/DCP Validator" --cli "/caminho/do/DCP"
```

Aceita várias pastas (ou uma pasta com vários DCPs). Opções principais: `-o <pasta>`, `--html`,
`--json`, `--csv`, `--relatorio-unico`, `--vf`, `--ov <pasta>`, `--kdm <arquivo ou pasta>`, `--hash rapido|nao`,
`--disco hd`, `--decodificar todos|nao`, `--amostra N`, `--bv21 informar|ignorar`,
`--so-problemas`, `--pdf-escuro`, `--idioma en`, `--conferido-por "Nome"`, `--pular <IDs>`,
`--comparar ANTERIOR.json NOVO.json`, `--conferir-copia ORIGINAL CÓPIA`, `--listar-testes`, `--ajuda`. O código de saída é 1 se algum
DCP tiver erro ou se a cópia for diferente.

## Onde ficam os arquivos

O que o app guarda fica em **Documentos/DCP Validator**, fácil de achar, mudar ou apagar:

- **Presets:** as suas predefinições de testes, um arquivo .json cada. Dá para copiar para outro Mac ou apagar no Finder (o app lê a pasta ao abrir).

Os programas baixados (o FFmpeg) ficam em `~/Library/Application Support/Onda Apps/Componentes`, porque servem a todos os Onda Apps. Em **Ajustes › Arquivos** você mostra ou apaga essas pastas.

Se você já tinha predefinições numa versão anterior, o app as traz para a pasta nova sozinho. Na primeira vez que ele usa Documentos, o macOS pode pedir permissão: clique em **Permitir**.

## Requisitos

- Mac com chip Apple e macOS 13 (Ventura) ou mais novo.
- **Na primeira abertura**, o app baixa o FFmpeg (uma vez só, cerca de 27 MB; precisa de internet).
  Ele fica numa pasta comum aos Onda Apps, então os outros apps já o encontram.

## Licenças e privacidade

O app é software livre, sob a GNU Affero General Public License versão 3 ou (a seu critério) qualquer versão posterior: você pode usá-lo, estudá-lo, modificá-lo e redistribuí-lo nos termos dessa licença. O código-fonte de cada versão vai publicado junto dela, em https://github.com/guidelamuta/onda-apps-releases/releases (arquivo "…-source.zip"), e o texto da licença está em **Ajuda → Licenças**.

O app inclui software de terceiros, cada um com a sua licença; a lista e os textos completos estão em **Ajuda → Licenças**. O FFmpeg é baixado à parte, na primeira abertura, com a pasta de licenças; o código-fonte dele está publicado em https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes.

Os esquemas XML (XSD) que o app usa para validar os pacotes são os publicados pela SMPTE e para o Interop, redistribuídos sem alteração.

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
