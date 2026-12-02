# Cyber PvP HUD

HUD do Cyber PvP para FiveM com vRP. A interface mostra informações do personagem e da arma equipada. O servidor registra XP, abates e nível por passaporte.

## Instalação

1. Baixe o projeto e coloque a pasta que contém `fxmanifest.lua` em `resources/[local]/hud`. O cliente e o servidor usam o nome `hud` na comunicação via Tunnel.
2. Use uma base vRP compatível com os arquivos de configuração e as funções de banco usadas pelo recurso. O manifesto lista os arquivos necessários. A conta de banco precisa conseguir criar a tabela `hud_stats` no primeiro início.
3. Adicione `ensure hud` ao `server.cfg` depois do vRP.

## Dentro do jogo

A HUD inicializa após a escolha do personagem. Use `/hud` para solicitar a inicialização se ela ainda estiver pendente. Com `/foto`, o jogador pode escolher uma imagem do computador ou colar uma foto para usar no perfil.

A interface compilada está em `web/` e já acompanha o recurso.
