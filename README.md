🥊 SPARRING NIGHT — Alliance Muay Thai

Aplicação web interativa em arquivo único (index.html) para organizar sorteios de sparring da Alliance Muay Thai (@amt_alliancemuaythai), com visual estilo transmissão de evento de luta (Fight Night), cronômetro de round com gongo e layout otimizado para celular (mobile) e desktop.

Simples, rápido e direto ao ponto: adicione os nomes, sorteie lutas inéditas e controle os rounds direto pelo navegador.

✨ Funcionalidades

🎯 Sorteio Inteligente (Anti-Repetição)

Cadastro rápido: adicione alunos um por vez ou cole uma lista inteira (separada por linha ou vírgula), com bloqueio automático de nomes repetidos.

Botão + Exemplo: carrega 9 atletas na hora para testar o sistema.

Algoritmo anti-repetição: usa backtracking embaralhado para garantir confrontos inéditos ao longo das rodadas.

Troca individual de adversário: altere qualquer luta direto no card sem repetir confrontos.

Rotação justa da reserva: com número ímpar de atletas, prioriza quem ainda não ficou no descanso.

Desfazer última rodada (↩ Desfazer): reverte a última rodada sorteada sem bagunçar o histórico.

Gaveta lateral (Atletas): visualize e remova alunos a qualquer momento.

🔔 Cronômetro de Round com Gongo

Presets rápidos: 2m / 1m, 3m / 1m e 5m / 1m.

Tempo personalizado: defina qualquer duração de luta e descanso em segundos.

Contagem regressiva (3-2-1): bipes curtos de preparação antes do gongo inicial.

Aviso de 10 segundos finais: som de clapper (toque de madeira) quando faltam 10s para acabar o round.

Gongo metálico (Web Audio API): sem arquivos externos de áudio — 1 toque no início da luta/round e 3 toques no fim do round.

Modo Tela Cheia (⛶ Tela Cheia): relógio gigante e centralizado para todo mundo enxergar do tatame.

Tela sempre acesa (Wake Lock): evita que a tela do celular apague enquanto o cronômetro estiver rodando.

Atalho no PC: pressione Espaço para iniciar/pausar o timer.

📱 Otimizado para Mobile & Compartilhamento

Barra de navegação fixa no celular: atalhos rápidos para Atletas, Sortear, Timer e Histórico.

Layout responsivo: nenhum botão corta ou sai da tela em celulares pequenos (com proteção contra zoom automático no iOS).

Copiar Card para WhatsApp: gera o texto formatado da rodada pronto para colar no grupo da academia.

Histórico persistente (localStorage): salva alunos, confrontos já realizados e progresso da temporada automaticamente no navegador.

🚀 Como usar

Localmente

Baixe ou clone este repositório.

Abra o arquivo index.html em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).

Adicione os nomes dos alunos (ou clique em + Exemplo) e clique em SORTEAR LUTAS.

No GitHub Pages

Suba o arquivo index.html para o repositório no GitHub.

Vá em Settings → Pages.

Em Branch, selecione main e a pasta / (root), depois clique em Save.

Acesse o link gerado pelo GitHub Pages direto no celular ou computador!

🛠️ Tecnologias utilizadas

HTML5 & JavaScript (Vanilla)

Tailwind CSS (via CDN)

Google Fonts (Anton, Space Grotesk e Inter)

Web Audio API (gongo, clapper de 10s e contagem 3-2-1)

Screen Wake Lock API (mantém a tela do celular acesa durante o round)

Fullscreen API (cronômetro em tela cheia)

localStorage (persistência dos dados no navegador)

📸 Créditos

Desenvolvido para os treinos de sparring da Alliance Muay Thai — @amt_alliancemuaythai.

Sawadee Krap! 🙏
