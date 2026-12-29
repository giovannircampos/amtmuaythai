🥊 SPARRING NIGHT — Alliance Muay Thai

Aplicação web interativa em arquivo único (index.html) para organizar sorteios de sparring da Alliance Muay Thai (@amt_alliancemuaythai) com visual estilo transmissão de evento de luta (Fight Night).

Simples, rápido e direto ao ponto: sem cadastro de peso (kg) ou nível — é só adicionar os nomes, sortear e partir para o treino!

✨ Funcionalidades

Cadastro rápido de atletas

Adição individual (1 por vez) ou importação em lote (colando uma lista de nomes separados por linha ou vírgula).

Botão + Exemplo para testar o sorteio rapidamente com 9 atletas.

Gaveta lateral (Roster Oficial) para gerenciar e remover alunos.

Sorteio inteligente anti-repetição

Algoritmo de backtracking embaralhado que garante confrontos inéditos entre os alunos ao longo das rodadas.

Troca individual de adversário direto no card da luta, também evitando repetições.

Rotação justa de reserva: quando o número de alunos é ímpar, o sistema prioriza quem ainda não ficou no descanso.

Histórico persistente (localStorage)

Salva automaticamente os alunos, os confrontos já realizados e o histórico de rodadas no navegador.

Barra de progresso mostrando quantas combinações inéditas já foram feitas (feitos / total possível).

Alerta automático quando todas as lutas possíveis já ocorreram, com opção de zerar o histórico e iniciar um novo ciclo.

Cronômetro de Round com Gongo

Presets rápidos: 2m/1m, 3m/1m e 5m/1m.

Alternância automática entre Round e Descanso.

Som de gongo metálico gerado via Web Audio API (sem arquivos de áudio externos):

1 toque ao revelar o card sorteado e ao iniciar o round;

3 toques ao finalizar o round;

Botão 🔔 Gongo para tocar manualmente.

Trilha do Treino (YouTube / YouTube Music)

Cole o link de qualquer playlist pública do YouTube ou YouTube Music para tocar direto no site.

Botões rápidos de estilos (Rap / Trap, Rock / Metal, Eletrônica, Funk, Sarama / Muay Thai e Treino Pesado) que carregam músicas aleatórias do YouTube.

Controles externos de ⏮ Voltar, ▶ Play / ⏸ Pause, Avançar ⏭ e contador de tempo da música (00:00).

Exportação rápida para WhatsApp

Botão Copiar Card que gera o texto formatado da rodada pronto para colar no grupo da academia.

🚀 Como usar

Baixe ou clone este repositório.

Abra o arquivo index.html em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).

Adicione os nomes dos alunos (ou clique em + Exemplo).

Clique em SORTEAR LUTAS para gerar o card da rodada.

Dica: Não é necessário instalar nada nem rodar servidor local — tudo funciona diretamente no navegador.

🛠️ Tecnologias utilizadas

HTML5 & JavaScript (Vanilla)

Tailwind CSS (via CDN)

Google Fonts (Anton, Space Grotesk e Inter)

Web Audio API (síntese do som de gongo)

YouTube IFrame Embed API (player de playlists e rádios por estilo)

localStorage (persistência dos dados no navegador)

📸 Créditos

Desenvolvido para os treinos de sparring da Alliance Muay Thai — @amt_alliancemuaythai.

Sawadee Krap! 🙏
