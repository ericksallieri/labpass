<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LabPass - Seu Acesso à Fluência</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            line-height: 1.6;
            color: #ffffff;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #0f2c3c 100%);
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        .header {
            padding: 20px 0;
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-text {
            font-size: 24px;
            font-weight: 700;
            background: linear-gradient(45deg, #00d4ff, #20b2aa);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-cta {
            background: linear-gradient(45deg, #00d4ff, #20b2aa);
            padding: 12px 24px;
            border-radius: 50px;
            text-decoration: none;
            color: white;
            font-weight: 600;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 212, 255, 0.3);
        }

        .nav-cta:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(0, 212, 255, 0.5);
        }

        /* Hero Section */
        .hero {
            margin-top: 100px;
            padding: 100px 0;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
            position: relative;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle at center, rgba(0, 212, 255, 0.1) 0%, transparent 70%);
            pointer-events: none;
        }

        .hero-content {
            text-align: left;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 6vw, 4rem);
            font-weight: 800;
            margin-bottom: 20px;
            background: linear-gradient(45deg, #ffffff, #00d4ff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            line-height: 1.1;
        }

        .hero .subtitle {
            font-size: 1.3rem;
            margin-bottom: 40px;
            color: rgba(255, 255, 255, 0.8);
            line-height: 1.6;
        }

        .hero-visual {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .hero-image {
            width: 100%;
            max-width: 500px;
            height: 400px;
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.05));
            backdrop-filter: blur(20px);
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            color: rgba(0, 212, 255, 0.8);
        }

        .pass-card {
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.05));
            backdrop-filter: blur(20px);
            border-radius: 20px;
            padding: 40px;
            margin: 60px 0;
            border: 1px solid rgba(255, 255, 255, 0.2);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
            transform: perspective(1000px) rotateX(10deg);
            transition: all 0.3s ease;
        }

        .pass-card:hover {
            transform: perspective(1000px) rotateX(0deg) translateY(-10px);
            box-shadow: 0 30px 60px rgba(0, 212, 255, 0.2);
        }

        .pass-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .pass-logo {
            font-size: 18px;
            font-weight: 700;
            color: #00d4ff;
        }

        .pass-type {
            font-size: 12px;
            color: rgba(255, 255, 255, 0.6);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .pass-title {
            font-size: 24px;
            font-weight: 700;
            margin-bottom: 10px;
            background: linear-gradient(45deg, #ffffff, #00d4ff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .pass-id {
            font-size: 14px;
            color: rgba(255, 255, 255, 0.6);
            font-family: 'Courier New', monospace;
            letter-spacing: 2px;
        }

        /* Sections */
        .section {
            padding: 100px 0;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 20px;
            background: linear-gradient(45deg, #ffffff, #00d4ff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .section-subtitle {
            text-align: center;
            font-size: 1.1rem;
            color: rgba(255, 255, 255, 0.7);
            margin-bottom: 60px;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        /* About LabPass */
        .about-labpass {
            background: linear-gradient(180deg, transparent, rgba(0, 212, 255, 0.02));
        }

        .labpass-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
            margin-top: 60px;
        }

        .labpass-feature {
            text-align: center;
            padding: 40px 30px;
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.05));
            backdrop-filter: blur(20px);
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s ease;
        }

        .labpass-feature:hover {
            transform: translateY(-10px);
            box-shadow: 0 30px 60px rgba(0, 212, 255, 0.2);
        }

        .labpass-feature .feature-icon {
            font-size: 3rem;
            margin-bottom: 20px;
        }

        .labpass-feature h3 {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 15px;
            color: #ffffff;
        }

        .labpass-feature p {
            color: rgba(255, 255, 255, 0.8);
            line-height: 1.6;
        }

        /* Benefits */
        .benefits {
            background: linear-gradient(180deg, rgba(0, 212, 255, 0.02), rgba(0, 212, 255, 0.04));
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 60px;
        }

        .benefit-card {
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.05));
            backdrop-filter: blur(20px);
            border-radius: 20px;
            padding: 30px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s ease;
            text-align: center;
        }

        .benefit-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 30px 60px rgba(0, 212, 255, 0.2);
        }

        .benefit-icon {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        .benefit-card h3 {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 15px;
            color: #ffffff;
        }

        .benefit-card p {
            color: rgba(255, 255, 255, 0.8);
            line-height: 1.6;
        }

        /* Plans */
        .plans {
            background: linear-gradient(180deg, transparent, rgba(0, 212, 255, 0.05));
        }

        .plans-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 60px;
        }

        .plan-card {
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.05));
            backdrop-filter: blur(20px);
            border-radius: 20px;
            padding: 40px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            position: relative;
            transition: all 0.3s ease;
        }

        .plan-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.3);
        }

        .plan-card.featured {
            border: 2px solid #00d4ff;
            box-shadow: 0 20px 40px rgba(0, 212, 255, 0.2);
        }

        .plan-badge {
            position: absolute;
            top: -15px;
            left: 50%;
            transform: translateX(-50%);
            background: linear-gradient(45deg, #00d4ff, #20b2aa);
            padding: 8px 20px;
            border-radius: 50px;
            font-size: 12px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .plan-name {
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 10px;
            color: #ffffff;
        }

        .plan-price {
            font-size: 2.5rem;
            font-weight: 800;
            margin-bottom: 5px;
            background: linear-gradient(45deg, #00d4ff, #20b2aa);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .plan-period {
            font-size: 0.9rem;
            color: rgba(255, 255, 255, 0.6);
            margin-bottom: 30px;
        }

        .plan-features {
            list-style: none;
            margin-bottom: 40px;
        }

        .plan-features li {
            padding: 10px 0;
            display: flex;
            align-items: center;
            color: rgba(255, 255, 255, 0.9);
        }

        .plan-features li::before {
            content: '✓';
            color: #00d4ff;
            font-weight: bold;
            margin-right: 15px;
            font-size: 1.2rem;
        }

        .plan-cta {
            width: 100%;
            background: linear-gradient(45deg, #00d4ff, #20b2aa);
            border: none;
            padding: 15px;
            border-radius: 10px;
            color: white;
            font-weight: 700;
            font-size: 1.1rem;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .plan-cta:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(0, 212, 255, 0.3);
        }

        /* Features */
        .features {
            background: linear-gradient(180deg, rgba(0, 212, 255, 0.05), rgba(0, 212, 255, 0.02));
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-top: 60px;
        }

        .feature-card {
            text-align: center;
            padding: 30px;
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 20px;
            background: linear-gradient(45deg, #00d4ff, #20b2aa);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .feature-title {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 15px;
            color: #ffffff;
        }

        .feature-description {
            color: rgba(255, 255, 255, 0.7);
            line-height: 1.6;
        }

        /* Contact */
        .contact {
            background: linear-gradient(180deg, rgba(0, 212, 255, 0.02), rgba(10, 10, 10, 0.8));
        }

        .contact-content {
            text-align: center;
            max-width: 600px;
            margin: 0 auto;
        }

        .whatsapp-btn {
            display: inline-flex;
            align-items: center;
            gap: 15px;
            background: linear-gradient(45deg, #25d366, #20b2aa);
            padding: 20px 40px;
            border-radius: 50px;
            text-decoration: none;
            color: white;
            font-weight: 700;
            font-size: 1.2rem;
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(37, 211, 102, 0.3);
            margin-top: 30px;
        }

        .whatsapp-btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(37, 211, 102, 0.4);
        }

        .whatsapp-icon {
            font-size: 1.5rem;
        }

        /* FAQ */
        .faq {
            background: linear-gradient(180deg, rgba(10, 10, 10, 0.8), rgba(0, 212, 255, 0.02));
        }

        .faq-container {
            max-width: 800px;
            margin: 0 auto;
        }

        .faq-item {
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.05));
            backdrop-filter: blur(20px);
            border-radius: 15px;
            margin-bottom: 20px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            overflow: hidden;
            transition: all 0.3s ease;
        }

        .faq-item:hover {
            box-shadow: 0 10px 30px rgba(0, 212, 255, 0.1);
        }

        .faq-question {
            padding: 25px;
            font-size: 1.1rem;
            font-weight: 600;
            color: #ffffff;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.3s ease;
        }

        .faq-question:hover {
            color: #00d4ff;
        }

        .faq-toggle {
            font-size: 1.5rem;
            color: #00d4ff;
            transition: transform 0.3s ease;
        }

        .faq-answer {
            padding: 0 25px 25px;
            color: rgba(255, 255, 255, 0.8);
            line-height: 1.6;
            display: none;
        }

        .faq-item.active .faq-answer {
            display: block;
        }

        .faq-item.active .faq-toggle {
            transform: rotate(45deg);
        }

        /* Footer */
        .footer {
            padding: 60px 0;
            text-align: center;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            background: linear-gradient(180deg, transparent, rgba(10, 10, 10, 0.8));
        }

        .footer-content {
            margin-bottom: 30px;
        }

        .footer-logo {
            font-size: 2rem;
            font-weight: 700;
            background: linear-gradient(45deg, #00d4ff, #20b2aa);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 20px;
        }

        .footer-text {
            color: rgba(255, 255, 255, 0.6);
            max-width: 500px;
            margin: 0 auto;
        }

        /* Responsive */
        @media (max-width: 968px) {
            .hero {
                grid-template-columns: 1fr;
                text-align: center;
            }
            
            .hero-content {
                text-align: center;
                order: 2;
            }
            
            .hero-visual {
                order: 1;
            }
            
            .plans-grid {
                grid-template-columns: 1fr;
            }
            
            .pass-card {
                margin: 40px 0;
                transform: none;
            }
        }

        /* Animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            animation: fadeInUp 0.8s ease forwards;
        }

        @keyframes fadeInUp {
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .glow {
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from {
                box-shadow: 0 20px 40px rgba(0, 212, 255, 0.2);
            }
            to {
                box-shadow: 0 20px 40px rgba(0, 212, 255, 0.4);
            }
        }
    </style>
</head>
<body>
    <header class="header">
        <div class="container">
            <nav class="nav">
                <div class="logo">
                    <span class="logo-text">LABPASS</span>
                </div>
                <a href="https://pay.kiwify.com.br/dyZRSZV" class="nav-cta">Obter Meu Pass</a>
            </nav>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <h1 class="fade-in">Seu Acesso à Fluência Chegou</h1>
                <p class="subtitle fade-in">Não é um curso. É uma comunidade. Aprenda idiomas junto com o poliglota Erick Sallieri, independente do seu nível ou idioma que esteja estudando, este é seu lugar.</p>
                
                <div class="pass-card glow">
                    <div class="pass-header">
                        <div class="pass-logo">LABPASS</div>
                        <div class="pass-type">Access Card</div>
                    </div>
                    <div class="pass-title">Laboratory Member</div>
                    <div class="pass-id">ID: LAB-2025-XXX</div>
                </div>
            </div>
            
            <div class="hero-visual">
                <!-- Espaço vazio - visual limpo -->
            </div>
        </div>
    </section>

    <section class="section about-labpass">
        <div class="container">
            <h2 class="section-title">O Que É o LabPass?</h2>
            <p class="section-subtitle">Pense no LabPass como uma academia para idiomas. Eu sou seu personal trainer linguístico e vou te guiar para a fluência através das nossas sessões de estudo guiadas (LabSesh).</p>
            
            <div class="labpass-grid">
                <div class="labpass-feature">
                    <div class="feature-icon">🏃‍♂️</div>
                    <h3>Seu Personal Trainer de Idiomas</h3>
                    <p>Assim como na academia você tem um personal para te guiar nos exercícios, no LabPass eu te guio através de sessões estruturadas para acelerar seu aprendizado.</p>
                </div>
                
                <div class="labpass-feature">
                    <div class="feature-icon">🎯</div>
                    <h3>Sessões Guiadas (LabSesh)</h3>
                    <p>Encontros focados onde praticamos juntos, resolvemos dúvidas em tempo real e aplicamos técnicas comprovadas de poliglotas.</p>
                </div>
                
                <div class="labpass-feature">
                    <div class="feature-icon">🚀</div>
                    <h3>Resultados Acelerados</h3>
                    <p>Com orientação direta e metodologia científica, você evolui mais rápido do que estudando sozinho ou em cursos tradicionais.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="section benefits">
        <div class="container">
            <h2 class="section-title">O Que Você Ganha com o LabPass</h2>
            <p class="section-subtitle">Acesso completo ao ecossistema de aprendizado mais completo do Brasil</p>
            
            <div class="benefits-grid">
                <div class="benefit-card">
                    <div class="benefit-icon">⏰</div>
                    <h3>Desafio de 21 Dias</h3>
                    <p>Kickstart intensivo para criar o hábito de estudos e ver resultados rapidamente.</p>
                </div>
                
                <div class="benefit-card">
                    <div class="benefit-icon">💬</div>
                    <h3>Comunidade Exclusiva</h3>
                    <p>WhatsApp e Discord privados com outros membros ativos, suporte 24/7 e networking constante.</p>
                </div>
                
                <div class="benefit-card">
                    <div class="benefit-icon">👨‍🏫</div>
                    <h3>Mentoria em Grupo Semanal</h3>
                    <p>Sessões ao vivo comigo para tirar dúvidas, praticar e receber feedback personalizado.</p>
                </div>
                
                <div class="benefit-card">
                    <div class="benefit-icon">🎙️</div>
                    <h3>Webinários com Convidados</h3>
                    <p>Especialistas, poliglotas e profissionais compartilhando insights exclusivos.</p>
                </div>
                
                <div class="benefit-card">
                    <div class="benefit-icon">🎓</div>
                    <h3>Bootcamp Autodidata</h3>
                    <p>Curso completo para se tornar independente nos estudos e acelerar qualquer idioma.</p>
                </div>
                
                <div class="benefit-card">
                    <div class="benefit-icon">🌍</div>
                    <h3>Networking Global</h3>
                    <p>Conecte-se com poliglotas e nômades digitais do mundo todo, criando uma rede internacional.</p>
                </div>
                
                <div class="benefit-card">
                    <div class="benefit-icon">📋</div>
                    <h3>Template Notion Exclusivo</h3>
                    <p>Sistema completo de organização de estudos, tracker de progresso e metodologia do laboratório.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="section plans" id="plans">
        <div class="container">
            <h2 class="section-title">Escolha Seu Nível de Acesso</h2>
            <p class="section-subtitle">Cada LabPass é uma chave para um mundo de possibilidades linguísticas. Qual porta você quer abrir?</p>
            
            <div class="plans-grid">
                <div class="plan-card">
                    <h3 class="plan-name">LabPass Mensal</h3>
                    <div class="plan-price">R$ 97</div>
                    <div class="plan-period">por mês</div>
                    <ul class="plan-features">
                        <li>Lab Sessions semanais exclusivas</li>
                        <li>Aulas de inglês com André (semanais)</li>
                        <li>Grupo WhatsApp exclusivo</li>
                        <li>Template Notion de estudos</li>
                        <li>Acesso ao hub de materiais</li>
                        <li>Suporte da comunidade</li>
                    </ul>
                    <a href="https://pay.kiwify.com.br/dyZRSZV" class="plan-cta" style="text-decoration: none; display: block; text-align: center;">Começar Agora</a>
                </div>

                <div class="plan-card featured">
                    <div class="plan-badge">Mais Popular</div>
                    <h3 class="plan-name">LabPass Anual</h3>
                    <div class="plan-price">R$ 997</div>
                    <div class="plan-period">por ano</div>
                    <ul class="plan-features">
                        <li>Todos os benefícios mensais</li>
                        <li>Webinários com convidados especialistas</li>
                        <li>Desafio 21 Dias intensivo</li>
                        <li>Comunidade exclusiva VIP</li>
                        <li>WhatsApp VIP com acesso direto</li>
                        <li>Template Notion PRO personalizado</li>
                        <li>Encontros semanais tira-dúvidas</li>
                        <li>Bootcamp Autodidata completo</li>
                        <li>Acesso prioritário a novos recursos</li>
                    </ul>
                    <a href="https://pay.kiwify.com.br/dyZRSZV" class="plan-cta" style="text-decoration: none; display: block; text-align: center;">Obter Acesso Total</a>
                </div>
            </div>
        </div>
    </section>

    <section class="section features">
        <div class="container">
            <h2 class="section-title">Por Que o LabPass é Diferente?</h2>
            <p class="section-subtitle">Não é mais uma plataforma de idiomas. É um laboratório vivo onde você experimenta, pratica e evolui.</p>
            
            <div class="features-grid">
                <div class="feature-card fade-in">
                    <div class="feature-icon">🧪</div>
                    <h3 class="feature-title">Método Laboratorial</h3>
                    <p class="feature-description">Abordagem científica e experimental para acelerar seu aprendizado através de sessões práticas e imersivas.</p>
                </div>
                
                <div class="feature-card fade-in">
                    <div class="feature-icon">👥</div>
                    <h3 class="feature-title">Comunidade Exclusiva</h3>
                    <p class="feature-description">Conecte-se com outros membros do laboratório, pratique em grupo e cresça junto com pessoas que têm os mesmos objetivos.</p>
                </div>
                
                <div class="feature-card fade-in">
                    <div class="feature-icon">📱</div>
                    <h3 class="feature-title">WhatsApp Direto</h3>
                    <p class="feature-description">Acesso direto via WhatsApp para tirar dúvidas, praticar e receber suporte personalizado da equipe do laboratório.</p>
                </div>
                
                <div class="feature-card fade-in">
                    <div class="feature-icon">📋</div>
                    <h3 class="feature-title">Template Notion Exclusivo</h3>
                    <p class="feature-description">Sistema completo de organização de estudos no Notion, com tracker de progresso e metodologia própria do laboratório.</p>
                </div>
                
                <div class="feature-card fade-in">
                    <div class="feature-icon">🚀</div>
                    <h3 class="feature-title">Acesso Prioritário</h3>
                    <p class="feature-description">Seja o primeiro a testar novas metodologias, materiais exclusivos e experimentos linguísticos inovadores.</p>
                </div>
                
                <div class="feature-card fade-in">
                    <div class="feature-icon">🎯</div>
                    <h3 class="feature-title">Resultados Mensuráveis</h3>
                    <p class="feature-description">Sistema de acompanhamento que mede seu progresso real, não apenas horas estudadas, mas fluência conquistada.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="section contact">
        <div class="container">
            <div class="contact-content">
                <h2 class="section-title">Ainda Tem Dúvidas?</h2>
                <p class="section-subtitle">Nossa equipe de suporte está pronta para te ajudar! Entre em contato via WhatsApp e tire todas suas dúvidas sobre o LabPass.</p>
                
                <a href="https://wa.me/5511999999999?text=Olá! Tenho interesse no LabPass e gostaria de tirar algumas dúvidas." class="whatsapp-btn">
                    <span class="whatsapp-icon">📱</span>
                    Falar com Suporte no WhatsApp
                </a>
                
                <p style="margin-top: 20px; color: rgba(255, 255, 255, 0.6); font-size: 0.9rem;">
                    Resposta em até 2 horas • Segunda a Sexta, 9h às 18h
                </p>
            </div>
        </div>
    </section>

    <section class="section faq">
        <div class="container">
            <h2 class="section-title">Perguntas Frequentes</h2>
            <p class="section-subtitle">Esclarecemos as principais dúvidas sobre o LabPass</p>
            
            <div class="faq-container">
                <div class="faq-item">
                    <div class="faq-question">
                        <span>O que exatamente é o LabPass?</span>
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        O LabPass é seu acesso completo ao nosso laboratório de idiomas. É como uma academia linguística onde eu sou seu personal trainer, te guiando através de sessões estruturadas (LabSesh), comunidade exclusiva e todos os recursos necessários para acelerar sua fluência.
                    </div>
                </div>

                <div class="faq-item">
                    <div class="faq-question">
                        <span>Funciona para qualquer idioma?</span>
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        Sim! Nosso método é universal e funciona para qualquer idioma. Embora o foco principal seja inglês, os princípios, técnicas e estratégias podem ser aplicados a francês, espanhol, alemão, japonês ou qualquer outro idioma que você queira aprender.
                    </div>
                </div>

                <div class="faq-item">
                    <div class="faq-question">
                        <span>Preciso ter conhecimento prévio?</span>
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        Não! O LabPass funciona para todos os níveis, desde iniciantes absolutos até avançados que querem aperfeiçoar sua fluência. Adaptamos as estratégias para seu nível atual e objetivos específicos.
                    </div>
                </div>

                <div class="faq-item">
                    <div class="faq-question">
                        <span>Como funcionam as LabSesh (sessões guiadas)?</span>
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        As LabSesh são encontros ao vivo onde praticamos juntos, aplicamos técnicas específicas, tiramos dúvidas em tempo real e trabalhamos em aspectos práticos do idioma. É como ter um personal trainer, mas para idiomas.
                    </div>
                </div>

                <div class="faq-item">
                    <div class="faq-question">
                        <span>Qual a diferença entre o plano mensal e anual?</span>
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        O plano anual inclui todos os benefícios do mensal MAIS: Bootcamp Autodidata completo, Desafio 21 Dias, webinários exclusivos com convidados, comunidade VIP, Template Notion PRO e networking com poliglotas e nômades digitais.
                    </div>
                </div>

                <div class="faq-item">
                    <div class="faq-question">
                        <span>Posso cancelar quando quiser?</span>
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        Sim! Você pode cancelar sua assinatura a qualquer momento sem burocracias. Para o plano mensal, o cancelamento é processado para o próximo ciclo. Para o plano anual, você mantém acesso até o final do período já pago.
                    </div>
                </div>

                <div class="faq-item">
                    <div class="faq-question">
                        <span>Como acesso a comunidade no WhatsApp e Discord?</span>
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        Após a confirmação do pagamento, você receberá os links de acesso para os grupos exclusivos via email. A comunidade está ativa 24/7 com membros do mundo todo prontos para praticar e ajudar.
                    </div>
                </div>

                <div class="faq-item">
                    <div class="faq-question">
                        <span>Quanto tempo leva para ver resultados?</span>
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        Com dedicação e seguindo nossa metodologia, muitos membros relatam melhorias significativas em 21-30 dias. Resultados dependem do seu nível inicial, tempo de dedicação e consistência na aplicação das técnicas.
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-logo">LABPASS</div>
                <p class="footer-text">O futuro do aprendizado de idiomas começa aqui. Junte-se ao laboratório que está revolucionando a forma como as pessoas se tornam fluentes.</p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scroll for internal navigation links only
        document.querySelectorAll('a[href^="#"]:not(.nav-cta)').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth'
                    });
                }
            });
        });

        // Add scroll-triggered animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.animationDelay = Math.random() * 0.5 + 's';
                    entry.target.classList.add('fade-in');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.feature-card').forEach(card => {
            observer.observe(card);
        });

        // FAQ Toggle functionality
        document.querySelectorAll('.faq-question').forEach(question => {
            question.addEventListener('click', function() {
                const faqItem = this.parentElement;
                const isActive = faqItem.classList.contains('active');
                
                // Close all FAQ items
                document.querySelectorAll('.faq-item').forEach(item => {
                    item.classList.remove('active');
                });
                
                // Open clicked item if it wasn't active
                if (!isActive) {
                    faqItem.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
