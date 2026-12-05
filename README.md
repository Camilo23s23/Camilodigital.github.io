<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>O Guia Definitivo da Produtividade | E-book Oficial</title>
    <!-- Fontes do Google -->
    <link rel="preconnect" href="https://googleapis.com">
    <link rel="preconnect" href="https://gstatic.com" crossorigin>
    <link href="https://googleapis.com" rel="stylesheet">
    
    <style>
        /* =========================================
           VARIÁVEIS E CONFIGURAÇÕES GERAIS
           ========================================= */
        :root {
            --bg-main: #F8FAFC;
            --bg-white: #FFFFFF;
            --text-dark: #0F172A;
            --text-muted: #475569;
            --primary: #2563EB;
            --primary-light: #EFF6FF;
            --cta-green: #16A34A;
            --cta-hover: #15803D;
            --border-color: #E2E8F0;
            --shadow-sm: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
            --shadow-lg: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.05);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-main);
            color: var(--text-dark);
            line-height: 1.6;
        }

        h1, h2, h3, h4 {
            font-family: 'Plus Jakarta Sans', sans-serif;
            line-height: 1.2;
            color: var(--text-dark);
        }

        .container {
            max-width: 1120px;
            margin: 0 auto;
            padding: 0 20px;
        }

        section {
            padding: 80px 0;
        }

        .section-header {
            text-align: center;
            max-width: 700px;
            margin: 0 auto 50px;
        }

        .section-header h2 {
            font-size: 2.2rem;
            margin-bottom: 16px;
        }

        .section-header p {
            color: var(--text-muted);
            font-size: 1.1rem;
        }

        /* Botão de Compra Principal */
        .btn-cta {
            display: inline-block;
            background-color: var(--cta-green);
            color: #FFFFFF;
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-weight: 700;
            font-size: 1.1rem;
            padding: 18px 36px;
            border-radius: 8px;
            text-decoration: none;
            text-align: center;
            transition: all 0.3s ease;
            box-shadow: 0 10px 15px -3px rgba(22, 163, 74, 0.3);
            border: none;
            cursor: pointer;
        }

        .btn-cta:hover {
            background-color: var(--cta-hover);
            transform: translateY(-2px);
            box-shadow: 0 15px 20px -3px rgba(22, 163, 74, 0.4);
        }

        /* =========================================
           1. TOP BAR (AVISO)
           ========================================= */
        .top-bar {
            background-color: var(--text-dark);
            color: #FFFFFF;
            text-align: center;
            padding: 10px 15px;
            font-size: 0.9rem;
            font-weight: 500;
        }

        .top-bar span {
            color: #4ADE80;
            font-weight: 700;
        }

        /* =========================================
           2. SEÇÃO HERO (PRIMEIRA DOBRA)
           ========================================= */
        .hero {
            background-color: var(--bg-white);
            border-bottom: 1px solid var(--border-color);
            padding: 70px 0 90px;
        }

        .hero-grid {
            display: grid;
            grid-template-columns: 1.2fr 0.8fr;
            gap: 50px;
            align-items: center;
        }

        .badge {
            display: inline-block;
            background-color: var(--primary-light);
            color: var(--primary);
            font-weight: 700;
            font-size: 0.85rem;
            padding: 6px 14px;
            border-radius: 50px;
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .hero h1 {
            font-size: 2.8rem;
            margin-bottom: 20px;
            letter-spacing: -0.5px;
        }

        .hero p.subtitle {
            font-size: 1.15rem;
            color: var(--text-muted);
            margin-bottom: 32px;
        }

        .trust-badges {
            display: flex;
            gap: 20px;
            margin-top: 20px;
            font-size: 0.85rem;
            color: var(--text-muted);
        }

        .trust-badges div {
            display: flex;
            align-items: center;
            gap: 6px;
        }

        /* Mockup 3D em CSS (Substitua pela sua imagem) */
        .ebook-mockup {
            background: linear-gradient(135deg, #1E3A8A 0%, #2563EB 100%);
            color: white;
            width: 100%;
            max-width: 340px;
            height: 460px;
            margin: 0 auto;
            border-radius: 6px 16px 16px 6px;
            padding: 40px 30px;
            box-shadow: -15px 20px 30px rgba(15, 23, 42, 0.25), inset 12px 0 20px rgba(0,0,0,0.2);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            position: relative;
        }

        .ebook-mockup::before {
            content: '';
            position: absolute;
            left: 14px;
            top: 0;
            bottom: 0;
            width: 2px;
            background: rgba(255,255,255,0.2);
        }

        .ebook-mockup .tag {
            font-size: 0.75rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            opacity: 0.8;
        }

        .ebook-mockup h3 {
            color: white;
            font-size: 2rem;
            margin: 15px 0;
        }

        .ebook-mockup .author-cover {
            font-size: 0.95rem;
            border-top: 1px solid rgba(255,255,255,0.2);
            padding-top: 15px;
        }

        /* =========================================
           3. SEÇÃO DE IDENTIFICAÇÃO (A DOR)
           ========================================= */
        .pain-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 24px;
        }

        .pain-card {
            background: var(--bg-white);
            padding: 28px;
            border-radius: 12px;
            border: 1px solid var(--border-color);
            box-shadow: var(--shadow-sm);
        }

        .pain-icon {
            width: 40px;
            height: 40px;
            background: #FEE2E2;
            color: #DC2626;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 1.2rem;
            margin-bottom: 16px;
        }

        .pain-card h3 {
            font-size: 1.15rem;
            margin-bottom: 10px;
        }

        .pain-card p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        /* =========================================
           4. CAPÍTULOS / O QUE VAI APRENDER
           ========================================= */
        .chapters-section {
            background-color: var(--bg-white);
            border-top: 1px solid var(--border-color);
            border-bottom: 1px solid var(--border-color);
        }

        .chapters-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 24px;
        }

        .chapter-card {
            padding: 30px;
            border-radius: 12px;
            background: var(--bg-main);
            border: 1px solid var(--border-color);
            transition: transform 0.2s ease;
        }

        .chapter-card:hover {
            transform: translateY(-4px);
            border-color: var(--primary);
        }

        .chapter-num {
            color: var(--primary);
            font-weight: 800;
            font-size: 0.85rem;
            text-transform: uppercase;
            margin-bottom: 8px;
            display: block;
        }

        .chapter-card h3 {
            font-size: 1.25rem;
            margin-bottom: 12px;
        }

        /* =========================================
           5. BÓNUS EXCLUSIVOS
           ========================================= */
        .bonus-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 30px;
        }

        .bonus-card {
            background: var(--bg-white);
            border: 2px dashed var(--primary);
            border-radius: 12px;
            padding: 30px;
            position: relative;
        }

        .bonus-tag {
            background: var(--primary);
            color: white;
            font-size: 0.75rem;
            font-weight: 700;
            padding: 4px 12px;
            border-radius: 4px;
            text-transform: uppercase;
            display: inline-block;
            margin-bottom: 12px;
        }

        .bonus-price {
            margin-top: 15px;
            font-size: 0.9rem;
            font-weight: 600;
            color: var(--cta-green);
        }

        .bonus-price span {
            text-decoration: line-through;
            color: var(--text-muted);
            margin-right: 8px;
        }

        /* =========================================
           6. DEPOIMENTOS (PROVA SOCIAL)
           ========================================= */
        .testimonials-section {
            background-color: var(--bg-white);
            border-top: 1px solid var(--border-color);
        }


