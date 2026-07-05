<template>
  <section class="hero">

    <!-- Premium Animated Background layers -->
    <div class="bg-base-gradient"></div>
    
    <!-- Animated Blobs in the background -->
    <div class="bg-animated-blobs" aria-hidden="true">
      <div class="blob blob-1"></div>
      <div class="blob blob-2"></div>
      <div class="blob blob-3"></div>
    </div>

    <!-- Particle canvas -->
    <canvas ref="canvasRef" class="bg-particles"></canvas>
    
    <!-- Subtle Grid Overlay -->
    <div class="bg-grid-overlay"></div>

    <!-- Elegant English/British Landmark & Icon Illustrations (5% - 15% opacity) -->
    <div class="bg-english-decorations" aria-hidden="true">
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 1440 900"
        preserveAspectRatio="xMidYMid slice"
        width="100%"
        height="100%"
      >
        <!-- Union Jack Abstract Geometry shapes -->
        <g opacity="0.06" stroke="#0F4C81" stroke-width="1.5" fill="none">
          <line x1="0" y1="0" x2="1440" y2="900" stroke-dasharray="10 10" />
          <line x1="1440" y1="0" x2="0" y2="900" stroke-dasharray="10 10" />
          <line x1="720" y1="0" x2="720" y2="900" stroke-dasharray="5 5" />
          <line x1="0" y1="450" x2="1440" y2="450" stroke-dasharray="5 5" />
          <!-- Abstract triangles mimicking flag corners -->
          <polygon points="100,50 250,50 100,200" />
          <polygon points="1340,50 1190,50 1340,200" />
          <polygon points="100,850 250,850 100,700" />
          <polygon points="1340,850 1190,850 1340,700" />
        </g>

        <!-- London Skyline (Right Side, Subtle) -->
        <g opacity="0.08" fill="#0F4C81">
          <!-- Big Ben / Elizabeth Tower Silhouette -->
          <path d="M1250,400 h24 v12 h-24 z M1244,412 h36 v200 h-36 z M1248,350 l16,-50 l16,50 z M1240,412 h44 v12 h-44 z M1244,350 h36 v50 h-36 z M1248,612 h28 v288 h-28 z" />
          <!-- Clock face circle outline -->
          <circle cx="1262" cy="375" r="10" fill="none" stroke="#FFD54F" stroke-width="1.5" />
          <!-- London Eye / Ferris Wheel silhouette -->
          <circle cx="1370" cy="550" r="60" fill="none" stroke="#0F4C81" stroke-width="3" />
          <circle cx="1370" cy="550" r="10" fill="#0F4C81" />
          <line x1="1370" y1="550" x2="1370" y2="610" stroke="#0F4C81" stroke-width="2" />
          <line x1="1370" y1="550" x2="1320" y2="510" stroke="#0F4C81" stroke-width="2" />
          <line x1="1370" y1="550" x2="1420" y2="510" stroke="#0F4C81" stroke-width="2" />
          <line x1="1370" y1="550" x2="1320" y2="590" stroke="#0F4C81" stroke-width="2" />
          <line x1="1370" y1="550" x2="1420" y2="590" stroke="#0F4C81" stroke-width="2" />
          <!-- Gherkin / 30 St Mary Axe style building top -->
          <path d="M1170,550 q20,-100 40,-100 q20,0 40,100 v350 h-80 z" />
          <!-- City buildings silhouette line -->
          <rect x="1100" y="680" width="60" height="220" />
          <rect x="1150" y="720" width="40" height="180" />
        </g>

        <!-- Tower Bridge Silhouette (Bottom Center/Right) -->
        <g opacity="0.07" fill="#0F4C81">
          <!-- Left tower -->
          <path d="M960,650 h30 v150 h-30 z M950,800 h50 v100 h-50 z M965,600 l10,-30 l10,30 z M960,600 h30 v50 h-30 z" />
          <!-- Right tower -->
          <path d="M840,650 h30 v150 h-30 z M830,800 h50 v100 h-50 z M845,600 l10,-30 l10,30 z M840,600 h30 v50 h-30 z" />
          <!-- Suspension bridge lines -->
          <path d="M830,820 Q900,850 970,820" fill="none" stroke="#0F4C81" stroke-width="4" />
          <path d="M855,650 Q900,750 945,750" fill="none" stroke="#0F4C81" stroke-width="2" />
          <path d="M975,650 Q1020,750 1065,750" fill="none" stroke="#0F4C81" stroke-width="2" />
          <line x1="800" y1="820" x2="1020" y2="820" stroke="#0F4C81" stroke-width="3" />
        </g>

        <!-- Small UK Map Outline (Left Side, Subtle) -->
        <g opacity="0.05" fill="none" stroke="#0F4C81" stroke-width="2" stroke-linejoin="round">
          <path d="M120,200 L130,220 L125,240 L135,260 L130,285 L145,300 L150,290 L165,310 L160,330 L175,350 L185,340 L195,360 L210,350 L205,370 L190,380 L185,400 L200,420 L215,410 L220,430 L210,450 L195,445 L180,460 L185,475 L170,480 L165,500 L145,510 L130,490 L125,505 L110,500 L95,515 L80,510 L75,490 L90,480 L95,460 L85,450 L100,430 L95,410 L105,400 L95,385 L105,370 L110,340 L100,325 L105,310 L100,290 L110,270 L105,250 L115,240 Z" />
          <path d="M80,300 L75,320 L65,310 L60,330 L70,340 L65,360 L50,355 L55,370 L70,365 L75,380 L60,390 L55,410 L75,420 L80,400 L90,410 L85,380 L95,370 L90,350 L80,340 Z" />
        </g>

        <!-- Speech Bubbles, Books, Graduation Cap, Dictionary, Globe, Notebook, Pencil, Microphone, Headphones Icons (Opacity 8% - 12%) -->
        
        <!-- Speech Bubble (Top Left) -->
        <g opacity="0.10" transform="translate(180, 80) scale(0.8)" fill="none" stroke="#0F4C81" stroke-width="2.5" stroke-linejoin="round">
          <path d="M20,20 h100 a10,10 0 0 1 10,10 v50 a10,10 0 0 1 -10,10 h-30 l-20,20 l-10,-20 h-50 a10,10 0 0 1 -10,-10 v-50 a10,10 0 0 1 10,-10 z" fill="#ffffff" />
          <line x1="45" y1="45" x2="95" y2="45" stroke="#1E88E5" stroke-width="3" stroke-linecap="round" />
          <line x1="45" y1="60" x2="115" y2="60" stroke="#1E88E5" stroke-width="3" stroke-linecap="round" />
          <!-- Letter inside speech bubble -->
          <text x="65" y="80" font-family="'Tajawal', sans-serif" font-size="12" fill="#0F4C81" font-weight="bold">Hello!</text>
        </g>

        <!-- Books Stack (Left Middle) -->
        <g opacity="0.09" transform="translate(80, 580) scale(0.9)" fill="none" stroke="#0F4C81" stroke-width="2" stroke-linejoin="round">
          <rect x="20" y="40" width="90" height="22" rx="3" fill="#ffffff" />
          <rect x="15" y="62" width="100" height="24" rx="3" fill="#ffffff" />
          <rect x="25" y="18" width="80" height="22" rx="3" fill="#ffffff" />
          <line x1="30" y1="28" x2="85" y2="28" stroke="#FFD54F" stroke-width="3" />
          <line x1="25" y1="50" x2="90" y2="50" stroke="#0F4C81" stroke-width="3" />
          <line x1="20" y1="74" x2="100" y2="74" stroke="#1E88E5" stroke-width="3" />
        </g>

        <!-- Graduation Cap (Top Right-ish) -->
        <g opacity="0.11" transform="translate(850, 100) scale(0.95)" fill="none" stroke="#0F4C81" stroke-width="2">
          <polygon points="100,30 160,50 100,70 40,50" fill="#ffffff" />
          <path d="M60,60 v25 c0,15 80,15 80,0 v-25" fill="#ffffff" />
          <!-- Tassel -->
          <path d="M100,50 L145,68 v20" stroke-linecap="round" />
          <circle cx="145" cy="90" r="4" fill="#FFD54F" stroke="none" />
        </g>

        <!-- Globe (Bottom Left) -->
        <g opacity="0.08" transform="translate(320, 780) scale(0.8)" fill="none" stroke="#0F4C81" stroke-width="2">
          <circle cx="50" cy="50" r="35" fill="#ffffff" />
          <path d="M20,50 Q50,70 80,50" />
          <path d="M20,50 Q50,30 80,50" />
          <path d="M50,15 Q30,50 50,85" />
          <path d="M50,15 Q70,50 50,85" />
          <!-- Stand -->
          <path d="M50,85 v10 M30,95 h40" stroke-width="3" />
        </g>

        <!-- Notebook & Pencil (Middle Right background) -->
        <g opacity="0.08" transform="translate(1050, 180) scale(0.85)" fill="none" stroke="#0F4C81" stroke-width="2">
          <rect x="20" y="20" width="70" height="90" rx="4" fill="#ffffff" />
          <!-- Binding rings -->
          <circle cx="16" cy="35" r="4" />
          <circle cx="16" cy="55" r="4" />
          <circle cx="16" cy="75" r="4" />
          <circle cx="16" cy="95" r="4" />
          <!-- Writing lines -->
          <line x1="35" y1="40" x2="80" y2="40" stroke-width="1" />
          <line x1="35" y1="55" x2="80" y2="55" stroke-width="1" />
          <line x1="35" y1="70" x2="80" y2="70" stroke-width="1" />
          <line x1="35" y1="85" x2="80" y2="85" stroke-width="1" />
          <!-- Pencil -->
          <g transform="rotate(35 80 80)">
            <rect x="80" y="30" width="8" height="60" fill="#ffffff" />
            <polygon points="80,30 84,20 88,30" fill="#FFD54F" />
          </g>
        </g>

        <!-- Headphones & Microphone (Left Side, floating) -->
        <g opacity="0.09" transform="translate(60, 240) scale(0.9)" fill="none" stroke="#0F4C81" stroke-width="2" stroke-linecap="round">
          <!-- Headphones -->
          <path d="M30,50 A30,30 0 0,1 90,50" stroke-width="3" />
          <rect x="24" y="45" width="10" height="20" rx="3" fill="#ffffff" />
          <rect x="86" y="45" width="10" height="20" rx="3" fill="#ffffff" />
          <!-- Microphone -->
          <rect x="53" y="55" width="14" height="28" rx="7" fill="#ffffff" />
          <path d="M48,65 v10 a12,12 0 0,0 24,0 v-10" />
          <line x1="60" y1="87" x2="60" y2="95" stroke-width="3" />
          <line x1="50" y1="95" x2="70" y2="95" stroke-width="2" />
        </g>

        <!-- Floating English Letters A, B, C with drifting motion styled inline -->
        <text x="320" y="240" font-family="'Tajawal', sans-serif" font-weight="900" font-size="44" fill="#0F4C81" opacity="0.10" style="animation: float-slow 8s ease-in-out infinite;">A</text>
        <text x="80" y="450" font-family="'Tajawal', sans-serif" font-weight="900" font-size="52" fill="#1E88E5" opacity="0.08" style="animation: float-slow 10s ease-in-out 1.5s infinite;">B</text>
        <text x="960" y="340" font-family="'Tajawal', sans-serif" font-weight="900" font-size="48" fill="#FFD54F" opacity="0.12" style="animation: float-slow 12s ease-in-out 3s infinite;">C</text>
      </svg>
    </div>

    <!-- Main Content Container -->
    <div class="hero-container">

      <!-- ===== Left Text Column ===== -->
      <div class="hero-text" :class="{ visible: textVisible }">
        
        <!-- Trust badge / Tag -->
        <div class="badge-glass">
          <span class="badge-dot"></span>
          <span>التسجيل متاح الآن للعام الدراسي الجديد</span>
        </div>

        <h1 class="hero-title-premium">
          <span class="title-top">لتفوق أبنائك في اللغة الإنجليزية</span>
          <span class="title-main">احجز الآن مع الأستاذ</span>
          <span class="t-name-premium" ref="nameRef"></span>
          <span class="title-sub">لمادة اللغة الإنجليزية — المرحلة الثانوية</span>
          <span class="title-highlight">شرح مبسط ونتائج مضمونة</span>
        </h1>

        <p class="hero-description-premium">
          مستقبل أبنائك يبدأ بتمكينهم من المهارات اللغوية والدرجات النهائية. نقدم لك تجربة تعليمية متميزة تعتمد على الفهم والتطبيق التفاعلي لطلاب الثانوية العامة.
        </p>

        <!-- Premium CTA Buttons -->
        <div class="cta-actions">
          <button class="cta-btn-primary" @click="scrollToForm">
            <span class="cta-text">احجز مكانك الآن</span>
            <span class="cta-arrow">←</span>
          </button>
          
          <button class="cta-btn-secondary" @click="scrollToForm">
            <span>تصفح تفاصيل الحصص</span>
            <span class="cta-icon">📖</span>
          </button>
        </div>

        <!-- Trust stats row -->
        <!-- TODO: update with real numbers -->
        <div class="stats-row-premium">
          <div class="stat-item">
            <span class="stat-num-val">+10</span>
            <span class="stat-lbl-val">سنوات خبرة</span>
          </div>
          <div class="stat-sep"></div>
          <div class="stat-item">
            <span class="stat-num-val">+500</span>
            <span class="stat-lbl-val">طالب وطالبة</span>
          </div>
          <div class="stat-sep"></div>
          <div class="stat-item">
            <span class="stat-num-val">95%</span>
            <span class="stat-lbl-val">نسبة النجاح</span>
          </div>
        </div>

      </div>

      <!-- ===== Right Visual Column ===== -->
      <div class="hero-image-wrapper-premium" :class="{ visible: imgVisible }">
        <div class="image-composition">
          
          <!-- Background decorative rings & glowing orb -->
          <div class="img-glow-accent"></div>
          <div class="decorative-circle circle-1"></div>
          <div class="decorative-circle circle-2"></div>

          <!-- Main Image Frame with sleek glass overlay border -->
          <div class="image-frame-premium">
            <img
              src="../assets/hero-person.png"
              alt="الأستاذ محمد العوضي العشري"
              class="hero-img-premium"
            />
            <div class="img-gradient-overlay"></div>
          </div>

          <!-- Glassmorphism Floating Cards (Premium UI elements) -->
          
          <!-- Card 1: 1000+ Students -->
          <div class="floating-card card-students">
            <div class="card-icon">👥</div>
            <div class="card-content">
              <span class="card-title">1000+ Students</span>
              <span class="card-subtitle">تأسيس وتفوق طلابي</span>
            </div>
          </div>

          <!-- Card 2: 95% Success Rate -->
          <div class="floating-card card-success">
            <div class="card-icon">⭐</div>
            <div class="card-content">
              <span class="card-title">95% Success Rate</span>
              <span class="card-subtitle">أعلى نسب نجاح بالثانوية</span>
            </div>
          </div>

          <!-- Card 3: Live Practice / Speaking -->
          <div class="floating-card card-practice">
            <div class="card-icon">🎙️</div>
            <div class="card-content">
              <span class="card-title">Speaking Practice</span>
              <span class="card-subtitle">تأهيل المحادثة والنطق</span>
            </div>
          </div>

          <!-- Card 4: Grammar & Vocab -->
          <div class="floating-card card-grammar">
            <div class="card-icon">📚</div>
            <div class="card-content">
              <span class="card-title">Grammar & Vocab</span>
              <span class="card-subtitle">تطبيقات شاملة وشرح مبسط</span>
            </div>
          </div>

        </div>
      </div>

    </div>

    <!-- Scroll Indicator -->
    <div class="scroll-indicator-premium">
      <div class="scroll-mouse">
        <div class="scroll-wheel"></div>
      </div>
    </div>

    <!-- Premium Scrolling Footer Strip -->
    <a href="https://mohamedasal-portfolio.vercel.app/" target="_blank" rel="noopener noreferrer" class="marquee-strip">
      <div class="marquee-content">
        <div class="marquee-track">
          <span class="marquee-item">© All Rights Reserved - Engineer Mohamed Ibrahim | Visit Portfolio | 01551866195</span>
          <span class="marquee-item">© All Rights Reserved - Engineer Mohamed Ibrahim | Visit Portfolio | 01551866195</span>
          <span class="marquee-item">© All Rights Reserved - Engineer Mohamed Ibrahim | Visit Portfolio | 01551866195</span>
        </div>
        <div class="marquee-track">
          <span class="marquee-item">© All Rights Reserved - Engineer Mohamed Ibrahim | Visit Portfolio | 01551866195</span>
          <span class="marquee-item">© All Rights Reserved - Engineer Mohamed Ibrahim | Visit Portfolio | 01551866195</span>
          <span class="marquee-item">© All Rights Reserved - Engineer Mohamed Ibrahim | Visit Portfolio | 01551866195</span>
        </div>
      </div>
    </a>

  </section>
