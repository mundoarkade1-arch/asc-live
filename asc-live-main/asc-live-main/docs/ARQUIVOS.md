# ARQUIVOS — o que cada arquivo faz (pasta `app/src/main/java/com/asclive/tvbox`)

## Entrada e login
| Arquivo | Para que serve |
|---|---|
| MainActivity | porta de entrada: senha do app (se ligada) -> login ou tela principal |
| LoginActivity, LoginChecker | login por servidor Xtream, link M3U ou código do aparelho |
| AppLock, ParentalStore, PinDialog | senha do app e controle parental |
| CredentialStore, Secure | login do aparelho e criptografia (Keystore, chave `asc_live_key`) |
| DeviceLink | código do aparelho (mesmo Supabase do ASC Admin) |
| Updater, UpdateUi | atualização do app pelo GitHub (valida o SHA-256 e abre o instalador do Android) |

Não há perfis: `Profiles` e `ProfilesActivity` foram removidos. Login e favoritos são únicos por aparelho.

## Lista de canais
| Arquivo | Para que serve |
|---|---|
| XtreamApi | servidor Xtream: categorias, canais ao vivo, guia (EPG), grade completa (`xmltv`), endereço do canal |
| M3uApi | lista M3U: lê só canais ao vivo; guarda URL, URL original e cabeçalhos por canal |
| LiveCache | arquivo guardado (criptografado, 6 h) com categorias e canais |
| Catalog | ponte única: `liveCategories`, `liveChannels`, `allLive`, `allGroups`, `urlOf`, `clearCache` |
| ChannelNames | nome do canal -> chave (`fullKey` com resolução), qualidade (SD/HD/FHD/UHD4K), H265 |
| ChannelGroup | UM canal da lista (nome com resolução, logo, categoria); chave e qualidade calculadas sob demanda |
| EpgCache | programação "agora / a seguir" dos canais (1 min, 80 canais, 2 pedidos por vez) |
| EpgDialog | janela da programação do canal (tecla de menu sobre um canal, nas grades) |
| Skeleton | esqueleto de carregamento (blocos de vidro com brilho que passa) |
| LoadingSpinner | bolinha de carregamento que gira (relógio próprio, não depende das animações do sistema) |

## Player
| Arquivo | Para que serve |
|---|---|
| LivePlayer | UM ExoPlayer reaproveitado; buffer de ao vivo; `DataSource` por canal; troca de versão e reconexão; pré-aquecer |
| LivePlayerActivity | tela cheia: zapping, OK = faixa de informação sobe, tecla de menu = lista rápida, número do canal |
| LiveSession | lista de canais, posição e versão passadas ao player (em memória) |
| PlaybackDiagnostics, PlaybackDiagnosticsDialog | relatório privado da reprodução (sem endereços nem senhas), para ver e exportar em Ajustes |

## Telas
| Arquivo | Para que serve |
|---|---|
| ShellActivity, MainHeader, Sidebar, Screen | tela principal: cabeçalho (lupa, relógio, ajustes) + menu lateral + uma tela por vez |
| FootballScreen, MatchDialog | Futebol: jogos e times -> janelinha com os canais confirmados do jogo |
| TeamView, TeamCard | página do time e cartão de time |
| LiveScreen | Ao vivo: categorias + grade (ou lista) de canais |
| FavoritesScreen, Favorites | canais favoritos do aparelho |
| SearchScreen, SearchKeyboard | buscar jogos, times e canais |
| GroupGridScreen, ChannelAdapter, ChannelCard, TvGrid | grade de canais em cartões |
| ChannelRow | linha de canal (lista da tela Ao vivo) |
| SettingsScreen | Ajustes (limpar cache, segurança, atualização, diagnóstico) |

## Futebol (dados)
| Arquivo | Para que serve |
|---|---|
| FootballApi, Match | jogos do dia pela API pública da ESPN (cache de 15 min), com TheSportsDB de reserva |
| ListGames | jogos achados nos nomes dos canais da própria lista ("Time A x Time B"), plano B |
| Teams, FavTeams | lista de times (ESPN, com brasão) e times favoritos / do coração |
| Fixtures, Lineups | calendário de jogos dos times e escalação (ESPN) |
| Broadcasts | quais canais passam o jogo (evento na lista, guia da lista, grade de TV do Brasil, tabela) |
| `assets/ligas.json` | ligas consultadas (editável) |
| `assets/transmissoes.json` | emissoras por liga (editável) |

## Testes (pasta `app/src/test/java/com/asclive/tvbox`)
| Arquivo | Para que serve |
|---|---|
| M3uApiTest | parser M3U: atributos, cabeçalhos, URLs longas |
| M3uApiHttpTest | download da lista M3U com servidor local: redirect, UTF-8, erro 404 |
| XtreamApiTest | geração de URLs Xtream |
| PlaybackDiagnosticsTest | relatório persistente e sanitização |

## Build e atualização
| Arquivo | Para que serve |
|---|---|
| `gradlew`, `gradlew.bat`, `gradle/wrapper` | Gradle Wrapper 8.7 |
| `.github/workflows/main.yml` | a cada mudança na `main`: testes (só avisam), APK, assinatura e Release `vN` |
| `app/build.gradle` | versão pelo número da execução; não assina (quem assina é o workflow) |

## Ferramentas
Ui, C (paleta), Bg, Dialogs, ImageLoader, AppPrefs.
