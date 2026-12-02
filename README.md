# Onda Apps

Ferramentas de finalização da **Onda Finalização** para macOS.
*Post-production finishing tools by Onda Finalização, for macOS.*

| App | O que faz | Requisitos |
|---|---|---|
| [DCP Tools](dcp-tools/) | Prepara a acessibilidade do DCP: a janela de Libras no canal 15 (ISDCF Doc 13) e legendas .srt/.vtt em XML SMPTE. | Mac com chip Apple · macOS 13 ou mais novo |
| [DCP Validator](dcp-validator/) | Testa um DCP pronto com mais de 40 verificações e gera um relatório em PDF. | Mac com chip Apple · macOS 13 ou mais novo |
| [DCP-o-matic Player Patcher](dcpomatic-acessibilidade/) | Acrescenta Libras e audiodescrição ao DCP-o-matic 2 Player. | Mac com chip Apple (macOS 11+) ou Intel (macOS 13+) |
| [DVD Digitizer](dvd-digitizer/) | Digitaliza e arquiva DVDs: MP4 para assistir ou master em ProRes/FFV1, com NTSC/PAL e 3:2 detectados sozinho. | Mac com chip Apple · macOS 14 ou mais novo (motores opcionais: macOS 15; super-resolução da Apple: macOS 26) |
| [XML Conformer](xml-conformer/) | Converte timelines do Premiere, Final Cut, Avid, Resolve e EDL num XML que o DaVinci Resolve importa sem errar escala, velocidade e transições. | Mac com chip Apple · macOS 14 ou mais novo |

| App | What it does | Requirements |
|---|---|---|
| [DCP Tools](dcp-tools/) | Prepares DCP accessibility: the sign language window for channel 15 (ISDCF Doc 13) and .srt/.vtt subtitles as SMPTE XML. | Apple silicon Mac · macOS 13 or later |
| [DCP Validator](dcp-validator/) | Tests a finished DCP with more than 40 checks and writes a PDF report. | Apple silicon Mac · macOS 13 or later |
| [DCP-o-matic Player Patcher](dcpomatic-acessibilidade/) | Adds sign language and audio description to the DCP-o-matic 2 Player. | Apple silicon (macOS 11+) or Intel (macOS 13+) Mac |
| [DVD Digitizer](dvd-digitizer/) | Digitizes and archives DVDs: MP4 for viewing or a ProRes/FFV1 master, with NTSC/PAL and 3:2 detected automatically. | Apple silicon Mac · macOS 14 or later (optional engines: macOS 15; Apple super resolution: macOS 26) |
| [XML Conformer](xml-conformer/) | Converts Premiere, Final Cut, Avid, Resolve and EDL timelines into an XML that DaVinci Resolve imports without getting scale, speed and transitions wrong. | Apple silicon Mac · macOS 14 or later |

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

## Apoie / Support

Os apps são gratuitos. Se eles ajudam no seu trabalho, você pode apoiar o desenvolvimento com um café:
[buymeacoffee.com/guidelamuta](https://buymeacoffee.com/guidelamuta) (DCP Tools, DCP Validator, DVD Digitizer e
XML Conformer). O DCP-o-matic Player Patcher funciona sobre o DCP-o-matic, que é gratuito e feito por
voluntários: para ele, apoie o autor do Player em [dcpomatic.com/donate](https://dcpomatic.com/donate).

*The apps are free. If they help your work, you can support their development with a coffee:
[buymeacoffee.com/guidelamuta](https://buymeacoffee.com/guidelamuta) (DCP Tools, DCP Validator, DVD Digitizer and
XML Conformer). DCP-o-matic Player Patcher builds on DCP-o-matic, which is free and made by volunteers: for it,
support the Player's author at [dcpomatic.com/donate](https://dcpomatic.com/donate).*

## Licenças / Licences

Cada app traz, em **Ajuda → Licenças de terceiros**, os textos de licença do software de terceiros que vai
dentro dele (Sparkle, Python e bibliotecas). O FFmpeg e os motores do DVD Digitizer são baixados à parte,
com as licenças, e o código-fonte das partes GPL/LGPL está publicado na Release
[componentes](https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes). O plugin do
DCP-o-matic Player Patcher é GPL 2.0 ou posterior, com o código-fonte publicado junto de cada versão. Os
apps não coletam dados pessoais.

*Each app lists, in **Help → Third-Party Licences**, the licence texts of the third-party software inside it.
FFmpeg and the DVD Digitizer engines are downloaded separately with their licences, and the source of the
GPL/LGPL parts is published in the [componentes](https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes)
release. The DCP-o-matic Player Patcher plugin is GPL 2.0 or later, with its source published with each
release. The apps do not collect personal data.*

Este repositório não tem código-fonte. / *This repository has no source code.*
