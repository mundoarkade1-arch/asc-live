# DECISIONS — decisões e motivos

1. **Pacote `com.asclive.tvbox`** e chave de Keystore `asc_live_key`, para não conflitar com o app antigo.
2. **Telas montadas em código Java** (sem XML de layout): menos ids cruzados para errar e mais leve.
3. **Reaproveitado do ASC Cine** só a lógica: login, perfis, atualização, código do aparelho,
   segurança, imagens. Filmes, séries, Top 10, banner e progresso foram apagados.
4. **Código do aparelho:** mesmo Supabase do app antigo (o ASC Admin continua igual).
5. **Só canais ao vivo na lista.** `Catalog` guarda a lista completa e aplica o controle parental
   na hora de devolver (ligar ou desligar o parental não pede rede).
6. **(SUBSTITUÍDA pela 18)** Versões do mesmo canal viram um canal (chave = nome sem acento e sem SD/HD/FHD/4K/H265/50fps/
   colchetes/"BR:"; "Sport TV" = "SporTV"). Ordem: FHD, HD, sem qualidade, SD, 4K. H265 depois da
   mesma qualidade (o TX9 pode não aguentar). 4K só abre sozinho se for a única opção.
7. **Fonte dos jogos (ESPN, com TheSportsDB de reserva):** API pública da ESPN (não oficial, sem chave). Pede de ontem a amanhã e filtra
   pelo dia do aparelho (o fuso da ESPN pode ser outro). Se falhar: "Sem jogos agora".
8. **Qual canal passa qual jogo:** tabela editável (`transmissoes.json`) + canais da lista com o nome
   de um dos times (mínimo de 4 letras). Nenhuma fonte grátis é 100% certa.
9. **Player (LivePlayer):** ExoPlayer único; buffer 3000/15000/1500/3000 ms (o mínimo não pode ser menor que
   o de rebuffer, senão o ExoPlayer lança erro); conexão 15 s, leitura 30 s, watchdog 45 s; fallback de
   decodificador; 1080p máximo; TS direto com `FLAG_ALLOW_NON_IDR_KEYFRAMES`. Trocar de canal = `setMediaItem` + `prepare`.
10. **Estabilidade:** erro ou 45 s travado -> próxima versão; acabaram as versões -> até 3 reconexões
    só da primeira versão; só então mostra erro. Última versão boa por canal fica em
    SharedPreferences (`asc_live_last`, guarda só o id do canal, nunca o endereço).
11. **Ao sair do player** (Voltar ou app em segundo plano) o vídeo para e a conexão é solta: servidores
    IPTV limitam telas ao mesmo tempo.
12. **Pré-aquecer** (focar 300 ms em um canal): só DNS + conexão TCP curta, sem pedir o vídeo, para não
    gastar uma "tela" do servidor.
13. **Zapping:** a troca de canal aparece na tela na hora, mas o vídeo só pede o novo canal 250 ms
    depois (quem zapeia rápido não abre vários canais à toa).
14. **Favoritos** guardam a chave do canal (nome com resolução) e ficam num armazenamento único do aparelho
    (arquivo `asc_favs`, criptografado). Os perfis foram removidos; favoritos antigos por perfil são importados.
15. **Busca em memória** (sem índice em disco), pela chave do canal: sem acento, sem ligar para HD/4K.
16. **Controle remoto:** nas telas, a grade e as listas controlam o foco (linhas não são focáveis).
    A Ao vivo tem categorias à esquerda; direita leva à grade, esquerda na primeira coluna volta
    às categorias.
17. **Removido:** "Itens bloqueados" (só existia na tela de detalhe do Cine) e `UserLists`.
18. **Cada resolução é um canal (como no ASC TV Box).** O agrupamento SD/HD/FHD/4K (decisão 6) e a tela de
    escolher resolução foram tirados a pedido do dono: a lista mostra "Premiere 1 SD", "Premiere 1 HD"... e
    OK abre o canal escolhido direto. `ChannelGroup` ficou com uma só versão (a classe e a lista `variants`
    ficaram para não mexer no player). Favoritos e busca usam `ChannelGroup.key()` (nome com resolução).
19. **Programação (EPG) igual ao TV Box:** "Agora / A seguir" nos cartões (só dos canais visíveis, 1 min de
    cache) e janela completa na tecla de menu. OK longo continua favoritando (o TV Box usa OK longo para a
    programação; aqui ele é dos favoritos). Player: Baixo = próximo canal, Cima = anterior (como no TV Box).
20. **Cabeçalhos IPTV por canal:** o parser preserva URL efetiva, URL original e apenas cabeçalhos HTTP
    reconhecidos. O player cria um `DefaultHttpDataSource.Factory` por transmissão para que os cabeçalhos
    também sejam aplicados às requisições HLS e não vazem para outro canal.
21. **Diagnóstico seguro do player:** não habilitar o `EventLogger` padrão porque ele pode registrar URI
    completa em Logcat. Usar `AnalyticsListener` próprio com resumo seguro, Content-Type, estado, decoder,
    primeiro frame e cadeia de causas, preservando a regra de nunca registrar credenciais ou URLs privadas.
22. **Diagnóstico persistente:** cada sessão de reprodução grava eventos em arquivo privado, com rotação
    limitada. A exportação passa pelo `FileProvider` existente e só disponibiliza uma cópia TXT sanitizada.
23. **Build e distribuição:** Gradle Wrapper 8.7 com AGP 8.5.2. O workflow `.github/workflows/main.yml` roda a cada
    mudança na `main`: testes (só avisam), APK, assinatura com `apksigner` (Secrets do repositório) e, só se
    assinado, Release `vN` com `ASC-Live.apk`, SHA-256 e `version.json`. O `app/build.gradle` não assina.

## Glassmorfismo sem blur
O vidro é feito com cor translúcida + degradê de brilho + borda fina (`Ui.glass*`). Blur real exige API 31+ ou capturar o fundo, e pesa em TV Box antigo (minSdk 21). Reavaliar só se o TX9 aguentar.

## Futebol do torcedor: fontes e "só canal certo"
- Times, calendário e escalação vêm da API pública (não oficial) da ESPN, sem chave: `/teams`, `/scoreboard?dates=INICIO-FIM&limit=500` (uma consulta por liga de `ligas.json`) e `/summary?event=ID` (campo `rosters`). Se a janela de datas não trouxer jogos de um time, tenta `/teams/ID/schedule`.
- Nenhuma fonte grátis diz em qual canal BRASILEIRO passa cada jogo. Por isso o popup mostra como "confirmado" só: (1) canal de evento da lista com os dois times no nome; (2) programação (EPG) da própria lista; (3) grade de TV do Brasil do TheSportsDB. As emissoras da ESPN deixaram de valer (são dos EUA). Se não há nenhum, avisa e oferece, separado e rotulado "NÃO confirmado", os canais de `transmissoes.json`.
- A ESPN só publica a escalação cerca de 1 h antes do jogo. Antes disso a tela mostra a do último jogo do time, marcada como "Provável".
- Pontos de atenção: a ESPN pode mudar rotas sem aviso; o código foi escrito para falhar sem travar (cada liga independente, cache em arquivo). Não foi testado contra a internet real neste ambiente.
