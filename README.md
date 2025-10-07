<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Saúde em Foco - Calculadora de Metabolismo Basal e Gasto Calórico</title>
    <style>
        /* Reset e estilos gerais */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f8f9fa;
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* Header */
        header {
            background: linear-gradient(135deg, #2c3e50, #4a6491);
            color: white;
            padding: 1rem 0;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
        }
        
        .logo span {
            color: #4CAF50;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 1.5rem;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        nav ul li a:hover {
            color: #4CAF50;
        }
        
        /* Hero Section */
        .hero {
            padding: 4rem 0;
            background: linear-gradient(rgba(255, 255, 255, 0.9), rgba(255, 255, 255, 0.9)), 
                        url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><rect width="100" height="100" fill="%234CAF50" opacity="0.1"/></svg>');
            background-size: 20px 20px;
        }
        
        .hero-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        }
        
        .hero-text h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: #2c3e50;
        }
        
        .hero-text p {
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
            color: #555;
        }
        
        .btn {
            display: inline-block;
            background: #4CAF50;
            color: white;
            padding: 0.8rem 1.5rem;
            border: none;
            border-radius: 4px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.3s;
            text-decoration: none;
        }
        
        .btn:hover {
            background: #3d8b40;
        }
        
        /* Calculator Section */
        .calculator {
            background: white;
            border-radius: 8px;
            padding: 2rem;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .calculator h2 {
            margin-bottom: 1.5rem;
            color: #2c3e50;
            text-align: center;
        }
        
        .form-group {
            margin-bottom: 1.2rem;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
            color: #555;
        }
        
        .form-group input, .form-group select {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 1rem;
        }
        
        .radio-group {
            display: flex;
            gap: 1rem;
        }
        
        .radio-option {
            display: flex;
            align-items: center;
        }
        
        .radio-option input {
            margin-right: 0.5rem;
        }
        
        .sleep-quality {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 0.5rem;
            margin-top: 0.5rem;
        }
        
        .sleep-option {
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 0.8rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            cursor: pointer;
            transition: all 0.3s;
            text-align: center;
        }
        
        .sleep-option:hover {
            background: #f5f5f5;
        }
        
        .sleep-option.selected {
            background: #e8f5e8;
            border-color: #4CAF50;
        }
        
        .sleep-option input {
            display: none;
        }
        
        .sleep-icon {
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }
        
        .calculate-btn {
            width: 100%;
            padding: 1rem;
            background: #4CAF50;
            color: white;
            border: none;
            border-radius: 4px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .calculate-btn:hover {
            background: #3d8b40;
        }
        
        .result {
            margin-top: 1.5rem;
            padding: 1.5rem;
            background: #f1f8e9;
            border-radius: 4px;
            display: none;
        }
        
        .result h3 {
            color: #2c3e50;
            margin-bottom: 1rem;
            text-align: center;
        }
        
        .result-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
            margin-bottom: 1.5rem;
        }
        
        .result-card {
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            text-align: center;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
        }
        
        .result-card h4 {
            color: #2c3e50;
            margin-bottom: 0.5rem;
            font-size: 1rem;
        }
        
        .result-value {
            font-size: 1.8rem;
            font-weight: 700;
            color: #4CAF50;
        }
        
        .result-description {
            font-size: 0.9rem;
            color: #666;
            margin-top: 0.5rem;
        }
        
        .calories-breakdown {
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            margin-top: 1rem;
        }
        
        .calories-breakdown h4 {
            color: #2c3e50;
            margin-bottom: 1rem;
            text-align: center;
        }
        
        .breakdown-item {
            display: flex;
            justify-content: space-between;
            padding: 0.5rem 0;
            border-bottom: 1px solid #eee;
        }
        
        .breakdown-item:last-child {
            border-bottom: none;
            font-weight: 600;
            color: #2c3e50;
        }
        
        .sleep-impact {
            margin-top: 1rem;
            padding: 0.8rem;
            background: #e3f2fd;
            border-radius: 4px;
            font-size: 0.9rem;
        }
        
        /* Features Section */
        .features {
            padding: 4rem 0;
            background: #f1f8e9;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            color: #2c3e50;
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }
        
        .feature-card {
            background: white;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.08);
            text-align: center;
            transition: transform 0.3s;
        }
        
        .feature-card:hover {
            transform: translateY(-5px);
        }
        
        .feature-icon {
            font-size: 2.5rem;
            color: #4CAF50;
            margin-bottom: 1rem;
        }
        
        .feature-card h3 {
            margin-bottom: 1rem;
            color: #2c3e50;
        }
        
        /* Footer */
        footer {
            background: #2c3e50;
            color: white;
            padding: 2rem 0;
            text-align: center;
        }
        
        .footer-content {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .footer-logo {
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }
        
        .footer-links {
            display: flex;
            gap: 1.5rem;
            margin-bottom: 1rem;
        }
        
        .footer-links a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-links a:hover {
            color: #4CAF50;
        }
        
        .copyright {
            margin-top: 1rem;
            font-size: 0.9rem;
            color: #ccc;
        }
        
        /* Responsividade */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 1rem;
                justify-content: center;
            }
            
            nav ul li {
                margin: 0 0.75rem;
            }
            
            .hero-content {
                grid-template-columns: 1fr;
                text-align: center;
            }
            
            .hero-text h1 {
                font-size: 2rem;
            }
            
            .sleep-quality {
                grid-template-columns: 1fr;
            }
            
            .result-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">Saúde<span>Foco</span></div>
                <nav>
                    <ul>
                        <li><a href="#home">Início</a></li>
                        <li><a href="#calculator">Calculadora</a></li>
                        <li><a href="#features">Benefícios</a></li>
                        <li><a href="#contact">Contato</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <div class="hero-text">
                    <h1>Descubra seu metabolismo basal e gasto calórico diário</h1>
                    <p>Calcule suas necessidades energéticas com nossa ferramenta precisa. Saiba quantas calorias seu corpo queima em repouso e durante suas atividades diárias.</p>
                    <a href="#calculator" class="btn">Calcular Agora</a>
                </div>
                <div class="calculator" id="calculator">
                    <h2>Calculadora de Metabolismo e Gasto Calórico</h2>
                    <form id="bmr-form">
                        <div class="form-group">
                            <label for="gender">Sexo</label>
                            <div class="radio-group">
                                <div class="radio-option">
                                    <input type="radio" id="male" name="gender" value="male" checked>
                                    <label for="male">Masculino</label>
                                </div>
                                <div class="radio-option">
                                    <input type="radio" id="female" name="gender" value="female">
                                    <label for="female">Feminino</label>
                                </div>
                            </div>
                        </div>
                        <div class="form-group">
                            <label for="age">Idade</label>
                            <input type="number" id="age" min="15" max="100" required>
                        </div>
                        <div class="form-group">
                            <label for="weight">Peso (kg)</label>
                            <input type="number" id="weight" min="30" max="200" step="0.1" required>
                        </div>
                        <div class="form-group">
                            <label for="height">Altura (cm)</label>
                            <input type="number" id="height" min="100" max="250" required>
                        </div>
                        <div class="form-group">
                            <label for="activity">Nível de Atividade</label>
                            <select id="activity" required>
                                <option value="1.2">Sedentário (pouco ou nenhum exercício)</option>
                                <option value="1.375">Levemente ativo (exercício leve 1-3 dias/semana)</option>
                                <option value="1.55">Moderadamente ativo (exercício moderado 3-5 dias/semana)</option>
                                <option value="1.725">Muito ativo (exercício intenso 6-7 dias/semana)</option>
                                <option value="1.9">Extremamente ativo (exercício muito intenso, trabalho físico)</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="work-type">Forma de Trabalho</label>
                            <select id="work-type" required>
                                <option value="1.0">Trabalho sentado (escritório)</option>
                                <option value="1.1">Trabalho em pé (atendimento, ensino)</option>
                                <option value="1.15">Trabalho com movimento (vendas, serviços)</option>
                                <option value="1.2">Trabalho físico moderado (construção, indústria)</option>
                                <option value="1.3">Trabalho físico intenso (carga pesada, agricultura)</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Qualidade do Sono</label>
                            <div class="sleep-quality">
                                <label class="sleep-option">
                                    <input type="radio" name="sleep" value="poor">
                                    <div class="sleep-icon">😴</div>
                                    <span>Ruim<br><small><6h/noite</small></span>
                                </label>
                                <label class="sleep-option">
                                    <input type="radio" name="sleep" value="average" checked>
                                    <div class="sleep-icon">😊</div>
                                    <span>Regular<br><small>6-7h/noite</small></span>
                                </label>
                                <label class="sleep-option">
                                    <input type="radio" name="sleep" value="good">
                                    <div class="sleep-icon">💤</div>
                                    <span>Bom<br><small>7-9h/noite</small></span>
                                </label>
                            </div>
                        </div>
                        <button type="submit" class="calculate-btn">Calcular Metabolismo e Gasto Calórico</button>
                    </form>
                    <div class="result" id="result">
                        <h3>Seus Resultados</h3>
                        <div class="result-grid">
                            <div class="result-card">
                                <h4>Metabolismo Basal</h4>
                                <div class="result-value" id="bmr-value">0 cal</div>
                                <div class="result-description">Calorias que seu corpo queima em repouso</div>
                            </div>
                            <div class="result-card">
                                <h4>Gasto Calórico Diário</h4>
                                <div class="result-value" id="tdee-value">0 cal</div>
                                <div class="result-description">Total de calorias queimadas por dia</div>
                            </div>
                        </div>
                        
                        <div class="calories-breakdown">
                            <h4>Detalhamento do Gasto Diário</h4>
                            <div class="breakdown-item">
                                <span>Metabolismo Basal:</span>
                                <span id="breakdown-bmr">0 cal</span>
                            </div>
                            <div class="breakdown-item">
                                <span>Atividade Física:</span>
                                <span id="breakdown-activity">0 cal</span>
                            </div>
                            <div class="breakdown-item">
                                <span>Atividade no Trabalho:</span>
                                <span id="breakdown-work">0 cal</span>
                            </div>
                            <div class="breakdown-item">
                                <span>Efeito do Sono:</span>
                                <span id="breakdown-sleep">0 cal</span>
                            </div>
                            <div class="breakdown-item">
                                <span><strong>Total Gasto Diário:</strong></span>
                                <span><strong id="breakdown-total">0 cal</strong></span>
                            </div>
                        </div>
                        
                        <div class="sleep-impact" id="sleep-impact">
                            <!-- Aqui será exibido o impacto do sono -->
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="container">
            <h2 class="section-title">Por que calcular seu metabolismo basal?</h2>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">⚖️</div>
                    <h3>Controle de Peso</h3>
                    <p>Conhecer seu metabolismo basal é o primeiro passo para um plano de perda ou ganho de peso eficaz.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🍎</div>
                    <h3>Nutrição Personalizada</h3>
                    <p>Adeque sua ingestão calórica às necessidades específicas do seu corpo.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">💪</div>
                    <h3>Performance Esportiva</h3>
                    <p>Otimize seu treino sabendo exatamente quanta energia seu corpo precisa.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">📊</div>
                    <h3>Monitoramento de Saúde</h3>
                    <p>Acompanhe mudanças no seu metabolismo ao longo do tempo.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-content">
                <div class="footer-logo">Saúde<span>Foco</span></div>
                <div class="footer-links">
                    <a href="#home">Início</a>
                    <a href="#calculator">Calculadora</a>
                    <a href="#features">Benefícios</a>
                    <a href="#contact">Contato</a>
                </div>
                <p class="copyright">&copy; 2023 SaúdeFoco. Todos os direitos reservados.</p>
            </div>
        </div>
    </footer>

    <script>
        // Adicionar interação aos botões de sono
        document.querySelectorAll('.sleep-option').forEach(option => {
            option.addEventListener('click', function() {
                // Remover seleção anterior
                document.querySelectorAll('.sleep-option').forEach(opt => {
                    opt.classList.remove('selected');
                });
                // Adicionar seleção atual
                this.classList.add('selected');
                // Marcar o radio button
                this.querySelector('input').checked = true;
            });
        });

        // Calcular metabolismo basal e gasto calórico
        document.getElementById('bmr-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Obter valores do formulário
            const gender = document.querySelector('input[name="gender"]:checked').value;
            const age = parseInt(document.getElementById('age').value);
            const weight = parseFloat(document.getElementById('weight').value);
            const height = parseInt(document.getElementById('height').value);
            const activity = parseFloat(document.getElementById('activity').value);
            const workType = parseFloat(document.getElementById('work-type').value);
            const sleep = document.querySelector('input[name="sleep"]:checked').value;
            
            // Calcular metabolismo basal (fórmula de Harris-Benedict)
            let bmr;
            if (gender === 'male') {
                bmr = 88.362 + (13.397 * weight) + (4.799 * height) - (5.677 * age);
            } else {
                bmr = 447.593 + (9.247 * weight) + (3.098 * height) - (4.330 * age);
            }
            
            // Ajustar com base na qualidade do sono
            let sleepAdjustment = 1;
            let sleepMessage = "";
            let sleepEffect = 0;
            
            switch(sleep) {
                case 'poor':
                    sleepAdjustment = 0.95; // Reduz 5% para sono ruim
                    sleepEffect = bmr * 0.05;
                    sleepMessage = "💡 Seu metabolismo pode estar comprometido pela qualidade do sono. Dormir menos de 6 horas reduz o gasto energético em até 5%.";
                    break;
                case 'average':
                    sleepAdjustment = 1; // Sem ajuste para sono regular
                    sleepEffect = 0;
                    sleepMessage = "💡 Seu sono está dentro do adequado. Manter 7-8 horas de qualidade ajuda a otimizar seu metabolismo.";
                    break;
                case 'good':
                    sleepAdjustment = 1.02; // Aumenta 2% para sono bom
                    sleepEffect = bmr * 0.02;
                    sleepMessage = "💡 Excelente! Sono de qualidade (7-9 horas) pode aumentar seu metabolismo em até 2% e melhorar a recuperação muscular.";
                    break;
            }
            
            const adjustedBmr = Math.round(bmr * sleepAdjustment);
            
            // Calcular gasto calórico total (TDEE)
            const activityEffect = Math.round(bmr * (activity - 1));
            const workEffect = Math.round(bmr * (workType - 1));
            const tdee = Math.round(adjustedBmr + activityEffect + workEffect);
            
            // Exibir resultados
            document.getElementById('bmr-value').textContent = adjustedBmr.toLocaleString() + ' cal';
            document.getElementById('tdee-value').textContent = tdee.toLocaleString() + ' cal';
            
            // Detalhamento
            document.getElementById('breakdown-bmr').textContent = adjustedBmr.toLocaleString() + ' cal';
            document.getElementById('breakdown-activity').textContent = '+' + activityEffect.toLocaleString() + ' cal';
            document.getElementById('breakdown-work').textContent = '+' + workEffect.toLocaleString() + ' cal';
            document.getElementById('breakdown-sleep').textContent = (sleepEffect > 0 ? '+' : '') + Math.round(sleepEffect).toLocaleString() + ' cal';
            document.getElementById('breakdown-total').textContent = tdee.toLocaleString() + ' cal';
            
            document.getElementById('sleep-impact').innerHTML = sleepMessage;
            
            // Mostrar resultado
            document.getElementById('result').style.display = 'block';
            
            // Rolar suavemente para os resultados
            document.getElementById('result').scrollIntoView({ behavior: 'smooth' });
        });

        // Preencher com os dados do exemplo
        window.addEventListener('load', function() {
            document.getElementById('age').value = 30;
            document.getElementById('weight').value = 92;
            document.getElementById('height').value = 172;
            document.getElementById('activity').value = 1.725; // Muito ativo (6-7 dias)
            document.getElementById('work-type').value = 1.0; // Trabalho sentado
        });
    </script>
</body>
</html>