</template>

<script setup>
import { onMounted, ref } from 'vue'

const nameRef = ref(null)
const canvasRef = ref(null)
const textVisible = ref(false)
const imgVisible = ref(false)

function scrollToForm() {
  document.getElementById('registration-form')?.scrollIntoView({ behavior: 'smooth' })
}

// Typewriter
function startTypewriter() {
  const el = nameRef.value
  if (!el) return
  const text = 'محمد العوضي العشري'
  el.textContent = ''
  el.style.visibility = 'visible'
  let i = 0
  const timer = setInterval(() => {
    el.textContent += text[i]
    i++
    if (i >= text.length) {
      clearInterval(timer)
      setTimeout(() => {
        el.style.borderColor = 'transparent'
      }, 800)
    }
  }, 110)
}

// Floating particles on canvas (updated colors to match blue & yellow palette)
function initParticles() {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  canvas.width = window.innerWidth
  canvas.height = window.innerHeight

  const particles = Array.from({ length: 45 }, () => ({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    r: Math.random() * 2.2 + 0.5,
    dx: (Math.random() - 0.5) * 0.35,
    dy: (Math.random() - 0.5) * 0.35,
    alpha: Math.random() * 0.4 + 0.1,
    accent: Math.random() > 0.7
  }))

  function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height)
    particles.forEach(p => {
      ctx.beginPath()
      ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2)
      ctx.fillStyle = p.accent
        ? `rgba(255, 213, 79, ${p.alpha})`  /* Accent yellow */
        : `rgba(30, 136, 229, ${p.alpha * 0.6})` /* Secondary Blue */
      ctx.fill()
      p.x += p.dx
      p.y += p.dy
      if (p.x < 0 || p.x > canvas.width) p.dx *= -1
      if (p.y < 0 || p.y > canvas.height) p.dy *= -1
    })
    requestAnimationFrame(draw)
  }
  draw()

  window.addEventListener('resize', () => {
    canvas.width = window.innerWidth
    canvas.height = window.innerHeight
  })
}

