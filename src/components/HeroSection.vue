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
    <!-- Elegant Arabic Calligraphy, Literature & Icon Illustrations (5% - 15% opacity) -->
    <div class="bg-arabic-decorations" aria-hidden="true">
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 1440 900"
        preserveAspectRatio="xMidYMid slice"
        width="100%"
        height="100%"
      >
        <!-- Concentric Islamic 8-pointed star in the background -->
        <g opacity="0.04" stroke="#0F4C81" stroke-width="1.5" fill="none">
          <!-- Star 1 -->
          <rect x="520" y="250" width="400" height="400" transform="rotate(0 720 450)" />
          <rect x="520" y="250" width="400" height="400" transform="rotate(45 720 450)" />
          <!-- Star 2 (nested) -->
          <rect x="570" y="300" width="300" height="300" transform="rotate(22.5 720 450)" />
          <rect x="570" y="300" width="300" height="300" transform="rotate(67.5 720 450)" />
          <!-- Diagonal lines connecting corners -->
          <line x1="0" y1="0" x2="1440" y2="900" stroke-dasharray="10 10" />
          <line x1="1440" y1="0" x2="0" y2="900" stroke-dasharray="10 10" />
          <line x1="720" y1="0" x2="720" y2="900" stroke-dasharray="5 5" />
          <line x1="0" y1="450" x2="1440" y2="450" stroke-dasharray="5 5" />
        </g>

        <!-- Traditional Arabic Islamic Archway (Right Side, Subtle) -->
        <g opacity="0.07" fill="#0F4C81" transform="translate(1100, 480) scale(1.3)">
          <!-- Main Arch outline -->
          <path d="M0,200 h160 v-100 q-80,-80 -160,0 z" />
          <!-- Inner Arch details -->
          <path d="M20,200 v-85 q60,-60 120,0 v85" fill="none" stroke="#FAF6F0" stroke-width="3" />
          <path d="M40,200 v-70 q40,-40 80,0 v70" fill="none" stroke="#FAF6F0" stroke-width="2" />
        </g>

        <!-- Traditional Book Stand (Left Side, Subtle) -->
        <g opacity="0.08" stroke="#0F4C81" stroke-width="2" fill="none" transform="translate(100, 520) scale(1.3)">
          <!-- X-shaped stand -->
          <line x1="20" y1="80" x2="80" y2="20" />
          <line x1="80" y1="80" x2="20" y2="20" />
          <!-- Open Book on top -->
          <path d="M15,25 Q50,5 85,25 L85,45 Q50,25 15,45 Z" fill="#ffffff" />
          <path d="M85,25 Q120,5 155,25 L155,45 Q120,25 85,45 Z" fill="#ffffff" />
          <line x1="85" y1="25" x2="85" y2="45" />
        </g>

        <!-- Quill and Inkwell Silhouette (Left Middle) -->
        <g opacity="0.08" fill="#0F4C81" transform="translate(150, 180) scale(1.3)">
          <!-- Inkwell base -->
          <path d="M10,40 h30 v25 a5,5 0 0,1 -5,5 h-20 a5,5 0 0,1 -5,-5 z" fill="#ffffff" stroke="#0F4C81" stroke-width="2" />
          <path d="M16,40 v-6 h18 v6 z" fill="#ffffff" stroke="#0F4C81" stroke-width="2" />
          <!-- Ink level -->
          <line x1="14" y1="55" x2="36" y2="55" stroke="#0F4C81" stroke-width="1.5" />
          <!-- Feather Pen / Quill -->
          <path d="M25,34 Q35,15 65,0 Q45,20 30,30 Z" fill="#ffffff" stroke="#0F4C81" stroke-width="2" />
          <line x1="25" y1="34" x2="65" y2="0" stroke="#0F4C81" stroke-width="1" />
        </g>

        <!-- Speech Bubble with "اقرأ" (Top Right-ish) -->
        <g opacity="0.09" transform="translate(850, 100) scale(0.9)" fill="none" stroke="#0F4C81" stroke-width="2" stroke-linejoin="round">
          <path d="M20,20 h100 a10,10 0 0 1 10,10 v50 a10,10 0 0 1 -10,10 h-30 l-20,20 l-10,-20 h-50 a10,10 0 0 1 -10,-10 v-50 a10,10 0 0 1 10,-10 z" fill="#ffffff" />
          <line x1="45" y1="45" x2="95" y2="45" stroke="#1E88E5" stroke-width="2.5" stroke-linecap="round" />
          <line x1="45" y1="58" x2="115" y2="58" stroke="#1E88E5" stroke-width="2.5" stroke-linecap="round" />
          <!-- Letter inside speech bubble -->
          <text x="60" y="80" font-family="'Amiri', serif" font-size="18" fill="#0F4C81" font-weight="bold">اقرأ!</text>
        </g>

        <!-- Graduation Cap (Left Side, floating) -->
        <g opacity="0.10" transform="translate(80, 360) scale(0.95)" fill="none" stroke="#0F4C81" stroke-width="2">
          <polygon points="100,30 160,50 100,70 40,50" fill="#ffffff" />
          <path d="M60,60 v25 c0,15 80,15 80,0 v-25" fill="#ffffff" />
          <!-- Tassel -->
          <path d="M100,50 L145,68 v20" stroke-linecap="round" />
          <circle cx="145" cy="90" r="4" fill="#FFD54F" stroke="none" />
        </g>

        <!-- Globe (Bottom Right) -->
        <g opacity="0.08" transform="translate(850, 720) scale(0.8)" fill="none" stroke="#0F4C81" stroke-width="2">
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

        <!-- Floating Arabic Letters أ, ب, ج, ض with drifting motion styled inline -->
        <text x="320" y="240" font-family="'Amiri', serif" font-weight="900" font-size="54" fill="#0F4C81" opacity="0.12" style="animation: float-slow 8s ease-in-out infinite;">أ</text>
        <text x="80" y="450" font-family="'Amiri', serif" font-weight="900" font-size="62" fill="#1E88E5" opacity="0.10" style="animation: float-slow 10s ease-in-out 1.5s infinite;">ب</text>
        <text x="960" y="340" font-family="'Amiri', serif" font-weight="900" font-size="58" fill="#FFD54F" opacity="0.15" style="animation: float-slow 12s ease-in-out 3s infinite;">ج</text>
        <text x="500" y="700" font-family="'Amiri', serif" font-weight="900" font-size="64" fill="#0F4C81" opacity="0.12" style="animation: float-slow 9s ease-in-out 2s infinite;">ض</text>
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
          <span class="title-top">لتفوق أبنائك في اللغة العربية</span>
          <span class="title-main">احجز الآن مع </span>
          <span class="t-name-premium" ref="nameRef"></span>
          <span class="title-sub">لمادة اللغة العربية — كافة المراحل التعليمية</span>
          <span class="title-highlight">شرح مبسط وتفوق مضمون</span>
        </h1>

        <p class="hero-description-premium">
          مستقبل أبنائك يبدأ بتمكينهم من مهارات لغتنا الجميلة. نقدم تجربة تعليمية فريدة ترتكز على تبسيط النحو، وتذوق البلاغة، وفهم الأدب لضمان التفوق والحصول على أعلى الدرجات.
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
        <div class="stats-row-premium">
          <div class="stat-item">
            <span class="stat-num-val">+15</span>
            <span class="stat-lbl-val">سنوات خبرة</span>
          </div>
          <div class="stat-sep"></div>
          <div class="stat-item">
            <span class="stat-num-val">+1000</span>
            <span class="stat-lbl-val">طالب وطالبة</span>
          </div>
          <div class="stat-sep"></div>
          <div class="stat-item">
            <span class="stat-num-val">99%</span>
            <span class="stat-lbl-val">نسبة التفوق</span>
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
              alt="الدكتور محمد محمود"
              class="hero-img-premium"
            />
            <div class="img-gradient-overlay"></div>
          </div>

          <!-- Glassmorphism Floating Cards (Premium UI elements) -->
          
          <!-- Card 1: 1000+ Students -->
          <div class="floating-card card-students">
            <div class="card-icon">👥</div>
            <div class="card-content">
              <span class="card-title">١٠٠٠+ طالب</span>
              <span class="card-subtitle">تأسيس وتفوق طلابي</span>
            </div>
          </div>

          <!-- Card 2: 99% Success Rate -->
          <div class="floating-card card-success">
            <div class="card-icon">⭐</div>
            <div class="card-content">
              <span class="card-title">٩٩٪ نسبة التفوق</span>
              <span class="card-subtitle">أعلى نسب تفوق دراسي</span>
            </div>
          </div>

          <!-- Card 3: Classical Arabic literature / Rhetoric -->
          <div class="floating-card card-practice">
            <div class="card-icon">✒️</div>
            <div class="card-content">
              <span class="card-title">بلاغة وأدب</span>
              <span class="card-subtitle">تذوق وتعبير لغوي فصيح</span>
            </div>
          </div>

          <!-- Card 4: Grammar & Syntax -->
          <div class="floating-card card-grammar">
            <div class="card-icon">📖</div>
            <div class="card-content">
              <span class="card-title">نحو وصرف</span>
              <span class="card-subtitle">شرح ميسر وتطبيقات عملية</span>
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
  const text = 'الدكتور محمد محمود'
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
  /* Light beige/cream premium gradient */
  background: radial-gradient(circle at 80% 20%, #FAF6F0 0%, #FAF6F0 40%, #F5EFEB 80%, #EDE4DB 100%);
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
  background: var(--primary-light);
  top: -10%;
  left: 5%;
}

