<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Passatella alla Torricellese - Regolamento Ufficiale</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            line-height: 1.7;
            color: #e2e8f0;
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 50%, #334155 100%);
            min-height: 100vh;
            padding: 2rem 1rem;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            background: linear-gradient(145deg, #1e293b, #334155);
            border-radius: 24px;
            box-shadow: 
                0 25px 50px -12px rgba(0, 0, 0, 0.6),
                0 0 0 1px rgba(255, 255, 255, 0.05);
            overflow: hidden;
            backdrop-filter: blur(20px);
        }

        .header {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            padding: 4rem 3rem;
            text-align: center;
            position: relative;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .header::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 60 60"><circle cx="30" cy="30" r="1.5" fill="rgba(255,255,255,0.03)"/></svg>');
            pointer-events: none;
        }

        .header h1 {
            font-size: 3.5rem;
            font-weight: 700;
            color: #f8fafc;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 20px rgba(0, 0, 0, 0.5);
            position: relative;
            z-index: 1;
            letter-spacing: -0.02em;
        }

        .header .subtitle {
            font-size: 1.25rem;
            color: #94a3b8;
            font-weight: 300;
            position: relative;
            z-index: 1;
            letter-spacing: 0.05em;
        }

        .content {
            padding: 3rem;
        }

        .section {
            margin-bottom: 3rem;
            background: linear-gradient(145deg, #334155, #475569);
            border-radius: 16px;
            padding: 2.5rem;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 
                0 10px 25px -5px rgba(0, 0, 0, 0.3),
                0 0 0 1px rgba(255, 255, 255, 0.05);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .section:hover {
            transform: translateY(-2px);
            box-shadow: 
                0 20px 40px -10px rgba(0, 0, 0, 0.4),
                0 0 0 1px rgba(255, 255, 255, 0.1);
        }

        .section h2 {
            color: #f1f5f9;
            font-size: 1.75rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            gap: 1rem;
            letter-spacing: -0.01em;
        }

        .section-number {
            background: linear-gradient(135deg, #3b82f6, #1d4ed8);
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 1.1rem;
            box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
        }

        .section p {
            color: #cbd5e1;
            font-size: 1.1rem;
            line-height: 1.8;
            margin-bottom: 1rem;
        }

        .card-list {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 1.5rem;
            margin-top: 2rem;
        }

        .card-effect {
            background: linear-gradient(145deg, #1e293b, #334155);
            padding: 2rem;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 
                0 4px 15px rgba(0, 0, 0, 0.2),
                inset 0 1px 0 rgba(255, 255, 255, 0.05);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .card-effect::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 2px;
            background: linear-gradient(90deg, #3b82f6, #8b5cf6, #ec4899);
        }

        .card-effect:hover {
            transform: translateY(-4px);
            box-shadow: 
                0 12px 30px rgba(0, 0, 0, 0.3),
                inset 0 1px 0 rgba(255, 255, 255, 0.1);
        }

        .card-name {
            font-weight: 600;
            color: #f1f5f9;
            font-size: 1.3rem;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .card-icon {
            background: linear-gradient(135deg, #3b82f6, #1d4ed8);
            color: white;
            width: 36px;
            height: 36px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 1rem;
            box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
        }

        .card-effect p {
            color: #cbd5e1;
            font-size: 1rem;
            line-height: 1.6;
        }

        .warning-box, .important {
            border-radius: 12px;
            padding: 2rem;
            margin: 2rem 0;
            border: 1px solid;
            position: relative;
            backdrop-filter: blur(10px);
        }

        .warning-box {
            background: linear-gradient(135deg, rgba(251, 191, 36, 0.1), rgba(245, 158, 11, 0.05));
            border-color: rgba(251, 191, 36, 0.3);
        }

        .important {
            background: linear-gradient(135deg, rgba(239, 68, 68, 0.15), rgba(220, 38, 38, 0.05));
            border-color: rgba(239, 68, 68, 0.3);
        }

        .warning-box h3, .important h3 {
            color: #fbbf24;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 0.75rem;
            font-weight: 600;
            font-size: 1.2rem;
        }

        .important h3 {
            color: #f87171;
        }

        .warning-box p, .important p {
            color: #e2e8f0;
        }

        ul {
            margin-left: 1.5rem;
            color: #cbd5e1;
        }

        li {
            margin-bottom: 0.75rem;
            line-height: 1.7;
        }

        .footer {
            background: linear-gradient(135deg, #0f172a, #1e293b);
            color: #94a3b8;
            text-align: center;
            padding: 3rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        .footer p {
            font-size: 1.1rem;
            line-height: 1.6;
        }

        .footer .quote {
            margin-top: 1.5rem;
            font-size: 0.95rem;
            opacity: 0.7;
            font-style: italic;
        }

        .highlight {
            background: linear-gradient(135deg, #3b82f6, #1d4ed8);
            color: white;
            padding: 0.25rem 0.75rem;
            border-radius: 6px;
            font-weight: 600;
            box-shadow: 0 2px 8px rgba(59, 130, 246, 0.3);
        }

        .scroll-to-top {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            background: linear-gradient(135deg, #3b82f6, #1d4ed8);
            color: white;
            border: none;
            border-radius: 16px;
            width: 56px;
            height: 56px;
            cursor: pointer;
            opacity: 0;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            z-index: 1000;
            font-size: 1.25rem;
            box-shadow: 0 8px 25px rgba(59, 130, 246, 0.4);
        }

        .scroll-to-top.visible {
            opacity: 1;
        }

        .scroll-to-top:hover {
            transform: translateY(-2px) scale(1.05);
            box-shadow: 0 12px 35px rgba(59, 130, 246, 0.6);
        }

        @media (max-width: 768px) {
            body {
                padding: 1rem 0.5rem;
            }

            .header {
                padding: 3rem 2rem;
            }

            .header h1 {
                font-size: 2.5rem;
            }
            
            .content {
                padding: 2rem 1.5rem;
            }
            
            .section {
                padding: 2rem;
            }
            
            .card-list {
                grid-template-columns: 1fr;
            }

            .scroll-to-top {
                bottom: 1.5rem;
                right: 1.5rem;
                width: 48px;
                height: 48px;
            }
        }

        /* Smooth scrolling */
        html {
            scroll-behavior: smooth;
        }

        /* Custom selection */
        ::selection {
            background: rgba(59, 130, 246, 0.3);
            color: #f1f5f9;
        }

        /* Subtle animations */
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .section {
            animation: fadeIn 0.6s ease-out forwards;
        }

        .section:nth-child(odd) {
            animation-delay: 0.1s;
        }

        .section:nth-child(even) {
            animation-delay: 0.2s;
        }
    </style>
</head>
<body>
    <div class="container">
        <header class="header">
            <h1>Passatella alla Torricellese</h1>
            <p class="subtitle">Regolamento Ufficiale</p>
        </header>

        <main class="content">
            <section class="section">
                <h2><span class="section-number">1</span>Numero di Giocatori</h2>
                <p>Il gioco si può svolgere da <span class="highlight">3 a 15 giocatori</span>. Il numero ideale è tra 5-8 giocatori per garantire il massimo divertimento e fluidità del gioco.</p>
            </section>

            <section class="section">
                <h2><span class="section-number">2</span>Obiettivo del Gioco</h2>
                <p>Divertirsi in compagnia e rispettare le azioni alcoliche determinate dalle carte. Vince chi riesce a gestire meglio le bevute e a restare sobrio più a lungo.</p>
                <div class="important">
                    <h3>⚠️ Responsabilità</h3>
                    <p>Giocate sempre responsabilmente. Il divertimento e la sicurezza devono essere sempre la priorità assoluta.</p>
                </div>
            </section>

            <section class="section">
                <h2><span class="section-number">3</span>Materiali Necessari</h2>
                <ul>
                    <li><strong>Un mazzo da 40 carte italiane</strong> (Briscola: Assi, 2–7, Fante, Cavallo, Re)</li>
                    <li><strong>Bicchieri</strong> per tutti i giocatori</li>
                    <li><strong>Bevande alcoliche</strong> a scelta del gruppo</li>
                    <li><strong>Eventualmente un taccuino</strong> per tenere il conto delle bevute</li>
                </ul>
            </section>

            <section class="section">
                <h2><span class="section-number">4</span>Preparazione e Mazziere</h2>
                <p>Alla prima mano si nomina un <strong>mazziere</strong>, che ha il compito di mescolare il mazzo e distribuire le carte. La distribuzione avviene una carta alla volta, <span class="highlight">scoperta</span>, partendo dal giocatore alla sinistra del mazziere e procedendo in senso orario.</p>
                <p>Dopo ogni mano, il ruolo di mazziere passa in senso orario al giocatore successivo, garantendo equità nella gestione del gioco.</p>
            </section>

            <section class="section">
                <h2><span class="section-number">5</span>Svolgimento del Gioco</h2>
                <p>Il gioco procede a turni, con il mazziere che distribuisce una carta a ciascun giocatore ad ogni mano. Ogni carta ha un <strong>effetto specifico</strong> che deve essere <span class="highlight">immediatamente rispettato</span>.</p>
                <div class="warning-box">
                    <h3>📋 Nota Importante</h3>
                    <p>Alcune carte hanno effetti temporanei, validi solo fino a quando la stessa carta non esce a un altro giocatore. Prestare particolare attenzione a queste meccaniche.</p>
                </div>
            </section>

            <section class="section">
                <h2><span class="section-number">6</span>Azioni delle Carte</h2>
                <div class="card-list">
                    <div class="card-effect">
                        <div class="card-name"><span class="card-icon">A</span>Asso (1)</div>
                        <p>Fa bere chi lo riceve <strong>un sorso</strong>.</p>
                    </div>

                    <div class="card-effect">
                        <div class="card-name"><span class="card-icon">2</span>Due (2)</div>
                        <p>Fa bere a <strong>tutti un sorso</strong> tranne a chi lo riceve.</p>
                    </div>

                    <div class="card-effect">
                        <div class="card-name"><span class="card-icon">3</span>Tre (3)</div>
                        <p>Fa bere un sorso al giocatore seduto alla <strong>destra</strong> di chi lo riceve.</p>
                    </div>

                    <div class="card-effect">
                        <div class="card-name"><span class="card-icon">4</span>Quattro (4)</div>
                        <p>Fa bere un sorso al giocatore seduto alla <strong>sinistra</strong> di chi lo riceve.</p>
                    </div>

                    <div class="card-effect">
                        <div class="card-name"><span class="card-icon">5</span>Cinque (5) - Domande</div>
                        <p>Permette di porre una <strong>domanda</strong> a un altro giocatore. Se risponde, deve bere; se risponde con un'altra domanda, a bere sarà chi ha posto la prima domanda. <em>Effetto temporaneo.</em></p>
                    </div>

                    <div class="card-effect">
                        <div class="card-name"><span class="card-icon">6</span>Sei (6) - Gioco del Pollice</div>
                        <p>Permette di partecipare al <strong>gioco del pollice</strong>: in qualsiasi momento può appoggiare il pollice sul tavolo e l'ultimo giocatore a farlo beve un sorso. <em>Effetto temporaneo.</em></p>
                    </div>

                    <div class="card-effect">
                        <div class="card-name"><span class="card-icon">7</span>Sette (7) - Categoria</div>
                        <p>Interrompe il gioco e chi lo riceve sceglie una <strong>categoria</strong>. A turno, in senso orario, ciascun giocatore deve nominare un elemento valido. Chi sbaglia o ripete deve bere un sorso.</p>
                    </div>

                    <div class="card-effect">
                        <div class="card-name"><span class="card-icon">F</span>Otto (8 / Fante) - Amaro</div>
                        <p>Obbliga chi lo riceve a bere un <strong>amaro</strong>. Se non disponibile, deve bere <strong>due sorsi</strong> della bevanda in gioco.</p>
                    </div>

                    <div class="card-effect">
                        <div class="card-name"><span class="card-icon">C</span>Nove (9 / Cavallo) - Bagno</div>
                        <p>Dà il <strong>permesso di andare in bagno</strong> senza penalità. Non è consentito andare in bagno senza aver ricevuto un 9! <em>Effetto temporaneo.</em></p>
                    </div>

                    <div class="card-effect">
                        <div class="card-name"><span class="card-icon">R</span>Dieci (10 / Re) - Fine Mano</div>
                        <p>Non ha effetto per i primi tre Dieci. Chi riceve il <strong>quarto Dieci</strong> deve calare un bicchiere intero. Il quarto Dieci segna la <span class="highlight">fine della mano</span>!</p>
                    </div>
                </div>
            </section>

            <section class="section">
                <h2><span class="section-number">7</span>Regole Speciali</h2>
                <div class="important">
                    <h3>🚨 Regole Critiche</h3>
                    <ul>
                        <li>Gli effetti del <strong>Cinque, Sei e Nove</strong> sono temporanei, validi solo fino a quando la stessa carta non esce a un altro giocatore.</li>
                        <li><strong>NON è consentito andare in bagno</strong> senza aver ricevuto un 9. Se lo si fa, al ritorno si deve <span class="highlight">calare un bicchiere intero</span>.</li>
                    </ul>
                </div>
            </section>

            <section class="section">
                <h2><span class="section-number">8</span>Fine del Gioco</h2>
                <p>Il gioco può terminare quando i giocatori decidono di concludere o in base al numero di mani prestabilito. Si può stabilire un <strong>vincitore morale</strong>: chi è riuscito a gestire meglio le bevute o chi ha subito meno penalità.</p>
                <p>In alternativa, il gioco può continuare fino a quando rimane l'<span class="highlight">ultimo giocatore sobrio</span>, dichiarato vincitore.</p>
                
                <div class="warning-box">
                    <h3>🏆 Filosofia del Gioco</h3>
                    <p>Ricordatevi che l'obiettivo principale è divertirsi insieme e creare bei ricordi. Il vero "vincitore" è chi ha passato la serata migliore in compagnia degli amici.</p>
                </div>
            </section>
        </main>

        <footer class="footer">
            <p>Giocate sempre responsabilmente - La Passatella alla Torricellese è un gioco di compagnia</p>
            <p class="quote">"In vino veritas, in ludis amicitia" - Nel vino la verità, nei giochi l'amicizia</p>
        </footer>
    </div>

    <button class="scroll-to-top" onclick="scrollToTop()">↑</button>

    <script>
        // Scroll to top functionality
        window.addEventListener('scroll', function() {
            const scrollButton = document.querySelector('.scroll-to-top');
            if (window.pageYOffset > 400) {
                scrollButton.classList.add('visible');
            } else {
                scrollButton.classList.remove('visible');
            }
        });

        function scrollToTop() {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        }

        // Enhanced interaction effects
        document.querySelectorAll('.card-effect').forEach(card => {
            card.addEventListener('mouseenter', function() {
                this.style.transform = 'translateY(-6px) scale(1.02)';
            });
            
            card.addEventListener('mouseleave', function() {
                this.style.transform = 'translateY(0) scale(1)';
            });
        });

        // Smooth reveal animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        document.querySelectorAll('.section').forEach(section => {
            section.style.opacity = '0';
            section.style.transform = 'translateY(30px)';
            section.style.transition = 'opacity 0.6s ease-out, transform 0.6s ease-out';
            observer.observe(section);
        });
    </script>
</body>
</html>
