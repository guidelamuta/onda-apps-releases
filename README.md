# Onda Apps

Ferramentas de finalização para macOS: DCP, acessibilidade, DVD, conformação de
timelines, QC de entregas, créditos rolando e a ficha técnica de mídia. Gratuitas, com atualização automática.
E, para Linux, a gravação de arquivos em fita LTO.

[English](README-EN.md)

| | App | O que faz | Requisitos |
|---|---|---|---|
| <img src="assets/better-info-icone.png" width="40" alt=""> | [BetterInfo](better-info/README.md) | A ficha técnica de qualquer arquivo de mídia: resumo, comparação entre arquivos, loudness e relatório em PDF, sobre a MediaInfoLib. | Mac com chip Apple · macOS 13 (Ventura) ou mais novo |
| <img src="assets/dcp-tools-icone.png" width="40" alt=""> | [DCP Tools](dcp-tools/README.md) | Prepara a acessibilidade do DCP: a janela de Libras no canal 15 (ISDCF Doc 13), a audiodescrição no canal 8 e legendas .srt/.vtt/.ass/.scc/.stl em XML SMPTE, com Verificar e Conferir. | Mac com chip Apple · macOS 13 (Ventura) ou mais novo |
| <img src="assets/dcp-validator-icone.png" width="40" alt=""> | [DCP Validator](dcp-validator/README.md) | Testa um DCP pronto com mais de 40 verificações e gera um relatório em PDF. | Mac com chip Apple · macOS 13 (Ventura) ou mais novo |
| <img src="assets/dcpomatic-acessibilidade-icone.png" width="40" alt=""> | [DCP-o-matic Player Patcher](dcpomatic-acessibilidade/README.md) | Acrescenta Libras e audiodescrição ao DCP-o-matic 2 Player. | Mac com chip Apple (macOS 11+) ou Intel (macOS 13+) |
| <img src="assets/dvd-digitizer-icone.png" width="40" alt=""> | [DVD Digitizer](dvd-digitizer/README.md) | Digitaliza e arquiva DVDs: MP4 para assistir ou master em ProRes/FFV1, com NTSC/PAL e 3:2 detectados sozinho. | Mac com chip Apple · macOS 14 (Sonoma) ou mais novo (motores opcionais: macOS 15) |
| <img src="assets/quality-control-icone.png" width="40" alt=""> | [QC Validator](quality-control/README.md) | Confere entregas de cinema e TV, aponta erros e pontos de atenção e gera o relatório e o certificado de validação em PDF. | Mac com chip Apple · macOS 13 (Ventura) ou mais novo |
| <img src="assets/rolling-creator-icone.png" width="40" alt=""> | [Rolling Creator](rolling-creator/README.md) | Créditos finais rolando sem tremer a partir de uma imagem alta: sugere as velocidades com menos batimento ou acerta um tempo fixo e gera o ProRes. | Mac com chip Apple · macOS 13 (Ventura) ou mais novo |
| <img src="assets/tar-to-tape-icone.png" width="40" alt=""> | [TARtoTAPE](tar-to-tape/README.md) | Grava uma pasta em fita LTO como um único arquivo TAR padrão, confere a fita lendo-a de volta e gera a folha de leitura. | Linux (Ubuntu 24.04 ou mais novo) · drive de fita LTO (testado em LTO-9, IBM ULTRIUM-HH9, SAS) |
| <img src="assets/xml-conformer-icone.png" width="40" alt=""> | [XML Conformer](xml-conformer/README.md) | Converte timelines do Premiere, Final Cut, Avid, Resolve e EDL num XML que o DaVinci Resolve importa sem errar escala, velocidade e transições. | Mac com chip Apple · macOS 14 (Sonoma) ou mais novo |

## Instalar

