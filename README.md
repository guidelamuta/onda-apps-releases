# Onda Apps

Ferramentas de finalização da **Onda Finalização** para macOS.
*Post-production finishing tools by Onda Finalização, for macOS.*

| App | O que faz |
|---|---|
| [DCP Tools](dcp-tools/) | Prepara a acessibilidade do DCP: a janela de Libras no canal 15 (ISDCF Doc 13) e legendas .srt/.vtt em XML SMPTE. |
| [DCP Validator](dcp-validator/) | Testa um DCP pronto com mais de 40 verificações e gera um relatório em PDF. |
| [DCP-o-matic Patch Acessibilidade](dcpomatic-acessibilidade/) | Acrescenta Libras e audiodescrição ao DCP-o-matic 2 Player. |
| [DVD Digitizer](dvd-digitizer/) | Digitaliza e arquiva DVDs: MP4 para assistir ou master em ProRes/FFV1, com NTSC/PAL e 3:2 detectados sozinho. |
| [XML Conformer](xml-conformer/) | Converte timelines do Premiere, Final Cut, Avid, Resolve e EDL num XML que o DaVinci Resolve importa sem errar escala, velocidade e transições. |

| App | What it does |
|---|---|
| [DCP Tools](dcp-tools/) | Prepares DCP accessibility: the sign language window for channel 15 (ISDCF Doc 13) and .srt/.vtt subtitles as SMPTE XML. |
| [DCP Validator](dcp-validator/) | Tests a finished DCP with more than 40 checks and writes a PDF report. |
| [DCP-o-matic Patch Acessibilidade](dcpomatic-acessibilidade/) | Adds sign language and audio description to the DCP-o-matic 2 Player. |
| [DVD Digitizer](dvd-digitizer/) | Digitizes and archives DVDs: MP4 for viewing or a ProRes/FFV1 master, with NTSC/PAL and 3:2 detected automatically. |
| [XML Conformer](xml-conformer/) | Converts Premiere, Final Cut, Avid, Resolve and EDL timelines into an XML that DaVinci Resolve imports without getting scale, speed and transitions wrong. |

## Instalar / Install

Baixe o `.dmg` em [Releases](https://github.com/guidelamuta/onda-apps-releases/releases), abra e arraste o app para
**Applications**. Cada `.dmg` traz o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).

*Download the `.dmg` from [Releases](https://github.com/guidelamuta/onda-apps-releases/releases), open it and drag the app
into **Applications**. Each `.dmg` includes the Portuguese (`LEIA-ME.md`) and English
(`README-EN.md`) guides.*

## Atualizações / Updates

Os apps se atualizam sozinhos: procuram versão nova uma vez por dia (ou pelo menu do app →
*Verificar atualizações…*). Cada atualização é assinada (EdDSA), e o app só instala o que tiver a
assinatura da Onda. A pasta de cada app tem o `appcast.xml` que ele consulta.

*The apps update themselves: they look for a new version once a day (or from the app menu →
Check for Updates…). Every update is signed (EdDSA) and the app only installs what carries Onda's
signature. Each app's folder holds the `appcast.xml` it checks.*

Este repositório não tem código-fonte. / *This repository has no source code.*
