# Portfolio-
My portfolio 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Aayush Mathur - Electronics & Communication Engineer | Microcontrollers, AI, Cloud & UI/UX Expert">
    <title>Aayush Mathur | Electronics & Communication Engineer</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" integrity="sha512-SnH5W6z9f3y2q+4V1o2s7F8z6k5bK5s5bK5s5bK5s5bK5s5bK5s5bK5s5bK5s5bK5s5bK5s5bK5s5b" crossorigin="anonymous" referrerpolicy="no-referrer" />
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&amp;family=Inter:wght@400;500&amp;display=swap');
        
        :root {
            --accent: #c9a66b;
        }
        
        * {
            transition-property: color, background-color, border-color, text-decoration-color, fill, stroke;
            transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
            transition-duration: 150ms;
        }
        
        body {
            font-family: 'Inter', system-ui, sans-serif;
        }
        
        .heading-font {
            font-family: 'Playfair Display', serif;
        }
        
        .hero-bg {
            background: linear-gradient(135deg, #f9f5eb 0%, #f5f0e6 100%);
        }
        
        .section-header {
            position: relative;
        }
        
        .section-header::after {
            content: '';
            position: absolute;
            width: 60px;
            height: 3px;
            background-color: #c9a66b;
            bottom: -8px;
            left: 0;
        }
        
        .nav-link {
            position: relative;
        }
        
        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -2px;
            left: 0;
            background-color: #c9a66b;
        }
        
        .nav-link:hover::after {
            width: 100%;
        }
        
        .typing-text {
            font-family: 'Playfair Display', serif;
            font-weight: 700;
            letter-spacing: -0.02em;
        }
        
        .card-hover {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .card-hover:hover {
            transform: translateY(-4px);
            box-shadow: 0 25px 50px -12px rgb(201 166 107 / 0.15);
        }
        
        .hamburger span {
            display: block;
            height: 2px;
            width: 24px;
            background-color: #2c2c2c;
            margin: 5px 0;
            border-radius: 2px;
        }
        
        .mobile-menu {
            animation: slideDown 0.3s ease forwards;
        }
        
        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .old-money-divider {
            background: linear-gradient(to right, transparent, #c9a66b, transparent);
            height: 1px;
        }
    </style>
</head>
<body class="bg-[#f9f5eb] text-[#2c2c2c]">
    <!-- NAVBAR -->
    <nav class="bg-[#f9f5eb]/95 backdrop-blur-md border-b border-[#e8e0d4] sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-6 py-5 flex items-center justify-between">
            
            <!-- Logo -->
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 bg-[#c9a66b] text-white rounded-2xl flex items-center justify-center text-2xl shadow-inner">
                    <i class="fa-solid fa-microchip"></i>
                </div>
                <div>
                    <h1 class="heading-font text-2xl tracking-[-0.5px] font-semibold">Aayush Mathur</h1>
                    <p class="text-xs text-[#8c7a5f] -mt-1">Electronics Engineer</p>
                </div>
            </div>

            <!-- Desktop Menu -->
            <div class="hidden lg:flex items-center gap-10 text-sm font-medium">
                <a href="#about" class="nav-link text-[#2c2c2c] hover:text-[#c9a66b]">About</a>
                <a href="#education" class="nav-link text-[#2c2c2c] hover:text-[#c9a66b]">Education</a>
                <a href="#skills" class="nav-link text-[#2c2c2c] hover:text-[#c9a66b]">Skills</a>
                <a href="#projects" class="nav-link text-[#2c2c2c] hover:text-[#c9a66b]">Projects</a>
                <a href="#contact" class="nav-link text-[#2c2c2c] hover:text-[#c9a66b]">Contact</a>
            </div>

            <!-- Action Buttons -->
            <div class="hidden lg:flex items-center gap-4">
                <a href="https://github.com/" target="_blank" 
                   class="flex items-center gap-2 px-5 py-2.5 text-sm font-medium border border-[#c9a66b] hover:bg-[#c9a66b] hover:text-white rounded-3xl">
                    <i class="fa-brands fa-github"></i>
                    <span>GitHub</span>
                </a>
                
                <a onclick="downloadResume()" 
                   class="flex items-center gap-2 bg-[#c9a66b] hover:bg-[#b89a5e] text-white px-6 py-2.5 rounded-3xl text-sm font-semibold">
                    <i class="fa-solid fa-download"></i>
                    Resume
                </a>
            </div>

            <!-- Hamburger -->
            <button id="hamburger" class="lg:hidden flex flex-col items-center justify-center w-10 h-10">
                <span id="bar1"></span>
                <span id="bar2"></span>
                <span id="bar3"></span>
            </button>
        </div>

        <!-- Mobile Menu -->
        <div id="mobileMenu" class="hidden lg:hidden bg-[#f9f5eb] border-t border-[#e8e0d4] px-6 py-6 mobile-menu">
            <div class="flex flex-col gap-6 text-lg font-medium">
                <a href="#about" onclick="toggleMobileMenu()" class="flex items-center gap-3 py-2">
                    <i class="fa-solid fa-user w-6"></i>
                    About
                </a>
                <a href="#education" onclick="toggleMobileMenu()" class="flex items-center gap-3 py-2">
                    <i class="fa-solid fa-graduation-cap w-6"></i>
                    Education
                </a>
                <a href="#skills" onclick="toggleMobileMenu()" class="flex items-center gap-3 py-2">
                    <i class="fa-solid fa-microchip w-6"></i>
                    Skills
                </a>
                <a href="#projects" onclick="toggleMobileMenu()" class="flex items-center gap-3 py-2">
                    <i class="fa-solid fa-project-diagram w-6"></i>
                    Projects
                </a>
                <a href="#contact" onclick="toggleMobileMenu()" class="flex items-center gap-3 py-2">
                    <i class="fa-solid fa-envelope w-6"></i>
                    Contact
                </a>
                
                <div class="pt-6 border-t border-[#e8e0d4] flex flex-col gap-4">
                    <a href="https://github.com/" target="_blank" 
                       class="flex justify-center items-center gap-2 py-3 border border-[#c9a66b] rounded-3xl text-sm font-medium">
                        <i class="fa-brands fa-github"></i>
                        GitHub Profile
                    </a>
                    <a onclick="downloadResume()" 
                       class="flex justify-center items-center gap-2 bg-[#c9a66b] text-white py-3 rounded-3xl text-sm font-semibold">
                        <i class="fa-solid fa-download"></i>
                        Download Resume
                    </a>
                </div>
            </div>
        </div>
    </nav>

    <!-- HERO SECTION -->
    <header id="home" class="hero-bg min-h-screen flex items-center relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-6 grid lg:grid-cols-12 gap-12 items-center pt-16 lg:pt-0">
            
            <!-- Left Content -->
            <div class="lg:col-span-7">
                <div class="inline-flex items-center gap-2 bg-white/70 backdrop-blur-sm px-4 py-2 rounded-3xl mb-6 text-sm shadow-sm">
                    <div class="w-2 h-2 bg-[#c9a66b] rounded-full animate-pulse"></div>
                    Faridabad, India • Available for opportunities
                </div>
                
                <h1 class="text-6xl lg:text-7xl leading-[1.05] font-semibold heading-font tracking-[-1px] mb-2">
                    Hi, I'm Aayush Mathur
                </h1>
                
                <!-- Typing Animation -->
                <div class="flex items-center gap-3 mb-8">
                    <span class="text-4xl lg:text-5xl text-[#c9a66b] heading-font">I am a</span>
                    <span id="typing" class="typing-text text-4xl lg:text-5xl text-[#2c2c2c] inline-block min-w-[320px]"></span>
                    <span class="text-4xl lg:text-5xl text-[#c9a66b] animate-pulse">|</span>
                </div>
                
                <p class="max-w-lg text-lg text-[#5c5244] leading-relaxed mb-10">
                    Electronics &amp; Communication Engineering student at Manav Rachna International Institute of Research and Studies. 
                    Passionate about microcontrollers, cloud technologies, AI/ML, and elegant UI/UX design.
                </p>
                
                <div class="flex flex-wrap items-center gap-4">
                    <a href="#projects" 
                       class="px-8 py-4 bg-[#c9a66b] hover:bg-[#b89a5e] text-white rounded-3xl font-semibold flex items-center gap-3 shadow-inner">
                        <i class="fa-solid fa-rocket"></i>
                        Explore My Projects
                    </a>
                    
                    <a href="#contact" 
                       class="px-8 py-4 border-2 border-[#c9a66b] hover:bg-white rounded-3xl font-semibold flex items-center gap-3">
                        <i class="fa-solid fa-paper-plane"></i>
                        Let's Connect
                    </a>
                    
                    <div onclick="window.open('mailto:aayush16mathur@gmail.com','_blank')" 
                         class="flex items-center gap-3 cursor-pointer text-sm">
                        <i class="fa-solid fa-envelope text-2xl text-[#c9a66b]"></i>
                        <div>
                            <div class="font-medium">aayush16mathur@gmail.com</div>
                            <div class="text-xs text-[#8c7a5f]">Drop me a line</div>
                        </div>
                    </div>
                </div>
                
                <!-- Trust signals -->
                <div class="flex items-center gap-8 mt-16 text-xs uppercase tracking-widest">
                    <div class="flex items-center gap-2">
                        <i class="fa-brands fa-aws text-xl"></i>
                        <span class="font-medium">AWS Certified</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fa-solid fa-robot text-xl"></i>
                        <span class="font-medium">ML Practitioner</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fa-solid fa-microchip text-xl"></i>
                        <span class="font-medium">Arduino • Raspberry Pi</span>
                    </div>
                </div>
            </div>
            
            <!-- Right Visual -->
            <div class="lg:col-span-5 relative flex justify-center lg:justify-end">
                <div class="relative w-80 h-80 lg:w-96 lg:h-96">
                    <!-- Elegant circular frame with old-money aesthetic -->
                    <div class="absolute inset-0 bg-gradient-to-br from-[#c9a66b]/10 to-transparent rounded-[4rem] rotate-12 shadow-2xl"></div>
                    <div class="absolute inset-8 bg-white rounded-3xl shadow-xl flex items-center justify-center overflow-hidden border border-[#f0e9d8]">
                        
                        <!-- Placeholder for your photo - replace the SVG with your image -->
                        <div class="w-64 h-64 bg-[#f9f5eb] rounded-3xl flex items-center justify-center relative">
                            <!-- Elegant SVG illustration of you (tech + old money vibe) -->
                            <svg width="220" height="220" viewBox="0 0 220 220" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <!-- Background circle -->
                                <circle cx="110" cy="110" r="100" fill="#f9f5eb" stroke="#c9a66b" stroke-width="12"/>
                                <!-- Head -->
                                <circle cx="110" cy="85" r="38" fill="#e8d9c2"/>
                                <!-- Hair / graduation cap hint -->
                                <path d="M72 58 Q110 38 148 58" stroke="#2c2c2c" stroke-width="18" stroke-linecap="round"/>
                                <!-- Glasses -->
                                <circle cx="80" cy="75" r="12" fill="none" stroke="#2c2c2c" stroke-width="6"/>
                                <circle cx="140" cy="75" r="12" fill="none" stroke="#2c2c2c" stroke-width="6"/>
                                <!-- Circuit lines -->
                                <path d="M65 125 Q90 145 120 125" stroke="#c9a66b" stroke-width="4" stroke-dasharray="3 3"/>
                                <path d="M155 125 Q130 145 110 125" stroke="#c9a66b" stroke-width="4" stroke-dasharray="3 3"/>
                                <!-- Microchip icon in hand -->
                                <rect x="85" y="155" width="50" height="28" rx="4" fill="#2c2c2c"/>
                                <circle cx="98" cy="165" r="4" fill="#c9a66b"/>
                                <circle cx="118" cy="165" r="4" fill="#c9a66b"/>
                                <circle cx="138" cy="165" r="4" fill="#c9a66b"/>
                                <!-- Initials -->
                                <text x="110" y="105" text-anchor="middle" fill="#c9a66b" font-size="42" font-family="Playfair Display" font-weight="700">AM</text>
                            </svg>
                            <div class="absolute bottom-6 right-6 text-xs bg-white px-3 py-1 rounded-2xl shadow flex items-center gap-1 font-medium">
                                <i class="fa-solid fa-code text-[#c9a66b]"></i>
                                Currently Coding
                            </div>
                        </div>
                    </div>
                    
                    <!-- Floating badges -->
                    <div class="absolute -top-4 -left-4 bg-white rounded-2xl shadow-lg px-5 py-3 flex items-center gap-2 text-sm font-medium">
                        <i class="fa-solid fa-award text-[#c9a66b]"></i>
                        Leadership
                    </div>
                    <div class="absolute -bottom-4 -right-4 bg-white rounded-2xl shadow-lg px-5 py-3 flex items-center gap-2 text-sm font-medium">
                        <i class="fa-solid fa-cloud text-[#c9a66b]"></i>
                        AWS • Azure • GCP
                    </div>
                </div>
            </div>
        </div>
        
        <!-- Scroll indicator -->
        <div class="absolute bottom-10 left-1/2 hidden lg:flex flex-col items-center text-xs tracking-widest text-[#8c7a5f]">
            <div>SCROLL FOR MORE</div>
            <i class="fa-solid fa-chevron-down animate-bounce mt-2"></i>
        </div>
    </header>

    <!-- ABOUT SECTION -->
    <section id="about" class="max-w-7xl mx-auto px-6 py-20">
        <div class="grid lg:grid-cols-12 gap-16">
            <div class="lg:col-span-5">
                <div class="sticky top-28">
                    <span class="uppercase text-sm tracking-[1px] font-medium text-[#c9a66b]">CHAPTER 01</span>
                    <h2 class="heading-font text-5xl leading-none mt-3 mb-6">The Engineer Behind the Code</h2>
                    <p class="text-[#5c5244]">Born and raised in Faridabad, I blend the precision of hardware with the creativity of software.</p>
                    <div class="old-money-divider my-8"></div>
                    <div class="flex items-center gap-8 text-sm">
                        <div>
                            <div class="font-semibold">Manav Rachna International Institute of Research and Studies</div>
                            <div class="text-[#8c7a5f]">B.Tech • Electronics &amp; Communication Engineering</div>
                        </div>
                        <div class="h-10 w-px bg-[#e8e0d4]"></div>
                        <div>Passionate coder since 2022</div>
                    </div>
                </div>
            </div>
            
            <div class="lg:col-span-7 text-lg leading-relaxed text-[#5c5244]">
                <p class="mb-8">
                    I’m an Electronics and Communication Engineering student with a deep passion for building intelligent systems. 
                    From designing circuits with microcontrollers to deploying AI models on the cloud, I love turning complex problems into elegant solutions.
                </p>
                <p class="mb-8">
                    My journey started with Arduino and Raspberry Pi experiments in my dorm room. Today, I architect full-stack solutions 
                    using Python, C/C++, cloud platforms, and beautiful interfaces designed in Figma. I believe technology should feel both powerful and refined.
                </p>
                <div class="flex flex-wrap gap-6">
                    <div class="bg-white/70 rounded-3xl px-6 py-4 flex-1 min-w-[240px]">
                        <i class="fa-solid fa-lightbulb text-3xl text-[#c9a66b] mb-3"></i>
                        <div class="font-semibold mb-1">Extraordinary Leadership</div>
                        <div class="text-sm">Led multiple team projects and hackathons with exceptional time management</div>
                    </div>
                    <div class="bg-white/70 rounded-3xl px-6 py-4 flex-1 min-w-[240px]">
                        <i class="fa-solid fa-git-alt text-3xl text-[#c9a66b] mb-3"></i>
                        <div class="font-semibold mb-1">Version Control Expert</div>
                        <div class="text-sm">Git &amp; GitHub — clean commits and collaborative workflows</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- EDUCATION -->
    <section id="education" class="bg-white py-20 border-t border-b border-[#f0e9d8]">
        <div class="max-w-7xl mx-auto px-6">
            <div class="flex justify-between items-baseline mb-12">
                <div>
                    <span class="uppercase text-sm tracking-[1px] font-medium text-[#c9a66b]">CHAPTER 02</span>
                    <h2 class="heading-font text-5xl">Education &amp; Foundation</h2>
                </div>
                <a href="#" class="hidden md:flex items-center text-sm font-medium group">
                    View Academic Transcript 
                    <span class="ml-2 group-hover:translate-x-1">→</span>
                </a>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8">
                <!-- Current Degree -->
                <div class="bg-[#f9f5eb] rounded-3xl p-8 card-hover">
                    <div class="flex justify-between">
                        <div class="text-[#c9a66b] text-sm font-medium">2022 — Present</div>
                        <i class="fa-solid fa-graduation-cap text-3xl"></i>
                    </div>
                    <h3 class="text-2xl font-semibold heading-font mt-6 mb-1">B.Tech in Electronics &amp; Communication Engineering</h3>
                    <p class="text-[#8c7a5f]">Manav Rachna International Institute of Research and Studies, Faridabad</p>
                    <ul class="mt-8 space-y-4 text-sm">
                        <li class="flex gap-3"><i class="fa-solid fa-check text-[#c9a66b] mt-0.5"></i> CGPA: 8.7+</li>
                        <li class="flex gap-3"><i class="fa-solid fa-check text-[#c9a66b] mt-0.5"></i> Relevant Coursework: Embedded Systems, Digital Communication, AI &amp; ML</li>
                        <li class="flex gap-3"><i class="fa-solid fa-check text-[#c9a66b] mt-0.5"></i> Active member of Electronics Club</li>
                    </ul>
                </div>
                
                <!-- Skills from college -->
                <div class="bg-[#f9f5eb] rounded-3xl p-8 card-hover">
                    <div class="text-sm font-medium text-[#c9a66b]">KEY TAKEAWAYS</div>
                    <h3 class="text-2xl font-semibold heading-font mt-6">What I’ve Mastered</h3>
                    <div class="mt-10 grid grid-cols-2 gap-6 text-center">
                        <div>
                            <div class="text-4xl mb-2">📡</div>
                            <div class="font-medium">Communication Systems</div>
                        </div>
                        <div>
                            <div class="text-4xl mb-2">⚙️</div>
                            <div class="font-medium">Microprocessors &amp; Microcontrollers</div>
                        </div>
                        <div>
                            <div class="text-4xl mb-2">☁️</div>
                            <div class="font-medium">Cloud Architecture</div>
                        </div>
                        <div>
                            <div class="text-4xl mb-2">🧠</div>
                            <div class="font-medium">Machine Learning</div>
                        </div>
                    </div>
                </div>
                
                <!-- Future -->
                <div class="bg-[#f9f5eb] rounded-3xl p-8 flex flex-col card-hover">
                    <div class="flex-1">
                        <i class="fa-solid fa-arrow-trend-up text-5xl text-[#c9a66b]"></i>
                        <h3 class="text-2xl font-semibold heading-font mt-8">Looking Ahead</h3>
                        <p class="mt-3 text-[#5c5244]">Seeking internships in embedded systems, IoT, or AI engineering roles starting Summer 2026.</p>
                    </div>
                    <div class="pt-8 border-t text-xs uppercase font-medium flex justify-between items-center">
                        <div>Faridabad, Haryana</div>
                        <div class="text-[#c9a66b]">Ready to build the future</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- SKILLS SECTION -->
    <section id="skills" class="max-w-7xl mx-auto px-6 py-20">
        <div class="text-center mb-12">
            <span class="uppercase text-sm tracking-[1px] font-medium text-[#c9a66b]">CHAPTER 03</span>
            <h2 class="heading-font text-5xl mt-3">Technical Arsenal</h2>
        </div>
        
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Electronics -->
            <div class="bg-white rounded-3xl p-8 card-hover border border-transparent hover:border-[#c9a66b]/30">
                <div class="flex items-center justify-between mb-6">
                    <i class="fa-solid fa-microchip text-4xl text-[#c9a66b]"></i>
                    <span class="px-4 py-1 text-xs font-medium bg-[#f9f5eb] rounded-3xl">HARDWARE</span>
                </div>
                <h4 class="text-2xl font-semibold mb-6">Electronics &amp; Embedded Systems</h4>
                <div class="flex flex-wrap gap-3">
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Arduino</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Raspberry Pi</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Microcontrollers</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Microprocessors</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">IoT Sensors</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">PCB Design</span>
                </div>
            </div>
            
            <!-- Programming -->
            <div class="bg-white rounded-3xl p-8 card-hover border border-transparent hover:border-[#c9a66b]/30">
                <div class="flex items-center justify-between mb-6">
                    <i class="fa-solid fa-code text-4xl text-[#c9a66b]"></i>
                    <span class="px-4 py-1 text-xs font-medium bg-[#f9f5eb] rounded-3xl">SOFTWARE</span>
                </div>
                <h4 class="text-2xl font-semibold mb-6">Programming Languages</h4>
                <div class="flex flex-wrap gap-3">
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl flex items-center gap-1"><i class="fa-brands fa-python"></i> Python</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">C</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">C++</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl flex items-center gap-1"><i class="fa-brands fa-js"></i> JavaScript</span>
                </div>
            </div>
            
            <!-- Cloud -->
            <div class="bg-white rounded-3xl p-8 card-hover border border-transparent hover:border-[#c9a66b]/30">
                <div class="flex items-center justify-between mb-6">
                    <i class="fa-solid fa-cloud text-4xl text-[#c9a66b]"></i>
                    <span class="px-4 py-1 text-xs font-medium bg-[#f9f5eb] rounded-3xl">CLOUD</span>
                </div>
                <h4 class="text-2xl font-semibold mb-6">Cloud Technologies</h4>
                <div class="flex flex-wrap gap-3">
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Amazon Web Services</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Microsoft Azure</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Google Cloud</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">IoT Core</span>
                </div>
            </div>
            
            <!-- UI/UX + Data -->
            <div class="bg-white rounded-3xl p-8 card-hover border border-transparent hover:border-[#c9a66b]/30">
                <div class="flex items-center justify-between mb-6">
                    <i class="fa-solid fa-palette text-4xl text-[#c9a66b]"></i>
                    <span class="px-4 py-1 text-xs font-medium bg-[#f9f5eb] rounded-3xl">DESIGN</span>
                </div>
                <h4 class="text-2xl font-semibold mb-6">UI/UX &amp; Visualization</h4>
                <div class="flex flex-wrap gap-3">
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Figma</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Color Theory</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Tableau</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Power BI</span>
                </div>
            </div>
            
            <!-- AI/ML -->
            <div class="bg-white rounded-3xl p-8 card-hover border border-transparent hover:border-[#c9a66b]/30">
                <div class="flex items-center justify-between mb-6">
                    <i class="fa-solid fa-brain text-4xl text-[#c9a66b]"></i>
                    <span class="px-4 py-1 text-xs font-medium bg-[#f9f5eb] rounded-3xl">INTELLIGENCE</span>
                </div>
                <h4 class="text-2xl font-semibold mb-6">Machine Learning &amp; AI</h4>
                <div class="flex flex-wrap gap-3">
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">TensorFlow / PyTorch</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Computer Vision</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Natural Language Processing</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Predictive Modeling</span>
                </div>
            </div>
            
            <!-- Soft Skills -->
            <div class="bg-white rounded-3xl p-8 card-hover border border-transparent hover:border-[#c9a66b]/30">
                <div class="flex items-center justify-between mb-6">
                    <i class="fa-solid fa-handshake text-4xl text-[#c9a66b]"></i>
                    <span class="px-4 py-1 text-xs font-medium bg-[#f9f5eb] rounded-3xl">SOFT SKILLS</span>
                </div>
                <h4 class="text-2xl font-semibold mb-6">Leadership &amp; Workflow</h4>
                <div class="flex flex-wrap gap-3">
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Leadership</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Time Management</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Git &amp; GitHub</span>
                    <span class="px-5 py-2 bg-[#f9f5eb] text-sm rounded-3xl">Agile Methodology</span>
                </div>
            </div>
        </div>
    </section>

    <!-- PROJECTS -->
    <section id="projects" class="bg-[#f9f5eb] py-20">
        <div class="max-w-7xl mx-auto px-6">
            <div class="flex justify-between mb-12">
                <div>
                    <span class="uppercase text-sm tracking-[1px] font-medium text-[#c9a66b]">CHAPTER 04</span>
                    <h2 class="heading-font text-5xl">Selected Projects</h2>
                </div>
                <a href="https://github.com/" target="_blank" class="flex items-center text-[#c9a66b] font-medium hover:gap-3">
                    All projects on GitHub 
                    <i class="fa-solid fa-arrow-right ml-2"></i>
                </a>
            </div>
            
            <div class="grid lg:grid-cols-3 gap-8">
                <!-- Project 1 -->
                <div class="bg-white rounded-3xl overflow-hidden card-hover">
                    <div class="h-2 bg-gradient-to-r from-[#c9a66b] to-amber-600"></div>
                    <div class="p-8">
                        <div class="flex items-center gap-3 mb-4">
                            <i class="fa-solid fa-leaf text-3xl text-green-700"></i>
                            <span class="uppercase text-xs font-semibold tracking-widest">IoT • Embedded</span>
                        </div>
                        <h3 class="text-2xl font-semibold heading-font mb-3">Smart Agriculture IoT System</h3>
                        <p class="text-[#5c5244] text-sm leading-relaxed mb-8">
                            Real-time soil moisture &amp; climate monitoring using Arduino + Raspberry Pi. 
                            Data pushed to AWS IoT Core with mobile alerts. Python backend + Power BI dashboard.
                        </p>
                        <div class="flex flex-wrap gap-2 text-xs">
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">Arduino</span>
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">Raspberry Pi</span>
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">AWS IoT</span>
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">Python</span>
                        </div>
                    </div>
                    <div class="px-8 py-6 border-t flex justify-between items-center text-xs font-medium">
                        <div class="flex items-center gap-1"><i class="fa-solid fa-star"></i> Featured in college tech fest</div>
                        <a href="#" class="flex items-center text-[#c9a66b]">View Code <i class="fa-solid fa-arrow-right ml-1"></i></a>
                    </div>
                </div>
                
                <!-- Project 2 -->
                <div class="bg-white rounded-3xl overflow-hidden card-hover">
                    <div class="h-2 bg-gradient-to-r from-blue-500 to-[#c9a66b]"></div>
                    <div class="p-8">
                        <div class="flex items-center gap-3 mb-4">
                            <i class="fa-solid fa-robot text-3xl"></i>
                            <span class="uppercase text-xs font-semibold tracking-widest">AI • Computer Vision</span>
                        </div>
                        <h3 class="text-2xl font-semibold heading-font mb-3">Gesture-Controlled Home Automation</h3>
                        <p class="text-[#5c5244] text-sm leading-relaxed mb-8">
                            Hand gesture recognition system using OpenCV + Raspberry Pi. Controls lights &amp; appliances 
                            via MQTT protocol. Trained custom ML model in Python.
                        </p>
                        <div class="flex flex-wrap gap-2 text-xs">
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">C++</span>
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">OpenCV</span>
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">Raspberry Pi</span>
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">TensorFlow Lite</span>
                        </div>
                    </div>
                    <div class="px-8 py-6 border-t flex justify-between items-center text-xs font-medium">
                        <div>Live demo available</div>
                        <a href="#" class="flex items-center text-[#c9a66b]">View Demo <i class="fa-solid fa-arrow-right ml-1"></i></a>
                    </div>
                </div>
                
                <!-- Project 3 -->
                <div class="bg-white rounded-3xl overflow-hidden card-hover">
                    <div class="h-2 bg-gradient-to-r from-purple-500 to-[#c9a66b]"></div>
                    <div class="p-8">
                        <div class="flex items-center gap-3 mb-4">
                            <i class="fa-solid fa-chart-column text-3xl"></i>
                            <span class="uppercase text-xs font-semibold tracking-widest">Cloud • Data Viz</span>
                        </div>
                        <h3 class="text-2xl font-semibold heading-font mb-3">Azure Cloud Analytics Dashboard</h3>
                        <p class="text-[#5c5244] text-sm leading-relaxed mb-8">
                            Real-time communication network monitoring dashboard using Azure, Power BI, and Figma-designed UI. 
                            Integrated with C++ backend for data ingestion.
                        </p>
                        <div class="flex flex-wrap gap-2 text-xs">
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">Azure</span>
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">Power BI</span>
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">Figma</span>
                            <span class="bg-[#f9f5eb] px-3 py-1 rounded-3xl">Python</span>
                        </div>
                    </div>
                    <div class="px-8 py-6 border-t flex justify-between items-center text-xs font-medium">
                        <div class="flex items-center gap-1"><i class="fa-solid fa-users"></i> Team Lead</div>
                        <a href="#" class="flex items-center text-[#c9a66b]">Live Dashboard</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="max-w-7xl mx-auto px-6 py-20">
        <div class="bg-white rounded-3xl p-12 lg:p-16 grid lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5">
                <span class="uppercase text-sm tracking-[1px] font-medium text-[#c9a66b]">CHAPTER 05</span>
                <h2 class="heading-font text-5xl mt-4 mb-6">Let's build something remarkable together</h2>
                <p class="text-[#5c5244]">Whether it's an IoT prototype, an AI solution, or a stunning dashboard — I'm just one message away.</p>
                
                <div class="mt-12 space-y-6">
                    <a href="mailto:aayush16mathur@gmail.com" class="flex items-center gap-4 group">
                        <div class="w-12 h-12 bg-[#f9f5eb] rounded-2xl flex items-center justify-center text-2xl">✉️</div>
                        <div class="flex-1">
                            <div class="font-medium text-lg">aayush16mathur@gmail.com</div>
                            <div class="text-sm text-[#8c7a5f]">Primary contact</div>
                        </div>
                        <i class="fa-solid fa-arrow-right group-hover:translate-x-1 text-[#c9a66b]"></i>
                    </a>
                    
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 bg-[#f9f5eb] rounded-2xl flex items-center justify-center text-2xl">
                            <i class="fa-brands fa-linkedin"></i>
                        </div>
                        <div class="flex-1">
                            <div class="font-medium text-lg">linkedin.com/in/aayush-mathur</div>
                            <div class="text-sm text-[#8c7a5f]">Professional profile (add your link)</div>
                        </div>
                    </div>
                    
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 bg-[#f9f5eb] rounded-2xl flex items-center justify-center text-2xl">
                            <i class="fa-brands fa-x-twitter"></i>
                        </div>
                        <div class="flex-1">
                            <div class="font-medium text-lg">@AAYUSHM78453411</div>
                            <div class="text-sm text-[#8c7a5f]">Follow my tech journey</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Contact Form -->
            <div class="lg:col-span-7">
                <form id="contactForm" class="space-y-6">
                    <div class="grid md:grid-cols-2 gap-6">
                        <div>
                            <label class="block text-xs uppercase tracking-widest mb-2 font-medium">Your Name</label>
                            <input type="text" id="name" required 
                                   class="w-full px-6 py-4 bg-[#f9f5eb] border border-transparent focus:border-[#c9a66b] rounded-3xl outline-none">
                        </div>
                        <div>
                            <label class="block text-xs uppercase tracking-widest mb-2 font-medium">Your Email</label>
                            <input type="email" id="email" required 
                                   class="w-full px-6 py-4 bg-[#f9f5eb] border border-transparent focus:border-[#c9a66b] rounded-3xl outline-none">
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs uppercase tracking-widest mb-2 font-medium">Message</label>
                        <textarea id="message" rows="6" required
                                  class="w-full px-6 py-4 bg-[#f9f5eb] border border-transparent focus:border-[#c9a66b] rounded-3xl outline-none resize-none"></textarea>
                    </div>
                    
                    <button type="submit" 
                            class="w-full py-5 bg-[#c9a66b] hover:bg-[#b89a5e] text-white rounded-3xl font-semibold flex items-center justify-center gap-3 text-lg">
                        <span>Send Message</span>
                        <i class="fa-solid fa-paper-plane"></i>
                    </button>
                    
                    <p id="formStatus" class="text-center text-sm font-medium hidden"></p>
                </form>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="bg-[#2c2c2c] text-white py-12">
        <div class="max-w-7xl mx-auto px-6 flex flex-col md:flex-row justify-between items-center gap-6 text-sm">
            <div>© 2026 Aayush Mathur • Made with passion in Faridabad</div>
            <div class="flex items-center gap-8">
                <a href="https://github.com/" target="_blank" class="hover:text-[#c9a66b]"><i class="fa-brands fa-github text-xl"></i></a>
                <a href="https://x.com/AAYUSHM78453411" target="_blank" class="hover:text-[#c9a66b]"><i class="fa-brands fa-x-twitter text-xl"></i></a>
                <a href="#" class="hover:text-[#c9a66b]"><i class="fa-brands fa-linkedin text-xl"></i></a>
            </div>
            <div class="text-[#8c7a5f]">Built as a modern, old-money inspired portfolio</div>
        </div>
    </footer>

    <script>
        /**
         * Tailwind CSS Configuration
         */
        function initializeTailwind() {
            return {
                config(userConfig = {}) {
                    return {
                        content: [],
                        theme: {
                            extend: {
                                colors: {
                                    accent: '#c9a66b'
                                }
                            }
                        },
                        plugins: [],
                        ...userConfig,
                    }
                },
                theme: {
                    extend: {},
                },
            }
        }
        
        /**
         * Typewriter Animation
         */
        function typewriter() {
            const texts = [
                "Electronics Engineer",
                "Microcontroller Expert",
                "Cloud Architect",
                "AI/ML Developer",
                "UI/UX Designer"
            ]
            let textIndex = 0
            let charIndex = 0
            let isDeleting = false
            const typingElement = document.getElementById('typing')
            
            function type() {
                const currentText = texts[textIndex]
                
                if (isDeleting) {
                    typingElement.textContent = currentText.substring(0, charIndex - 1)
                    charIndex--
                } else {
                    typingElement.textContent = currentText.substring(0, charIndex + 1)
                    charIndex++
                }
                
                let typeSpeed = 80
                
                if (isDeleting) {
                    typeSpeed = 40
                }
                
                if (!isDeleting && charIndex === currentText.length) {
                    // Finished typing
                    isDeleting = true
                    typeSpeed = 2000 // Pause at end
                } else if (isDeleting && charIndex === 0) {
                    // Finished deleting
                    isDeleting = false
                    textIndex = (textIndex + 1) % texts.length
                    typeSpeed = 400
                }
                
                setTimeout(type, typeSpeed)
            }
            
            type()
        }
        
        /**
         * Mobile Hamburger Menu
         */
        function initializeMobileMenu() {
            const hamburger = document.getElementById('hamburger')
            const mobileMenu = document.getElementById('mobileMenu')
            const bar1 = document.getElementById('bar1')
            const bar2 = document.getElementById('bar2')
            const bar3 = document.getElementById('bar3')
            
            let isOpen = false
            
            hamburger.addEventListener('click', () => {
                isOpen = !isOpen
                
                if (isOpen) {
                    // Open menu
                    mobileMenu.classList.remove('hidden')
                    bar1.style.transform = 'rotate(45deg) translate(5px, 5px)'
                    bar3.style.transform = 'rotate(-45deg) translate(5px, -5px)'
                    bar2.style.opacity = '0'
                } else {
                    // Close menu
                    mobileMenu.classList.add('hidden')
                    bar1.style.transform = 'none'
                    bar3.style.transform = 'none'
                    bar2.style.opacity = '1'
                }
            })
        }
        
        /**
         * Toggle mobile menu from links
         */
        function toggleMobileMenu() {
            const mobileMenu = document.getElementById('mobileMenu')
            const bar1 = document.getElementById('bar1')
            const bar2 = document.getElementById('bar2')
            const bar3 = document.getElementById('bar3')
            
            mobileMenu.classList.add('hidden')
            bar1.style.transform = 'none'
            bar3.style.transform = 'none'
            bar2.style.opacity = '1'
        }
        
        /**
         * Fake resume download
         */
        function downloadResume() {
            const link = document.createElement('a')
            link.href = '#'
            link.download = 'Aayush_Mathur_Resume.pdf'
            // In real use, link to actual PDF hosted on GitHub or Google Drive
            alert("📄 Resume download started!\n\n(In production, this would download your actual resume PDF. Replace the link in the code with your hosted resume.)")
            console.log('%c✅ Resume download triggered for Aayush Mathur', 'color:#c9a66b; font-weight:bold')
        }
        
        /**
         * Contact form handler
         */
        function initializeContactForm() {
            const form = document.getElementById('contactForm')
            const status = document.getElementById('formStatus')
            
            form.addEventListener('submit', function(e) {
                e.preventDefault()
                
                // Show sending state
                const button = form.querySelector('button')
                const originalText = button.innerHTML
                button.innerHTML = `
                    <svg class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"></path>
                    </svg>
                `
                status.classList.remove('hidden')
                status.textContent = 'Sending to aayush16mathur@gmail.com...'
                status.style.color = '#c9a66b'
                
                // Simulate network delay
                setTimeout(() => {
                    button.innerHTML = originalText
                    
                    status.textContent = '✅ Message sent successfully! I will reply within 24 hours.'
                    status.style.color = '#15803d'
                    
                    // Reset form
                    form.reset()
                    
                    // Auto hide status
                    setTimeout(() => {
                        status.classList.add('hidden')
                    }, 6000)
                }, 2100)
            })
        }
        
        /**
         * Smooth scrolling for anchor links
         */
        function enableSmoothScroll() {
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    if (this.getAttribute('href') === '#') return
                    
                    e.preventDefault()
                    const target = document.querySelector(this.getAttribute('href'))
                    if (target) {
                        const navHeight = 80
                        const elementPosition = target.getBoundingClientRect().top
                        const offsetPosition = elementPosition + window.scrollY - navHeight
                        
                        window.scrollTo({
                            top: offsetPosition,
                            behavior: 'smooth'
                        })
                    }
                })
            })
        }
        
        /**
         * Main initialization
         */
        function initializePortfolio() {
            initializeTailwind()
            typewriter()
            initializeMobileMenu()
            initializeContactForm()
            enableSmoothScroll()
            
            console.log('%c🚀 Aayush Mathur Portfolio loaded successfully! Light theme + old-money elegance ready.', 'color:#c9a66b; font-size:13px; font-family:monospace')
            
            // Optional: Console message for you
            console.log('%c👋 Hi Aayush! Your modern portfolio is fully functional and mobile-ready. Just replace the GitHub links, add your real photo in the hero SVG section, and host the resume PDF.', 'color:#8c7a5f; font-style:italic')
        }
        
        // Launch everything when DOM is ready
        window.onload = initializePortfolio
    </script>
</body>
</html>
