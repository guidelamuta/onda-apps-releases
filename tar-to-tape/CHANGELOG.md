# TARtoTAPE — histórico de versões / version history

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