.blob-2 {
  width: 600px;
  height: 600px;
  background: var(--primary);
  bottom: -15%;
  right: 5%;
  animation-delay: 5s;
}

.blob-3 {
  width: 400px;
  height: 400px;
  background: var(--secondary-light);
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
    linear-gradient(rgba(11, 91, 58, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(11, 91, 58, 0.03) 1px, transparent 1px);
  background-size: 50px 50px;
  mask-image: radial-gradient(ellipse at center, black 40%, transparent 90%);
  pointer-events: none;
}

/* Background Arabic decorations */
.bg-arabic-decorations {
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
  border: 1px solid rgba(11, 91, 58, 0.15);
  border-radius: 50px;
  color: var(--primary);
  font-size: 0.9rem;
  font-weight: 700;
  margin-bottom: 24px;
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(12px);
  box-shadow: 0 4px 20px rgba(11, 91, 58, 0.04);
}

.badge-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--secondary);
  box-shadow: 0 0 10px var(--secondary-light);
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
  color: var(--primary-light);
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
  color: var(--primary);
  visibility: hidden;
  border-left: 4px solid var(--secondary);
  padding-left: 12px;
  min-height: 1.25em;
  line-height: 1.15;
  text-shadow: 0 8px 30px rgba(11, 91, 58, 0.15);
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
  color: var(--primary-light);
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
  background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
  color: #ffffff;
  font-family: 'Tajawal', sans-serif;
  font-size: 1.1rem;
  font-weight: 700;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  box-shadow: 0 8px 24px rgba(11, 91, 58, 0.25);
}

