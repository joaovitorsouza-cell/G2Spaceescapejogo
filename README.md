# Space Escape

Jogo 2D feito na Unity pelo grupo: Mateus Santana Machado, Arthur Garcez de Moraes Carvalho, Guilherme Figueiredo Malaquias e João Vitor Santos Souza.

## Como abrir

1. Instale a Unity **6000.5.9f1** pelo Unity Hub (Installs → Install Editor → Archive, se ela não aparecer na lista).
2. No Unity Hub, clique em **Add → Add project from disk** e escolha esta pasta.
3. Abra a cena `Assets/Scenes/Menu` e aperte **Play**.

## Controles
Para movimentar a nave, utilize as teclas W, A, S e D ou as setas do teclado, permitindo que você se desloque em todas as direções durante a partida.

Para atacar os inimigos, basta segurar a tecla Espaço, fazendo com que a nave dispare continuamente enquanto a tecla estiver pressionada.

Além disso, o jogador pode utilizar a habilidade de teleporte curto, pressionando a tecla Shift. Essa habilidade permite realizar um deslocamento rápido para escapar de ataques ou evitar obstáculos. Porém, após utilizá-la, será necessário aguardar 5 segundos para que ela esteja disponível novamente.



## Como funciona

Sobreviva aos meteoros até o portal carregar. Quando aparecer **PORTAL PRONTO!**, entre no portal para ir ao próximo setor. Depois do terceiro setor você chega à base.

## Scripts

Os scripts do jogo estão em `Assets/Scripts`. A pasta `Assets/Editor` tem os testes e um gerador que montou as cenas, os prefabs e as imagens.

Para trocar uma imagem, basta substituir o arquivo em `Assets/Sprites` mantendo o mesmo nome. Os valores das fases (tempo do portal, quantidade e velocidade dos meteoros) ficam no prefab `Assets/Prefabs/GameManager`, e dá pra mudar pelo Inspector.