onMounted(() => {
  initParticles()

  // Staggered entrance
  setTimeout(() => { textVisible.value = true }, 100)
  setTimeout(() => { imgVisible.value = true }, 400)
  setTimeout(() => { startTypewriter() }, 900)
})
</script>

<style scoped>
/* ===== Core Hero Section Container ===== */
.hero {
  position: relative;
  min-height: 100vh;
  width: 100%;
  display: flex;
  align-items: center;
  overflow: hidden;
  font-family: 'Tajawal', sans-serif;
  direction: rtl;
  padding: 80px 0;
}

/* ===== Background System ===== */
.bg-base-gradient {
  position: absolute;
  inset: 0;
  /* Light blue premium gradient mixed with white gradients */
  background: radial-gradient(circle at 80% 20%, rgba(255, 255, 255, 1) 0%, rgba(240, 247, 255, 0.95) 40%, rgba(224, 242, 254, 0.8) 80%, rgba(243, 244, 246, 0.95) 100%);
  z-index: 1;
}

/* Animated glassmorphic accent blobs */
.bg-animated-blobs {
  position: absolute;
  inset: 0;
  overflow: hidden;
  z-index: 2;
  pointer-events: none;
}

.blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(120px);
  mix-blend-mode: multiply;
  opacity: 0.18;
  animation: blob-bounce 25s infinite alternate ease-in-out;
}

