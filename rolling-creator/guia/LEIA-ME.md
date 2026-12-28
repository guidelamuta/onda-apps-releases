# Rolling Creator

**Créditos finais rolando sem tremer, a partir de uma imagem alta.**

*macOS 13 ou mais novo · Mac com Apple Silicon*

O Rolling Creator transforma a arte dos créditos (uma imagem alta, em PNG, JPEG, TIFF ou PSD) num
arquivo ProRes já rolando, no formato e no frame rate da entrega. A rolagem anda sempre um número
inteiro de pixels por frame: o texto fica nítido e não treme, ao contrário de um keyframe comum, que
recalcula a imagem em posições fracionárias.

O app sugere as melhores velocidades para a arte escolhida ou acerta um tempo fixo, mostra a prévia
e, se você quiser, já coloca os créditos na timeline aberta do DaVinci Resolve Studio.

---

## Instalar

1. Abra o `.dmg` e arraste o **Rolling Creator** para a pasta **Applications**. Se já houver uma
   versão lá, escolha **Substituir**.
2. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
   No macOS 14 ou anterior, basta clicar com o botão direito no app → **Abrir** → **Abrir**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/Rolling Creator.app"
   ```

Na primeira abertura, o app baixa o FFmpeg comum dos Onda Apps (uma vez só, cerca de 27 MB).

## Atualizações

O Rolling Creator procura versões novas sozinho, uma vez por dia, e avisa quando houver uma. Para
procurar na hora, use **Rolling Creator → Verificar atualizações…**. A versão aparece ao lado do nome,
no alto da janela.

---

## Como usar

A janela tem quatro páginas na barra lateral (⌘1 a ⌘4), na ordem do trabalho:

1. **Arte:** arraste a imagem dos créditos para a janela (ou clique na área tracejada). O app lê o
   tamanho e já escolhe o formato que tem a mesma largura (por exemplo, 4096 px → DCI 4K Scope).
2. **Quadro:** confira o formato, o frame rate e como os créditos entram e saem.
3. **Velocidade:** escolha entre **Batimento ideal** e **Tempo fixo** (veja abaixo).
4. **Destino:** só o arquivo, ou o arquivo e a timeline do Resolve.

Confira a prévia e clique em **Gerar**, no canto de baixo (o botão fica em todas as páginas).

Embaixo da prévia, ao lado do tempo:

- **Guias** (o quadrado tracejado): mostra o centro da tela, a área segura de 90 % e, nos quadros mais
  altos que Scope, onde cairia um corte 2.39.
- **Tela cheia** (as setas): toca a rolagem numa tela inteira, no tamanho real (1 pixel do arquivo = 1
  pixel da tela, quando cabe) e na velocidade real, a partir da arte em resolução cheia. Com uma segunda
  tela, ela abre lá. **Esc** fecha, **espaço** pausa, **← →** anda um frame. Numa tela de 60 Hz, 24 fps
  têm cadência irregular (o arquivo não tem): numa tela de 120 Hz ou 48 Hz o movimento fica igual ao do
  cinema. O motion blur não aparece aqui.

Passe o mouse sobre qualquer ⓘ para ver a explicação da opção.

## Velocidade

### Batimento ideal

A duração sai da velocidade. O app mostra três opções, todas com velocidade inteira:

- **Mais suave:** o movimento mais lento que ainda se lê bem (uma linha leva até 16 s para cruzar a
  tela).
- **Recomendado ★:** leitura confortável (de 7 a 11 s para cruzar a tela) com o movimento mais calmo.
- **Mais curto:** a rolagem mais curta que ainda se lê com conforto.

Em **Todas as velocidades** ficam as outras, com a duração e o tempo de leitura de cada uma.

### Tempo fixo

Digite a duração que os créditos precisam ter (`4:00`, `00:04:00:00` ou `240s`). O app mostra:

- **Velocidade inteira ★:** a rolagem perfeita que cabe no tempo; o que sobrar vira pausa (no fim,
  no início ou metade em cada ponta);
- **Passos alternados:** alterna dois passos (por exemplo, 6 e 7 px) para ocupar quase todo o tempo.
  Fica quase liso, mas não tão perfeito quanto uma velocidade inteira.

Embaixo, o app diz quanto mudar na **altura da arte** para fechar no tempo exato com velocidade inteira, sem
sobra (por exemplo, `+212 px`). Some ou tire esse espaço entre os blocos de texto, não só no pé da arte, e
salve por cima: o app recarrega e confirma quando a altura fecha. Só aparece quando a mudança é de até um
quarto da altura.

### Motion blur

O interruptor **Motion blur**, na página Velocidade, vem desligado. Ligado, ele imita uma câmera de
cinema com obturador de 180°: enquanto o texto sobe, cada frame ganha um rastro curto na direção do
movimento (metade do passo: com 5 px/frame, 2,5 px), o que suaviza o batimento a 24 fps. Os frames parados
continuam nítidos. A prévia mostra a posição sem o desfoque; ele aparece no arquivo. Gerar com motion blur
leva cerca do dobro do tempo.

## Movimento

- **Entra e sai:** começa com a tela vazia e termina vazia.
- **Entra e fica:** começa vazia e termina com o fim da arte parado na tela (bom para terminar no
  logo).
- **Já começa na tela:** o topo da arte já aparece no primeiro frame e termina com o fim da arte parado.

Embaixo da escolha, uma linha resume o movimento escolhido.

### Paradas

Quando a arte para na tela, logo abaixo do Movimento você escolhe onde ela fica parada:

- **Parada no fim:** **Fim na borda** (o fim da arte encosta na borda de baixo) ou **Último bloco no
  centro** (o app acha o último bloco de texto da arte, como o logo, e põe no meio da tela).
- **Parada no início** (em "Já começa na tela"): **Topo na borda** ou **Primeiro bloco no centro**.
- **Ajuste:** move a parada em pixels (positivo sobe, negativo desce). A prévia pula para o frame da
  parada a cada mudança, para alinhar certinho.
- **Curva:** **Seca** para de uma vez; **Suave** (cerca de 1 s) e **Bem suave** (cerca de 2 s)
  desaceleram um pixel por frame de cada vez, até parar. Cada frame continua andando um número inteiro
  de pixels, então o texto não treme. A 1 px/frame a parada já é a mais suave possível, e no tempo exato
  com passos alternados ela fica seca.
- **Pausa no início / no fim (s):** segundos com a arte parada antes e depois da rolagem.
  Com menos de 1 s de pausa numa parada, o app avisa ao lado: não dá tempo de ler o que ficou na tela.

## Fundo

A tela vazia do começo e do fim (e as faixas dos lados, quando a arte é mais estreita que o quadro) fica
na cor de **Fundo**, na página Quadro. Ao abrir a arte, o app lê a borda dela: se for uma cor só, usa essa
cor, para a arte entrar e sair sem emenda. Dá para trocar no seletor de cor (com o conta-gotas do macOS)
ou voltar para **Preto**; **Cor da arte** volta para a cor lida. No ProRes 4444 o fundo fica transparente.

Em **Destino → Avançado** ficam o modo para material entrelaçado (só
velocidades pares) e o formato do arquivo.

## O arquivo

- **ProRes 422 HQ** quando a arte não tem transparência; **ProRes 4444 com alfa** quando tem (os
  créditos ficam sobre o vídeo). Dá para escolher em **Destino → Avançado**.
- Cor Rec. 709, no tamanho exato do quadro. A arte só muda de tamanho pelo múltiplo exato (veja
  **A arte**).
- O arquivo fica ao lado da arte, com o formato no nome (por exemplo,
  `Creditos Finais - 4096x1716 24p.mov`), ou na pasta escolhida em **Ajustes**.

### Conferência

Depois de gerar, o app lê o vídeo pronto e mede, em cada frame, se a arte está na linha certa. No fim, a barra
de baixo diz **conferido: N frames no lugar certo**. Se um frame estiver fora do lugar, repetido ou faltando, o
app diz quantos, onde está o primeiro e quantos pixels ele errou, e não põe o arquivo no Resolve.

Costuma levar bem menos tempo que gerar. Dá para pular (o arquivo fica) ou desligar em
**Destino → Avançado → Conferir o arquivo**. Com motion blur, a medida é de um frame para o seguinte.

### Várias versões

Em **Destino → Versões**, clique em **Adicionar versão** para gerar a mesma arte em outros formatos ou frame
rates de uma vez (por exemplo, 24 e 25 fps, ou 4K e 2K). Cada versão sai num arquivo, uma depois da outra, com a
melhor velocidade para ela, ou com o mesmo tempo fixo (4:00 a 24 fps continuam 4:00 a 25). Se você escolheu uma velocidade à mão, as outras usam a
que dá a leitura mais parecida. Movimento, paradas, pausas e motion blur são os mesmos, e a prévia mostra a
principal. Se você cancelar no meio, as versões prontas ficam. Se a arte for salva de novo no meio, o app para e avisa,
para não misturar duas artes.

## No DaVinci Resolve

Com **Arquivo e timeline do Resolve**, o app gera o arquivo e o coloca na timeline aberta, no ponto da
agulha, numa trilha nova chamada **Créditos**. O arquivo também entra no Media Pool, numa pasta
**Rolling Creator**. Nada é instalado no Resolve.

- **Só funciona com o DaVinci Resolve Studio** (a versão gratuita não aceita scripting externo), aberto e
  com o scripting externo ligado: **Preferências → Sistema → Geral → Scripting externo: Local**. Com a
  versão gratuita, use **Só o arquivo** e importe o .mov.
- **Gerar de novo:** se os créditos já estão na timeline aberta, o app pergunta se você quer **atualizar o
  clipe** no mesmo lugar (a trilha, a posição e a cor aplicada nele continuam; a duração acompanha o arquivo)
  ou pôr numa trilha nova. Um clipe cortado à mão, numa trilha travada ou sem espaço para crescer não é
  atualizado: os créditos entram numa trilha nova, e o app diz por quê. Em outras timelines que usam o mesmo arquivo,
  a imagem muda, mas a duração do clipe não: confira nelas.
- Com várias versões, só a principal vai para o Resolve.
- **Usar a timeline do Resolve** lê o formato e o frame rate da timeline aberta. Se não baterem com os
  do app, ele avisa antes de gerar.

O Rolling Creator não é afiliado à Blackmagic Design nem à Apple. DaVinci Resolve é marca da Blackmagic Design; ProRes é
marca da Apple. O arquivo ProRes é gravado pelo FFmpeg.

## A arte

- Faça a arte **na largura exata do quadro** (por exemplo, 4096 px para DCI 4K, 1920 px para HD). A
  altura pode ser a que for preciso.
- Arte feita para outra largura, num múltiplo exato (2K num quadro 4K, HD em UHD, ou 4K num quadro 2K):
  o app oferece **Ajustar à largura do quadro (2×, exato)** e muda o tamanho uma vez, antes de rolar
  (Lanczos para ampliar, média exata para reduzir). Cada frame continua andando pixels inteiros. Sem
  múltiplo exato, a arte fica no tamanho dela, centralizada, e o app avisa.
- Traços de 1 px na horizontal (serifas finas, fios) cintilam na rolagem quando o material é entrelaçado
  ou quando o filme é exibido reduzido (um DCP 4K num projetor 2K). O app avisa ao abrir a arte e diz a
  linha do primeiro; com 2 px ou mais não acontece.
- Letra muito pequena fica difícil de ler mesmo na rolagem lenta. O app mede as linhas de texto e avisa quando
  várias têm menos de 1,4 % da altura do quadro (cerca de 16 px em HD), com a posição da primeira. É uma
  estimativa: logos, fontes incomuns e colunas desencontradas podem enganar a medida.
- Fundo transparente (PNG, TIFF ou PSD) deixa os créditos sobre o vídeo; fundo de uma cor só (preto ou
  outra), sobre essa cor.
- **Correções de última hora:** salve a arte por cima, com o mesmo nome. O app percebe, recarrega e mantém
  formato, velocidade, paradas e ajustes, e avisa se a altura ou a duração mudou. Depois é só gerar de novo.
- Prefira RGB. Arte em CMYK é convertida, mas as cores podem mudar.
- PSD: o app usa a imagem achatada (salve com "Maximizar compatibilidade"). Se ela estiver cortada ou danificada, o app
  avisa e, quando dá, diz a partir de que linha: salve a arte de novo antes de gerar.

## Requisitos

- macOS 13 ou mais novo, Mac com Apple Silicon.
- Para colocar no Resolve: DaVinci Resolve Studio com o scripting externo ligado.

## Licenças e privacidade

O app é software livre, sob a GNU Affero General Public License versão 3 ou (a seu critério) qualquer versão
posterior: você pode usá-lo, estudá-lo, modificá-lo e redistribuí-lo nos termos dessa licença. O
código-fonte de cada versão vai publicado junto dela, em
https://github.com/guidelamuta/onda-apps-releases/releases (arquivo "…-source.zip"), e o texto da licença
está em **Ajuda → Licenças**.

O Rolling Creator não coleta nem envia dados. Ele só acessa a internet para procurar atualizações e
baixar o FFmpeg (no GitHub). As licenças dos componentes estão em **Ajuda → Licenças**.

## Termos de uso e marcas

O app é gratuito e fornecido como está, sem garantia de nenhum tipo, expressa ou implícita; o uso é por
conta e risco de quem usa. Use o app só com material que você tem o direito de usar.

## Apoie

Gostou do app? Você pode apoiar o desenvolvimento com um café: https://buymeacoffee.com/guidelamuta (também em **Ajuda → Apoiar com um café**). É opcional: o app é e continua gratuito.
