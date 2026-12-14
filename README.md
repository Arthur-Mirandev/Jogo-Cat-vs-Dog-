
# Cat vs Dog

Jogo desenvolvido no **Construct 3**, com projeto salvo no formato `.c3p`. O projeto apresenta uma fase de plataforma na qual o jogador controla o personagem Steven, coleta itens e precisa evitar o personagem Marcus.

## Sobre o jogo

O jogo contém uma tela inicial, uma tela com orientações, a fase principal, uma tela de derrota e uma tela de vitória. Durante a fase, o jogador coleta peixes e itens identificados como `la`. A pontuação é contabilizada por duas variáveis globais.

## Como executar

1. Abra o [Construct 3](https://www.construct.net/).
2. Selecione a opção para abrir um projeto existente.
3. Escolha o arquivo `Cat VS Dog Finalez.c3p`.
4. Aguarde o carregamento dos recursos e utilize a opção **Preview/Visualizar** para executar o jogo.

> O arquivo `.c3p` contém o projeto editável do Construct 3, incluindo eventos, layouts, objetos e recursos de imagem/áudio.

## Telas e fluxo do jogo

| Tela/Layout | Função |
|---|---|
| `Home` | Tela inicial. O botão de início leva à tela de objetivo. |
| `objetivo` | Apresenta a etapa de objetivo/instruções. O botão de jogar inicia a fase. |
| `Fase` | Fase principal, com personagens, cenário, itens coletáveis e pontuação. |
| `Game over` | Tela exibida quando ocorre a colisão de Marcus com Steven. Permite continuar ou voltar ao início. |
| `victory` | Tela de vitória, com opções para reiniciar ou voltar ao início. |

## Personagens e objetos

- **Steven:** personagem controlado pelo jogador. Possui animações de parado, caminhada e pulo, além dos comportamentos de plataforma, restrição ao layout e centralização da câmera.
- **Marcus:** personagem adversário. Possui comportamentos de plataforma, projétil, retorno ao layout e perseguição.
- **peixe:** item coletável que incrementa a variável `Peixes`.
- **la:** item coletável que incrementa a variável `las`.
- **Cenário e obstáculos:** objetos como chão, pedra, arbusto e árvore compõem o ambiente da fase.
- **Interface:** inclui elementos de menu, textos, botões de continuar, reiniciar e retorno à tela inicial.

## Controles

O personagem Steven utiliza o comportamento **Plataforma** do Construct 3 e o projeto inclui eventos de teclado para orientar a direção do personagem (esquerda e direita). Os comandos efetivos de movimento e pulo dependem das configurações do comportamento Plataforma no projeto.

## Regras e lógica identificadas

- Ao mover Steven, sua animação muda para caminhada; quando para, muda para parado.
- Ao pular, é reproduzido um efeito sonoro e a animação de pulo é iniciada.
- Ao colidir com um peixe, o item é removido e `Peixes` aumenta em 1.
- Ao colidir com um objeto `la`, o item é removido e `las` aumenta em 1.
- Quando Marcus colide com Steven, o jogo interrompe os sons e muda para a tela `Game over`.
- A condição de vitória configurada na folha de eventos verifica se `Peixes` e `las` atingiram, cada um, pelo menos 50; quando isso ocorre, o jogo muda para `victory`.
- Na tela de derrota, **continue** reinicia a fase e **Home** retorna ao menu. Na tela de vitória, **restart** reinicia a fase e **Home2** retorna ao menu. Essas ações também redefinem as variáveis globais.

## Organização técnica

O projeto está organizado em:

- **Object Types:** personagens, itens, cenário, interface e objetos de áudio/teclado.
- **Layouts:** `Home`, `objetivo`, `Fase`, `Game over` e `victory`.
- **Event Sheets:** folhas de eventos separadas para a fase, menu, objetivo, derrota e vitória.
- **Images e recursos de áudio:** sprites, animações, cenários e efeitos/músicas utilizados pelo jogo.

## Observações

- O nome do arquivo do projeto é `Cat VS Dog Finalez.c3p` e o nome interno registrado no projeto é `Cat vs Dog`.
- A condição de vitória exige a coleta de 50 unidades de cada tipo (`Peixes` e `las`), conforme os eventos encontrados no projeto.
- Este README descreve a estrutura e as regras identificadas no arquivo do projeto. Para confirmar ou alterar teclas, velocidades, colisões e demais parâmetros, abra os comportamentos e as folhas de eventos no Construct 3.
