# Painel-de-Controle
Painel de Controle
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Painel de Locomotivas</title>
    <style>
        body { font-family: sans-serif; background: #f0f2f5; padding: 20px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 20px; }
        
        .card { 
            background: white; border-radius: 12px; padding: 15px; 
            box-shadow: 0 4px 6px rgba(0,0,0,0.1); border: 4px solid transparent;
            transition: all 0.3s ease;
        }

        h3 { margin-top: 0; color: #333; font-size: 1.1rem; }
        input, textarea { width: 100%; margin-bottom: 10px; padding: 8px; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
        
        .timer-display { 
            font-size: 1.2rem; font-weight: bold; text-align: center; 
            padding: 10px; background: #eee; border-radius: 5px; margin-bottom: 10px;
        }

        .buttons { display: flex; gap: 5px; }
        button { flex: 1; padding: 10px; border: none; border-radius: 4px; cursor: pointer; color: white; font-weight: bold; }
        .btn-save { background-color: #28a745; }
        .btn-clear { background-color: #dc3545; }

        /* Animação Alerta */
        @keyframes alert-blink {
            0% { border-color: yellow; background-color: #fff9c4; }
            50% { border-color: red; background-color: #ffcdd2; }
            100% { border-color: yellow; background-color: #fff9c4; }
        }
        .warning-blink { animation: alert-blink 1s infinite; }
    </style>
</head>
<body>

    <h2 style="text-align: center;">Painel: Locomotivas Desligadas (48h)</h2>
    <div class="grid" id="painel"></div>

    <script>
        const TOTAL_CARDS = 10;
        const LIMIT_HOURS = 48;

        function createCards() {
            const container = document.getElementById('painel');
            for (let i = 1; i <= TOTAL_CARDS; i++) {
                const savedData = JSON.parse(localStorage.getItem(`loco_${i}`)) || {};
                
                const card = document.createElement('div');
                card.className = 'card';
                card.id = `card-${i}`;
                
                card.innerHTML = `
                    <h3>Locomotiva Desligada #${i}</h3>
                    <input type="text" id="num-${i}" placeholder="Nº da Locomotiva" value="${savedData.num || ''}">
                    <textarea id="obs-${i}" placeholder="Observações">${savedData.obs || ''}</textarea>
                    <label>Data/Hora Desligamento:</label>
                    <input type="datetime-local" id="time-${i}" value="${savedData.startTime || ''}">
                    
                    <div class="timer-display" id="display-${i}">--:--:--</div>
                    
                    <div class="buttons">
                        <button class="btn-save" onclick="saveCard(${i})">Salvar</button>
                        <button class="btn-clear" onclick="clearCard(${i})">Limpar</button>
                    </div>
                `;
                container.appendChild(card);
            }
        }

        function saveCard(id) {
            const data = {
                num: document.getElementById(`num-${id}`).value,
                obs: document.getElementById(`obs-${id}`).value,
                startTime: document.getElementById(`time-${id}`).value
            };
            localStorage.setItem(`loco_${id}`, JSON.stringify(data));
            alert(`Dados da Locomotiva ${id} salvos!`);
        }

        function clearCard(id) {
            if(confirm("Deseja limpar os dados deste card?")) {
                localStorage.removeItem(`loco_${id}`);
                location.reload();
            }
        }

        function updateTimers() {
            for (let i = 1; i <= TOTAL_CARDS; i++) {
                const startTimeInput = document.getElementById(`time-${i}`).value;
                const display = document.getElementById(`display-${i}`);
                const cardDiv = document.getElementById(`card-${i}`);

                if (startTimeInput) {
                    const start = new Date(startTimeInput).getTime();
                    const now = new Date().getTime();
                    const deadline = start + (LIMIT_HOURS * 60 * 60 * 1000);
                    const diff = deadline - now;

                    if (diff <= 0) {
                        display.innerHTML = "TEMPO ESGOTADO";
                        cardDiv.classList.add('warning-blink');
                    } else {
                        const hours = Math.floor(diff / (1000 * 60 * 60));
                        const mins = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
                        const secs = Math.floor((diff % (1000 * 60)) / 1000);
                        
                        display.innerHTML = `${hours}h ${mins}m ${secs}s`;

                        // Alerta visual quando faltar menos de 2 horas
                        if (hours < 2) {
                            cardDiv.classList.add('warning-blink');
                        } else {
                            cardDiv.classList.remove('warning-blink');
                        }
                    }
                }
            }
        }

        createCards();
        setInterval(updateTimers, 1000); // Atualiza o contador a cada segundo
    </script>
</body>
</html>
