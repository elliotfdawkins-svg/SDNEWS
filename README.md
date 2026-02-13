<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SD NEWS - A Informação Que Você Precisa</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700;900&display=swap');
        
        * {
            font-family: 'Montserrat', sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #0a0a0a 0%, #1a0000 50%, #2d0000 100%);
            min-height: 100vh;
        }
        
        .neon-text {
            text-shadow: 0 0 10px rgba(255, 0, 0, 0.8),
                         0 0 20px rgba(255, 0, 0, 0.6),
                         0 0 30px rgba(255, 0, 0, 0.4);
        }
        
        .glow-border {
            box-shadow: 0 0 20px rgba(255, 0, 0, 0.5),
                        inset 0 0 20px rgba(255, 0, 0, 0.1);
        }
        
        .card-hover {
            transition: all 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(255, 0, 0, 0.3);
        }
        
        .pulse-animation {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        
        .float-animation {
            animation: float 3s ease-in-out infinite;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
        
        .counter {
            font-variant-numeric: tabular-nums;
        }
        
        .bg-pattern {
            background-image: 
                radial-gradient(circle at 20% 50%, rgba(255, 0, 0, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(255, 0, 0, 0.1) 0%, transparent 50%);
        }
        
        .glass-effect {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .best-seller {
            position: relative;
            overflow: hidden;
        }
        
        .best-seller::before {
            content: 'MAIS VENDIDO';
            position: absolute;
            top: 20px;
            right: -35px;
            background: linear-gradient(45deg, #FFD700, #FFA500);
            color: #000;
            padding: 5px 40px;
            font-size: 0.75rem;
            font-weight: 900;
            transform: rotate(45deg);
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
            z-index: 10;
        }
    </style>
</head>
<body class="text-white overflow-x-hidden">

    <!-- Header/Logo Section -->
    <header class="relative py-12 px-4 text-center bg-pattern">
        <div class="absolute inset-0 bg-gradient-to-b from-red-900/20 to-transparent"></div>
        
        <div class="relative z-10 max-w-4xl mx-auto">
            <div class="mb-6 float-animation">
                <h1 class="text-6xl md:text-8xl font-black tracking-tighter mb-2">
                    <span class="text-white">SD</span><span class="text-red-600 neon-text">NEWS</span>
                </h1>
                <p class="text-xl md:text-2xl text-gray-300 font-semibold tracking-widest uppercase">
                    A Informação Que Você Precisa
                </p>
            </div>
            
            <!-- Social Proof Stats -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-12 max-w-3xl mx-auto">
                <div class="glass-effect rounded-2xl p-6 glow-border">
                    <i class="fab fa-whatsapp text-4xl text-green-500 mb-3"></i>
                    <div class="text-3xl font-black text-white counter" data-target="477">0</div>
                    <div class="text-sm text-gray-400 uppercase tracking-wide">Grupos</div>
                </div>
                
                <div class="glass-effect rounded-2xl p-6 glow-border">
                    <i class="fab fa-facebook text-4xl text-blue-500 mb-3"></i>
                    <div class="text-3xl font-black text-white"><span class="counter" data-target="113">0</span>K</div>
                    <div class="text-sm text-gray-400 uppercase tracking-wide">Seguidores</div>
                </div>
                
                <div class="glass-effect rounded-2xl p-6 glow-border">
                    <i class="fab fa-instagram text-4xl text-pink-500 mb-3"></i>
                    <div class="text-3xl font-black text-white"><span class="counter" data-target="112">0</span>K</div>
                    <div class="text-sm text-gray-400 uppercase tracking-wide">Instagram</div>
                </div>
            </div>
        </div>
    </header>

    <!-- Pricing Section -->
    <section class="py-16 px-4">
        <div class="max-w-6xl mx-auto">
            <h2 class="text-4xl md:text-5xl font-black text-center mb-4 text-red-500 neon-text">
                TABELA DE PREÇOS
            </h2>
            <div class="w-32 h-1 bg-gradient-to-r from-transparent via-red-600 to-transparent mx-auto mb-12"></div>
            
            <!-- Individual Services -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-12">
                <!-- Live -->
                <div class="glass-effect rounded-3xl p-8 card-hover border border-red-500/30 relative overflow-hidden group">
                    <div class="absolute top-0 right-0 w-32 h-32 bg-red-600/20 rounded-full blur-3xl group-hover:bg-red-600/30 transition-all"></div>
                    <div class="relative z-10">
                        <h3 class="text-2xl font-black text-red-500 mb-4 uppercase tracking-wider">Live</h3>
                        <div class="text-5xl font-black text-white mb-6">
                            R$<span class="text-red-500">200</span>,00<span class="text-lg text-gray-400 font-normal">/cada</span>
                        </div>
                        <ul class="space-y-3 text-gray-300">
                            <li class="flex items-center gap-3">
                                <i class="fas fa-check-circle text-green-500"></i>
                                <span>Até 10 min Gravado ou Ao Vivo</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fas fa-check-circle text-green-500"></i>
                                <span>Divulgação nos Grupos de Whatsapp</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fas fa-check-circle text-green-500"></i>
                                <span>Divulgação no Instagram</span>
                            </li>
                        </ul>
                    </div>
                </div>

                <!-- Matéria Site -->
                <div class="glass-effect rounded-3xl p-8 card-hover border border-red-500/30 relative overflow-hidden group">
                    <div class="absolute top-0 right-0 w-32 h-32 bg-red-600/20 rounded-full blur-3xl group-hover:bg-red-600/30 transition-all"></div>
                    <div class="relative z-10">
                        <h3 class="text-2xl font-black text-red-500 mb-4 uppercase tracking-wider">Matéria (Site)</h3>
                        <div class="text-5xl font-black text-white mb-6">
                            R$<span class="text-red-500">170</span>,00<span class="text-lg text-gray-400 font-normal">/cada</span>
                        </div>
                        <ul class="space-y-3 text-gray-300">
                            <li class="flex items-center gap-3">
                                <i class="fas fa-check-circle text-green-500"></i>
                                <span>Divulgação fixa no Site</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fas fa-check-circle text-green-500"></i>
                                <span>Divulgação nos Grupos de Whatsapp</span>
                            </li>
                            <li class="flex items-center gap-3">
                                <i class="fas fa-check-circle text-green-500"></i>
                                <span>Divulgação no Instagram</span>
                            </li>
                        </ul>
                    </div>
                </div>

                <!-- Publicação -->
                <div class="glass-effect rounded-3xl p-8 card-hover border border-red-500/30 relative overflow-hidden group">
                    <div class="absolute top-0 right-0 w-32 h-32 bg-red-600/20 rounded-full blur-3xl group-hover:bg-red-600/30 transition-all"></div>
                    <div class="relative z-10">
                        <h3 class="text-2xl font-black text-red-500 mb-4 uppercase tracking-wider">Publicação</h3>
                        <div class="text-5xl font-black text-white mb-6">
                            R$<span class="text-red-500">100</span>,00<span class="text-lg text-gray-400 font-normal">/cada</span>
                        </div>
                        <ul class="space-y-3 text-gray-300">
                            <li class="flex items-center gap-3">
                                <i class="fas fa-check-circle text-green-500"></i>
                                <span>Divulgação fixa no Facebook ou Instagram</span>
                            </li>
                        </ul>
                    </div>
                </div>

                <!-- Achados/Vagas -->
                <div class="glass-effect rounded-3xl p-8 card-hover border border-red-500/30 relative overflow-hidden group">
                    <div class="absolute top-0 right-0 w-32 h-32 bg-red-600/20 rounded-full blur-3xl group-hover:bg-red-600/30 transition-all"></div>
                    <div class="relative z-10">
                        <h3 class="text-2xl font-black text-red-500 mb-4 uppercase tracking-wider">Achados/Vagas</h3>
                        <div class="text-5xl font-black text-white mb-6">
                            R$<span class="text-red-500">50</span>,00<span class="text-lg text-gray-400 font-normal">/cada</span>
                        </div>
                        <ul class="space-y-3 text-gray-300">
                            <li class="flex items-center gap-3">
                                <i class="fas fa-check-circle text-green-500"></i>
                                <span>Divulgação nos Grupos de Whatsapp</span>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>

            <!-- Monthly Subscriptions -->
            <h3 class="text-3xl font-black text-center mb-8 text-white">
                ASSINATURA <span class="text-red-500">MENSAL</span>
            </h3>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Básico -->
                <div class="glass-effect rounded-3xl p-6 card-hover border border-gray-600/30">
                    <h4 class="text-xl font-bold text-gray-300 mb-4 uppercase text-center">Básico</h4>
                    <div class="text-4xl font-black text-white text-center mb-6">
                        R$<span class="text-red-500">400</span>,00<span class="text-sm text-gray-400 font-normal">/mês</span>
                    </div>
                    <ul class="space-y-3 text-gray-400 text-sm">
                        <li class="flex items-center gap-2">
                            <i class="fas fa-check text-green-500"></i>
                            <span>Divulgação nos Grupos de Whatsapp</span>
                        </li>
                    </ul>
                </div>

                <!-- Intermediário -->
                <div class="glass-effect rounded-3xl p-6 card-hover border-2 border-yellow-500/50 best-seller transform scale-105">
                    <h4 class="text-xl font-bold text-yellow-400 mb-4 uppercase text-center">Intermediário</h4>
                    <div class="text-4xl font-black text-white text-center mb-6">
                        R$<span class="text-yellow-400">600</span>,00<span class="text-sm text-gray-400 font-normal">/mês</span>
                    </div>
                    <ul class="space-y-3 text-gray-300 text-sm">
                        <li class="flex items-center gap-2">
                            <i class="fas fa-check text-green-500"></i>
                            <span>Divulgação nos Grupos de Whatsapp</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fas fa-check text-green-500"></i>
                            <span>Logo Fixa na Lateral do Site</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fas fa-check text-green-500"></i>
                            <span>Divulgação no Facebook</span>
                        </li>
                    </ul>
                </div>

                <!-- Avançado -->
                <div class="glass-effect rounded-3xl p-6 card-hover border border-red-500/50 relative overflow-hidden">
                    <div class="absolute inset-0 bg-gradient-to-br from-red-600/10 to-transparent"></div>
                    <h4 class="text-xl font-bold text-red-400 mb-4 uppercase text-center relative z-10">Avançado</h4>
                    <div class="text-4xl font-black text-white text-center mb-6 relative z-10">
                        R$<span class="text-red-500">800</span>,00<span class="text-sm text-gray-400 font-normal">/mês</span>
                    </div>
                    <ul class="space-y-3 text-gray-300 text-sm relative z-10">
                        <li class="flex items-center gap-2">
                            <i class="fas fa-check text-green-500"></i>
                            <span>Tudo do Intermediário +</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fas fa-check text-green-500"></i>
                            <span>Destaque Premium</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fas fa-check text-green-500"></i>
                            <span>Prioridade nas Divulgações</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="py-16 px-4 text-center bg-gradient-to-t from-red-900/30 to-transparent">
        <div class="max-w-2xl mx-auto">
            <h2 class="text-3xl md:text-4xl font-black mb-6">
                Pronto para impulsionar seu negócio?
            </h2>
            <p class="text-gray-400 mb-8 text-lg">
                Alcance milhares de pessoas através dos nossos 477 grupos e redes sociais
            </p>
            
            <a href="https://wa.me/55SEUNUMERO" target="_blank" 
               class="inline-flex items-center gap-3 bg-green-600 hover:bg-green-500 text-white font-bold py-4 px-8 rounded-full text-lg transition-all transform hover:scale-105 pulse-animation shadow-lg shadow-green-600/30">
                <i class="fab fa-whatsapp text-2xl"></i>
                Falar no WhatsApp
            </a>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-8 px-4 border-t border-red-900/30">
        <div class="max-w-4xl mx-auto flex flex-col md:flex-row justify-between items-center gap-4">
            <div class="text-2xl font-black">
                <span class="text-white">SD</span><span class="text-red-600">NEWS</span>
            </div>
            
            <div class="flex gap-6 text-2xl">
                <a href="#" class="text-green-500 hover:text-green-400 transition-colors transform hover:scale-110">
                    <i class="fab fa-whatsapp"></i>
                </a>
                <a href="#" class="text-blue-500 hover:text-blue-400 transition-colors transform hover:scale-110">
                    <i class="fab fa-facebook"></i>
                </a>
                <a href="#" class="text-pink-500 hover:text-pink-400 transition-colors transform hover:scale-110">
                    <i class="fab fa-instagram"></i>
                </a>
            </div>
            
            <div class="text-gray-500 text-sm">
                © 2025 SD NEWS - Todos os direitos reservados
            </div>
        </div>
    </footer>

    <script>
        // Counter Animation
        const counters = document.querySelectorAll('.counter');
        const speed = 200;

        const animateCounters = () => {
            counters.forEach(counter => {
                const target = +counter.getAttribute('data-target');
                const count = +counter.innerText;
                const inc = target / speed;

                if (count < target) {
                    counter.innerText = Math.ceil(count + inc);
                    setTimeout(animateCounters, 20);
                } else {
                    counter.innerText = target;
                }
            });
        };

        // Intersection Observer for counters
        const observerOptions = {
            threshold: 0.5
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    animateCounters();
                    observer.unobserve(entry.target);
                }
            });
        }, observerOptions);

        document.querySelector('.grid').querySelectorAll('.glass-effect').forEach(el => {
            observer.observe(el);
        });

        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });

        // Parallax effect on scroll
        window.addEventListener('scroll', () => {
            const scrolled = window.pageYOffset;
            const parallax = document.querySelector('header');
            parallax.style.transform = `translateY(${scrolled * 0.5}px)`;
        });
    </script>
</body>
</html>
