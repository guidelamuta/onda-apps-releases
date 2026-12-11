# DCP Validator — histórico de versões / version history

## 2026.12.11 — 2026-12-11

- **Revisão das normas**: a gravidade de cada regra agora segue o verificador do libdcp (a base do DCP-o-matic) e o ISDCF Doc 13. Menos alarmes falsos de Bv2.1 e mais pontos conferidos:
  - Bv2.1: container full (o Bv2.1 só aceita flat ou scope); frame rate por resolução (2K: 24, 25 ou 48; 4K: só 24); perfil “SMPTE-RDD-52:2020-Bv2.1” exato; legenda ou closed caption sem EntryPoint; ReleaseTerritory e a lista de idiomas de legenda (MainSubtitleLanguageList) conferidos.
  - Viraram erro: falta de ContentVersion, MainSoundConfiguration com número de canais errado, legenda sem LoadFont, faixa com menos de 1 segundo.
  - Viraram aviso (eram Bv2.1): FFOC/LFOC, tempos e linhas de legenda, AnnotationText diferente do título, closed caption acima de 256 KB.
  - Libras: vídeo fora de 480×640 ou de 24 fps é erro; acima de 1 Mbit/s avisa.
- **Nova recomendação**: avisa quando o CPL não traz ReleaseTerritory, Distributor ou Facility, ou quando o nome não traz o código do laboratório. Não muda o resultado: são campos opcionais.
- O Facility do CPL agora é lido (o app procurava o campo com o nome errado).
- Legendas SMPTE com StartTime diferente de zero não acusam mais legendas fora do rolo.
- **Correções**:
  - o relatório não quebra mais quando nenhum teste fica N/A;
  - um MXF truncado ou um CPL estragado vira erro no relatório em vez de parar a análise;
  - sem o FFmpeg, as miniaturas ficam puladas em vez de dar erro;
  - um PKL sem hash não acusa arquivo corrompido;
  - IDs repetidos no ASSETMAP agora são detectados;
  - a pasta vigiada não começa uma segunda análise ao mesmo tempo.
- Esta é a **2026.12.11**, de 11 de dezembro de 2026.
- ***Standards review**: each rule's severity now follows the libdcp verifier (the base of DCP-o-matic) and ISDCF Doc 13. Fewer false Bv2.1 alarms and more checks:*
  - *Bv2.1: full container (Bv2.1 only accepts flat or scope); frame rate by resolution (2K: 24, 25 or 48; 4K: only 24); exact “SMPTE-RDD-52:2020-Bv2.1” profile; subtitle or closed caption without EntryPoint; ReleaseTerritory and MainSubtitleLanguageList checked.*
  - *Now errors: missing ContentVersion, MainSoundConfiguration with the wrong channel count, subtitle without LoadFont, a track shorter than 1 second.*
  - *Now warnings (were Bv2.1): FFOC/LFOC, subtitle timing and lines, AnnotationText different from the title, closed captions over 256 KB.*
  - *Sign language: video other than 480×640 or 24 fps is an error; above 1 Mbit/s warns.*
- ***New recommendation**: warns when the CPL has no ReleaseTerritory, Distributor or Facility, or when the name has no facility code. It doesn't change the result: these fields are optional.*
- *The CPL's Facility is now read (the app looked for the wrong element name).*
- *SMPTE subtitles with a non-zero StartTime no longer report subtitles outside the reel.*
- ***Fixes**:*
  - *the report no longer breaks when no test is N/A;*
  - *a truncated MXF or a broken CPL becomes an error in the report instead of stopping the analysis;*
  - *without FFmpeg, thumbnails are skipped instead of failing;*
  - *a PKL without hashes no longer reports a corrupted file;*
  - *repeated IDs in the ASSETMAP are now detected;*
  - *the watched folder no longer starts a second analysis at the same time.*
- *This is **2026.12.11**, from December 11, 2026.*

## 2026.12.9-2 — 2026-12-09

- **Licença AGPL-3**: o app passa da GNU GPL 3 para a GNU Affero GPL versão 3 ou posterior. Continua software livre e gratuito, com o código-fonte nesta mesma página (arquivo …-source.zip). A diferença: quem oferecer uma versão modificada como serviço pela rede também precisa abrir o código.
- Esta é a **2026.12.9-2**, de 9 de dezembro de 2026.
- ***AGPL-3 licence**: the app moves from the GNU GPL 3 to the GNU Affero GPL version 3 or later. It remains free software, free of charge, with the source code on this same page (…-source.zip file). The difference: anyone who offers a modified version as a service over a network must also open the code.*
- *This is **2026.12.9-2**, from December 9, 2026.*

## 2026.12.9 — 2026-12-09

- **Software livre (GPL-3)**: o app agora é software livre, sob a GNU GPL versão 3 ou posterior. O código-fonte desta versão está nesta mesma página (arquivo …-source.zip).
- O item do menu Ajuda agora se chama **Licenças**: mostra a licença do app e as dos componentes de terceiros.
- Na interface em inglês, quatro avisos sobre os formatos do relatório apareciam em português; agora estão em inglês.
- Esta é a **2026.12.9**, de 9 de dezembro de 2026.
- ***Free software (GPL-3)**: the app is now free software, under the GNU GPL version 3 or later. This version's source code is on this same page (…-source.zip file).*
- *The Help menu item is now called **Licences**: it shows the app's licence and those of the third-party components.*
- *In the English interface, four messages about report formats showed in Portuguese; they are now in English.*
- *This is **2026.12.9**, from December 9, 2026.*

