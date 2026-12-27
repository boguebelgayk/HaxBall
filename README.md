# ⚽ Futebol de botão

Jogo de futebol estilo Haxball que roda direto no navegador, sem instalar nada. Dá para jogar sozinho contra bots, em 2 jogadores no mesmo teclado ou online, em salas com até 16 jogadores.

**Jogar:** coloque aqui o link do seu site (veja "Como publicar" abaixo).

## O que tem

- Salas online com lista de salas, anfitrião que monta as equipes e inicia a partida, chat e expulsão de jogadores
- Partida com tempo (padrão 5 minutos) e limite de gols opcional
- 27 mapas, incluindo um sorteado a cada vez, com obstáculos, gelo, lama, bumpers e obstáculos móveis
- Bots clássicos e uma IA que aprende jogando (treinada no próprio navegador)
- Predefinições de ajustes (Padrão, Rápido, Lento, Caótico e outras), cores e nomes dos times
- Controles configuráveis no teclado e controles de toque ajustáveis no celular
- Sons, efeitos visuais e placar

## Controles padrão

| Ação | Teclas |
|---|---|
| Mover (jogador 1) | W A S D ou setas |
| Chutar (jogador 1) | Espaço ou X |
| Mover (jogador 2, mesmo teclado) | setas |
| Chutar (jogador 2) | Ctrl direito |
| Chat | Enter |
| Reiniciar | R |
| Pausar (modo sozinho) | P |

Tudo isso pode ser mudado no botão **Controles** dentro do jogo.

## Como publicar (GitHub Pages)

1. Crie um repositório **público** no GitHub e envie os arquivos `index.html` e `README.md`.
2. Vá em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Depois de um ou dois minutos, o jogo fica em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Lista de salas (opcional)

A lista de salas usa o Firebase Realtime Database. Sem ele o jogo funciona normalmente, mas os amigos entram nas salas pelo código.

1. Crie um projeto no [Firebase](https://console.firebase.google.com) e um **Realtime Database**.
2. Na aba **Regras**, use:
   ```
   { "rules": { "rooms": { ".read": true, ".write": true } } }
   ```
3. Copie o endereço do banco (algo como `https://nome-default-rtdb.firebaseio.com`) e cole na linha `const DB_URL='';` do `index.html`.

As regras acima deixam qualquer pessoa ler e escrever na lista de salas. Não guarde nada importante nesse banco.

## Tecnologias

HTML, CSS e JavaScript puros, em um único arquivo. As conexões entre jogadores usam WebRTC por meio da biblioteca [PeerJS](https://peerjs.com).
