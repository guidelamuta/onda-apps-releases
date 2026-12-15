<img src="../assets/tar-to-tape-icone.png" width="96" align="right" alt="">

# TARtoTAPE

**Grava uma pasta em fita LTO como um único arquivo TAR padrão, confere a fita lendo-a de volta e gera a folha de leitura.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![TARtoTAPE](../assets/tar-to-tape.png)

## Recursos

- Um único TAR no padrão POSIX, sem compressão e sem criptografia: a fita se lê em qualquer Linux só com `mt` e `tar`
- Feito para entregas em fita LTO, como o Depósito Legal da Cinemateca Brasileira
- Antes de gravar, confere a pasta, o drive e a fita
- Depois de gravar, lê a fita inteira de volta e compara o SHA-256 de cada arquivo com o da origem
- Opcional: manifesto MD5 e os metadados técnicos dos vídeos e áudios (mediainfo) junto na fita; arquivos de sistema (`.DS_Store`, `._*`…) ficam de fora
- Gera a folha de especificações de leitura, o relatório e um dossiê completo (texto e PDF) de cada gravação
- Biblioteca com todas as gravações da máquina e a busca "em qual fita está este arquivo?"
- Ler, listar e restaurar fitas; linha de comando completa; modo sem fita para testar
- Interface e documentos em português ou inglês, escolhidos separadamente

## Baixar e instalar

- **Baixar:** [versão 2026.12.15 (.tar.gz)](https://github.com/guidelamuta/onda-apps-releases/releases/download/p-tar-to-tape-v2026.12.15/tar-to-tape-2026.12.15.tar.gz) · [página da versão](https://github.com/guidelamuta/onda-apps-releases/releases/tag/p-tar-to-tape-v2026.12.15)
- **Requisitos:** Linux (Ubuntu 24.04 ou mais novo) · drive de fita LTO ligado por SAS (testado em LTO-9, IBM ULTRIUM-HH9) · usuário no grupo `tape`
- **Instalar:** extraia o `.tar.gz` e, no Terminal, dentro da pasta, rode `bash instalar.sh`. Ele instala os pacotes do sistema (`tar`, `mt-st`, `sg3-utils`, `lsscsi`, `stenc`, `mediainfo`), põe o usuário no grupo `tape` e baixa a PySide6. Depois abra **TARtoTAPE** no menu de aplicativos, ou `tartotape` no Terminal. [Passo a passo](guia/LEIA-ME.md#instalar)
- **Atualizações:** o programa não se atualiza sozinho; ao abrir, no máximo uma vez por dia, avisa se há versão nova (dá para desligar em Configurações). Baixe a versão nova e rode `bash instalar.sh` de novo; trabalhos e configurações ficam como estão
- **Apoie:** gostou do programa? [Um café pelo Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — opcional, o programa continua gratuito
- **Termos:** gratuito e fornecido como está, sem garantia; o PASS diz que a fita lida de volta confere com a origem, não garante a aceitação da entrega nem a conservação da fita. Guarde sempre outra cópia. [Termos de uso e marcas](guia/LEIA-ME.md#termos-de-uso-e-marcas)

O `.tar.gz` traz o programa, o instalador (`instalar.sh`), a licença e o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).

O TARtoTAPE é um projeto independente, sem vínculo, certificação ou endosso da Cinemateca Brasileira. LTO e Ultrium são marcas dos seus donos.
