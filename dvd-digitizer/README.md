<img src="../assets/dvd-digitizer-icone.png" width="96" align="right" alt="">

# DVD Digitizer

**Digitaliza e arquiva DVDs: MP4 para assistir ou master em ProRes/FFV1, com NTSC/PAL e 3:2 detectados sozinho.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![DVD Digitizer](../assets/dvd-digitizer.png)

## Recursos

- Detecta sozinho NTSC ou PAL e o tipo real de imagem: filme com 3:2, vídeo entrelaçado, progressivo ou misto
- MP4 para assistir ou master de arquivo em ProRes/FFV1, com o stream original, checksums e registro
- Legendas do disco viram .srt (reconhecimento de texto do macOS); áudios e legendas faixa a faixa
- Motores opcionais QTGMC e Real-ESRGAN, baixados pelo próprio app; fila de vários discos
- Prévia antes e depois com cortina, trechos marcados com QTGMC forçado, revisão das legendas e leitura de discos riscados setor por setor
- Abre imagens .iso, converte cada ângulo de câmera em separado, tira as faixas pretas (opcional) e ajusta o volume da cópia de acesso para TV ou web

## Baixar e instalar

- **Baixar:** [versão 2026.12.25-2 (.dmg)](https://github.com/guidelamuta/onda-apps-releases/releases/download/t-dvd-digitizer-v2026.12.25-2/dvd-digitizer-2026.12.25-2.dmg) · [página da versão](https://github.com/guidelamuta/onda-apps-releases/releases/tag/t-dvd-digitizer-v2026.12.25-2)
- **Requisitos:** Mac com chip Apple · macOS 14 (Sonoma) ou mais novo (motores opcionais: macOS 15)
- **Primeira abertura:** o app não é verificado pela Apple: no macOS 15 ou mais novo, tente abrir e depois vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*; no macOS 14 ou anterior, botão direito → *Abrir*. Ou no Terminal: `xattr -dr com.apple.quarantine "/Applications/DVD Digitizer.app"`. [Passo a passo](../README.md#instalar)
- **Atualizações:** automáticas, pelo menu do app → *Verificar atualizações…*
- **Apoie:** gostou do app? [Um café pelo Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — opcional, o app continua gratuito
- **Termos:** gratuito e fornecido como está, sem garantia; use só com material que você tem o direito de usar, e as marcas citadas são dos seus donos. [Termos de uso e marcas](../README.md#termos-de-uso-e-marcas)

O `.dmg` traz o app, o atalho para Applications, o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
`appcast.xml` nesta pasta é o feed que o app consulta para se atualizar.
