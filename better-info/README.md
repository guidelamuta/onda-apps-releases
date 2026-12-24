<img src="../assets/better-info-icone.png" width="96" align="right" alt="">

# BetterInfo

**A ficha técnica de qualquer arquivo de mídia: resumo, comparação entre arquivos, loudness e relatório em PDF, sobre a MediaInfoLib.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![BetterInfo](../assets/better-info.png)

## Recursos

- Resumo em linguagem de finalização: codec e perfil, frame rate exato, varredura, cor e HDR, timecode e rolo, mapa de áudio canal por canal e legendas
- O menu Campos escolhe o que aparece no Resumo; a Árvore traz todos os campos do MediaInfo em seções, com busca, e o texto clássico
- Vários arquivos numa tabela com as colunas à escolha, que ordena e filtra; pastas de DCP e IMF lidas pela CPL, com os rolos juntados num programa só
- Comparar arquivos lado a lado, com as diferenças em destaque
- Preto e silêncio: onde a imagem entra e sai, preto no meio do programa e trechos de silêncio, em timecode
- Loudness EBU R128 (integrado, LRA, true peak), com o programa medido junto quando o áudio vem em faixas mono
- As medições ficam guardadas para a próxima vez; os quadros da ficha ampliam com o timecode
- Relatório em PDF (uma página A4 por arquivo), HTML, CSV, JSON ou texto
- Botão direito no Finder: *Ações Rápidas → Ver no BetterInfo*; também funciona pelo Terminal

## Baixar e instalar

- **Baixar:** [versão 2026.12.24-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/zz-better-info-v2026.12.24-2/better-info-2026.12.24-2.dmg) · [página da versão](https://github.com/guidelamuta/onda-apps-releases/releases/tag/zz-better-info-v2026.12.24-2)
- **Requisitos:** Mac com chip Apple · macOS 13 (Ventura) ou mais novo
- **Primeira abertura:** o app não é verificado pela Apple: no macOS 15 ou mais novo, tente abrir e depois vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*; no macOS 14 ou anterior, botão direito → *Abrir*. Ou no Terminal: `xattr -dr com.apple.quarantine "/Applications/BetterInfo.app"`. [Passo a passo](../README.md#instalar)
- **Atualizações:** automáticas, pelo menu do app → *Verificar atualizações…*
- **Apoie:** gostou do app? [Um café pelo Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — opcional, o app continua gratuito
- **Termos:** gratuito e fornecido como está, sem garantia; use só com material que você tem o direito de usar, e as marcas citadas são dos seus donos. [Termos de uso e marcas](../README.md#termos-de-uso-e-marcas)

O `.dmg` traz o app, o atalho para Applications, o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
`appcast.xml` nesta pasta é o feed que o app consulta para se atualizar.

O BetterInfo é um projeto independente, não afiliado à MediaArea nem à Apple. MediaInfo é marca da MediaArea; ProRes é marca da Apple.
