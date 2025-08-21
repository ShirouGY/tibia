Visão geral
Objetivo: criar um servidor estilo Tibia, com temática inspirada em Kimetsu no Yaiba
(KY), combate cinematográfico, progressão hardcore e zero tolerância a bot
(elfbot/cavebot/skillbot). O foco é retenção por desafios, domínio mecânico e sensação
de “melhorar de verdade”.
Pilares - Client próprio (OTClient v8) + servidor TFS 1.3+/1.4 com RevScriptSys. -
Protocolo custom, checagens de integridade e telemetria comportamental. - Game
design “hardcore justo”: morte significativa, XP baixo/moderado, metas de maestria
diárias/semanais. - Combate técnico com stances, breathing meter e combo inputs.
1) Stack técnico detalhado
 Servidor: The Forgotten Server (TFS >= 1.3/1.4) com RevScriptSys para scripts
avançados e extensíveis em Lua.
 Cliente: OTClientV8 com interface personalizada, suporte a shaders, animações
complexas, multiplataforma (Windows/Android).
 Banco de dados: MariaDB/MySQL para produção; SQLite para
desenvolvimento local.
 Build/CI: CMake, vcpkg, GitHub Actions para integração contínua; Docker para
ambientes padronizados.
 Painel de administração: Gesior/Modern AAC ou painel custom em
Node.js/Next.js com API Lua/REST.
 Hospedagem: VPS dedicada (mínimo 2 CPUs, 8–16 GB RAM, NVMe); uso de
Cloudflare como proxy + firewall; logs centralizados via Grafana/Loki.
Observação: evitar client 8.6 vanilla, altamente compatível com bots antigos. OTCv8
moderno é recomendado.
2) Estrutura de projeto (esqueleto)
kimetsu-ot/
 server/ # TFS com módulos custom (src/ + data/)
 client/ # OTCv8 custom (themes/, modules/, shaders/)
 tools/ # scripts de conversão de sprites, empacotamento, JSON de
efeitos
 assets/ # sprites, sfx, bgm (licenças compatíveis)
 ops/ # docker, scripts de deploy, backups
 docs/ # GDD, roadmap, balance, wiki
Passos de bootstrap 1. Forkar TFS 1.4 e habilitar RevScriptSys. 2. Clonar OTCv8 e
implementar feature flags para protocolo custom. 3. Implementar obfuscation layer leve
(handshake + salt por sessão) e checksum de módulos. 4. Criar pipeline de build para
release do servidor e auto-updater do client.
3) Anti-bot: arquitetura em camadas
3.1 Prevenção - Client obrigatório OTCv8 com handshake + salt por sessão, assinatura
de módulos e memory guard leve. - Desativar hotkeys automáticas de macros; autouse restrito a funções de qualidade de vida sem vantagem competitiva. - Map design
anti-cavebot: microquebra-cabeças contextuais, waypoints dinâmicos, eventos
aleatórios que exigem atenção do jogador.
3.2 Detecção - Perfil de sessão baseado em padrões de cliques, variação de rota,
jitter, latência vs ação. - FSM de comportamento para sequências exatas de teclas,
loops de tile e timing de poções impossíveis para humanos. - Sensores de combate:
checagem de reação a emotes de bosses, fake-cast checks.
3.3 Reação - Shadow flag: redução de loot/XP sem aviso. - Soft prompts: mini-quests
de verificação aleatórias. - Softban: kick para zona segura + cooldown. - Hardban:
suspensão em reincidência ou cheats detectados.
3.4 Mini-eventos de atenção - “Respiração irregular”: ajuste rápido de breathing slider;
bots falham. - “Corte preciso”: tiles especiais surgem aleatoriamente e exigem input
correto em tempo limitado.
4) Game design hardcore
 Rates de XP: L1–30 x3, 31–80 x1.5, 81+ x1.0.
 Morte significativa: perda de 8% XP (máx. 1 nível), chance de drop de item
não-protegido, ferimento temporário (−5% stats por 15 min).
 Breathing meter: influencia dano/velocidade; penalidade por overbreath.
 Quests diárias/semanais para pontos de Escola de Respiração e cosméticos.
 Party incentives: bônus de XP por diversidade de stances e combos.
5) Sistema de combate: Stances, Respiração e
Combos
 4 stances iniciais: Água, Chama, Trovão, Hashira Híbrido.
 Breathing Meter (0–100) consome energia para usar forms; recarrega com
movimentos.
 Stance switches: cooldown curto, cancels táticos.
 Combo inputs: sequências de teclas dentro de windows de 500–800ms.
6) Pipeline de animações/sprites
 Spritesheets 64x64 ou 96x96, 6–12 frames por form.
 JSON de efeito por spell: partículas, trails, glow.
 Shaders simples: outline pulsante, blur direcional, screen shake.
Exemplo JSON de efeito
{
 "id": "water_slash",
 "frames": 8,
 "fps": 14,
 "offset": {"x": 0, "y": -8},
 "particles": [
 {"type": "splash", "rate": 12, "life": [120,180], "speed": [35,60]},
 {"type": "mist", "rate": 6, "life": [200,300], "alpha": [0.3,0.7]}
 ],
 "cameraShake": {"amp": 2, "duration": 120},
 "sound": "sfx/water_slash_01.ogg"
}
7) Spells/Combate (servidor Lua)
 Estrutura modular para cada form com checagem de breathing, dano e trigger de
efeitos no client via opcodes custom.
8) Anti-bot: attention checks
 Eventos periódicos que requerem input rápido ou respostas em mini-UIs.
 Penalidades leves para falhas, punções graduais para reincidência.
9) Conteúdo inicial (vertical slice)
 Cidade inicial + 2 hunts.
 2 stances básicas com 8 forms.
 Boss roteirizado, HUD completo, efeitos básicos e atenção mínima
implementada.
10) Economia e progressão
 Loot focado em materiais, crafting de armas com affixes leves e cosméticos
sazonais.
 Sinks: reparo, encantamentos temporários, fast-travel limitado.
11) Infraestrutura e segurança
 Firewall L7, limitação de IP/ASN, logs críticos, backups horários e diários.
12) Legal/IP
 Evitar uso direto de Kimetsu no Yaiba; criar tema próprio inspirado, com nomes
originais.
13) Próximos entregáveis
 Repositório base com TFS + módulos (breathing, stances, attention checks)
 OTCv8 com HUD e efeitos water_slash/flame_burst
 Mapas vertical slice com waypoints dinâmicos
 Painel admin, pipeline de build e logs anti-bot
