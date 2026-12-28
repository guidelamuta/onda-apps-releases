# TAR to TAPE

**Grava uma pasta em fita LTO como um único arquivo TAR padrão, confere a fita lendo-a de volta e gera a folha de leitura.**

*Linux (Ubuntu 24.04 ou mais novo) · drive de fita LTO (testado em LTO-9, IBM ULTRIUM-HH9, SAS)*

O TAR to TAPE foi feito para entregas em fita LTO, como o Depósito Legal da Cinemateca
Brasileira: a fita sai com um único TAR no padrão POSIX, sem compressão e sem
criptografia, legível em qualquer Linux só com `mt` e `tar`.

Antes de gravar ele confere a pasta, o drive e a fita. Depois de gravar lê a fita inteira
de volta e compara o SHA-256 de cada arquivo com o da origem. No fim entrega a folha de
especificações de leitura, o relatório e um dossiê completo para arquivo.

---

## Instalar

1. Baixe `tar-to-tape-<versão>.tar.gz` da página de versões e extraia.
2. No Terminal, dentro da pasta extraída:

```bash
bash instalar.sh
```

O instalador pede a senha de administrador para instalar os pacotes do sistema (`tar`,
`mt-st`, `sg3-utils`, `lsscsi`, `stenc`, `mediainfo`), coloca o usuário no grupo `tape`, baixa a
PySide6 (interface gráfica) num ambiente só do programa e copia o programa para
`~/.local/share/tartotape`. Ele não toca no drive nem em fita.

Se o instalador avisar que adicionou você ao grupo `tape`, saia da sessão e entre de novo
antes de usar o drive.

Para abrir: **TARtoTAPE** no menu de aplicativos, ou `tartotape` no Terminal.

## Atualizações

O programa não se atualiza sozinho. Ao abrir, no máximo uma vez por dia, ele consulta a
página de versões no GitHub e, se houver uma versão mais nova, mostra um aviso no topo da
janela com o link; não baixa nem instala nada, e sem internet não avisa nada. Dá para
desligar essa consulta em **Configurações**. Pelo Terminal: `tartotape versao --verificar`.

Para atualizar, baixe a versão nova e rode `bash instalar.sh` de novo: ele substitui a
instalação anterior. Os trabalhos já gravados e as configurações ficam como estão. A versão
instalada aparece na aba **Configurações** e em `tartotape --version`.

---

## Como usar

### Gravar uma fita

1. Coloque a fita no drive e abra o programa.
2. Na aba **Gravar**, escolha a **pasta matriz** (a pasta que vai para a fita) e digite a
   **identificação da fita** (por exemplo `lto_001`).
3. **Checar drive e fita** mostra o drive, o cartucho e se a fita está vazia, com dados ou
   invalidada. Mostra também o uso da fita (vida útil restante, número de cargas e o total
   já gravado e lido nela) e os alertas do próprio drive (TapeAlert), como pedido de
   limpeza ou problema na mídia.
4. **1. Checar pasta** examina nomes, estrutura, links e tamanho (limite de 80% da fita).
   Bloqueios impedem a gravação; avisos não. A estrutura esperada é a da entrega:
   `<título>_preservacao`, `<título>_exibicao`, `legendas` e `recursos_de_acessibilidade`
   (com `audiodescricao`, `legendas_descritivas` e `libras`). A checagem também mede a
   velocidade de leitura da origem (avisa se o disco estiver numa porta USB 2 ou lento
   demais para o drive) e mostra o tempo previsto de hash, gravação e verificação, com a
   hora de término. Arquivos e pastas de sistema (`.DS_Store`, `._*`, `Thumbs.db`,
   `.Trashes` e afins) ficam de fora da fita e do manifesto; a checagem lista o que ficou
   de fora. A lista pode ser editada ou desligada em **Configurações**.
5. **2. Gravar e verificar** pede que você digite a identificação da fita para confirmar.
   Se a fita já tiver dados, pede de novo antes de gravar por cima. Se o drive tiver um
   alerta crítico, a gravação não começa sem a sua confirmação.
6. O programa calcula o SHA-256 de cada arquivo, grava, rebobina, lê a fita inteira e
   compara. O resultado é **PASS** ou **FAIL**. Se algum arquivo da pasta mudar ou sumir
   durante a gravação, o programa avisa na hora e o resultado é FAIL, com a lista dos
   arquivos. Ao terminar uma operação longa, o programa
   mostra uma notificação do sistema e toca um som (os dois podem ser desligados em
   **Configurações**).

