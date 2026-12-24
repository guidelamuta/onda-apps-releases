<img src="../assets/dcp-tools-icone.png" width="96" align="right" alt="">

# DCP Tools

**Prepara a acessibilidade do DCP: a janela de Libras no canal 15 (ISDCF Doc 13) e legendas .srt/.vtt em XML SMPTE.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![DCP Tools](../assets/dcp-tools.png)

## Recursos

- **Libras:** o vídeo da janela de Libras vira o WAV do canal 15, como pede o ISDCF Doc 13, com recorte de fundo verde
- **Legendas:** .srt, .vtt, .ass, .scc, .stl ou o XML de outro DCP viram XML SMPTE (ou Interop), com tempos e quebras de linha dentro das regras Bv2.1
- **Conferir:** o filme com a janela de Libras no canto e a legenda desenhada por cima, quadro a quadro, com a audiodescrição junto ou sozinha, antes de fechar o DCP
- **Audiodescrição** no canal 8 (VI-N) e **Verificar** o que veio pronto: XML de legenda pelas regras do DCP-o-matic, WAV de Libras e de audiodescrição
- Fila de arquivos, predefinições ★ pelas normas e passo a passo para fechar no DCP-o-matic

## Baixar e instalar

- **Baixar:** [versão 2026.12.24-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/z-dcp-tools-v2026.12.24-2/dcp-tools-2026.12.24-2.dmg) · [página da versão](https://github.com/guidelamuta/onda-apps-releases/releases/tag/z-dcp-tools-v2026.12.24-2)
- **Requisitos:** Mac com chip Apple · macOS 13 (Ventura) ou mais novo
- **Primeira abertura:** o app não é verificado pela Apple: no macOS 15 ou mais novo, tente abrir e depois vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*; no macOS 14 ou anterior, botão direito → *Abrir*. Ou no Terminal: `xattr -dr com.apple.quarantine "/Applications/DCP Tools.app"`. [Passo a passo](../README.md#instalar)
- **Atualizações:** automáticas, pelo menu do app → *Verificar atualizações…*
- **Apoie:** gostou do app? [Um café pelo Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — opcional, o app continua gratuito
- **Termos:** gratuito e fornecido como está, sem garantia; os relatórios são conferências de apoio e as marcas citadas são dos seus donos. [Termos de uso e marcas](../README.md#termos-de-uso-e-marcas)

O `.dmg` traz o app, o atalho para Applications, o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
`appcast.xml` nesta pasta é o feed que o app consulta para se atualizar.
