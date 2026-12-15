# STATUS — ASC Live

Plano original em `docs/PLANO.md`. Todas as etapas (0 a 10) foram escritas e o dono já testou o app no TX9
mais de uma vez. Depois disso vieram várias rodadas de ajuste.
Este arquivo foi reorganizado: antes ele tinha rodadas com o mesmo número repetidas. Agora está dividido
por assunto, com o estado de hoje primeiro. O que ainda falta provar no aparelho está em "Falta validar".

## Estado de hoje
- **Entrada:** `MainActivity` (senha do app, se ligada) -> login ou tela principal. Não há perfis (`Profiles` e
  `ProfilesActivity` foram removidos). Login e favoritos são únicos por aparelho.
- **Telas:** cabeçalho no topo (marca, lupa, relógio, data, conexão, ajustes) + menu lateral compacto
  (Início, Canais, Esportes, Favoritos, Atualizar, Ajustes) + uma tela por vez.
- **Visual:** verde-escuro `#03231F`, verde-água `#0E9F7E`, dourado `#D4B06A`, texto branco. Vidro sem blur
  (`Ui.glass*`). As paletas antigas (limão, salvia/vermilion, ciano) não valem mais.
- **Canais:** só ao vivo. Cada resolução é um canal (Premiere 1 SD, HD, FHD...). OK abre direto. Cartões e
  linhas mostram "Agora" e "A seguir" (só login por servidor; M3U não tem guia).
- **Player:** um ExoPlayer só; buffer 3000/15000/1500/3000 ms; conexão 15 s, leitura 30 s, watchdog 45 s; até 3
  reconexões; 1080p no máximo. Cima/Baixo troca de canal. OK = faixa de informação. Tecla de menu = lista
  rápida de canais. Números digitam o canal. Nas grades, a tecla de menu abre a programação (`EpgDialog`).
- **Endereço do canal:** Xtream usa a extensão que o servidor informa (`ts` ou `m3u8`; se não informar, `m3u8`).
  M3U entrega a URL original completa e os cabeçalhos (User-Agent, Referer, Cookie...) por canal.
- **Futebol:** time do coração e Meus times, página do time (próximos jogos, resultados, escalação), jogos do
  dia (ESPN, TheSportsDB de reserva, e jogos achados nos nomes dos canais da lista). A janela do jogo mostra SÓ
  canais confirmados (evento na lista, guia da lista ou grade de TV do Brasil).
- **Busca:** lupa no topo; 3 abas (jogos, times, canais).
- **Diagnóstico:** relatório privado da reprodução em Ajustes (ver e exportar), sem endereços nem senhas.
- **Build:** `.github/workflows/main.yml` roda a cada mudança na `main`: testes (só avisam), APK, assinatura
  com os 4 Secrets e Release `vN` com `ASC-Live.apk` e `version.json`. Sem os Secrets, o APK sai só como
  arquivo de teste. O `app/build.gradle` não assina.

## Falta validar no TV Box (TX9)
- [ ] Reprodução real HLS/TS, primeiro quadro, áudio e troca de canais.
- [ ] Capturar o diagnóstico de uma falha real (Ajustes -> diagnóstico) e exportar.
- [ ] Futebol: jogos de hoje, time do coração, canais confirmados. A ESPN e o TheSportsDB não são APIs
      oficiais; a grade de TV do TheSportsDB é mantida por voluntários e pode faltar jogo.
- [ ] Foco do controle remoto em todas as telas (setas, OK, Voltar, menu).
- [ ] Texto sobre o vidro: se ficar fraco, subir o alfa em `C.GLASS_TINT` e `C.GLASS_STRONG_TINT`.
- [ ] Os testes do workflow passam? (o passo "Rodar os testes" só avisa; olhar a bolinha amarela no Actions.)

## Pontos de atenção
- `assets/transmissoes.json` é uma sugestão inicial de emissoras por campeonato. O dono precisa conferir e
  ajustar (é só editar o arquivo, sem mexer em código).
- ESPN: se mudar a API ou cair, a tela Futebol mostra "Sem jogos agora" e o resto do app segue.
- O pré-aquecimento só resolve o DNS e abre uma conexão curta (sem pedir o vídeo), para não gastar uma "tela"
  do servidor IPTV.
- Nenhum endereço de canal, usuário, senha ou servidor é registrado em log (o diagnóstico usa só esquema,
  tamanho e um código curto).
- O projeto está na pasta `asc-live-main/asc-live-main/` do repositório; o workflow já sabe disso.

## Histórico por assunto
**Etapas do plano:** 0 repositório; 1 renomear e limpar; 2 só canais ao vivo (`Catalog`, `LiveCache`); 3 agrupar
versões (depois trocado por "cada resolução é um canal"); 4 player; 5 tela Ao vivo; 6 Favoritos e busca; 7 jogos do
dia; 8 canais do jogo; 9 tela Futebol; 10 acabamento.

**Canais e controle remoto:** sem agrupar resoluções; "Agora / A seguir" nos cartões; Cima/Baixo troca de
canal como no ASC TV Box; tirada a "Qualidade preferida" dos Ajustes; favoritos antigos (sem resolução na
chave) deixaram de valer; OK longo favorita; OK abre direto.

**Player (correções):** o buffer `(2500, 15000, 1200, 3000)` violava a regra do ExoPlayer (mínimo >= rebuffer) e
nenhum canal abria; corrigido para `(3000, 15000, 1500, 3000)` com reserva para o padrão. Capa "Abrindo..." removida.
Bolinha de carregamento gira com relógio próprio. Proteção contra grupo/variante inválidos, URL inválida, erro
duplicado e falha de criação do player. Timeouts ajustados para IPTV. Logs seguros (sem URL, usuário ou senha).

**Lista M3U e Xtream:** parser separa URL efetiva, URL original e cabeçalhos (pipe, EXTVLCOPT, EXTHTTP); URLs longas
não são cortadas (limite de 1 MiB); um `DataSource` por canal; Xtream normaliza a barra final do servidor e
respeita a extensão informada. Testes unitários para parser, download HTTP, URLs Xtream e diagnóstico.

**Futebol:** a ESPN não aceita intervalo de datas (consulta ontem, hoje e amanhã); TheSportsDB como reserva; filtro
com margem de 8 h; erro de rede separado de "sem jogos" (botão Tentar de novo). Página do time: busca em etapas
(liga do time, todas as ligas, calendário do time) e mostra o motivo da falha. Canais "confirmados" só por evento
na lista, guia da lista (`xmltv` completo) ou grade de TV do Brasil; as emissoras da ESPN (dos EUA) deixaram de
valer. O próximo jogo aparece em destaque; jogos passados saem da lista.

**Visual:** passou por várias paletas (limão, salvia, ciano) até a atual, verde-escuro com verde-água e dourado.
Vidro sem blur (pesa em TV Box). Esqueleto de carregamento (`Skeleton`). Cartões de jogo com emissoras e canais
em ícones compactos.

**Diagnóstico:** relatório por sessão em `files/playback-diagnostics`, com rotação por quantidade e tamanho,
exportado pelo `FileProvider`.
