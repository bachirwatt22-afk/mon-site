

Aperçu
Code
index.html

<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CinéLibre - Films Gratuits en Français</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://d3js.org/d3.v7.min.js"></script>
    <style>
        :root {
            --primary: #6a11cb;
            --secondary: #2575fc;
            --accent: #ff3366;
            --dark: #121212;
            --light: #f8f9fa;
            --gray: #2d2d2d;
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', system-ui, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
            color: var(--light);
            min-height: 100vh;
            overflow-x: hidden;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: rgba(18, 18, 18, 0.95);
            backdrop-filter: blur(10px);
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }

        .logo {
            font-size: 28px;
            font-weight: 800;
            background: linear-gradient(45deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo i {
            font-size: 32px;
        }

        .nav-links {
            display: flex;
            gap: 30px;
        }

        .nav-links a {
            color: var(--light);
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
            padding: 8px 16px;
            border-radius: 20px;
        }

        .nav-links a:hover {
            background: rgba(106, 17, 203, 0.2);
            color: #fff;
        }

        .search-container {
            display: flex;
            align-items: center;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 25px;
            padding: 8px 20px;
            width: 300px;
            transition: var(--transition);
        }

        .search-container:focus-within {
            background: rgba(255, 255, 255, 0.15);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(106, 17, 203, 0.3);
        }

        .search-container input {
            background: transparent;
            border: none;
            color: var(--light);
            width: 100%;
            padding: 8px;
            font-size: 16px;
            outline: none;
        }

        .search-container button {
            background: transparent;
            border: none;
            color: var(--light);
            cursor: pointer;
            font-size: 18px;
        }

        .mobile-menu {
            display: none;
            font-size: 24px;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            padding: 80px 0 50px;
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            background: linear-gradient(45deg, #ff3366, #6a11cb, #2575fc);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            animation: gradient 5s ease infinite;
            background-size: 200% 200%;
        }

        @keyframes gradient {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .hero p {
            font-size: 1.2rem;
            color: #ccc;
            margin-bottom: 40px;
            line-height: 1.6;
        }

        .cta-buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            margin-top: 30px;
        }

        .btn {
            padding: 15px 30px;
            border-radius: 30px;
            font-weight: 600;
            font-size: 16px;
            cursor: pointer;
            transition: var(--transition);
            border: none;
            display: inline-flex;
            align-items: center;
            gap: 10px;
        }

        .btn-primary {
            background: linear-gradient(45deg, var(--primary), var(--secondary));
            color: white;
            box-shadow: 0 5px 15px rgba(106, 17, 203, 0.4);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(106, 17, 203, 0.6);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            color: white;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: translateY(-3px);
        }

        /* Categories */
        .section-title {
            font-size: 2.5rem;
            margin-bottom: 40px;
            text-align: center;
            position: relative;
            display: inline-block;
            left: 50%;
            transform: translateX(-50%);
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            border-radius: 2px;
        }

        .categories {
            padding: 80px 0;
        }

        .categories-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }

        .category-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 30px 20px;
            text-align: center;
            transition: var(--transition);
            cursor: pointer;
            border: 1px solid rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(5px);
        }

        .category-card:hover {
            background: rgba(255, 255, 255, 0.1);
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
            border-color: var(--primary);
        }

        .category-icon {
            font-size: 40px;
            margin-bottom: 20px;
            color: var(--primary);
        }

        .category-card h3 {
            font-size: 1.5rem;
            margin-bottom: 10px;
        }

        /* Featured Movies */
        .featured {
            padding: 80px 0;
        }

        .movies-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .movie-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            overflow: hidden;
            transition: var(--transition);
            cursor: pointer;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .movie-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.4);
            border-color: var(--primary);
        }

        .movie-poster {
            height: 350px;
            width: 100%;
            object-fit: cover;
        }

        .movie-info {
            padding: 20px;
        }

        .movie-title {
            font-size: 1.3rem;
            margin-bottom: 10px;
            color: white;
        }

        .movie-meta {
            display: flex;
            justify-content: space-between;
            color: #aaa;
            font-size: 0.9rem;
            margin-bottom: 15px;
        }

        .movie-description {
            color: #ccc;
            font-size: 0.95rem;
            line-height: 1.5;
            margin-bottom: 15px;
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .watch-btn {
            width: 100%;
            padding: 12px;
            background: linear-gradient(45deg, var(--primary), var(--secondary));
            color: white;
            border: none;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
        }

        .watch-btn:hover {
            background: linear-gradient(45deg, var(--secondary), var(--primary));
        }

        /* Stats Section */
        .stats {
            padding: 80px 0;
            background: rgba(0, 0, 0, 0.3);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .stat-card {
            text-align: center;
            padding: 30px 20px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .stat-number {
            font-size: 3rem;
            font-weight: 800;
            background: linear-gradient(45deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 10px;
        }

        .stat-label {
            color: #ccc;
            font-size: 1.1rem;
        }

        /* Trending Chart */
        .trending {
            padding: 80px 0;
        }

        .chart-container {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 30px;
            margin-top: 40px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        /* Footer */
        footer {
            background: rgba(0, 0, 0, 0.8);
            padding: 60px 0 30px;
            margin-top: 80px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-column h3 {
            font-size: 1.3rem;
            margin-bottom: 20px;
            color: white;
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column ul li {
            margin-bottom: 10px;
        }

        .footer-column ul li a {
            color: #ccc;
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-column ul li a:hover {
            color: var(--primary);
            padding-left: 5px;
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #aaa;
            font-size: 0.9rem;
        }

        /* Responsive */
        @media (max-width: 1024px) {
            .hero h1 {
                font-size: 2.8rem;
            }
        }

        @media (max-width: 768px) {
            .nav-links, .search-container {
                display: none;
            }
            
            .mobile-menu {
                display: block;
            }
            
            .hero h1 {
                font-size: 2.2rem;
            }
            
            .cta-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .btn {
                width: 100%;
                max-width: 300px;
                justify-content: center;
            }
            
            .section-title {
                font-size: 2rem;
            }
        }

        @media (max-width: 480px) {
            .hero h1 {
                font-size: 1.8rem;
            }
            
            .categories-grid, .movies-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Animation for cards */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .fade-in {
            animation: fadeIn 0.6s ease forwards;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="nav-container">
                <div class="logo">
                    <i class="fas fa-film"></i>
                    CinéLibre
                </div>
                
                <div class="nav-links">
                    <a href="#accueil">Accueil</a>
                    <a href="#films">Films</a>
                    <a href="#categories">Catégories</a>
                    <a href="#nouveautes">Nouveautés</a>
                    <a href="#trending">Tendances</a>
                </div>
                
                <div class="search-container">
                    <input type="text" placeholder="Rechercher un film...">
                    <button><i class="fas fa-search"></i></button>
                </div>
                
                <div class="mobile-menu">
                    <i class="fas fa-bars"></i>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="accueil">
        <div class="container">
            <div class="hero-content">
                <h1>Des Films de Tous Genres, Gratuits en Français</h1>
                <p>Découvrez une vaste bibliothèque de films classiques, blockbusters et indépendants. 
                Streaming illimité, sans publicités et 100% gratuit. Du cinéma français aux productions internationales doublées.</p>
                
                <div class="cta-buttons">
                    <button class="btn btn-primary" id="exploreBtn">
                        <i class="fas fa-play"></i> Commencer à regarder
                    </button>
                    <button class="btn btn-secondary" id="categoriesBtn">
                        <i class="fas fa-list"></i> Explorer les catégories
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Categories Section -->
    <section class="categories" id="categories">
        <div class="container">
            <h2 class="section-title">Catégories Populaires</h2>
            <div class="categories-grid">
                <div class="category-card fade-in" data-delay="0">
                    <div class="category-icon">
                        <i class="fas fa-mask"></i>
                    </div>
                    <h3>Action</h3>
                    <p>420 films</p>
                </div>
                
                <div class="category-card fade-in" data-delay="100">
                    <div class="category-icon">
                        <i class="fas fa-laugh-beam"></i>
                    </div>
                    <h3>Comédie</h3>
                    <p>380 films</p>
                </div>
                
                <div class="category-card fade-in" data-delay="200">
                    <div class="category-icon">
                        <i class="fas fa-heart"></i>
                    </div>
                    <h3>Romance</h3>
                    <p>290 films</p>
                </div>
                
                <div class="category-card fade-in" data-delay="300">
                    <div class="category-icon">
                        <i class="fas fa-ghost"></i>
                    </div>
                    <h3>Horreur</h3>
                    <p>210 films</p>
                </div>
                
                <div class="category-card fade-in" data-delay="400">
                    <div class="category-icon">
                        <i class="fas fa-rocket"></i>
                    </div>
                    <h3>Science-fiction</h3>
                    <p>180 films</p>
                </div>
                
                <div class="category-card fade-in" data-delay="500">
                    <div class="category-icon">
                        <i class="fas fa-user-secret"></i>
                    </div>
                    <h3>Thriller</h3>
                    <p>320 films</p>
                </div>
                
                <div class="category-card fade-in" data-delay="600">
                    <div class="category-icon">
                        <i class="fas fa-theater-masks"></i>
                    </div>
                    <h3>Drame</h3>
                    <p>450 films</p>
                </div>
                
                <div class="category-card fade-in" data-delay="700">
                    <div class="category-icon">
                        <i class="fas fa-child"></i>
                    </div>
                    <h3>Animation</h3>
                    <p>190 films</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Featured Movies -->
    <section class="featured" id="films">
        <div class="container">
            <h2 class="section-title">Films en Vedette</h2>
            <div class="movies-grid">
                <!-- Movie 1 -->
                <div class="movie-card fade-in">
                    <img src="https://images.unsplash.com/photo-1536440136628-849c177e76a1?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Film Action" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">L'Évasion Finale</h3>
                        <div class="movie-meta">
                            <span>Action · 2023</span>
                            <span><i class="fas fa-star"></i> 8.2</span>
                        </div>
                        <p class="movie-description">Un ancien agent secret doit sortir de sa retraite pour sauver sa famille d'une organisation criminelle internationale.</p>
                        <button class="watch-btn">
                            <i class="fas fa-play"></i> Regarder Gratuitement
                        </button>
                    </div>
                </div>
                
                <!-- Movie 2 -->
                <div class="movie-card fade-in">
                    <img src="https://images.unsplash.com/photo-1489599809516-9827b6d1cf13?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Film Comédie" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">Amis Imprévus</h3>
                        <div class="movie-meta">
                            <span>Comédie · 2022</span>
                            <span><i class="fas fa-star"></i> 7.5</span>
                        </div>
                        <p class="movie-description">Deux voisins aux personnalités opposées sont forcés de collaborer pour sauver leur immeuble de la démolition.</p>
                        <button class="watch-btn">
                            <i class="fas fa-play"></i> Regarder Gratuitement
                        </button>
                    </div>
                </div>
                
                <!-- Movie 3 -->
                <div class="movie-card fade-in">
                    <img src="https://images.unsplash.com/photo-1518709268805-4e9042af2176?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Film Romance" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">Sous les Étoiles de Paris</h3>
                        <div class="movie-meta">
                            <span>Romance · 2023</span>
                            <span><i class="fas fa-star"></i> 8.7</span>
                        </div>
                        <p class="movie-description">Deux étrangers se rencontrent par hasard à Paris et découvrent qu'ils partagent un passé mystérieux.</p>
                        <button class="watch-btn">
                            <i class="fas fa-play"></i> Regarder Gratuitement
                        </button>
                    </div>
                </div>
                
                <!-- Movie 4 -->
                <div class="movie-card fade-in">
                    <img src="https://images.unsplash.com/photo-1489599809516-9827b6d1cf13?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Film Horreur" class="movie-poster">
                    <div class="movie-info">
                        <h3 class="movie-title">La Maison du Silence</h3>
                        <div class="movie-meta">
                            <span>Horreur · 2021</span>
                            <span><i class="fas fa-star"></i> 6.9</span>
                        </div>
                        <p class="movie-description">Une famille emménage dans une vieille maison de campagne qui cache un terrible secret.</p>
                        <button class="watch-btn">
                            <i class="fas fa-play"></i> Regarder Gratuitement
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="stats">
        <div class="container">
            <h2 class="section-title">CinéLibre en Chiffres</h2>
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-number" id="movieCount">0</div>
                    <div class="stat-label">Films Disponibles</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-number" id="userCount">0</div>
                    <div class="stat-label">Utilisateurs Actifs</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-number" id="streamCount">0</div>
                    <div class="stat-label">Heures de Streaming</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-number" id="countryCount">0</div>
                    <div class="stat-label">Pays Desservis</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Trending Chart -->
    <section class="trending" id="trending">
        <div class="container">
            <h2 class="section-title">Tendances du Mois</h2>
            <div class="chart-container">
                <canvas id="trendingChart"></canvas>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>CinéLibre</h3>
                    <p>Votre destination pour des films gratuits en français. Des classiques aux dernières sorties, tout est à portée de clic.</p>
                </div>
                
                <div class="footer-column">
                    <h3>Catégories</h3>
                    <ul>
                        <li><a href="#">Action</a></li>
                        <li><a href="#">Comédie</a></li>
                        <li><a href="#">Drame</a></li>
                        <li><a href="#">Science-fiction</a></li>
                        <li><a href="#">Horreur</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Navigation</h3>
                    <ul>
                        <li><a href="#accueil">Accueil</a></li>
                        <li><a href="#films">Films</a></li>
                        <li><a href="#categories">Catégories</a></li>
                        <li><a href="#nouveautes">Nouveautés</a></li>
                        <li><a href="#trending">Tendances</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Légal</h3>
                    <ul>
                        <li><a href="#">Mentions légales</a></li>
                        <li><a href="#">Conditions d'utilisation</a></li>
                        <li><a href="#">Politique de confidentialité</a></li>
                        <li><a href="#">DMCA</a></li>
                        <li><a href="#">Contact</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 CinéLibre - Tous les films sont gratuits et disponibles légalement. Projet à but non lucratif.</p>
            </div>
        </div>
    </footer>

    <script>
        // Animation des cartes
        document.addEventListener('DOMContentLoaded', function() {
            // Animation des cartes au défilement
            const fadeElements = document.querySelectorAll('.fade-in');
            
            const fadeInOnScroll = function() {
                fadeElements.forEach(element => {
                    const elementTop = element.getBoundingClientRect().top;
                    const elementVisible = 150;
                    
                    if (elementTop < window.innerHeight - elementVisible) {
                        const delay = element.getAttribute('data-delay') || 0;
                        setTimeout(() => {
                            element.style.opacity = 1;
                            element.style.transform = 'translateY(0)';
                        }, delay);
                    }
                });
            };
            
            fadeElements.forEach(el => {
                el.style.opacity = 0;
                el.style.transform = 'translateY(20px)';
                el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            });
            
            window.addEventListener('scroll', fadeInOnScroll);
            fadeInOnScroll();
            
            // Compteurs animés
            function animateCounter(elementId, finalValue, duration = 2000) {
                let start = 0;
                const element = document.getElementById(elementId);
                const increment = finalValue / (duration / 16); // 60fps
                const timer = setInterval(() => {
                    start += increment;
                    if (start >= finalValue) {
                        element.textContent = finalValue.toLocaleString();
                        clearInterval(timer);
                    } else {
                        element.textContent = Math.floor(start).toLocaleString();
                    }
                }, 16);
            }
            
            // Déclencher les compteurs quand la section stats devient visible
            const statsSection = document.querySelector('.stats');
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        animateCounter('movieCount', 2530);
                        animateCounter('userCount', 1248000);
                        animateCounter('streamCount', 5620000);
                        animateCounter('countryCount', 78);
                        observer.unobserve(statsSection);
                    }
                });
            }, { threshold: 0.5 });
            
            observer.observe(statsSection);
            
            // Graphique des tendances
            const ctx = document.getElementById('trendingChart').getContext('2d');
            const trendingChart = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: ['Semaine 1', 'Semaine 2', 'Semaine 3', 'Semaine 4'],
                    datasets: [{
                        label: 'Vues (en milliers)',
                        data: [120, 190, 300, 450],
                        borderColor: '#6a11cb',
                        backgroundColor: 'rgba(106, 17, 203, 0.1)',
                        borderWidth: 3,
                        fill: true,
                        tension: 0.4
                    }, {
                        label: 'Nouveaux Utilisateurs',
                        data: [80, 120, 200, 280],
                        borderColor: '#2575fc',
                        backgroundColor: 'rgba(37, 117, 252, 0.1)',
                        borderWidth: 3,
                        fill: true,
                        tension: 0.4
                    }]
                },
                options: {
                    responsive: true,
                    plugins: {
                        legend: {
                            labels: {
                                color: '#fff'
                            }
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: true,
                            grid: {
                                color: 'rgba(255, 255, 255, 0.1)'
                            },
                            ticks: {
                                color: '#ccc'
                            }
                        },
                        x: {
                            grid: {
                                color: 'rgba(255, 255, 255, 0.1)'
                            },
                            ticks: {
                                color: '#ccc'
                            }
                        }
                    }
                }
            });
            
            // Recherche
            const searchInput = document.querySelector('.search-container input');
            const searchButton = document.querySelector('.search-container button');
            
            searchButton.addEventListener('click', function() {
                if (searchInput.value.trim() !== '') {
                    alert(`Recherche pour: "${searchInput.value}"\n(Fonctionnalité de recherche en développement)`);
                }
            });
            
            searchInput.addEventListener('keypress', function(e) {
                if (e.key === 'Enter' && this.value.trim() !== '') {
                    alert(`Recherche pour: "${this.value}"\n(Fonctionnalité de recherche en développement)`);
                }
            });
            
            // Boutons CTA
            document.getElementById('exploreBtn').addEventListener('click', function() {
                document.querySelector('.movies-grid').scrollIntoView({ behavior: 'smooth' });
            });
            
            document.getElementById('categoriesBtn').addEventListener('click', function() {
                document.querySelector('.categories').scrollIntoView({ behavior: 'smooth' });
            });
            
            // Boutons "Regarder"
            document.querySelectorAll('.watch-btn').forEach(button => {
                button.addEventListener('click', function() {
                    const movieTitle = this.closest('.movie-card').querySelector('.movie-title').textContent;
                    alert(`Démarrage de "${movieTitle}"\n(Le lecteur vidéo s'ouvrirait normalement ici)`);
                });
            });
            
            // Catégories cliquables
            document.querySelectorAll('.category-card').forEach(card => {
                card.addEventListener('click', function() {
                    const category = this.querySelector('h3').textContent;
                    alert(`Ouverture de la catégorie: ${category}\n(Filtrage des films par catégorie)`);
                });
            });
            
            // Menu mobile
            document.querySelector('.mobile-menu').addEventListener('click', function() {
                alert('Menu mobile - En développement');
            });
        });
    </script>
</body>
</html