Só entregue uma fita com **PASS**. Se a gravação for cancelada ou falhar, a fita fica com
um TAR incompleto: use **Invalidar a fita**, para que ela não seja confundida com uma boa.
Para invalidar, o programa pede que você digite a palavra INVALIDAR.

Toda operação longa mostra porcentagem, velocidade, tempo restante e hora de término
(gravar, verificar, listar, restaurar e a checagem da pasta); rebobinar, ejetar e
invalidar mostram o tempo decorrido.

**Memória intermediária** (em **Configurações**, desligada por padrão): guarda 1, 2 ou 4 GiB
entre o tar e o drive, para a fita não parar e voltar quando a origem lê aos trancos (muitos
arquivos pequenos, disco lento). Use se o aviso de origem lenta aparecer. O relatório diz
quantas vezes a memória esvaziou.

**Formatos extras** (em **Configurações**, desligados por padrão): além do manifesto SHA-256,
que continua sendo a base da verificação, o programa pode gravar `manifesto_md5.txt` (no
formato do `md5sum`) e os metadados técnicos `metadados_tecnicos.txt` e `.json` (codec,
resolução, taxa de quadros, duração e canais de áudio de cada vídeo e áudio, pelo
`mediainfo`). Eles vão na raiz da pasta matriz, junto do manifesto, e a folha de leitura
traz um resumo dos metadados.

O manifesto `manifesto_sha256.txt` é gravado dentro da pasta matriz e vai junto na fita
(dá para desligar essa opção). Fora isso, o programa só lê a pasta de origem.

### O que o programa confere

- drive pronto, fita sem proteção contra gravação, do tipo esperado (LTO-9) e com uma
  única partição (fita usada com LTFS precisa ser reformatada);
- compressão do drive desligada;
- criptografia: o drive não está criptografando e a fita não tem blocos criptografados;
- alertas do drive (TapeAlert): alerta crítico pede confirmação antes de gravar;
- na leitura de volta: todos os arquivos do manifesto estão na fita, com o mesmo SHA-256,
  e não há nada a mais nem a menos.

### Ler, listar e restaurar

Na aba **Ler / Restaurar**: verificar uma fita contra um manifesto, listar o conteúdo,
restaurar para uma pasta vazia (e conferir contra o manifesto), rebobinar, ejetar, salvar
um diagnóstico do drive (só leitura) e exportar de novo o dossiê de um trabalho.

Para ler a fita sem o programa, bastam os comandos da folha de leitura:

```
mt -f /dev/nst0 rewind
mt -f /dev/nst0 setblk 0
tar -b 512 -xvf /dev/nst0
```

### Biblioteca

A aba **Biblioteca** mostra todas as gravações guardadas na pasta de trabalhos: projeto,
fita, data, situação, tamanho, número do cartucho, vida útil da fita e para onde foi
entregue. A situação diz se a fita vale: **válida**, **regravada depois** (o mesmo cartucho
foi gravado de novo), **invalidada**, **FAIL** ou **incompleta**. Dali dá para abrir a pasta,
a folha de leitura, o relatório e o dossiê, ver o histórico de cada cartucho e anotar a
entrega (destino, data e observação, guardados no próprio trabalho). A busca responde
“em qual fita está este arquivo?”: digite parte do nome ou do caminho (`*` e `?` valem como
curingas). A Biblioteca não usa o drive.

### Documentos de cada trabalho

- `folha_de_leitura.txt` e `.pdf`: especificações para quem vai ler a fita;
- `relatorio.txt` e `.csv`: resultado, arquivo por arquivo, com a velocidade da origem, os
  alertas do drive e os erros corrigidos na gravação e na verificação;
- `manifesto_sha256.txt` e `indice_da_fita.txt`;
- `saude_do_drive.txt`: alertas e contadores de erro do drive antes e depois;
- `dossie_<trabalho>.txt` e `.pdf`: tudo num documento só, para arquivo;
- `deixados_de_fora.txt` e `origem_alterada.txt`, quando houver: o que o filtro deixou de
  fora e o que mudou na origem durante a gravação;
- `log.txt`: todos os comandos executados e suas saídas.

### Idiomas

Português e inglês, com dois ajustes independentes em **Configurações**: o idioma da
interface e o idioma dos documentos. A folha que vai para a Cinemateca deve ficar em
português.

### Modo sem fita

Em **Configurações**, qualquer caminho que não seja um drive de fita é tratado como um
arquivo comum. Serve para ensaiar o fluxo inteiro sem ocupar o drive.