## 2026.12.8-2 — 2026-12-08

- **Interruptores**: todo liga/desliga agora é um interruptor pequeno, igual em todos os apps; clicar no texto ao lado também liga e desliga.
- A versão agora é a data da publicação: esta é a **2026.12.8-2**, a segunda do dia 8 de dezembro de 2026. As atualizações automáticas continuam iguais.
- As suas predefinições de testes (um arquivo .json cada) agora ficam em **Documentos/DCP Validator**, fáceis de achar, copiar ou apagar. Na primeira abertura o app traz sozinho os que você já tinha.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- ***Switches**: every on/off option is now a small switch, the same in every app; clicking the text next to it also turns it on or off.*
- *The version is now the publish date: this one is **2026.12.8-2**, the second of December 8, 2026. Automatic updates work as before.*
- *Your test presets (one .json file each) are now kept in **Documents/DCP Validator**, easy to find, copy or delete. On first launch the app moves the ones you already had.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 2026.12.8 — 2026-12-08

- A versão agora é a data da publicação: esta é a **2026.12.8**. Se sair outra no mesmo dia, ela vem como 2026.12.8-2. As atualizações automáticas continuam iguais.
- As suas predefinições de testes (um arquivo .json cada) agora ficam em **Documentos/DCP Validator**, fáceis de achar, copiar ou apagar. Na primeira abertura o app traz sozinho os que você já tinha.
- Barra lateral: a versão aparece embaixo do nome do app.
- **Ajustes › Arquivos**: mostra a pasta do app em Documentos e os programas baixados (FFmpeg e motores), com botões para mostrar no Finder e apagar.
- *The version is now the publish date: this one is **2026.12.8**. Another release on the same day would be 2026.12.8-2. Automatic updates work as before.*
- *Your test presets (one .json file each) are now kept in **Documents/DCP Validator**, easy to find, copy or delete. On first launch the app moves the ones you already had.*
- *Sidebar: the version now sits below the app name.*
- ***Settings › Files**: shows the app's folder in Documents and the downloaded programs (FFmpeg and engines), with buttons to show them in the Finder or delete them.*

## 2.0 — 2026-12-04

- Barra lateral: o título da página (como "Comparar relatórios") volta a aparecer inteiro; o atalho ⌘ só aparece ao passar o mouse quando cabe ao lado dele.
- *Sidebar: page titles (such as "Compare reports") show in full again; the ⌘ shortcut appears on hover only when it fits beside the title.*

## 1.9 — 2026-12-04

- Guia com a seção "Termos de uso e marcas": o app é gratuito e fornecido como está, sem garantia, e os relatórios são conferência técnica de apoio.
- Barra lateral: o atalho (⌘1, ⌘2…) que aparece ao passar o mouse não faz mais o subtítulo da página mudar de linha.
- Licenças de terceiros (Ajuda → Licenças de terceiros) sem frase de crédito da Onda no cabeçalho.
- *The guide has a "Terms of use and trademarks" section: the app is free and provided as is, without warranty, and its reports are supporting technical checks.*
- *Sidebar: the shortcut (⌘1, ⌘2…) shown on hover no longer makes the page subtitle re-wrap.*
- *Third-party licences (Help → Third-Party Licences) without the Onda credit line in the header.*

## 1.8 — 2026-12-03

- Ícone novo, no estilo do macOS 27 Golden Gate: fundo com brilho de vidro e cores mais fáceis de distinguir no Dock.
- *New icon in the macOS 27 Golden Gate style: glassy background and colors that are easier to tell apart in the Dock.*

## 1.7 — 2026-12-02

- O app não traz mais texto de crédito nas informações do Finder (Obter Informações).
- Relatórios (PDF, HTML e comparação) sem o crédito no rodapé: só o nome e a versão do app.
- *The app no longer carries a credit line in Finder info (Get Info).*
- *Reports (PDF, HTML and comparison) without the credit in the footer: just the app name and version.*

## 1.6 — 2026-12-02

- No rodapé da barra lateral, o link para apoiar com um café (Buy Me a Coffee) no lugar do crédito; o Sobre não tem mais a linha de crédito.
- *The sidebar footer shows the Buy Me a Coffee link instead of the credit line; About no longer has the credit line.*

## 1.5 — 2026-12-02

- Apoiar com um café (Buy Me a Coffee) no menu Ajuda e no Sobre.
- *Support with a coffee (Buy Me a Coffee) in the Help menu and About.*

## 1.4 — 2026-12-02

- Ajuda → Licenças de terceiros; guias com requisitos de macOS e seção Licenças e privacidade.
- *Help → Third-Party Licences; guides with macOS requirements and a Licences and privacy section.*

## 1.3 — 2026-11-27

- FFmpeg compilado pela Onda a partir do código-fonte oficial (publicado ao lado).
- *FFmpeg built by Onda from the official source (published alongside).*

## 1.2 — 2026-11-27

- Janela de download revisada; ajustes de privacidade no app publicado.
- *Revised download window; privacy clean-up in the published app.*

## 1.1 — 2026-11-27

- App menor: o FFmpeg é baixado uma vez, na primeira abertura.
- *Smaller app: FFmpeg is downloaded once, on first launch.*

## 1.0 — 2026-11-27

- Primeira versão online, com atualização automática.
- *First online version, with automatic updates.*
