# TatGelAshtray-
"TAT Temporary Ashtray Official Website"
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TAT - Stop the Smoke, Kill the Odor!</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;900&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 100%);
            color: #ffffff;
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            background: radial-gradient(circle at 50% 50%, #1a1a2e 0%, #0a0a0a 100%);
            position: relative;
            overflow: hidden;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            width: 500px;
            height: 500px;
            background: radial-gradient(circle, rgba(0, 123, 255, 0.15) 0%, transparent 70%);
            border-radius: 50%;
            top: -250px;
            right: -250px;
            animation: pulse 4s ease-in-out infinite;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 0.5; }
            50% { transform: scale(1.1); opacity: 0.8; }
        }
        
        .hero-content {
            position: relative;
            z-index: 2;
            padding: 40px 20px;
        }
        
        .logo {
            font-size: 4rem;
            font-weight: 900;
            background: linear-gradient(135deg, #007bff 0%, #00d4ff 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 20px;
            letter-spacing: 8px;
        }
        
        h1 {
            font-size: 3.5rem;
            font-weight: 900;
            margin-bottom: 20px;
            text-shadow: 0 0 30px rgba(0, 123, 255, 0.5);
            line-height: 1.2;
        }
        
        .subheadline {
            font-size: 1.3rem;
            color: #c0c0c0;
            margin-bottom: 40px;
            font-weight: 300;
        }
        
        .cta-buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }
        
        .btn {
            padding: 18px 40px;
            font-size: 1.1rem;
            font-weight: 600;
            text-decoration: none;
            border-radius: 50px;
            transition: all 0.3s ease;
            display: inline-block;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, #007bff 0%, #0056b3 100%);
            color: white;
            box-shadow: 0 10px 30px rgba(0, 123, 255, 0.4);
        }
        
        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(0, 123, 255, 0.6);
        }
        
        .btn-secondary {
            background: transparent;
            color: #007bff;
            border: 2px solid #007bff;
        }
        
        .btn-secondary:hover {
            background: #007bff;
            color: white;
            transform: translateY(-3px);
        }
        
        /* Section Styles */
        section {
            padding: 100px 0;
        }
        
        .section-title {
            font-size: 2.8rem;
            font-weight: 700;
            text-align: center;
            margin-bottom: 20px;
            color: #007bff;
        }
        
        .section-description {
            text-align: center;
            font-size: 1.2rem;
            color: #b0b0b0;
            margin-bottom: 60px;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }
        
        /* Magic Pouch Section */
        .magic-pouch {
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            position: relative;
        }
        
        .magic-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }
        
        .magic-text h2 {
            font-size: 2.5rem;
            margin-bottom: 30px;
            color: #00d4ff;
        }
        
        .magic-text p {
            font-size: 1.1rem;
            line-height: 1.8;
            color: #c0c0c0;
        }
        
        .magic-visual {
            background: rgba(0, 123, 255, 0.1);
            padding: 60px;
            border-radius: 20px;
            text-align: center;
            border: 2px solid rgba(0, 123, 255, 0.3);
            position: relative;
            overflow: hidden;
        }
        
        .magic-visual::before {
            content: '💧';
            font-size: 8rem;
            position: absolute;
            opacity: 0.1;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }
        
        .magic-steps {
            position: relative;
            z-index: 2;
        }
        
        .step {
            margin: 20px 0;
            font-size: 1.2rem;
        }
        
        .step-number {
            display: inline-block;
            width: 35px;
            height: 35px;
            background: #007bff;
            border-radius: 50%;
            text-align: center;
            line-height: 35px;
            margin-right: 15px;
            font-weight: 700;
        }
        
        /* Fragrance Variants */
        .fragrances {
            background: #0a0a0a;
        }
        
        .fragrance-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }
        
        .fragrance-card {
            background: linear-gradient(135deg, #1a1a2e 0%, #0f0f1e 100%);
            padding: 40px 30px;
            border-radius: 20px;
            text-align: center;
            transition: all 0.3s ease;
            border: 2px solid transparent;
            position: relative;
            overflow: hidden;
        }
        
        .fragrance-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(135deg, rgba(0, 123, 255, 0.1) 0%, transparent 100%);
            opacity: 0;
            transition: opacity 0.3s ease;
        }
        
        .fragrance-card:hover {
            transform: translateY(-10px);
            border-color: #007bff;
            box-shadow: 0 20px 40px rgba(0, 123, 255, 0.3);
        }
        
        .fragrance-card:hover::before {
            opacity: 1;
        }
        
        .fragrance-icon {
            font-size: 4rem;
            margin-bottom: 20px;
        }
        
        .fragrance-card h3 {
            font-size: 1.8rem;
            margin-bottom: 15px;
            color: #00d4ff;
            position: relative;
            z-index: 2;
        }
        
        .fragrance-card p {
            color: #b0b0b0;
            position: relative;
            z-index: 2;
        }
        
        /* Benefits Section */
        .benefits {
            background: linear-gradient(135deg, #16213e 0%, #1a1a2e 100%);
        }
        
        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 40px;
        }
        
        .benefit-item {
            text-align: center;
            padding: 30px;
        }
        
        .benefit-icon {
            font-size: 3.5rem;
            margin-bottom: 20px;
            display: block;
        }
        
        .benefit-item h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: #007bff;
        }
        
        .benefit-item p {
            color: #c0c0c0;
            line-height: 1.7;
        }
        
        /* Footer */
        footer {
            background: #000000;
            padding: 40px 0;
            text-align: center;
            border-top: 1px solid rgba(0, 123, 255, 0.2);
        }
        
        .footer-content p {
            margin: 10px 0;
            color: #808080;
        }
        
        .brand-name {
            color: #007bff;
            font-weight: 600;
        }
        
        .warning {
            color: #ff4444;
            font-weight: 600;
            margin-top: 20px;
            font-size: 0.9rem;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .logo {
                font-size: 2.5rem;
                letter-spacing: 4px;
            }
            
            h1 {
                font-size: 2rem;
            }
            
            .subheadline {
                font-size: 1rem;
            }
            
            .magic-content {
                grid-template-columns: 1fr;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .cta-buttons {
                flex-direction: column;
                align-items: stretch;
            }
            
            .btn {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <div class="logo">TAT</div>
            <h1>Stop the Smoke, Kill the Odor!</h1>
            <p class="subheadline">The ultimate instant gel ashtray that turns liquid into gel instantly and locks away bad smells.</p>
            <div class="cta-buttons">
                <a href="https://ltl.sh/share/bniwxmaaaa?external_product_id=b8207f&product_name=product&shared_by=MjY4MTM5OTU1" class="btn btn-primary" target="_blank">🛒 Shop on Meesho</a>
                <a href="https://wa.me/message/WA4XTMSJASAKC1" class="btn btn-secondary" target="_blank">📦 Wholesale / Bulk Inquiry</a>
            </div>
        </div>
    </section>

    <!-- Magic Pouch Section -->
    <section class="magic-pouch">
        <div class="container">
            <div class="magic-content">
                <div class="magic-text">
                    <h2>The Magic PVA Technology</h2>
                    <p>Forget messy powders. Our advanced water-soluble magic pouch dissolves completely in seconds. Just drop the pouch in the cup, add water, and the magic begins. Watch as the liquid transforms into a solid gel that traps ash, cigarette butts, and eliminates odors instantly.</p>
                </div>
                <div class="magic-visual">
                    <div class="magic-steps">
                        <div class="step">
                            <span class="step-number">1</span>
                            Drop the Magic Pouch
                        </div>
                        <div class="step">
                            <span class="step-number">2</span>
                            Add Water
                        </div>
                        <div class="step">
                            <span class="step-number">3</span>
                            Watch It Transform
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Fragrance Variants -->
    <section class="fragrances">
        <div class="container">
            <h2 class="section-title">Signature Fragrance Variants</h2>
            <p class="section-description">Choose from our premium collection of fragrances designed to eliminate smoke odor and refresh your space.</p>
            <div class="fragrance-grid">
                <div class="fragrance-card">
                    <div class="fragrance-icon">🌹</div>
                    <h3>Rose</h3>
                    <p>Classic floral freshness that brings elegance and natural aroma to any space.</p>
                </div>
                <div class="fragrance-card">
                    <div class="fragrance-icon">🫐</div>
                    <h3>Blueberry</h3>
                    <p>Fruity and energetic scent that revitalizes your environment with a burst of freshness.</p>
                </div>
                <div class="fragrance-card">
                    <div class="fragrance-icon">🍫</div>
                    <h3>Chocolate</h3>
                    <p>Rich and cozy aroma that creates a warm, comforting atmosphere.</p>
                </div>
                <div class="fragrance-card">
                    <div class="fragrance-icon">🌿</div>
                    <h3>Mint</h3>
                    <p>Cooling and powerful odor neutralizer that provides instant freshness.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Key Benefits -->
    <section class="benefits">
        <div class="container">
            <h2 class="section-title">Why Choose TAT?</h2>
            <div class="benefits-grid">
                <div class="benefit-item">
                    <span class="benefit-icon">🔒</span>
                    <h3>Instant Odor Lock</h3>
                    <p>Traps cigarette smells immediately with our advanced gel technology, keeping your space fresh.</p>
                </div>
                <div class="benefit-item">
                    <span class="benefit-icon">✨</span>
                    <h3>Zero Ash Mess</h3>
                    <p>Gel prevents ash from flying, keeping cars and rooms clean without any cleanup hassle.</p>
                </div>
                <div class="benefit-item">
                    <span class="benefit-icon">🚗</span>
                    <h3>Highly Portable</h3>
                    <p>Perfectly sized for car cup holders and office desks. Take it anywhere you go.</p>
                </div>
                <div class="benefit-item">
                    <span class="benefit-icon">🛡️</span>
                    <h3>Safety First</h3>
                    <p>Instantly cools cigarette butts to reduce fire risks, ensuring maximum safety.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <p>A Product by <span class="brand-name">Vinayaka Sanji</span>, Rajasthan</p>
                <p class="warning">⚠️ CAUTION: Smoking is injurious to health</p>
                <p style="margin-top: 20px; font-size: 0.9rem;">© 2025 TAT. All rights reserved.</p>
            </div>
        </div>
    </footer>
</body>
</html>
