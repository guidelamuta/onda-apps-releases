<img src="../assets/dcp-validator-icone.png" width="96" align="right" alt="">

# DCP Validator

**Testa um DCP pronto com mais de 40 verificações e gera um relatório em PDF.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![DCP Validator](../assets/dcp-validator.png)

## Recursos

- Mais de 40 testes: hashes, assinatura digital, esquemas XML, JPEG 2000 quadro a quadro, som, legendas, Libras, audiodescrição e nome ISDCF
- KDM conferida (CPL, chaves, validade, assinatura e destino) e o que o verificador do DCP-o-matic vai dizer, com os alarmes falsos explicados
- Relatório em PDF (e HTML/JSON), em português ou inglês, com o resultado no nome do arquivo
- Vários DCPs de uma vez, VF conferido junto com o OV e comparação de relatórios antes × depois
- Pasta vigiada e linha de comando para automatizar

## Baixar e instalar

- **Baixar:** [versão 2026.12.25-4 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/x-dcp-validator-v2026.12.25-4/dcp-validator-2026.12.25-4.dmg) · [página da versão](https://github.com/guidelamuta/onda-apps-releases/releases/tag/x-dcp-validator-v2026.12.25-4)
- **Requisitos:** Mac com chip Apple · macOS 13 (Ventura) ou mais novo
- **Primeira abertura:** o app não é verificado pela Apple: no macOS 15 ou mais novo, tente abrir e depois vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*; no macOS 14 ou anterior, botão direito → *Abrir*. Ou no Terminal: `xattr -dr com.apple.quarantine "/Applications/DCP Validator.app"`. [Passo a passo](../README.md#instalar)
- **Atualizações:** automáticas, pelo menu do app → *Verificar atualizações…*
- **Apoie:** gostou do app? [Um café pelo Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — opcional, o app continua gratuito
- **Termos:** gratuito e fornecido como está, sem garantia; os relatórios são conferências de apoio e as marcas citadas são dos seus donos. [Termos de uso e marcas](../README.md#termos-de-uso-e-marcas)

O `.dmg` traz o app, o atalho para Applications, o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
`appcast.xml` nesta pasta é o feed que o app consulta para se atualizar.
