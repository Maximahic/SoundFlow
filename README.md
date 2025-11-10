<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SoundFlow - Музыкальная дистрибуция</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #1DB954;
            --primary-dark: #1aa34a;
            --dark: #121212;
            --dark-light: #181818;
            --gray: #b3b3b3;
            --light: #ffffff;
            --card-bg: #252525;
            --shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--dark);
            color: var(--light);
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
            background-color: var(--dark-light);
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: var(--shadow);
        }
        
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--primary);
        }
        
        .logo i {
            font-size: 2rem;
        }
        
        .nav-links {
            display: flex;
            list-style: none;
        }
        
        .nav-links li {
            margin-left: 1.5rem;
        }
        
        .nav-links a {
            color: var(--light);
            text-decoration: none;
            transition: color 0.3s;
            font-weight: 500;
        }
        
        .nav-links a:hover {
            color: var(--primary);
        }
        
        .auth-buttons {
            display: flex;
            gap: 10px;
        }
        
        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }
        
        .btn-primary {
            background-color: var(--primary);
            color: var(--light);
        }
        
        .btn-primary:hover {
            background-color: var(--primary-dark);
            transform: translateY(-2px);
        }
        
        .btn-secondary {
            background-color: transparent;
            color: var(--light);
            border: 1px solid var(--light);
        }
        
        .btn-secondary:hover {
            background-color: rgba(255, 255, 255, 0.1);
        }
        
        .btn-outline {
            background-color: transparent;
            color: var(--primary);
            border: 1px solid var(--primary);
        }
        
        .btn-outline:hover {
            background-color: rgba(29, 185, 84, 0.1);
        }
        
        /* Main Content */
        .main-content {
            min-height: calc(100vh - 140px);
            padding: 2rem 0;
        }
        
        /* Forms */
        .form-container {
            max-width: 500px;
            margin: 0 auto;
            background-color: var(--dark-light);
            padding: 2.5rem;
            border-radius: 10px;
            box-shadow: var(--shadow);
        }
        
        .form-title {
            text-align: center;
            margin-bottom: 1.5rem;
            color: var(--primary);
            font-size: 1.8rem;
        }
        
        .form-group {
            margin-bottom: 1.5rem;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
        }
        
        .form-control {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #333;
            border-radius: 5px;
            background-color: var(--dark);
            color: var(--light);
            font-size: 1rem;
        }
        
        .form-control:focus {
            outline: none;
            border-color: var(--primary);
        }
        
        .form-footer {
            text-align: center;
            margin-top: 1.5rem;
        }
        
        .form-footer a {
            color: var(--primary);
            text-decoration: none;
            font-weight: 500;
        }
        
        /* Home Page */
        .hero {
            text-align: center;
            padding: 4rem 0;
            background: linear-gradient(135deg, var(--dark-light) 0%, var(--dark) 100%);
            border-radius: 10px;
            margin-bottom: 3rem;
        }
        
        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            background: linear-gradient(to right, var(--primary), #4cc9f0);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            color: var(--gray);
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }
        
        .feature-card {
            background-color: var(--dark-light);
            padding: 2rem;
            border-radius: 10px;
            text-align: center;
            transition: transform 0.3s;
            box-shadow: var(--shadow);
        }
        
        .feature-card:hover {
            transform: translateY(-5px);
        }
        
        .feature-card i {
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 1rem;
        }
        
        .feature-card h3 {
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }
        
        .feature-card p {
            color: var(--gray);
        }
        
        /* Release Form */
        .file-upload {
            border: 2px dashed var(--gray);
            border-radius: 5px;
            padding: 2rem;
            text-align: center;
            margin-bottom: 1.5rem;
            cursor: pointer;
            transition: border-color 0.3s;
        }
        
        .file-upload:hover {
            border-color: var(--primary);
        }
        
        .file-upload i {
            font-size: 2rem;
            color: var(--gray);
            margin-bottom: 1rem;
        }
        
        /* Dashboard */
        .dashboard {
            display: grid;
            grid-template-columns: 250px 1fr;
            gap: 2rem;
        }
        
        .sidebar {
            background-color: var(--dark-light);
            border-radius: 10px;
            padding: 1.5rem;
            box-shadow: var(--shadow);
        }
        
        .sidebar-menu {
            list-style: none;
        }
        
        .sidebar-menu li {
            margin-bottom: 0.5rem;
        }
        
        .sidebar-menu a {
            color: var(--light);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 12px 15px;
            border-radius: 5px;
            transition: background-color 0.3s;
        }
        
        .sidebar-menu a:hover, .sidebar-menu a.active {
            background-color: var(--dark);
            color: var(--primary);
        }
        
        .dashboard-content {
            background-color: var(--dark-light);
            border-radius: 10px;
            padding: 2rem;
            box-shadow: var(--shadow);
        }
        
        .dashboard-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
        }
        
        .releases-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 1.5rem;
            margin-top: 1.5rem;
        }
        
        .release-card {
            background-color: var(--card-bg);
            border-radius: 10px;
            overflow: hidden;
            transition: transform 0.3s;
            box-shadow: var(--shadow);
        }
        
        .release-card:hover {
            transform: translateY(-5px);
        }
        
        .release-cover {
            width: 100%;
            height: 200px;
            background: linear-gradient(135deg, #434343, #2c2c2c);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gray);
            font-size: 3rem;
        }
        
        .release-info {
            padding: 1rem;
        }
        
        .release-title {
            font-weight: bold;
            margin-bottom: 0.5rem;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        
        .release-artist {
            color: var(--gray);
            font-size: 0.9rem;
            margin-bottom: 0.5rem;
        }
        
        .release-stats {
            display: flex;
            justify-content: space-between;
            font-size: 0.8rem;
            color: var(--gray);
        }
        
        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            margin-bottom: 2rem;
        }
        
        .stat-card {
            background-color: var(--card-bg);
            padding: 1.5rem;
            border-radius: 10px;
            text-align: center;
            box-shadow: var(--shadow);
        }
        
        .stat-card h3 {
            font-size: 0.9rem;
            color: var(--gray);
            margin-bottom: 0.5rem;
        }
        
        .stat-card p {
            font-size: 2rem;
            font-weight: bold;
            color: var(--primary);
        }
        
        /* Footer */
        footer {
            background-color: var(--dark-light);
            padding: 3rem 0 2rem;
            margin-top: 3rem;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .footer-column h3 {
            margin-bottom: 1.5rem;
            color: var(--primary);
        }
        
        .footer-links {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 0.8rem;
        }
        
        .footer-links a {
            color: var(--gray);
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-links a:hover {
            color: var(--primary);
        }
        
        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid #333;
            color: var(--gray);
            font-size: 0.9rem;
        }
        
        /* Hidden class for toggling visibility */
        .hidden {
            display: none;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .dashboard {
                grid-template-columns: 1fr;
            }
            
            .sidebar {
                margin-bottom: 1.5rem;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .navbar {
                flex-direction: column;
                gap: 1rem;
            }
            
            .nav-links {
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <nav class="navbar">
                <div class="logo">
                    <i class="fas fa-wave-square"></i>
                    <span>SoundFlow</span>
                </div>
                <ul class="nav-links">
                    <li><a href="#" id="home-link">Главная</a></li>
                    <li><a href="#" id="releases-link" class="hidden">Релизы</a></li>
                    <li><a href="#" id="dashboard-link" class="hidden">Кабинет</a></li>
                    <li><a href="#" id="pricing-link">Тарифы</a></li>
                    <li><a href="#" id="about-link">О нас</a></li>
                </ul>
                <div class="auth-buttons">
                    <button class="btn btn-secondary" id="login-btn">
                        <i class="fas fa-sign-in-alt"></i> Вход
                    </button>
                    <button class="btn btn-primary" id="register-btn">
                        <i class="fas fa-user-plus"></i> Регистрация
                    </button>
                    <button class="btn btn-outline hidden" id="logout-btn">
                        <i class="fas fa-sign-out-alt"></i> Выйти
                    </button>
                </div>
            </nav>
        </div>
    </header>

    <!-- Main Content -->
    <main class="main-content">
        <div class="container">
            <!-- Home Page -->
            <section id="home-page">
                <div class="hero">
                    <h1>Распространяйте свою музыку по всему миру</h1>
                    <p>SoundFlow - это современная платформа для дистрибуции вашей музыки на все популярные стриминговые сервисы. Получайте максимум от вашего творчества.</p>
                    <button class="btn btn-primary" id="get-started-btn">
                        <i class="fas fa-rocket"></i> Начать сейчас
                    </button>
                </div>
                
                <div class="features">
                    <div class="feature-card">
                        <i class="fas fa-globe-americas"></i>
                        <h3>Глобальное распространение</h3>
                        <p>Ваша музыка будет доступна на Spotify, Apple Music, YouTube Music, Deezer и других платформах по всему миру</p>
                    </div>
                    <div class="feature-card">
                        <i class="fas fa-chart-line"></i>
                        <h3>Детальная аналитика</h3>
                        <p>Отслеживайте статистику прослушиваний, географию аудитории и доходы в реальном времени</p>
                    </div>
                    <div class="feature-card">
                        <i class="fas fa-money-bill-wave"></i>
                        <h3>Прозрачные выплаты</h3>
                        <p>Получайте роялти за каждое прослушивание. Выплаты без задержек и скрытых комиссий</p>
                    </div>
                </div>
            </section>

            <!-- Registration Form -->
            <section id="registration-form" class="hidden">
                <div class="form-container">
                    <h2 class="form-title">Создать аккаунт</h2>
                    <form id="register-form">
                        <div class="form-group">
                            <label for="reg-name">Имя и фамилия</label>
                            <input type="text" id="reg-name" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="reg-email">Email</label>
                            <input type="email" id="reg-email" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="reg-password">Пароль</label>
                            <input type="password" id="reg-password" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="reg-confirm-password">Подтвердите пароль</label>
                            <input type="password" id="reg-confirm-password" class="form-control" required>
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%;">
                            <i class="fas fa-user-plus"></i> Зарегистрироваться
                        </button>
                        <div class="form-footer">
                            <p>Уже есть аккаунт? <a href="#" id="to-login">Войти</a></p>
                        </div>
                    </form>
                </div>
            </section>

            <!-- Login Form -->
            <section id="login-form" class="hidden">
                <div class="form-container">
                    <h2 class="form-title">Вход в аккаунт</h2>
                    <form id="login-form-el">
                        <div class="form-group">
                            <label for="login-email">Email</label>
                            <input type="email" id="login-email" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="login-password">Пароль</label>
                            <input type="password" id="login-password" class="form-control" required>
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%;">
                            <i class="fas fa-sign-in-alt"></i> Войти
                        </button>
                        <div class="form-footer">
                            <p>Нет аккаунта? <a href="#" id="to-register">Зарегистрироваться</a></p>
                        </div>
                    </form>
                </div>
            </section>

            <!-- Add Release Form -->
            <section id="add-release-form" class="hidden">
                <div class="form-container">
                    <h2 class="form-title">Добавить релиз</h2>
                    <form id="release-form">
                        <div class="form-group">
                            <label for="release-title">Название трека</label>
                            <input type="text" id="release-title" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="release-artist">Исполнитель</label>
                            <input type="text" id="release-artist" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="release-genre">Жанр</label>
                            <select id="release-genre" class="form-control" required>
                                <option value="">Выберите жанр</option>
                                <option value="pop">Поп</option>
                                <option value="rock">Рок</option>
                                <option value="hiphop">Хип-хоп</option>
                                <option value="electronic">Электронная</option>
                                <option value="jazz">Джаз</option>
                                <option value="classical">Классическая</option>
                                <option value="other">Другое</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="release-date">Дата релиза</label>
                            <input type="date" id="release-date" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label>Обложка альбома</label>
                            <div class="file-upload" id="cover-upload">
                                <i class="fas fa-cloud-upload-alt"></i>
                                <p>Перетащите файл сюда или нажмите для загрузки</p>
                                <input type="file" id="cover-file" accept="image/*" style="display: none;">
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Аудиофайл</label>
                            <div class="file-upload" id="audio-upload">
                                <i class="fas fa-music"></i>
                                <p>Перетащите аудиофайл сюда или нажмите для загрузки</p>
                                <input type="file" id="audio-file" accept="audio/*" style="display: none;">
                            </div>
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%;">
                            <i class="fas fa-paper-plane"></i> Опубликовать релиз
                        </button>
                    </form>
                </div>
            </section>

            <!-- Dashboard -->
            <section id="dashboard" class="hidden">
                <div class="dashboard">
                    <div class="sidebar">
                        <ul class="sidebar-menu">
                            <li><a href="#" class="active" data-tab="overview">
                                <i class="fas fa-chart-pie"></i> Обзор
                            </a></li>
                            <li><a href="#" data-tab="releases">
                                <i class="fas fa-music"></i> Мои релизы
                            </a></li>
                            <li><a href="#" data-tab="analytics">
                                <i class="fas fa-chart-bar"></i> Аналитика
                            </a></li>
                            <li><a href="#" data-tab="earnings">
                                <i class="fas fa-wallet"></i> Доходы
                            </a></li>
                            <li><a href="#" data-tab="settings">
                                <i class="fas fa-cog"></i> Настройки
                            </a></li>
                        </ul>
                    </div>
                    <div class="dashboard-content">
                        <div id="overview-tab" class="tab-content">
                            <div class="dashboard-header">
                                <h2>Обзор аккаунта</h2>
                                <button class="btn btn-primary" id="add-release-dash-btn">
                                    <i class="fas fa-plus"></i> Добавить релиз
                                </button>
                            </div>
                            <div class="stats">
                                <div class="stat-card">
                                    <h3>Всего релизов</h3>
                                    <p id="total-releases">0</p>
                                </div>
                                <div class="stat-card">
                                    <h3>Всего прослушиваний</h3>
                                    <p id="total-streams">0</p>
                                </div>
                                <div class="stat-card">
                                    <h3>Общий доход</h3>
                                    <p id="total-earnings">$0.00</p>
                                </div>
                                <div class="stat-card">
                                    <h3>Платформы</h3>
                                    <p id="total-platforms">8</p>
                                </div>
                            </div>
                            <div class="recent-activity">
                                <h3>Последние релизы</h3>
                                <div class="releases-grid" id="recent-releases">
                                    <!-- Recent releases will be added here -->
                                </div>
                            </div>
                        </div>
                        
                        <div id="releases-tab" class="tab-content hidden">
                            <div class="dashboard-header">
                                <h2>Мои релизы</h2>
                                <button class="btn btn-primary" id="add-release-btn">
                                    <i class="fas fa-plus"></i> Добавить релиз
                                </button>
                            </div>
                            <div class="releases-grid" id="releases-container">
                                <!-- Releases will be added here dynamically -->
                            </div>
                        </div>
                        
                        <div id="analytics-tab" class="tab-content hidden">
                            <h2>Аналитика</h2>
                            <p>Здесь будет отображаться аналитика по вашим релизам</p>
                        </div>
                        
                        <div id="earnings-tab" class="tab-content hidden">
                            <h2>Доходы</h2>
                            <p>Здесь будет отображаться информация о ваших доходах</p>
                        </div>
                        
                        <div id="settings-tab" class="tab-content hidden">
                            <h2>Настройки аккаунта</h2>
                            <p>Здесь вы можете изменить настройки вашего аккаунта</p>
                        </div>
                    </div>
                </div>
            </section>
        </div>
    </main>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>SoundFlow</h3>
                    <p>Современная платформа для дистрибуции музыки на все популярные стриминговые сервисы.</p>
                </div>
                <div class="footer-column">
                    <h3>Платформы</h3>
                    <ul class="footer-links">
                        <li><a href="#">Spotify</a></li>
                        <li><a href="#">Apple Music</a></li>
                        <li><a href="#">YouTube Music</a></li>
                        <li><a href="#">Deezer</a></li>
                        <li><a href="#">Amazon Music</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Поддержка</h3>
                    <ul class="footer-links">
                        <li><a href="#">Помощь</a></li>
                        <li><a href="#">Контакты</a></li>
                        <li><a href="#">FAQ</a></li>
                        <li><a href="#">Сообщество</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Компания</h3>
                    <ul class="footer-links">
                        <li><a href="#">О нас</a></li>
                        <li><a href="#">Блог</a></li>
                        <li><a href="#">Карьера</a></li>
                        <li><a href="#">Партнеры</a></li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 SoundFlow. Все права защищены.</p>
            </div>
        </div>
    </footer>

    <script>
        // DOM Elements
        const homePage = document.getElementById('home-page');
        const registrationForm = document.getElementById('registration-form');
        const loginForm = document.getElementById('login-form');
        const addReleaseForm = document.getElementById('add-release-form');
        const dashboard = document.getElementById('dashboard');
        
        // Navigation Links
        const homeLink = document.getElementById('home-link');
        const releasesLink = document.getElementById('releases-link');
        const dashboardLink = document.getElementById('dashboard-link');
        
        // Buttons
        const loginBtn = document.getElementById('login-btn');
        const registerBtn = document.getElementById('register-btn');
        const logoutBtn = document.getElementById('logout-btn');
        const getStartedBtn = document.getElementById('get-started-btn');
        const toLoginLink = document.getElementById('to-login');
        const toRegisterLink = document.getElementById('to-register');
        const addReleaseBtn = document.getElementById('add-release-btn');
        const addReleaseDashBtn = document.getElementById('add-release-dash-btn');
        
        // Forms
        const registerForm = document.getElementById('register-form');
        const loginFormEl = document.getElementById('login-form-el');
        const releaseForm = document.getElementById('release-form');
        
        // Dashboard Elements
        const sidebarLinks = document.querySelectorAll('.sidebar-menu a');
        const tabContents = document.querySelectorAll('.tab-content');
        const releasesContainer = document.getElementById('releases-container');
        const recentReleasesContainer = document.getElementById('recent-releases');
        const totalReleases = document.getElementById('total-releases');
        const totalStreams = document.getElementById('total-streams');
        const totalEarnings = document.getElementById('total-earnings');
        
        // File Uploads
        const coverUpload = document.getElementById('cover-upload');
        const coverFile = document.getElementById('cover-file');
        const audioUpload = document.getElementById('audio-upload');
        const audioFile = document.getElementById('audio-file');
        
        // User Data (in a real app, this would be stored in a database)
        let currentUser = null;
        let users = JSON.parse(localStorage.getItem('users')) || [];
        let releases = JSON.parse(localStorage.getItem('releases')) || [];
        
        // Initialize the app
        function init() {
            // Check if user is logged in
            const loggedInUser = localStorage.getItem('currentUser');
            if (loggedInUser) {
                currentUser = JSON.parse(loggedInUser);
                updateUIForLoggedInUser();
            }
            
            // Set up event listeners
            setupEventListeners();
            
            // Load releases for the current user
            if (currentUser) {
                loadUserReleases();
            }
        }
        
        // Set up event listeners
        function setupEventListeners() {
            // Navigation
            homeLink.addEventListener('click', () => showPage('home'));
            releasesLink.addEventListener('click', () => showPage('add-release'));
            dashboardLink.addEventListener('click', () => showPage('dashboard'));
            
            // Auth buttons
            loginBtn.addEventListener('click', () => showPage('login'));
            registerBtn.addEventListener('click', () => showPage('register'));
            logoutBtn.addEventListener('click', logout);
            getStartedBtn.addEventListener('click', () => showPage('register'));
            
            // Form links
            toLoginLink.addEventListener('click', (e) => {
                e.preventDefault();
                showPage('login');
            });
            toRegisterLink.addEventListener('click', (e) => {
                e.preventDefault();
                showPage('register');
            });
            
            // Form submissions
            registerForm.addEventListener('submit', handleRegistration);
            loginFormEl.addEventListener('submit', handleLogin);
            releaseForm.addEventListener('submit', handleReleaseSubmission);
            
            // Dashboard
            addReleaseBtn.addEventListener('click', () => showPage('add-release'));
            addReleaseDashBtn.addEventListener('click', () => showPage('add-release'));
            
            // Sidebar navigation
            sidebarLinks.forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    const tab = e.target.getAttribute('data-tab');
                    
                    // Update active link
                    sidebarLinks.forEach(l => l.classList.remove('active'));
                    e.target.classList.add('active');
                    
                    // Show corresponding tab
                    tabContents.forEach(content => content.classList.add('hidden'));
                    document.getElementById(`${tab}-tab`).classList.remove('hidden');
                });
            });
            
            // File uploads
            coverUpload.addEventListener('click', () => coverFile.click());
            coverFile.addEventListener('change', handleCoverUpload);
            
            audioUpload.addEventListener('click', () => audioFile.click());
            audioFile.addEventListener('change', handleAudioUpload);
        }
        
        // Show specific page
        function showPage(page) {
            // Hide all pages
            homePage.classList.add('hidden');
            registrationForm.classList.add('hidden');
            loginForm.classList.add('hidden');
            addReleaseForm.classList.add('hidden');
            dashboard.classList.add('hidden');
            
            // Show requested page
            switch(page) {
                case 'home':
                    homePage.classList.remove('hidden');
                    break;
                case 'register':
                    registrationForm.classList.remove('hidden');
                    break;
                case 'login':
                    loginForm.classList.remove('hidden');
                    break;
                case 'add-release':
                    if (currentUser) {
                        addReleaseForm.classList.remove('hidden');
                    } else {
                        showPage('login');
                    }
                    break;
                case 'dashboard':
                    if (currentUser) {
                        dashboard.classList.remove('hidden');
                        loadUserReleases();
                    } else {
                        showPage('login');
                    }
                    break;
            }
        }
        
        // Handle user registration
        function handleRegistration(e) {
            e.preventDefault();
            
            const name = document.getElementById('reg-name').value;
            const email = document.getElementById('reg-email').value;
            const password = document.getElementById('reg-password').value;
            const confirmPassword = document.getElementById('reg-confirm-password').value;
            
            // Basic validation
            if (password !== confirmPassword) {
                alert('Пароли не совпадают');
                return;
            }
            
            // Check if user already exists
            if (users.find(user => user.email === email)) {
                alert('Пользователь с таким email уже существует');
                return;
            }
            
            // Create new user
            const newUser = {
                id: Date.now().toString(),
                name,
                email,
                password // In a real app, this should be hashed
            };
            
            users.push(newUser);
            localStorage.setItem('users', JSON.stringify(users));
            
            // Log the user in
            currentUser = newUser;
            localStorage.setItem('currentUser', JSON.stringify(currentUser));
            
            updateUIForLoggedInUser();
            showPage('dashboard');
            
            // Reset form
            registerForm.reset();
        }
        
        // Handle user login
        function handleLogin(e) {
            e.preventDefault();
            
            const email = document.getElementById('login-email').value;
            const password = document.getElementById('login-password').value;
            
            // Find user
            const user = users.find(u => u.email === email && u.password === password);
            
            if (user) {
                currentUser = user;
                localStorage.setItem('currentUser', JSON.stringify(currentUser));
                
                updateUIForLoggedInUser();
                showPage('dashboard');
                
                // Reset form
                loginFormEl.reset();
            } else {
                alert('Неверный email или пароль');
            }
        }
        
        // Handle logout
        function logout() {
            currentUser = null;
            localStorage.removeItem('currentUser');
            
            updateUIForLoggedOutUser();
            showPage('home');
        }
        
        // Handle release submission
        function handleReleaseSubmission(e) {
            e.preventDefault();
            
            const title = document.getElementById('release-title').value;
            const artist = document.getElementById('release-artist').value;
            const genre = document.getElementById('release-genre').value;
            const date = document.getElementById('release-date').value;
            
            // Create new release
            const newRelease = {
                id: Date.now().toString(),
                title,
                artist,
                genre,
                date,
                userId: currentUser.id,
                streams: Math.floor(Math.random() * 10000),
                earnings: (Math.random() * 100).toFixed(2),
                platforms: ['Spotify', 'Apple Music', 'YouTube Music', 'Deezer']
            };
            
            releases.push(newRelease);
            localStorage.setItem('releases', JSON.stringify(releases));
            
            // Show success message
            alert('Релиз успешно добавлен!');
            
            // Reset form
            releaseForm.reset();
            
            // Go to dashboard
            showPage('dashboard');
        }
        
        // Handle cover upload
        function handleCoverUpload(e) {
            const file = e.target.files[0];
            if (file) {
                coverUpload.innerHTML = `<p>Файл загружен: ${file.name}</p>`;
            }
        }
        
        // Handle audio upload
        function handleAudioUpload(e) {
            const file = e.target.files[0];
            if (file) {
                audioUpload.innerHTML = `<p>Файл загружен: ${file.name}</p>`;
            }
        }
        
        // Load user releases
        function loadUserReleases() {
            const userReleases = releases.filter(release => release.userId === currentUser.id);
            
            // Update stats
            totalReleases.textContent = userReleases.length;
            
            let totalStreamsCount = 0;
            let totalEarningsCount = 0;
            
            userReleases.forEach(release => {
                totalStreamsCount += release.streams;
                totalEarningsCount += parseFloat(release.earnings);
            });
            
            totalStreams.textContent = totalStreamsCount.toLocaleString();
            totalEarnings.textContent = `$${totalEarningsCount.toFixed(2)}`;
            
            // Display releases
            releasesContainer.innerHTML = '';
            recentReleasesContainer.innerHTML = '';
            
            if (userReleases.length === 0) {
                releasesContainer.innerHTML = '<p>У вас пока нет релизов</p>';
                recentReleasesContainer.innerHTML = '<p>У вас пока нет релизов</p>';
                return;
            }
            
            // Show all releases
            userReleases.forEach(release => {
                const releaseCard = createReleaseCard(release);
                releasesContainer.appendChild(releaseCard);
            });
            
            // Show recent releases (last 3)
            const recentReleases = userReleases.slice(-3);
            recentReleases.forEach(release => {
                const releaseCard = createReleaseCard(release);
                recentReleasesContainer.appendChild(releaseCard);
            });
        }
        
        // Create release card element
        function createReleaseCard(release) {
            const releaseCard = document.createElement('div');
            releaseCard.className = 'release-card';
            releaseCard.innerHTML = `
                <div class="release-cover">
                    <i class="fas fa-music"></i>
                </div>
                <div class="release-info">
                    <div class="release-title">${release.title}</div>
                    <div class="release-artist">${release.artist}</div>
                    <div class="release-stats">
                        <span>${release.streams.toLocaleString()} прослушиваний</span>
                        <span>$${release.earnings}</span>
                    </div>
                </div>
            `;
            return releaseCard;
        }
        
        // Update UI for logged in user
        function updateUIForLoggedInUser() {
            loginBtn.classList.add('hidden');
            registerBtn.classList.add('hidden');
            logoutBtn.classList.remove('hidden');
            releasesLink.classList.remove('hidden');
            dashboardLink.classList.remove('hidden');
        }
        
        // Update UI for logged out user
        function updateUIForLoggedOutUser() {
            loginBtn.classList.remove('hidden');
            registerBtn.classList.remove('hidden');
            logoutBtn.classList.add('hidden');
            releasesLink.classList.add('hidden');
            dashboardLink.classList.add('hidden');
        }
        
        // Initialize the app
        init();
    </script>
</body>
</html>