.blob-1 {
  width: 500px;
  height: 500px;
  background: #64B5F6;
  top: -10%;
  left: 5%;
}

.blob-2 {
  width: 600px;
  height: 600px;
  background: #0F4C81;
  bottom: -15%;
  right: 5%;
  animation-delay: 5s;
}

.blob-3 {
  width: 400px;
  height: 400px;
  background: #FFD54F;
  top: 40%;
  left: 40%;
  animation-delay: 10s;
}

@keyframes blob-bounce {
  0% { transform: translate(0, 0) scale(1); }
  33% { transform: translate(40px, -60px) scale(1.15); }
  66% { transform: translate(-30px, 40px) scale(0.9); }
  100% { transform: translate(0, 0) scale(1); }
}

.bg-particles {
  position: absolute;
  inset: 0;
  z-index: 3;
  pointer-events: none;
}

.bg-grid-overlay {
  position: absolute;
  inset: 0;
  z-index: 4;
  background-image: 
    linear-gradient(rgba(15, 76, 129, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(15, 76, 129, 0.03) 1px, transparent 1px);
  background-size: 50px 50px;
  mask-image: radial-gradient(ellipse at center, black 40%, transparent 90%);
  pointer-events: none;
}

/* Background English decorations & landmarks */
.bg-english-decorations {
  position: absolute;
  inset: 0;
  z-index: 5;
  pointer-events: none;
}

/* ===== Structural Layout ===== */
.hero-container {
  position: relative;
  z-index: 10;
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 40px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 60px;
}

/* ===== Left Column (Text & actions) ===== */
.hero-text {
  flex: 1.2;
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.8s cubic-bezier(0.16, 1, 0.3, 1), transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}

.hero-text.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Tag / Badge */
.badge-glass {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 8px 20px;
  border: 1px solid rgba(15, 76, 129, 0.15);
  border-radius: 50px;
  color: #0F4C81;
  font-size: 0.9rem;
  font-weight: 700;
  margin-bottom: 24px;
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(12px);
  box-shadow: 0 4px 20px rgba(15, 76, 129, 0.04);
}

.badge-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #FFD54F;
  box-shadow: 0 0 10px #FFD54F;
  animation: blink-dot 1.8s ease-in-out infinite;
}

