# DVD Digitizer — histórico de versões / version history

## 2.3 — 2026-12-03

- Ícone novo, no estilo do macOS 27 Golden Gate: fundo com brilho de vidro e cores mais fáceis de distinguir no Dock.
- *New icon in the macOS 27 Golden Gate style: glassy background and colors that are easier to tell apart in the Dock.*

## 2.2 — 2026-12-02

- O app não traz mais o crédito "Desenvolvido por Onda Finalização" nas informações do Finder (Obter Informações).
- *The app no longer carries the "Developed by Onda Finalização" credit in Finder info (Get Info).*

## 2.1 — 2026-12-02

- Desentrelaçamento mais fiel: o QTGMC reconstrói as linhas com o EEDI3 (diagonais limpas, sem "escadinha") e com o source match, que mantém as linhas originais do disco (fidelidade de 41 para 44 dB).
- Filme sem linhas na cor: listras finas de cor em áreas escuras e saturadas (de filme codificado como entrelaçado) são removidas sem tocar no brilho.
- Quadros resgatados pela cadência 3:2: quando o casamento de campos sai penteado mas o padrão em volta indica um casamento limpo, o app usa esse e o quadro mantém todo o detalhe.
- Ampliação com IA mais natural: a IA só mexe no brilho (sem manchas de cor), o detalhe tem limite suave (sem halos) e o grão é de filme fino no tamanho novo, na intensidade do grão do disco.
- More faithful deinterlacing: QTGMC rebuilds the lines with EEDI3 (clean diagonals, no staircase) and source matching, which keeps the disc's own lines (fidelity from 41 to 44 dB).
- Film without colour lines: fine colour stripes on dark and saturated areas (from film encoded as interlaced) are removed without touching brightness.
- Frames rescued by the 3:2 cadence: when field matching comes out combed but the surrounding pattern points to a clean match, the app uses it and the frame keeps all its detail.
- More natural AI upscaling: the AI only touches brightness (no colour smears), the detail is soft-limited (no halos) and the grain is fine film grain at the new size, as strong as the disc's own.
- Requisitos:** Mac com chip Apple · macOS 14 (Sonoma) ou mais novo. Motores opcionais: macOS 15. Super-resolução da Apple: macOS 26.
- Requirements:** Apple silicon Mac · macOS 14 (Sonoma) or later. Optional engines: macOS 15. Apple super resolution: macOS 26.

## 2.0 — 2026-12-02

- Apoiar com um café (Buy Me a Coffee) no menu Ajuda e no Sobre.
- *Support with a coffee (Buy Me a Coffee) in the Help menu and About.*

## 1.9 — 2026-12-02

- Ajuda → Licenças de terceiros; guias com requisitos de macOS e seção Licenças e privacidade.
- *Help → Third-Party Licences; guides with macOS requirements and a Licences and privacy section.*

## 1.8 — 2026-12-01

- Reparo de pente pixel a pixel no filme.
- *Pixel-by-pixel comb repair on film.*

## 1.7 — 2026-11-28

- Legendas faixa a faixa e compatibilidade por formato.
- *Subtitles track by track and per-format compatibility.*

## 1.6 — 2026-11-28

- Sem resto de pente no filme; áudios faixa a faixa.
- *No leftover combing on film; audio track by track.*

## 1.5 — 2026-11-27

- Nome dos arquivos no estilo DCP e áudios soltos.
- *DCP-style file names and separate audio files.*

## 1.4 — 2026-11-27

- Predefinições por upscaler e valores digitáveis.
- *Presets per upscaler and typed values.*

## 1.3 — 2026-11-27

- FFmpeg compilado pela Onda; motores 3, com licenças e código-fonte publicados ao lado.
- *FFmpeg built by Onda; engines package 3, with licences and source published alongside.*

## 1.2 — 2026-11-27

- Motores menores, botão Cancelar no download; com os motores, IVTC com VFM + QTGMC e controle de qualidade.
- *Smaller engines, Cancel button on download; with the engines, IVTC with VFM + QTGMC and quality check.*

## 1.1 — 2026-11-27

- FFmpeg baixado na primeira abertura; motores QTGMC/Real-ESRGAN baixados pelo app, sem Homebrew.
- *FFmpeg downloaded on first launch; QTGMC/Real-ESRGAN engines downloaded by the app, without Homebrew.*

## 1.0 — 2026-11-27

- Primeira versão online, com atualização automática.
- *First online version, with automatic updates.*
