<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Biodata - Kamelia Rusdiyanto</title>
    <style>
        :root {
            --bg: #f5f0eb;
            --card-bg: #ffffff;
            --primary: #6b5b4f;
            --accent: #c4a882;
            --text: #3e3632;
            --text-light: #7a7068;
            --border: #e0d6cc;
            --shadow: 0 8px 32px rgba(107, 91, 79, 0.12);
            --shadow-hover: 0 16px 40px rgba(107, 91, 79, 0.2);
            --radius: 20px;
            --radius-sm: 12px;
            --transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', 'Inter', system-ui, -apple-system, sans-serif;
            background: linear-gradient(160deg, #f5f0eb 0%, #ede4d8 30%, #f0e8db 60%, #f5f0eb 100%);
            background-attachment: fixed;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 24px;
            position: relative;
            overflow-x: hidden;
        }

        /* Decorative background elements */
        body::before {
            content: '';
            position: fixed;
            top: -120px;
            right: -80px;
            width: 400px;
            height: 400px;
            background: radial-gradient(circle, rgba(196, 168, 130, 0.15) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
        }

        body::after {
            content: '';
            position: fixed;
            bottom: -100px;
            left: -60px;
            width: 350px;
            height: 350px;
            background: radial-gradient(circle, rgba(180, 160, 140, 0.12) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
        }

        .card {
            position: relative;
            z-index: 1;
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            padding: 44px 40px 36px;
            max-width: 500px;
            width: 100%;
            border: 1px solid var(--border);
            transition: var(--transition);
            animation: fadeInUp 0.7s ease-out;
        }

        .card:hover {
            box-shadow: var(--shadow-hover);
            transform: translateY(-4px);
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(32px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Avatar */
        .avatar-wrapper {
            display: flex;
            justify-content: center;
            margin-bottom: 28px;
        }

        .avatar {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            background: linear-gradient(135deg, #d9c9b5 0%, #b8a088 50%, #c4a882 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 42px;
            font-weight: 700;
            color: #fff;
            letter-spacing: 2px;
            box-shadow: 0 6px 20px rgba(107, 91, 79, 0.25);
            user-select: none;
            position: relative;
        }

        .avatar::after {
            content: '';
            position: absolute;
            inset: -5px;
            border-radius: 50%;
            border: 3px dashed var(--accent);
            opacity: 0.5;
            animation: spin 20s linear infinite;
        }

        @keyframes spin {
            from {
                transform: rotate(0deg);
            }
            to {
                transform: rotate(360deg);
            }
        }

        /* Name */
        .name {
            text-align: center;
            font-size: 26px;
            font-weight: 700;
            color: var(--text);
            margin-bottom: 4px;
            letter-spacing: -0.3px;
        }

        .role-tag {
            text-align: center;
            font-size: 13px;
            font-weight: 500;
            color: var(--accent);
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 28px;
        }

        /* Divider */
        .divider {
            height: 1px;
            background: var(--border);
            margin: 0 0 28px 0;
            position: relative;
        }

        .divider::after {
            content: '✦';
            position: absolute;
            left: 50%;
            top: 50%;
            transform: translate(-50%, -50%);
            background: var(--card-bg);
            padding: 0 14px;
            color: var(--accent);
            font-size: 12px;
        }

        /* Info rows */
        .info-list {
            display: flex;
            flex-direction: column;
            gap: 16px;
            margin-bottom: 28px;
        }

        .info-row {
            display: flex;
            align-items: flex-start;
            gap: 14px;
            padding: 12px 16px;
            background: #faf8f5;
            border-radius: var(--radius-sm);
            transition: var(--transition);
            border: 1px solid transparent;
        }

        .info-row:hover {
            background: #f7f3ed;
            border-color: var(--border);
            transform: translateX(4px);
        }

        .info-icon {
            width: 40px;
            height: 40px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            flex-shrink: 0;
            background: #f0e8db;
            color: var(--primary);
        }

        .info-content {
            display: flex;
            flex-direction: column;
            gap: 2px;
        }

        .info-label {
            font-size: 11px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            color: var(--text-light);
        }

        .info-value {
            font-size: 15px;
            font-weight: 500;
            color: var(--text);
            line-height: 1.4;
        }

        /* Motivation quote */
        .motivation-box {
            background: linear-gradient(135deg, #faf7f2 0%, #f5efe6 100%);
            border-left: 4px solid var(--accent);
            border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
            padding: 16px 18px;
            margin-bottom: 28px;
            font-style: italic;
            color: var(--text);
            font-size: 14px;
            line-height: 1.6;
            position: relative;
        }

        .motivation-box::before {
            content: '"';
            position: absolute;
            top: -8px;
            left: 12px;
            font-size: 48px;
            color: var(--accent);
            opacity: 0.3;
            font-family: Georgia, serif;
            line-height: 1;
        }

        .motivation-label {
            font-size: 10px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: var(--accent);
            margin-bottom: 6px;
            font-style: normal;
        }

        /* Button */
        .btn-wrapper {
            text-align: center;
        }

        .btn-proyek {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 14px 32px;
            background: var(--primary);
            color: #fff;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            font-size: 15px;
            letter-spacing: 0.3px;
            transition: var(--transition);
            box-shadow: 0 4px 16px rgba(107, 91, 79, 0.3);
            border: none;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .btn-proyek::before {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.15) 0%, transparent 50%);
            border-radius: 50px;
            transition: var(--transition);
        }

        .btn-proyek:hover {
            background: #5a4b3f;
            box-shadow: 0 8px 24px rgba(107, 91, 79, 0.45);
            transform: translateY(-3px);
            gap: 14px;
        }

        .btn-proyek:active {
            transform: scale(0.96);
            box-shadow: 0 2px 8px rgba(107, 91, 79, 0.3);
        }

        .btn-icon {
            font-size: 20px;
            position: relative;
            z-index: 1;
        }

        .btn-text {
            position: relative;
            z-index: 1;
        }

        .btn-arrow {
            position: relative;
            z-index: 1;
            transition: var(--transition);
            font-size: 16px;
        }

        .btn-proyek:hover .btn-arrow {
            transform: translateX(4px);
        }

        /* Footer */
        .footer-text {
            text-align: center;
            margin-top: 20px;
            font-size: 11px;
            color: var(--text-light);
            letter-spacing: 0.5px;
            opacity: 0.7;
        }

        /* Responsive */
        @media (max-width: 500px) {
            .card {
                padding: 28px 20px 24px;
            }

            .name {
                font-size: 22px;
            }

            .info-row {
                gap: 10px;
                padding: 10px 12px;
            }

            .info-icon {
                width: 34px;
                height: 34px;
                font-size: 17px;
                border-radius: 8px;
            }

            .info-value {
                font-size: 14px;
            }

            .btn-proyek {
                padding: 12px 24px;
                font-size: 14px;
            }
        }
    </style>
</head>
<body>

    <div class="card">
        <!-- Avatar -->
        <div class="avatar-wrapper">
            <div class="avatar">KR</div>
        </div>

        <!-- Name & Role -->
        <h1 class="name">Kamelia Rusdiyanto</h1>
        <p class="role-tag">🌍 Calon Translator</p>

        <!-- Divider -->
        <div class="divider"></div>

        <!-- Info List -->
        <div class="info-list">
            <!-- Tanggal Lahir -->
            <div class="info-row">
                <div class="info-icon">🎂</div>
                <div class="info-content">
                    <span class="info-label">Tanggal Lahir</span>
                    <span class="info-value">19 Januari 2011</span>
                </div>
            </div>

            <!-- Hobi -->
            <div class="info-row">
                <div class="info-icon">🎬</div>
                <div class="info-content">
                    <span class="info-label">Hobi</span>
                    <span class="info-value">Menonton</span>
                </div>
            </div>

            <!-- Cita-cita -->
            <div class="info-row">
                <div class="info-icon">🎯</div>
                <div class="info-content">
                    <span class="info-label">Cita-cita</span>
                    <span class="info-value">Translator</span>
                </div>
            </div>
        </div>

        <!-- Motivasi -->
        <div class="motivation-box">
            <div class="motivation-label">💡 Motivasi Hidup</div>
            "Jangan pernah menyerah melewati rintangan."
        </div>

        <!-- Tombol Proyek -->
        <div class="btn-wrapper">
            <a href="https://github.com/amel150/Aqua-blast.git" target="_blank" rel="noopener noreferrer" class="btn-proyek">
                <span class="btn-icon">🚀</span>
                <span class="btn-text">Lihat Proyek</span>
                <span class="btn-arrow">→</span>
            </a>
        </div>

        <!-- Footer -->
        <p class="footer-text">© 2024 Kamelia Rusdiyanto • Aqua Blast Project</p>
    </div>

</body>
</html>
