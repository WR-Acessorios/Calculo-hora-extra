<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Horas Extras</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --accent: #3b82f6;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --border: #334155;
            --success: #10b981;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            padding: 1rem;
            display: flex;
            justify-content: center;
        }

        .container {
            width: 100%;
            max-width: 600px;
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        header {
            text-align: center;
            padding: 1rem 0;
        }

        header h1 {
            font-size: 1.5rem;
            color: var(--accent);
        }

        .card {
            background-color: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 1.25rem;
        }

        .card h2 {
            font-size: 1.1rem;
            margin-bottom: 1rem;
            border-bottom: 1px solid var(--border);
            padding-bottom: 0.5rem;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 0.4rem;
            margin-bottom: 1rem;
        }

        .form-row {
            display: flex;
            gap: 1rem;
        }

        .form-row .form-group {
            flex: 1;
        }

        label {
            font-size: 0.85rem;
            color: var(--text-muted);
        }

        input, select, button {
            background-color: var(--bg-color);
            border: 1px solid var(--border);
            color: var(--text-main);
            padding: 0.75rem;
            border-radius: 8px;
            font-size: 1rem;
            outline: none;
        }

        input:focus, select:focus {
            border-color: var(--accent);
        }

        button {
            background-color: var(--accent);
            color: white;
            font-weight: bold;
            cursor: pointer;
            border: none;
            transition: opacity 0.2s;
        }

        button:hover {
            opacity: 0.9;
        }

        .summary-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 1rem;
        }

        .summary-item {
            background-color: rgba(255, 255, 255, 0.03);
            padding: 0.75rem;
            border-radius: 8px;
            text-align: center;
        }

        .summary-item .label {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        .summary-item .value {
            font-size: 1.2rem;
            font-weight: bold;
            margin-top: 0.2rem;
        }

        .total-highlight {
            grid-column: span 2;
            background-color: rgba(16, 185, 129, 0.1);
            border: 1px solid var(--success);
        }

        .total-highlight .value {
            color: var(--success);
            font-size: 1.5rem;
        }

        .history-list {
            display: flex;
            flex-direction: column;
            gap: 0.75rem;
            max-height: 300px;
            overflow-y: auto;
        }

        .history-item {
            background-color: var(--bg-color);
            border: 1px solid var(--border);
            padding: 0.75rem;
            border-radius: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .history-info strong {
            display: block;
            font-size: 0.9rem;
        }

        .history-info span {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        .history-value {
            text-align: right;
            font-weight: bold;
            color: var(--success);
        }

        .btn-delete {
            background: none;
            border: none;
            color: #ef4444;
            cursor: pointer;
            padding: 0.2rem 0.5rem;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>⏱️ Banco de Horas Extras</h1>
    </header>

    <!-- Parâmetros Base -->
    <section class="card">
        <h2>⚙️ Configuração Base</h2>
        <div class="form-row">
            <div class="form-group">
                <label for="valorHora">Valor da Hora Base (R$)</label>
                <input type="number" id="valorHora" step="0.01" value="16.88">
            </div>
            <div class="form-group">
                <label for="pctAdicNoturno">Adicional Noturno (%)</label>
                <input type="number" id="pctAdicNoturno" value="20">
            </div>
        </div>
    </section>

    <!-- Form de Lançamento -->
    <section class="card">
        <h2>➕ Registrar Hora Extra</h2>
        <form id="formRegistro">
            <div class="form-group">
                <label for="dataHora">Data</label>
                <input type="date" id="dataHora" required>
            </div>
            
            <div class="form-row">
                <div class="form-group">
                    <label for="horaInicio">Início</label>
                    <input type="time" id="horaInicio" required>
                </div>
                <div class="form-group">
                    <label for="horaFim">Término</label>
                    <input type="time" id="horaFim" required>
                </div>
            </div>

            <div class="form-group">
                <label for="taxaExtra">Multiplicador de Hora Extra</label>
                <select id="taxaExtra">
                    <option value="1.5">50% (Dias Úteis / Sábados)</option>
                    <option value="2.0" selected>100% (Domingos / Feriados)</option>
                </select>
            </div>

            <button type="submit">Calcular e Salvar</button>
        </form>
    </section>

    <!-- Resumo de Totais -->
    <section class="card">
        <h2>📊 Resumo Acumulado</h2>
        <div class="summary-grid">
            <div class="summary-item">
                <div class="label">Horas Diurnas</div>
                <div class="value" id="totalDiurno">0h 00m</div>
            </div>
            <div class="summary-item">
                <div class="label">Horas Noturnas (c/ Redução)</div>
                <div class="value" id="totalNoturno">0h 00m</div>
            </div>
            <div class="summary-item total-highlight">
                <div class="label">Estimativa Total a Receber</div>
                <div class="value" id="totalValor">R$ 0,00</div>
            </div>
        </div>
    </section>

    <!-- Histórico de Registros -->
    <section class="card">
        <h2>📋 Registros Salvos</h2>
        <div class="history-list" id="listaHistorico">
            <!-- Itens entram via JS -->
        </div>
    </section>
</div>

<script>
    // Carrega data de hoje no input
    document.getElementById('dataHora').valueAsDate = new Date();

    let registros = JSON.parse(localStorage.getItem('he_registros')) || [];

    const form = document.getElementById('formRegistro');
    form.addEventListener('submit', function(e) {
        e.preventDefault();

        const data = document.getElementById('dataHora').value;
        const inicio = document.getElementById('horaInicio').value;
        const fim = document.getElementById('horaFim').value;
        const taxaHE = parseFloat(document.getElementById('taxaExtra').value);
        const valorHoraBase = parseFloat(document.getElementById('valorHora').value);
        const pctAdicNoturno = parseFloat(document.getElementById('pctAdicNoturno').value) / 100;

        const calculo = calcularHoras(inicio, fim, valorHoraBase, taxaHE, pctAdicNoturno);

        const novoRegistro = {
            id: Date.now(),
            data,
            inicio,
            fim,
            taxaHE,
            ...calculo
        };

        registros.push(novoRegistro);
        salvarEAtualizar();
        form.reset();
        document.getElementById('dataHora').valueAsDate = new Date();
    });

    function calcularHoras(inicioStr, fimStr, valorHora, multiplicadorHE, pctNoturno) {
        let [hIni, mIni] = inicioStr.split(':').map(Number);
        let [hFim, mFim] = fimStr.split(':').map(Number);

        let inicioMin = hIni * 60 + mIni;
        let fimMin = hFim * 60 + mFim;

        // Se o horário final for menor que o inicial, assumimos virada de dia
        if (fimMin <= inicioMin) {
            fimMin += 24 * 60;
        }

        let minutosDiurnos = 0;
        let minutosNoturnosReais = 0;

        // Janela Noturna: 22:00 (1320 min) às 05:00 do dia seguinte (1740 min)
        for (let m = inicioMin; m < fimMin; m++) {
            let mMod = m % (24 * 60);
            if (mMod >= 22 * 60 || mMod < 5 * 60) {
                minutosNoturnosReais++;
            } else {
                minutosDiurnos++;
            }
        }

        // Aplicação da hora noturna reduzida (52m30s = 52.5min por hora -> fator 60/52.5 = 1.142857)
        let minutosNoturnosFicticios = minutosNoturnosReais * (60 / 52.5);

        // Valor por hora
        let valorHoraHE = valorHora * multiplicadorHE;
        let valorHoraHENoturna = (valorHora * (multiplicadorHE + pctNoturno));

        let valorDiurno = (minutosDiurnos / 60) * valorHoraHE;
        let valorNoturno = (minutosNoturnosFicticios / 60) * valorHoraHENoturna;

        return {
            minutosDiurnos,
            minutosNoturnos: Math.round(minutosNoturnosFicticios),
            valorTotal: valorDiurno + valorNoturno
        };
    }

    function salvarEAtualizar() {
        localStorage.setItem('he_registros', JSON.stringify(registros));
        renderizar();
    }

    function deletarRegistro(id) {
        registros = registros.filter(r => r.id !== id);
        salvarEAtualizar();
    }

    function formatarMinutos(minutos) {
        const hrs = Math.floor(minutos / 60);
        const mins = Math.round(minutos % 60);
        return `${hrs}h ${mins < 10 ? '0' : ''}${mins}m`;
    }

    function renderizar() {
        const lista = document.getElementById('listaHistorico');
        lista.innerHTML = '';

        let totDiurno = 0;
        let totNoturno = 0;
        let totValor = 0;

        registros.forEach(reg => {
            totDiurno += reg.minutosDiurnos;
            totNoturno += reg.minutosNoturnos;
            totValor += reg.valorTotal;

            const div = document.createElement('div');
            div.className = 'history-item';
            div.innerHTML = `
                <div class="history-info">
                    <strong>${reg.data.split('-').reverse().join('/')} (${reg.inicio} - ${reg.fim})</strong>
                    <span>Diurno: ${formatarMinutos(reg.minutosDiurnos)} | Noturno: ${formatarMinutos(reg.minutosNoturnos)}</span>
                </div>
                <div>
                    <div class="history-value">R$ ${reg.valorTotal.toFixed(2)}</div>
                    <button class="btn-delete" onclick="deletarRegistro(${reg.id})">🗑️</button>
                </div>
            `;
            lista.appendChild(div);
        });

        document.getElementById('totalDiurno').innerText = formatarMinutos(totDiurno);
        document.getElementById('totalNoturno').innerText = formatarMinutos(totNoturno);
        document.getElementById('totalValor').innerText = `R$ ${totValor.toFixed(2)}`;
    }

    // Inicializa tela
    renderizar();
</script>
</body>
</html>
