<img src="../assets/xml-conformer-icone.png" width="96" align="right" alt="">

# XML Conformer

**Converte timelines do Premiere, Final Cut, Avid, Resolve e EDL num XML que o DaVinci Resolve importa sem errar escala, velocidade e transições.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![XML Conformer](../assets/xml-conformer.png)

## Recursos

- Lê XML e projeto .prproj do Premiere, FCPXML do Final Cut, AAF do Avid, .drt do Resolve e EDL CMX3600
- Corrige o que o Resolve erra sozinho: escala, posição, velocidade, rampas, reverso, congelado e transições
- Confere a conversão contra o vídeo exportado (com leitura do timecode queimado) e reconstrói enquadramento
- Relink para os originais de câmera (inclusive RAW) e botão Abrir no Resolve, que põe o export de referência numa trilha, cobre os títulos e confere um quadro de cada clipe dentro do Resolve

## Baixar e instalar

- **Baixar:** [versão 2026.12.25-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/r-xml-conformer-v2026.12.25-2/xml-conformer-2026.12.25-2.dmg) · [página da versão](https://github.com/guidelamuta/onda-apps-releases/releases/tag/r-xml-conformer-v2026.12.25-2)
- **Requisitos:** Mac com chip Apple · macOS 14 (Sonoma) ou mais novo
- **Primeira abertura:** o app não é verificado pela Apple: no macOS 15 ou mais novo, tente abrir e depois vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*; no macOS 14 ou anterior, botão direito → *Abrir*. Ou no Terminal: `xattr -dr com.apple.quarantine "/Applications/XML Conformer.app"`. [Passo a passo](../README.md#instalar)
- **Atualizações:** automáticas, pelo menu do app → *Verificar atualizações…*
- **Apoie:** gostou do app? [Um café pelo Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — opcional, o app continua gratuito
- **Termos:** gratuito e fornecido como está, sem garantia; os relatórios são conferências de apoio e as marcas citadas são dos seus donos. [Termos de uso e marcas](../README.md#termos-de-uso-e-marcas)

O `.dmg` traz o app, o atalho para Applications, o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
`appcast.xml` nesta pasta é o feed que o app consulta para se atualizar.
