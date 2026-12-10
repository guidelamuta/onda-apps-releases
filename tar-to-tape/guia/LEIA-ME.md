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
`mt-st`, `sg3-utils`, `lsscsi`, `stenc`), coloca o usuário no grupo `tape`, baixa a
PySide6 (interface gráfica) num ambiente só do programa e copia o programa para
`~/.local/share/tartotape`. Ele não toca no drive nem em fita.

Se o instalador avisar que adicionou você ao grupo `tape`, saia da sessão e entre de novo
antes de usar o drive.

Para abrir: **TARtoTAPE** no menu de aplicativos, ou `tartotape` no Terminal.

## Atualizações

O programa não se atualiza sozinho e não acessa a internet. Para atualizar, baixe a versão
nova e rode `bash instalar.sh` de novo: ele substitui a instalação anterior. Os trabalhos
já gravados e as configurações ficam como estão. A versão instalada aparece na aba
**Configurações** e em `tartotape --version`.

---

## Como usar

### Gravar uma fita

1. Coloque a fita no drive e abra o programa.
2. Na aba **Gravar**, escolha a **pasta matriz** (a pasta que vai para a fita) e digite a
   **identificação da fita** (por exemplo `lto_001`).
3. **Checar drive e fita** mostra o drive, o cartucho e se a fita está vazia, com dados ou
   invalidada. Mostra também o uso da fita: vida útil restante, número de cargas e o total
   já gravado e lido nela.
4. **1. Checar pasta** examina nomes, estrutura, links e tamanho (limite de 80% da fita).
   Bloqueios impedem a gravação; avisos não.
5. **2. Gravar e verificar** pede que você digite a identificação da fita para confirmar.
   Se a fita já tiver dados, pede de novo antes de gravar por cima.
6. O programa calcula o SHA-256 de cada arquivo, grava, rebobina, lê a fita inteira e
   compara. O resultado é **PASS** ou **FAIL**.

Só entregue uma fita com **PASS**. Se a gravação for cancelada ou falhar, a fita fica com
um TAR incompleto: use **Invalidar a fita**, para que ela não seja confundida com uma boa.
Para invalidar, o programa pede que você digite a palavra INVALIDAR.

O manifesto `manifesto_sha256.txt` é gravado dentro da pasta matriz e vai junto na fita
(dá para desligar essa opção). Fora isso, o programa só lê a pasta de origem.

### O que o programa confere

- drive pronto, fita sem proteção contra gravação, do tipo esperado (LTO-9) e com uma
  única partição (fita usada com LTFS precisa ser reformatada);
- compressão do drive desligada;
- criptografia: o drive não está criptografando e a fita não tem blocos criptografados;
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

### Documentos de cada trabalho

- `folha_de_leitura.txt` e `.pdf`: especificações para quem vai ler a fita;
- `relatorio.txt` e `.csv`: resultado, arquivo por arquivo;
- `manifesto_sha256.txt` e `indice_da_fita.txt`;
- `saude_do_drive.txt`: alertas e contadores de erro do drive antes e depois;
- `dossie_<trabalho>.txt` e `.pdf`: tudo num documento só, para arquivo;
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
tartotape diagnostico --dispositivo /dev/nst0
```

```bash
tartotape dossie /caminho/do/trabalho --saida /caminho/arquivo
```

Gravar em fita de verdade exige `--fita-real`, e `--sobrescrever` se a fita tiver dados.
`tartotape <comando> --help` mostra todas as opções.

## Onde ficam os arquivos

- Trabalhos (documentos de cada gravação): `Documentos/TARtoTAPE/<fita>_<data>_<hora>/`
- Programa instalado: `~/.local/share/tartotape/` (com este guia e a licença)
- Ambiente da interface gráfica: `~/.venvs/lto-tar/`
- Configurações: `~/.config/LTO-TAR/`

## Requisitos

- Ubuntu 24.04 ou mais novo (ou outro Linux com Python 3.10+, GNU tar, mt-st e sg3-utils)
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
licença LGPL-3.0) e instala os pacotes do sistema `tar`, `mt-st`, `sg3-utils`, `lsscsi` e
`stenc`, cada um sob a sua própria licença.

O programa não coleta nem envia dados pessoais ou os seus arquivos, e não acessa a
internet.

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
