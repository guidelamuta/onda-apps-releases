<img src="../assets/quality-control-icone.png" width="96" align="right" alt="">

# QC Validator


**Confere entregas de cinema e TV, aponta erros e pontos de atenção e gera o relatório e o certificado de validação em PDF.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![QC Validator](../assets/quality-control.png)

## Recursos

- Solte a pasta da entrega: o app reconhece master, versões, DCPs, som e legendas e compara tudo com o master
- Formato, imagem e som medidos em cada arquivo: duração, frame rate, TC, cor, preto, congelamento, flash frame, loudness, true peak, fase
- Comparação com o master: frames a mais ou a menos, imagem diferente, legenda queimada, sync, ganho e canais
- Cor do DCP contra o master: conversão para XYZ, níveis e gama
- Legenda queimada fora da área segura e master que parece ampliado de uma resolução menor
- Fala e acessibilidade: sync da legenda pela fala (deriva e trechos deslocados), legenda forçada contra as falas e os textos na tela em outra língua, audiodescrição só com a narração e entrelaçamento lido na imagem
- Fala, créditos e risco visual: diálogo contra música e efeitos, sincronia labial, créditos contra a lista oficial e pré-conferência de flashes para epilepsia fotossensível (não substitui o laudo oficial)
- HDR, Atmos e IMF: metadados HDR10, XML de Dolby Vision, Atmos (ADM BWF e DAMF) e pacote IMF com hashes, durações e idiomas, e a imagem e o som medidos por dentro (o Atmos em IAB não é lido)
- Versões derivadas: textless quadro a quadro, versões em 24↔25 fps (duração, pitch e SRT), 2.0 contra o 5.1 reduzido, legendas do DCP contra as SRTs, stems contra o printmaster (null test) e pop de sincronia nos rolos
- Rodadas: compara a entrega corrigida com a análise anterior (corrigido, não corrigido, novo) e confere a grade de versões esperadas (idioma × formato)
- Cópias corrigidas sem mexer no original: loudness (só ganho), níveis e gamut, proporção de pixel e ordem de campo
- Mais formatos e conferências: legendas EBU STL, SCC e TTML, closed caption embutido, MXF de TV (XDCAM e AS-11), KDM, TC e marca d'água queimados, claquete, barras e tom, cadência, gamut e pixel travado
- Entregas em série: planilha do cliente, regras da casa, política de arquivo do destino, fila de entregas e pasta vigiada
- Ler documento: propõe os valores do preset a partir da especificação ou do edital, com a página e a frase de onde vieram
- Sem padrão rígido: você decide cada achado (arrumar, informar ao cliente ou intencional) até a entrega ficar validada
- Player com timecode real: cada achado abre no TC certo, e a tecla M cria notas com o frame; wipe A/B contra o master, também com DCP, MXF e sequência de imagens
- ASC MHL da entrega, mensagem pronta para o fornecedor ou o cliente e histórico dos erros que mais se repetem (só no seu Mac)
- Relatório de erros (PDF, HTML, CSV, JSON/XML e marcadores do DaVinci Resolve) e certificado de validação verificável, com o nome e a logo da sua empresa; assinatura digital do PDF e exportação para o QCTools

## Baixar e instalar

- **Baixar:** [versão 2026.12.24-3 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/s-quality-control-v2026.12.24-3/quality-control-2026.12.24-3.dmg) · [página da versão](https://github.com/guidelamuta/onda-apps-releases/releases/tag/s-quality-control-v2026.12.24-3)
- **Requisitos:** Mac com chip Apple · macOS 13 (Ventura) ou mais novo
- **Primeira abertura:** o app não é verificado pela Apple: no macOS 15 ou mais novo, tente abrir e depois vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*; no macOS 14 ou anterior, botão direito → *Abrir*. Ou no Terminal: `xattr -dr com.apple.quarantine "/Applications/QC Validator.app"`. [Passo a passo](../README.md#instalar)
- **Atualizações:** automáticas, pelo menu do app → *Verificar atualizações…*
- **Apoie:** gostou do app? [Um café pelo Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — opcional, o app continua gratuito
- **Termos:** gratuito e fornecido como está, sem garantia; os relatórios são conferências de apoio e as marcas citadas são dos seus donos. [Termos de uso e marcas](../README.md#termos-de-uso-e-marcas)

O `.dmg` traz o app, o atalho para Applications, o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
`appcast.xml` nesta pasta é o feed que o app consulta para se atualizar.
