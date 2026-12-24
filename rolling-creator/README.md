<img src="../assets/rolling-creator-icone.png" width="96" align="right" alt="">

# Rolling Creator

**Créditos finais rolando sem tremer, a partir de uma imagem alta: sugere as velocidades com menos batimento ou acerta um tempo fixo e gera o ProRes.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![Rolling Creator](../assets/rolling-creator.png)

## Recursos

- Solte a arte dos créditos (PNG, JPEG, TIFF ou PSD): o app lê o tamanho e escolhe o formato pela largura (DCI 4K/2K Scope e Flat, UHD, HD ou personalizado)
- A rolagem anda sempre um número inteiro de pixels por frame: o texto fica nítido e não treme
- **Batimento ideal:** três sugestões prontas (Mais suave, Recomendado e Mais curto), com o tempo de leitura de cada uma
- **Tempo fixo:** digite a duração (4:00, 00:04:00:00 ou 240s) e escolha entre velocidade inteira com parada ou passos alternados
- Prévia com a posição exata de cada frame; entra e sai, entra e para, ou começa na tela
- Arte de outra largura por múltiplo exato (HD em UHD, 2K em 4K) ajustada ao quadro; aviso de traço fino que tremula; guias e prévia em tela cheia no tamanho e na velocidade reais
- ProRes 422 HQ, ou ProRes 4444 com alfa quando a arte tem transparência, em Rec. 709
- Depois de gerar, lê o vídeo pronto e confere a posição da arte em cada frame; arte salva por cima é recarregada sozinha, com os mesmos ajustes
- Com o DaVinci Resolve Studio aberto, coloca o arquivo na timeline, no ponto da agulha, numa trilha nova

## Baixar e instalar

- **Baixar:** [versão 2026.12.24-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/q-rolling-creator-v2026.12.24-2/rolling-creator-2026.12.24-2.dmg) · [página da versão](https://github.com/guidelamuta/onda-apps-releases/releases/tag/q-rolling-creator-v2026.12.24-2)
- **Requisitos:** Mac com chip Apple · macOS 13 (Ventura) ou mais novo · para pôr na timeline: DaVinci Resolve Studio com o scripting externo ligado
- **Primeira abertura:** o app não é verificado pela Apple: no macOS 15 ou mais novo, tente abrir e depois vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*; no macOS 14 ou anterior, botão direito → *Abrir*. Ou no Terminal: `xattr -dr com.apple.quarantine "/Applications/Rolling Creator.app"`. [Passo a passo](../README.md#instalar)
- **Atualizações:** automáticas, pelo menu do app → *Verificar atualizações…*
- **Apoie:** gostou do app? [Um café pelo Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — opcional, o app continua gratuito
- **Termos:** gratuito e fornecido como está, sem garantia; use só com material que você tem o direito de usar, e as marcas citadas são dos seus donos. [Termos de uso e marcas](../README.md#termos-de-uso-e-marcas)

O `.dmg` traz o app, o atalho para Applications, o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
`appcast.xml` nesta pasta é o feed que o app consulta para se atualizar.

O Rolling Creator não é afiliado à Blackmagic Design nem à Apple. DaVinci Resolve é marca da Blackmagic Design; ProRes é marca da Apple.