.cta-btn-primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 30px rgba(11, 91, 58, 0.35);
  background: linear-gradient(135deg, var(--primary-light) 0%, var(--primary) 100%);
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
  border: 1px solid rgba(11, 91, 58, 0.15);
  color: var(--primary);
  font-family: 'Tajawal', sans-serif;
  font-size: 1.05rem;
  font-weight: 700;
  border-radius: 50px;
  cursor: pointer;
  backdrop-filter: blur(8px);
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.cta-btn-secondary:hover {
  background: rgba(11, 91, 58, 0.05);
  border-color: var(--primary);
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
  color: var(--primary);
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
  background: rgba(11, 91, 58, 0.15);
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
  background: radial-gradient(circle, rgba(11, 91, 58, 0.25) 0%, transparent 70%);
  filter: blur(20px);
  z-index: 1;
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  border: 1.5px solid rgba(11, 91, 58, 0.1);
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
  box-shadow: 0 20px 50px rgba(11, 91, 58, 0.15);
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
  background: linear-gradient(to bottom, transparent 60%, rgba(11, 91, 58, 0.5) 100%);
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
  box-shadow: 0 10px 30px rgba(11, 91, 58, 0.08);
  backdrop-filter: blur(12px);
  z-index: 5;
  transition: all 0.3s ease;
}

.floating-card:hover {
  transform: translateY(-4px) scale(1.03);
  box-shadow: 0 15px 35px rgba(11, 91, 58, 0.15);
  border-color: rgba(11, 91, 58, 0.3);
}

.card-icon {
  font-size: 1.5rem;
  background: var(--primary-glow);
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
  color: var(--primary);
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
  border: 2px solid rgba(11, 91, 58, 0.3);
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
  background: var(--primary);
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