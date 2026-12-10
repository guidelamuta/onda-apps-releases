# TAR to TAPE — histórico de versões / version history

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

- Primeira versão pública do TAR to TAPE, para Linux.
- Grava uma pasta em fita LTO como um único TAR padrão (POSIX), sem compressão e sem criptografia.
- Confere a pasta, o drive e a fita antes de gravar; depois lê a fita inteira e compara o SHA-256 de cada arquivo.
- Gera a folha de leitura, o relatório e um dossiê completo (texto e PDF) de cada gravação.
- Interface e documentos em português ou inglês, escolhidos separadamente.
- Testado em um drive LTO-9 IBM ULTRIUM-HH9.
- Esta é a **2026.12.9**, de 9 de dezembro de 2026.

- *First public version of TAR to TAPE, for Linux.*
- *Writes a folder to LTO tape as a single standard (POSIX) TAR, with no compression and no encryption.*
- *Checks the folder, the drive and the tape before writing; then reads the whole tape and compares the SHA-256 of every file.*
- *Produces the reading sheet, the report and a full dossier (text and PDF) for each write.*
- *Interface and documents in Portuguese or English, chosen separately.*
- *Tested on an IBM ULTRIUM-HH9 LTO-9 drive.*
- *This is **2026.12.9**, from December 9, 2026.*


