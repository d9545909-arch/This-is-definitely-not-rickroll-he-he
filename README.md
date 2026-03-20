from flask import Flask

app = Flask(__name__)

# Весь твой HTML/CSS код перенесен в переменную
html_content = """
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Core Tech Node - Python Powered</title>
    <style>
        :root {
            --primary-blue: #007bff;
            --light-blue: #00d2ff;
            --bg-dark: #0a0a0c;
            --card-bg: #16161a;
            --text-main: #e0e0e0;
        }
        body {
            margin: 0;
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-main);
            min-height: 100vh;
        }
        nav {
            display: flex;
            justify-content: space-between;
            padding: 20px 10%;
            background: rgba(0, 0, 0, 0.5);
            backdrop-filter: blur(15px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }
        .logo { font-weight: 800; color: var(--light-blue); cursor: pointer; text-decoration: none; }
        main { padding: 40px 10%; max-width: 1000px; margin: 0 auto; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 25px; margin-top: 40px; }
        .card {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.03);
            text-decoration: none;
            color: inherit;
            display: block;
            transition: 0.3s;
        }
        .card:hover { transform: translateY(-5px); border-color: var(--primary-blue); background: #1c1c21; }
        .card h3 { margin-top: 0; color: white; }
        .page { display: none; animation: fadeIn 0.4s ease; }
        .page h1 { color: white; border-left: 4px solid var(--primary-blue); padding-left: 15px; }
        .back-btn { display: inline-block; margin-bottom: 20px; color: var(--light-blue); text-decoration: none; font-size: 0.9rem; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        .bottom-section { padding: 80px 0; text-align: center; }
        .action-btn {
            display: inline-block;
            padding: 18px 40px;
            font-weight: 600;
            color: white;
            text-decoration: none;
            background: linear-gradient(135deg, var(--primary-blue), var(--light-blue));
            border-radius: 8px;
        }
        footer { padding: 40px; text-align: center; font-size: 0.8rem; color: #555; }
    </style>
</head>
<body>
    <nav><a href="#" class="logo" onclick="showPage('home')">CORE_TECH (Python Server)</a></nav>
    <main>
        <div id="home" class="page" style="display: block;">
            <p style="border-left: 3px solid var(--primary-blue); padding-left: 20px;">
                Система запущена на Python Flask. Выберите модуль:
            </p>
            <div class="grid">
                <a href="javascript:void(0)" class="card" onclick="showPage('terminal')">
                    <h3>Терминал</h3>
                    <p>Управление процессами через удаленный интерфейс командной строки.</p>
                </a>
                <a href="javascript:void(0)" class="card" onclick="showPage('security')">
                    <h3>Безопасность</h3>
                    <p>Автоматическое подавление угроз и мониторинг целостности данных.</p>
                </a>
                <a href="javascript:void(0)" class="card" onclick="showPage('network')">
                    <h3>Сеть</h3>
                    <p>Распределенная архитектура с минимальной задержкой отклика.</p>
                </a>
            </div>
        </div>

        <div id="terminal" class="page">
            <a href="javascript:void(0)" class="back-btn" onclick="showPage('home')">← Назад</a>
            <h1>Модуль: Терминал</h1>
            <p>Доступ к ядру системы открыт через Flask Backend.</p>
        </div>

        <div id="security" class="page">
            <a href="javascript:void(0)" class="back-btn" onclick="showPage('home')">← Назад</a>
            <h1>Модуль: Безопасность</h1>
            <div style="background: rgba(0, 123, 255, 0.1); padding: 20px; border-radius: 10px; border: 1px solid var(--primary-blue);">
                <strong>Внимание:</strong> Python-сервер подтверждает: в синей кнопке <strong>ТОЧНО НЕТ</strong> рикролла.
            </div>
        </div>

        <div id="network" class="page">
            <a href="javascript:void(0)" class="back-btn" onclick="showPage('home')">← Назад</a>
            <h1>Модуль: Сеть</h1>
            <p>Статус: Python-сервер в сети.</p>
        </div>

        <div class="bottom-section">
            <a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ" class="action-btn" target="_blank">Открыть панель управления</a>
        </div>
    </main>
    <footer>&copy; 2026 Core Tech Industries (Powered by Python)</footer>

    <script>
        function showPage(pageId) {
            document.querySelectorAll('.page').forEach(p => p.style.display = 'none');
            document.getElementById(pageId).style.display = 'block';
            window.scrollTo(0, 0);
        }
    </script>
</body>
</html>
"""

@app.route('/')
def home():
    return html_content

if __name__ == '__main__':
    # Запуск сервера
    app.run(debug=True, port=5000)
