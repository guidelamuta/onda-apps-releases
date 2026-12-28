<img src="../assets/dcpomatic-acessibilidade-icone.png" width="96" align="right" alt="">

# DCP-o-matic Player Patcher

**Acrescenta Libras e audiodescrição ao DCP-o-matic 2 Player.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![DCP-o-matic Player Patcher](../assets/dcpomatic-acessibilidade.png)

## Recursos

- Baixa o DCP-o-matic 2 Player do site oficial, confere a assinatura e aplica o plugin de acessibilidade
- No Player: janela de Libras (canal 15) e audiodescrição mixada ou isolada, com volume; trilha HI, medidor da audiodescrição e navegação pelos trechos com Libras; salva em PNG o quadro do intérprete
- Avisa quando sai uma versão nova do Player; restaura o Player original com um clique
- 23 idiomas, os mesmos do Player

## Baixar e instalar

- **Baixar:** [versão 2026.12.25-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/v-dcpomatic-acessibilidade-v2026.12.25-2/dcpomatic-acessibilidade-2026.12.25-2.dmg) · [página da versão](https://github.com/guidelamuta/onda-apps-releases/releases/tag/v-dcpomatic-acessibilidade-v2026.12.25-2)
- **Requisitos:** Mac com chip Apple (macOS 11+) ou Intel (macOS 13+)
- **Primeira abertura:** o app não é verificado pela Apple: no macOS 15 ou mais novo, tente abrir e depois vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*; no macOS 14 ou anterior, botão direito → *Abrir*. Ou no Terminal: `xattr -dr com.apple.quarantine "/Applications/DCP-o-matic Player Patcher.app"`. [Passo a passo](../README.md#instalar)
- **Atualizações:** automáticas, pelo menu do app → *Verificar atualizações…*
- **Apoie o DCP-o-matic:** o Player é gratuito e feito por voluntários; doe ao autor, Carl Hetherington: [dcpomatic.com/donate](https://dcpomatic.com/donate)
- **Termos:** gratuito e fornecido como está, sem garantia; não afiliado ao projeto DCP-o-matic, e as marcas citadas são dos seus donos. [Termos de uso e marcas](../README.md#termos-de-uso-e-marcas)

O plugin instalado no Player é software livre (GNU GPL 2.0 ou posterior); o código-fonte completo vai junto de cada versão, dentro do `…-source.zip`. O DCP-o-matic é software livre de Carl Hetherington (https://dcpomatic.com); este app não é afiliado ao projeto DCP-o-matic nem endossado por ele.

O `.dmg` traz o app, o atalho para Applications, o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
`appcast.xml` nesta pasta é o feed que o app consulta para se atualizar.
