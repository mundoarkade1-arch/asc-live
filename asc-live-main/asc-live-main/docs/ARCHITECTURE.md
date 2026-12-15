# ARCHITECTURE

```
MainActivity (porta de entrada: senha do app, se ligada -> login ou tela principal)
 ├─ LoginActivity      servidor | M3U | código do aparelho
 ├─ ShellActivity      cabeçalho (MainHeader) + menu lateral (Sidebar) + UMA tela por vez (Screen)
 │    ├─ FootballScreen   jogos e times -> MatchDialog (canais confirmados do jogo)
 │    ├─ LiveScreen       categorias + grade de canais
 │    ├─ FavoritesScreen  canais favoritos
 │    ├─ SearchScreen     busca de jogos, times e canais
 │    └─ SettingsScreen
 └─ LivePlayerActivity    tela cheia; usa o LivePlayer (um ExoPlayer só)
```

Dados de canais: `Catalog` é a única ponte para a lista (Xtream ou M3U). Ordem: memória, arquivo
(`LiveCache`, 6 h), servidor. Só canais AO VIVO são lidos. `Catalog.allGroups` devolve UM `ChannelGroup`
por canal da lista (cada resolução é um canal, como no ASC TV Box); a chave de busca é calculada só quando
alguém pede. Programação (EPG): `EpgCache` (1 min, 80 canais) nos cartões e no player; `EpgDialog` na tecla
de menu.

Futebol: `FootballApi` (ESPN, cache de 15 min) devolve `Match`; `Broadcasts` cruza o jogo com os
canais da lista usando `assets/transmissoes.json` e o nome dos times.

Player: `LivePlayer` cria o ExoPlayer uma vez. Erro ou travada de 45 s: reconecta (até 3 vezes) e só então
mostra o erro (cada canal tem uma versão só). Cada transmissão tem o seu `DataSource` com os cabeçalhos do canal.

Tudo que faz rede ou disco pesado roda em `Bg` (ou thread própria) e nunca na thread principal.
Armazenamento privado: login (Keystore), favoritos e cache de canais (`Secure`), ajustes. Um login e uma lista de favoritos por aparelho (não há perfis).

Foco: a barra lateral é um overlay (não refaz o layout). Seta direita leva ao conteúdo; seta esquerda
na borda volta à barra; seta para cima no topo vai à lupa. Voltar fora de Futebol vai a Futebol;
Voltar em Futebol pergunta se quer sair.