1. Baixe o `.dmg` na página do app (ou em [Releases](https://github.com/guidelamuta/onda-apps-releases/releases)), abra e arraste o app para **Applications**.
   Cada `.dmg` traz o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
2. **Primeira abertura (app não verificado pela Apple).** Os apps não têm a assinatura paga da Apple, então na
   primeira vez o macOS bloqueia com um aviso de que não pode verificar o desenvolvedor. Para liberar:
   - **macOS 15 (Sequoia) ou mais novo:** tente abrir o app uma vez e feche o aviso. Vá em
     **Ajustes do Sistema → Privacidade e Segurança**, role até o fim e clique em **Abrir Mesmo Assim** ao lado
     do nome do app. Confirme com **Abrir** (e a senha do Mac, se pedir).
   - **macOS 14 (Sonoma) ou anterior:** clique com o **botão direito** no app em Applications → **Abrir** → **Abrir**.
   - **Ou, de uma vez, pelo Terminal** (troque pelo nome do app):
     ```
     xattr -dr com.apple.quarantine "/Applications/DCP Tools.app"
     ```
   Isso só é preciso uma vez. Depois o app abre normal, e as atualizações chegam sem esse aviso.

O **TARtoTAPE** é para Linux e se instala de outro jeito (`bash instalar.sh`): veja a [página dele](tar-to-tape/README.md).

## Atualizações

Os apps se atualizam sozinhos: procuram versão nova uma vez por dia (ou pelo menu do app →
*Verificar atualizações…*). Cada atualização é assinada (EdDSA), e o app só instala o que tiver a assinatura
da Onda. A pasta de cada app tem o `appcast.xml` que ele consulta e o histórico de versões.

O TARtoTAPE (Linux) não se atualiza sozinho: ele só avisa quando há versão nova; baixe-a e rode `bash instalar.sh` de novo.

## Apoie

Os apps são gratuitos. Se eles ajudam no seu trabalho, você pode apoiar o desenvolvimento com um café:
[buymeacoffee.com/guidelamuta](https://buymeacoffee.com/guidelamuta) (BetterInfo, DCP Tools, DCP Validator, DVD Digitizer, QC Validator, Rolling Creator, TARtoTAPE e XML Conformer). O DCP-o-matic
Player Patcher funciona sobre o DCP-o-matic, que é gratuito e feito por voluntários: para ele, apoie o autor do
Player em [dcpomatic.com/donate](https://dcpomatic.com/donate).

## Problemas e sugestões

Abra uma [issue](https://github.com/guidelamuta/onda-apps-releases/issues/new/choose) dizendo o app, a versão, o macOS e o que aconteceu.

## Licenças

Os apps são software livre, sob a [GNU Affero General Public License versão 3](LICENSE) ou (a seu critério) qualquer
versão posterior: você pode usá-los, estudá-los, modificá-los e redistribuí-los nos termos dessa licença. O
código-fonte de cada versão vai publicado junto dela, na página de Releases (arquivo `…-source.zip`). Cada app
traz, em **Ajuda → Licenças**, a licença dele e os textos de licença do software de terceiros que vai dentro
dele. O FFmpeg, os motores do DVD Digitizer e o Whisper do QC Validator (MIT) são baixados à parte, com as
licenças, e o código-fonte deles está publicado na Release [componentes](https://github.com/guidelamuta/onda-apps-releases/releases/tag/componentes). O plugin do DCP-o-matic Player
Patcher é GPL 2.0 ou posterior, com o código-fonte publicado junto de cada versão. Os apps não coletam dados
pessoais; ao baixar e procurar atualizações, o acesso é ao GitHub, sob a política de privacidade dele.

## Termos de uso e marcas

Os apps são gratuitos e fornecidos como estão, sem garantia de nenhum tipo, expressa ou implícita; o uso é
por conta e risco de quem usa. Relatórios, validações e certificados gerados pelos apps são conferências
técnicas de apoio: não substituem o QC da plataforma de destino, a revisão de quem entrega nem laudos
exigidos por norma, e a conferência final de cada entrega é de responsabilidade de quem a faz. Os direitos
sobre os filmes, discos e arquivos processados são dos seus donos: use os apps só com material que você
tem o direito de usar.

DaVinci Resolve é marca da Blackmagic Design; Premiere Pro, da Adobe; Final Cut Pro, Mac, macOS e ProRes,
da Apple; Avid e Media Composer, da Avid Technology; DVD, Netflix, Dolby e os demais nomes de empresas,
produtos e formatos citados pertencem aos seus donos e aparecem só para dizer com o que os apps trabalham.
Os apps são projetos independentes, sem afiliação, certificação ou endosso desses donos nem do projeto
DCP-o-matic.
