<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MAKITAVERSE SYSTÈME</title>
    <style>
        /* On force le fond à prendre toute la page */
        html, body {
            background-color: #0a0e27; 
            color: white;
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            min-height: 100vh; /* Force la hauteur totale */
        }

        body {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            overflow-x: hidden;
        }
        
        h1 {
            font-size: 2.2rem;
            color: white;
            text-shadow: 0 0 15px rgba(0, 212, 255, 0.6);
            margin-bottom: 10px;
        }

        p {
            color: #8b93b8;
            font-size: 1.1rem;
            margin-bottom: 30px;
        }

        .btn {
            background: #0a0e27; 
            border-radius: 30px;
            border: 2px solid #00d4ff; 
            padding: 15px 40px;
            color: white;
            font-size: 1.2rem;
            font-weight: bold;
            text-decoration: none;
            letter-spacing: 2px;
            cursor: pointer;
            margin-bottom: 50px;
            display: inline-block;
        }

        .services-section {
            width: 90%;
            max-width: 800px;
            margin-bottom: 50px;
        }

        .services-title {
            font-size: 1.8rem;
            color: #00d4ff;
            margin-bottom: 20px;
        }

        .services-grid {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .service-card {
            background: #111633;
            padding: 20px;
            border-radius: 15px;
            border-left: 5px solid #7b2ff7;
            text-align: left;
        }

        .service-card h3 {
            margin: 0 0 10px 0;
            color: white;
            font-size: 1.2rem;
        }

        .service-card p {
            margin: 0;
            font-size: 0.95rem;
            color: #a0a6c0;
            line-height: 1.4;
        }

        .version {
            font-size: 0.9rem;
            color: #8b93b8;
            margin-bottom: 20px;
        }
    </style>
</head>
<body>

    <div style="margin-top: 40px;">
        <h1>MAKITAVERSE SYSTÈME</h1>
        <p>Maintenance Informatique & Intelligence Artificielle</p>
        <a href="inscription.html" class="btn">S'inscrire</a>
    </div>

    <div class="services-section">
        <h2 class="services-title">Nos Solutions Entreprises</h2>
        <div class="services-grid">
            
            <div class="service-card">
                <h3>🛠️ Maintenance Préventive</h3>
                <p>Surveillance de vos parcs informatiques pour éviter les pannes avant qu'elles n'arrivent.</p>
            </div>

            <div class="service-card">
                <h3>🤖 Assistance IA</h3>
                <p>Diagnostic intelligent et support technique automatisé 24h/24 pour vos équipes.</p>
            </div>

            <div class="service-card">
                <h3>🔒 Cybersécurité</h3>
                <p>Protection de vos données, audit de sécurité et sauvegarde pour écoles et ONG.</p>
            </div>

        </div>
    </div>

    <div class="version">MAKITAVERSE 2026 version MI27</div>

</body>
</html>