## Pelo Terminal

```bash
tartotape checar /caminho/pasta_matriz
```

```bash
tartotape gravar /caminho/pasta_matriz --fita lto_001 --dispositivo /dev/nst0 --fita-real
```

```bash
tartotape verificar --dispositivo /dev/nst0 --manifesto /caminho/manifesto_sha256.txt
```

```bash
tartotape listar --dispositivo /dev/nst0
```

```bash
tartotape restaurar /caminho/pasta_vazia --dispositivo /dev/nst0
```

```bash
tartotape invalidar --dispositivo /dev/nst0 --fita-real
```

```bash
tartotape folha /caminho/do/trabalho
```

```bash
tartotape biblioteca
```

```bash
tartotape buscar "nome_do_arquivo"
```

```bash
tartotape entrega /caminho/do/trabalho --para "Cinemateca Brasileira"
```

```bash
tartotape diagnostico --dispositivo /dev/nst0
```

```bash
tartotape dossie /caminho/do/trabalho --saida /caminho/arquivo
```

```bash
tartotape versao --verificar
```

Gravar em fita de verdade exige `--fita-real`, e `--sobrescrever` se a fita tiver dados.
Com alerta crítico do drive, a gravação só segue com `--ignorar-alertas`.
`--extra md5` e `--extra metadados` gravam os formatos extras; `--memoria 1` (ou 2, 4; 0 = desligada, o padrão) liga
a memória intermediária; `--sem-filtro` grava também os
arquivos de sistema e `--excluir PADRAO` deixa mais nomes de fora. `invalidar` pede que
você digite INVALIDAR; `folha` gera de novo a folha de leitura em PDF. Durante gravar,
verificar, listar, restaurar e invalidar o computador não entra em suspensão.
`tartotape <comando> --help` mostra todas as opções.

## Onde ficam os arquivos

- Trabalhos (documentos de cada gravação): `Documentos/TARtoTAPE/<fita>_<data>_<hora>/`
- Programa instalado: `~/.local/share/tartotape/` (com este guia e a licença)
- Ambiente da interface gráfica: `~/.venvs/lto-tar/`
- Configurações: `~/.config/LTO-TAR/`

## Requisitos

- Ubuntu 24.04 ou mais novo (ou outro Linux com Python 3.10+, GNU tar, mt-st e sg3-utils; mediainfo para os metadados técnicos)
- Drive de fita LTO ligado por SAS e visto pelo sistema como `/dev/nst0`
- Usuário no grupo `tape`
- Espaço em disco só para os documentos do trabalho (a verificação não extrai a fita)

## Licenças e privacidade

O programa é software livre, sob a GNU Affero General Public License versão 3 ou (à sua
escolha) qualquer versão posterior: você pode usar, estudar, modificar e redistribuir
nos termos dessa licença. O código-fonte de cada versão é publicado junto com ela, na
página de versões (arquivo `tar-to-tape-<versão>-source.zip`), e o texto da licença está no
arquivo `LICENSE`, ao lado deste guia.

O pacote não inclui software de terceiros. O instalador baixa a PySide6 (Qt for Python,
licença LGPL-3.0) e instala os pacotes do sistema `tar`, `mt-st`, `sg3-utils`, `lsscsi`,
`stenc` e `mediainfo`, cada um sob a sua própria licença.

O programa não coleta nem envia dados pessoais ou os seus arquivos. O único acesso à
internet é a consulta de versão nova (no máximo uma vez por dia, ao abrir): um pedido à
página pública de versões no GitHub, que informa só a versão instalada. Dá para desligar em
**Configurações**.

## Termos de uso e marcas

O programa é gratuito e fornecido como está, sem garantia de qualquer tipo, expressa ou
implícita; o uso é por sua conta e risco. O resultado PASS diz que a fita, lida de volta
neste drive, confere com a origem; ele não garante a aceitação da entrega por terceiros
nem a conservação da fita. Guarde sempre outra cópia do material. Use o programa só com
material que você tem o direito de usar.

Os nomes de empresas, produtos e formatos citados neste guia e no programa pertencem aos
seus donos e aparecem só para dizer com o que o programa funciona. O programa é um projeto
independente, sem vínculo, certificação ou endosso desses donos nem da Cinemateca
Brasileira.

## Apoie

Gostou do programa? Você pode apoiar o desenvolvimento com um café:
https://buymeacoffee.com/guidelamuta (o link também está na aba Configurações). É
opcional: o programa é e continua gratuito.
