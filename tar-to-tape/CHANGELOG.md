# TARtoTAPE — histórico de versões / version history

## 2026.12.15 — 2026-12-15

- Nova aba Biblioteca: todas as gravações desta máquina com a situação de cada uma (válida, regravada depois, invalidada, FAIL), o cartucho, a vida útil e a entrega anotada, mais a busca “em qual fita está este arquivo?”.
- Formatos extras à escolha: manifesto MD5, além do SHA-256, e metadados técnicos dos vídeos e áudios pelo mediainfo (txt e json na fita, resumo na folha de leitura e no dossiê).
- Filtro de arquivos de sistema, ligado por padrão: `.DS_Store`, `._*`, `Thumbs.db` e semelhantes ficam fora da fita, e a lista do que ficou de fora vai para a pasta do trabalho.
- Memória intermediária opcional (1, 2 ou 4 GiB) para quando a origem é mais lenta que o drive.
- Porcentagem, velocidade e tempo restante também ao verificar, listar e restaurar.
- Se algum arquivo da pasta mudar, sumir ou aparecer durante a gravação, o resultado é FAIL, com a lista em `origem_alterada.txt`.
- Linha de comando completa: invalidar, folha, biblioteca, buscar e entrega. Durante gravar, verificar, listar, restaurar e invalidar o computador não entra em suspensão.
- Invalidar a fita pela interface marca a gravação daquele cartucho, mesmo de outro dia. A confirmação para sobrescrever vale só para o cartucho que você viu.
- O instalador agora instala também o mediainfo.
- Testado no drive LTO-9 real: gravação, verificação, restauração e leitura à mão com tar e sha256sum.
- Esta é a **2026.12.15**, de 15 de dezembro de 2026.

- *New Library tab: every write made on this machine with its status (valid, rewritten later, invalidated, FAIL), the cartridge, its remaining life and the recorded delivery, plus a “which tape holds this file?” search.*
- *Optional extra formats: an MD5 manifest in addition to SHA-256, and technical metadata for video and audio from mediainfo (txt and json on the tape, a summary on the reading sheet and in the dossier).*
- *System-file filter, on by default: `.DS_Store`, `._*`, `Thumbs.db` and the like stay off the tape, and the list of what was left out goes in the job folder.*
- *Optional memory buffer (1, 2 or 4 GiB) for when the source is slower than the drive.*
- *Percentage, speed and time remaining also when verifying, listing and restoring.*
- *If any file in the folder changes, disappears or appears during the write, the result is FAIL, with the list in `origem_alterada.txt`.*
- *Complete command line: invalidar, folha, biblioteca, buscar and entrega. While writing, verifying, listing, restoring and invalidating, the computer does not go to sleep.*
- *Invalidating the tape from the interface marks that cartridge's write, even one from another day. The overwrite confirmation only applies to the cartridge you saw.*
- *The installer now also installs mediainfo.*
- *Tested on the real LTO-9 drive: writing, verification, restoring and reading by hand with tar and sha256sum.*
- *This is **2026.12.15**, from December 15, 2026.*

## 2026.12.11 — 2026-12-11

- Com a interface em português, os botões das janelas de confirmação aparecem como Sim e Não.
- A folha de leitura informa o tipo de fita que o drive reconheceu (por exemplo, LTO-9), em vez de um valor fixo.
- Ao restaurar uma fita, o programa confere antes se há espaço livre no destino, pelo tamanho registrado na gravação daquele cartucho, e avisa claramente se o espaço acabar.
- Se o disco da pasta de trabalhos encher durante a gravação, o programa não fica mais parado.
- Quando a fita já tem dados e a sobrescrita não é confirmada, não sobra mais uma pasta de trabalho com erro.
- Captura de tela nova na página.
- Esta é a **2026.12.11**, de 11 de dezembro de 2026.

- *With the interface in Portuguese, the buttons in confirmation windows show as Sim and Não.*
- *The reading sheet states the tape type the drive recognised (for example, LTO-9) instead of a fixed value.*
- *When restoring a tape, the program first checks for free space at the destination, using the size recorded when that cartridge was written, and says clearly if space runs out.*
- *If the jobs folder's disk fills up during a write, the program no longer stalls.*
- *When the tape already has data and overwriting is not confirmed, no job folder with an error is left behind.*
- *New screenshot on the page.*
- *This is **2026.12.11**, from December 11, 2026.*

## 2026.12.9-4 — 2026-12-09

- Invalidar a fita ficou mais seguro: o botão foi afastado dos outros, pede que você digite a palavra INVALIDAR e alerta quando a última gravação deu PASS. O trabalho passa a constar como fita invalidada.
- Checar drive e fita agora mostra o uso da fita: vida útil restante, número de cargas e o total já gravado e lido.
- Exportar o dossiê ficou mais simples: escolha o trabalho em uma lista e depois a pasta de destino.
- Cancelar durante as checagens finais, logo antes de gravar, não toca mais na fita.
- O dossiê é gerado mesmo com nomes de arquivo incomuns, e a folha de leitura inclui o manifesto no tamanho do conteúdo.
- Ao atualizar, o instalador mantém a biblioteca gráfica já instalada.
- Esta é a **2026.12.9-4**, de 9 de dezembro de 2026.

- *Invalidating a tape is safer: the button was moved away from the others, asks you to type the word INVALIDATE and warns when the last write was PASS. The job is then recorded as an invalidated tape.*
- *Check drive and tape now shows the tape usage: useful life remaining, number of loads and the total written and read so far.*
- *Exporting the dossier is simpler: pick the job from a list, then the destination folder.*
- *Cancelling during the final checks, right before writing, no longer touches the tape.*
- *The dossier is created even with unusual file names, and the reading sheet includes the manifest in the content size.*
- *When updating, the installer keeps the graphics library already installed.*
- *This is **2026.12.9-4**, from December 9, 2026.*

## 2026.12.9 — 2026-12-09

- Primeira versão pública do TARtoTAPE, para Linux.
- Grava uma pasta em fita LTO como um único TAR padrão (POSIX), sem compressão e sem criptografia.
- Confere a pasta, o drive e a fita antes de gravar; depois lê a fita inteira e compara o SHA-256 de cada arquivo.
- Gera a folha de leitura, o relatório e um dossiê completo (texto e PDF) de cada gravação.
- Interface e documentos em português ou inglês, escolhidos separadamente.
- Testado em um drive LTO-9 IBM ULTRIUM-HH9.
- Esta é a **2026.12.9**, de 9 de dezembro de 2026.

- *First public version of TARtoTAPE, for Linux.*
- *Writes a folder to LTO tape as a single standard (POSIX) TAR, with no compression and no encryption.*
- *Checks the folder, the drive and the tape before writing; then reads the whole tape and compares the SHA-256 of every file.*
- *Produces the reading sheet, the report and a full dossier (text and PDF) for each write.*
- *Interface and documents in Portuguese or English, chosen separately.*
- *Tested on an IBM ULTRIUM-HH9 LTO-9 drive.*
- *This is **2026.12.9**, from December 9, 2026.*