@keyframes blink-dot {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.4; transform: scale(0.9); }
}

/* Premium Typography Hierarchy */
.hero-title-premium {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 24px;
}

.title-top {
  font-size: 1.2rem;
  font-weight: 700;
  color: #1E88E5;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.title-main {
  font-size: 2.2rem;
  font-weight: 700;
  color: #2D3748;
}

.t-name-premium {
  display: block;
  font-size: 3.8rem;
  font-weight: 900;
  color: #0F4C81;
  visibility: hidden;
  border-left: 4px solid #FFD54F;
  padding-left: 12px;
  min-height: 1.25em;
  line-height: 1.15;
  text-shadow: 0 8px 30px rgba(15, 76, 129, 0.1);
  letter-spacing: -0.5px;
}

.title-sub {
  font-size: 1.6rem;
  font-weight: 700;
  color: #4A5568;
}

.title-highlight {
  font-size: 1.35rem;
  font-weight: 700;
  color: #1E88E5;
  display: inline-block;
}

.hero-description-premium {
  font-size: 1.15rem;
  line-height: 1.7;
  color: #4A5568;
  margin-bottom: 36px;
  max-width: 580px;
}

/* Premium CTA buttons */
.cta-actions {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 40px;
  flex-wrap: wrap;
}

.cta-btn-primary {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 12px;
  padding: 16px 40px;
  background: linear-gradient(135deg, #0F4C81 0%, #1E88E5 100%);
  color: #ffffff;
  font-family: 'Tajawal', sans-serif;
  font-size: 1.1rem;
  font-weight: 700;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  box-shadow: 0 8px 24px rgba(15, 76, 129, 0.25);
}

.cta-btn-primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 30px rgba(15, 76, 129, 0.35);
  background: linear-gradient(135deg, #1E88E5 0%, #0F4C81 100%);
}

.cta-arrow {
  transition: transform 0.3s ease;
}

.cta-btn-primary:hover .cta-arrow {
  transform: translateX(-6px);
}

.cta-btn-secondary {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 15px 32px;
  background: rgba(255, 255, 255, 0.8);
  border: 1px solid rgba(15, 76, 129, 0.15);
  color: #0F4C81;
  font-family: 'Tajawal', sans-serif;
  font-size: 1.05rem;
  font-weight: 700;
  border-radius: 50px;
  cursor: pointer;
  backdrop-filter: blur(8px);
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.cta-btn-secondary:hover {
  background: rgba(15, 76, 129, 0.05);
  border-color: #0F4C81;
  transform: translateY(-2px);
}

.cta-icon {
  font-size: 1.2rem;
}

/* Premium Stats list */
.stats-row-premium {
  display: flex;
  align-items: center;
  gap: 32px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stat-num-val {
  font-size: 1.8rem;
  font-weight: 900;
  color: #0F4C81;
  line-height: 1;
}

.stat-lbl-val {
  font-size: 0.85rem;
  color: #718096;
  font-weight: 700;
}

.stat-sep {
  width: 1px;
  height: 40px;
  background: rgba(15, 76, 129, 0.15);
}

/* ===== Right Column (Image with glassmorphic cards) ===== */
.hero-image-wrapper-premium {
  flex: 0 0 500px;
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.2s, transform 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.2s;
}

.hero-image-wrapper-premium.visible {
  opacity: 1;
  transform: translateY(0);
}

.image-composition {
  position: relative;
  width: 100%;
  height: 550px;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Glowing background behind image */
.img-glow-accent {
  position: absolute;
  width: 320px;
  height: 320px;
  background: radial-gradient(circle, rgba(30, 136, 229, 0.25) 0%, transparent 70%);
  filter: blur(20px);
  z-index: 1;
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  border: 1.5px solid rgba(15, 76, 129, 0.1);
  pointer-events: none;
  z-index: 2;
}

.circle-1 {
  width: 460px;
  height: 460px;
  animation: rotate-clockwise 40s linear infinite;
}

.circle-2 {
  width: 380px;
  height: 380px;
  border-style: dashed;
  animation: rotate-counter-clockwise 30s linear infinite;
}

@keyframes rotate-clockwise {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@keyframes rotate-counter-clockwise {
  from { transform: rotate(0deg); }
  to { transform: rotate(-360deg); }
}

/* Premium Image Frame */
.image-frame-premium {
  position: relative;
  width: 320px;
  height: 420px;
  border-radius: 24px;
  overflow: hidden;
  border: 4px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 20px 50px rgba(15, 76, 129, 0.15);
  z-index: 3;
}

.hero-img-premium {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top center;
  transition: transform 0.5s ease;
}

.image-frame-premium:hover .hero-img-premium {
  transform: scale(1.05);
}

.img-gradient-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, transparent 60%, rgba(15, 76, 129, 0.5) 100%);
  pointer-events: none;
}

/* Glassmorphism Floating Cards styling */
.floating-card {
  position: absolute;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 20px;
  background: rgba(255, 255, 255, 0.85);
  border: 1px solid rgba(255, 255, 255, 0.7);
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(15, 76, 129, 0.08);
  backdrop-filter: blur(12px);
  z-index: 5;
  transition: all 0.3s ease;
}

.floating-card:hover {
  transform: translateY(-4px) scale(1.03);
  box-shadow: 0 15px 35px rgba(15, 76, 129, 0.15);
  border-color: rgba(30, 136, 229, 0.3);
}

.card-icon {
  font-size: 1.5rem;
  background: rgba(30, 136, 229, 0.1);
  width: 38px;
  height: 38px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 10px;
}

.card-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  text-align: right;
}

.card-title {
  font-size: 0.9rem;
  font-weight: 700;
  color: #0F4C81;
}

.card-subtitle {
  font-size: 0.75rem;
  color: #718096;
}

/* Individual Floating Card positions & unique hover/floating animation delays */
.card-students {
  top: 10%;
  right: -25px;
  animation: float-vertical 5s ease-in-out infinite;
}

.card-success {
  bottom: 12%;
  left: -35px;
  animation: float-vertical 6s ease-in-out 1s infinite;
}

.card-practice {
  top: 45%;
  left: -45px;
  animation: float-vertical 5.5s ease-in-out 0.5s infinite;
}

.card-grammar {
  bottom: 8%;
  right: -35px;
  animation: float-vertical 6.5s ease-in-out 1.5s infinite;
}

@keyframes float-vertical {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

@keyframes float-slow {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(5px, -12px); }
}

/* ===== Premium Scroll Indicator ===== */
.scroll-indicator-premium {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10;
  display: flex;
  justify-content: center;
}

.scroll-mouse {
  width: 28px;
  height: 46px;
  border: 2px solid rgba(15, 76, 129, 0.3);
  border-radius: 20px;
  display: flex;
  justify-content: center;
  padding-top: 8px;
  background: rgba(255, 255, 255, 0.5);
  backdrop-filter: blur(4px);
}

.scroll-wheel {
  width: 4px;
  height: 8px;
  background: #0F4C81;
  border-radius: 2px;
  animation: scroll-wheel-slide 2s ease-in-out infinite;
}

@keyframes scroll-wheel-slide {
  0% { transform: translateY(0); opacity: 1; }
  100% { transform: translateY(16px); opacity: 0; }
}

/* ===== Responsive adjustments ===== */
@media (max-width: 1024px) {
  .hero-container {
    gap: 40px;
    padding: 0 24px;
  }
  
  .t-name-premium {
    font-size: 3rem;
  }
  
  .hero-image-wrapper-premium {
    flex: 0 0 420px;
  }
  
  .image-frame-premium {
    width: 280px;
    height: 380px;
  }
  
  .decorative-circle {
    display: none;
  }
}

@media (max-width: 900px) {
  .hero {
    padding: 60px 0;
  }
  
  .hero-container {
    flex-direction: column-reverse;
    text-align: center;
    gap: 50px;
  }
  
  .hero-text {
    width: 100%;
  }
  
  .t-name-premium {
    font-size: 2.8rem;
    border-left: none;
    border-bottom: 3px solid #FFD54F;
    padding-left: 0;
    padding-bottom: 6px;
    display: inline-block;
    min-height: auto;
  }
  
  .hero-description-premium {
    margin-left: auto;
    margin-right: auto;
  }
  
  .cta-actions {
    justify-content: center;
  }
  
  .stats-row-premium {
    justify-content: center;
  }
  
  .hero-image-wrapper-premium {
    flex: none;
    width: 100%;
    max-width: 400px;
    margin: 0 auto;
  }
  
  .floating-card {
    padding: 8px 14px;
  }
  
  .card-students { right: -15px; }
  .card-success { left: -15px; }
  .card-practice { left: -25px; }
  .card-grammar { right: -15px; }
}

@media (max-width: 480px) {
  .t-name-premium {
    font-size: 2.2rem;
  }
  
  .cta-btn-primary, .cta-btn-secondary {
    width: 100%;
    justify-content: center;
  }
  
  .floating-card {
    display: none; /* Hide floating cards on small mobile screens to prevent clutter */
  }
}
</style>