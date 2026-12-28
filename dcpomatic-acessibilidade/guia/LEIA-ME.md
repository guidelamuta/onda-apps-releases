# DCP-o-matic Player Patcher

**Acrescenta Libras e audiodescrição ao DCP-o-matic 2 Player.**

*macOS 11 (Big Sur) ou mais novo no Mac com chip Apple · macOS 13 (Ventura) ou mais novo no Mac Intel*

O app baixa o DCP-o-matic 2 Player do site oficial, aplica o plugin de acessibilidade e instala o
Player pronto. No Player aparece o menu **Acessibilidade**, com a janela de Libras e a
audiodescrição. O plugin é software livre (GPL), como o próprio DCP-o-matic.

O app abre em português e fala os mesmos 23 idiomas do Player (**Ajustes…** (⌘,)).

---

## Instalar

1. Abra o `.dmg` e arraste o **DCP-o-matic Player Patcher** para a pasta **Applications**.
   Se já houver uma versão lá, escolha **Substituir**.
2. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
   No macOS 14 ou anterior, basta clicar com o botão direito no app → **Abrir** → **Abrir**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/DCP-o-matic Player Patcher.app"
   ```

## Atualizações

O app procura uma versão nova uma vez por dia. Quando encontra, mostra o que mudou e pergunta se
pode instalar; ele se atualiza e abre de novo sozinho. Para procurar na hora: menu
**DCP-o-matic Player Patcher → Verificar atualizações…**. Para ligar ou desligar a procura
automática: **DCP-o-matic Player Patcher → Ajustes…** (⌘,).

Se a versão nova do app trouxer um plugin mais novo, a janela avisa que o plugin do Player ficou
antigo; clique em **Instalar** para atualizar só o plugin.

---

## Como usar

1. Abra o app, escolha a versão do Player (estável ou beta) e o destino, e clique em **Instalar**.
   O app baixa o Player, aplica o patch e o instala.
2. Também dá para soltar o `.dmg` do Player (baixado do site) na janela ou no ícone do app.
3. Rode o app de novo sempre que sair uma versão nova do Player — ou ligue **Avisar quando sair
   uma versão nova do Player**, que verifica o site a cada 6 horas.

Antes de trocar o Player, o app abre o novo escondido por alguns segundos para conferir que ele abre e
que o plugin carregou. Se ele não abrir neste Mac, nada é trocado: o Player que você já tinha continua no
lugar. Se uma instalação anterior ficou pela metade, o app avisa, e **Instalar** ou **Restaurar** conserta.

Para voltar ao Player original, use **Restaurar o Player original**.

## No Player

No DCP-o-matic 2 Player, abra o menu **Acessibilidade**:

- **Janela de Libras** (⌥⌘L); se ela estava aberta quando o Player fechou, ela abre de novo sozinha;
- **Salvar quadro da Libras…** (⇧⌥⌘S): grava em PNG o quadro do intérprete que está na tela, com o
  título do filme e o tempo no nome do arquivo (para um relatório de QC ou para mandar ao intérprete);
- **Opacidade** da janela de Libras (o tamanho e a posição ficam memorizados);
- **Tamanho da janela de Libras:** 1/4, 1/3 ou 1/2 da altura da tela, para conferir sempre na mesma medida;
- **Posição da janela de Libras:** um dos quatro cantos da tela do Player, ou **Tela cheia no outro
  monitor** (⇧⌥⌘F), para uma sala com projetor ou segundo monitor;
- **Próximo trecho com Libras** (⌥⌘→), **Trecho anterior com Libras** (⌥⌘←) e **Próximo trecho sem
  Libras** (⇧⌥⌘→), para achar onde o intérprete entra e sai sem procurar na mão, e **Primeiro trecho com
  Libras** (⌥⌘↑) e **Último trecho com Libras** (⌥⌘↓), para conferir a sincronia no começo e no fim do filme;
- **Audiodescrição:** desligada (⌥⌘0), mixada ao som do filme (⌥⌘1) ou só a audiodescrição (⌥⌘2);
- **Volume da audiodescrição** (−6 a +12 dB) e o nível dela no trecho atual (também num medidor no pé
  da janela de Libras), para ver se o canal tem som mesmo com a audiodescrição desligada;
- **Deficiência auditiva (HI):** desligado (⌥⌘7), mixado ao som do filme (⌥⌘8) ou só a trilha HI (⌥⌘9).

A audiodescrição e o HI ficam como você deixou da última vez que usou o Player. Exceção: se o DCP não
informa quais são os canais, "só a audiodescrição" e "só a trilha HI" voltam como mixado, para o filme não
ficar mudo; escolha de novo no menu se quiser.

O menu Acessibilidade segue o idioma do próprio Player. DCPs criptografados funcionam depois que a
KDM é carregada no Player.

## Requisitos

- Mac com chip Apple e macOS 11 (Big Sur) ou mais novo, ou Mac Intel com macOS 13 (Ventura) ou
  mais novo.
- Internet para baixar o Player (ou o `.dmg` do Player já baixado).

## Licenças e privacidade

O app (o instalador) é software livre, sob a GNU Affero General Public License versão 3 ou (a seu critério) qualquer versão posterior: você pode usá-lo, estudá-lo, modificá-lo e redistribuí-lo nos termos dessa licença. O código-fonte de cada versão vai publicado junto dela, em https://github.com/guidelamuta/onda-apps-releases/releases (arquivo "…-source.zip"), e o texto da licença está em **Ajuda → Licenças**.

O app inclui software de terceiros (o Sparkle, para as atualizações); os textos estão em **Ajuda → Licenças**.

O plugin que o app instala dentro do Player é software livre, sob a GNU GPL versão 2 ou posterior (a mesma licença do DCP-o-matic), sem nenhuma garantia. O código-fonte completo dele vai publicado junto de cada versão, em https://github.com/guidelamuta/onda-apps-releases/releases (arquivo "…-source.zip", pasta "DCP-o-matic Acessibilidade/src", com a licença em COPYING).

O DCP-o-matic é software livre de Carl Hetherington (https://dcpomatic.com). Este app e o plugin não são afiliados ao projeto DCP-o-matic nem endossados por ele; o nome só indica o programa com que funcionam. O app baixa o Player do site oficial e o modifica no seu Mac; ele não redistribui o DCP-o-matic.

O app não coleta nem envia dados pessoais nem os seus arquivos. Ele só se conecta à internet para procurar atualizações no GitHub e para consultar e baixar o Player no site do DCP-o-matic.

## Termos de uso e marcas

O app é gratuito e fornecido como está, sem garantia de nenhum tipo, expressa ou implícita; o uso é por
conta e risco de quem usa. Os relatórios e conferências que ele gera são apoio técnico: não substituem o
QC da plataforma de destino nem a revisão de quem entrega, e a conferência final de cada entrega é de
responsabilidade de quem a faz. Use o app só com material que você tem o direito de usar.

Os nomes de empresas, produtos e formatos citados neste guia e no app pertencem aos seus donos e aparecem
só para dizer com o que o app trabalha. O app é um projeto independente, sem afiliação, certificação ou
endosso desses donos.

## Apoie o DCP-o-matic

O DCP-o-matic é gratuito e feito por voluntários. Para apoiar o autor, Carl Hetherington: https://dcpomatic.com/donate (também em **Ajuda → Apoiar o DCP-o-matic**).
