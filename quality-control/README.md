<img src="../assets/quality-control-icone.png" width="96" align="right" alt="">

# QC Validator

> **Antes se chamava Quality Control** (até a versão 1.8). Quem atualiza por dentro do app continua com o arquivo "Quality Control.app" na pasta Aplicativos; dá para renomear no Finder para "QC Validator" sem perder ajustes nem atualizações.

**Confere entregas de cinema e TV, aponta erros e pontos de atenção e gera o relatório e o certificado de validação em PDF.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![QC Validator](../assets/quality-control.png)

## Recursos

- Solte a pasta da entrega: o app reconhece master, versões, DCPs, som e legendas e compara tudo com o master
- Formato, imagem e som medidos em cada arquivo: duração, frame rate, TC, cor, preto, congelamento, flash frame, loudness, true peak, fase
- Comparação com o master: frames a mais ou a menos, imagem diferente, legenda queimada, sync, ganho e canais
- Sem padrão rígido: você decide cada achado (arrumar, informar ao cliente ou intencional) até a entrega ficar validada
- Player com timecode real: cada achado abre no TC certo, e a tecla M cria notas com o frame
- Relatório de erros (PDF, CSV e marcadores do DaVinci Resolve) e certificado de validação, com o nome e a logo da sua empresa

## Baixar e instalar

- **Baixar:** [versão 2026.12.9-4 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/s-quality-control-v2026.12.9-4/quality-control-2026.12.9-4.dmg) · [página da versão](https://github.com/guidelamuta/onda-apps-releases/releases/tag/s-quality-control-v2026.12.9-4)
- **Requisitos:** Mac com chip Apple · macOS 13 (Ventura) ou mais novo
- **Primeira abertura:** o app não é verificado pela Apple: no macOS 15 ou mais novo, tente abrir e depois vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*; no macOS 14 ou anterior, botão direito → *Abrir*. Ou no Terminal: `xattr -dr com.apple.quarantine "/Applications/QC Validator.app"`. [Passo a passo](../README.md#instalar)
- **Atualizações:** automáticas, pelo menu do app → *Verificar atualizações…*
- **Apoie:** gostou do app? [Um café pelo Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — opcional, o app continua gratuito
- **Termos:** gratuito e fornecido como está, sem garantia; os relatórios são conferências de apoio e as marcas citadas são dos seus donos. [Termos de uso e marcas](../README.md#termos-de-uso-e-marcas)

O `.dmg` traz o app, o atalho para Applications, o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
`appcast.xml` nesta pasta é o feed que o app consulta para se atualizar.
