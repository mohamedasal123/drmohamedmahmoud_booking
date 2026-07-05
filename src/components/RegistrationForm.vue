<template>
  <section id="registration-form" class="registration-section">

    <!-- Premium background layers -->
    <div class="reg-bg-base"></div>
    <div class="reg-bg-glows" aria-hidden="true">
      <div class="reg-glow glow-1"></div>
      <div class="reg-glow glow-2"></div>
      <div class="reg-glow glow-3"></div>
    </div>
    <div class="reg-bg-grid" aria-hidden="true"></div>
    <div class="reg-bg-decorations" aria-hidden="true">
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 1440 900"
        preserveAspectRatio="xMidYMid slice"
        width="100%"
        height="100%"
      >
        <!-- Union Jack Geometric pattern lines -->
        <g opacity="0.05" stroke="#0F4C81" stroke-width="1.5" fill="none">
          <line x1="0" y1="0" x2="1440" y2="900" stroke-dasharray="10 10" />
          <line x1="1440" y1="0" x2="0" y2="900" stroke-dasharray="10 10" />
          <line x1="720" y1="0" x2="720" y2="900" stroke-dasharray="5 5" />
          <line x1="0" y1="450" x2="1440" y2="450" stroke-dasharray="5 5" />
        </g>

        <!-- Big Ben Silhouette (Subtle, opacity 5%-10%) -->
        <g opacity="0.06" fill="#0F4C81">
          <path d="M1200,380 h22 v10 h-22 z M1195,390 h32 v210 h-32 z M1198,330 l13,-45 l13,45 z M1190,390 h42 v10 h-42 z M1194,330 h34 v45 h-34 z M1198,590 h26 v290 h-26 z" />
          <circle cx="1211" cy="352" r="9" fill="none" stroke="#FFD54F" stroke-width="1.5" />
        </g>

        <!-- Tower Bridge Silhouette (Subtle, bottom center/left, opacity 5%-10%) -->
        <g opacity="0.05" fill="#0F4C81">
          <!-- Left tower -->
          <path d="M220,680 h26 v120 h-26 z M210,800 h46 v100 h-46 z M225,640 l8,-25 l8,25 z" />
          <!-- Right tower -->
          <path d="M120,680 h26 v120 h-26 z M110,800 h46 v100 h-46 z M125,640 l8,-25 l8,25 z" />
          <!-- Suspension bridge lines -->
          <path d="M110,820 Q170,850 230,820" fill="none" stroke="#0F4C81" stroke-width="3" />
          <path d="M133,680 Q170,760 207,760" fill="none" stroke="#0F4C81" stroke-width="2" />
        </g>

        <!-- ABC Letters, speech bubbles, books, cap, globe (subtle, opacity 5%-10%) -->
        <!-- Floating letters -->
        <text x="960" y="220" font-family="'Tajawal', sans-serif" font-weight="900" font-size="44" fill="#0F4C81" opacity="0.07" style="animation: float-slow 10s ease-in-out infinite;">A</text>
        <text x="280" y="420" font-family="'Tajawal', sans-serif" font-weight="900" font-size="52" fill="#1E88E5" opacity="0.06" style="animation: float-slow 12s ease-in-out 2s infinite;">B</text>
        <text x="820" y="720" font-family="'Tajawal', sans-serif" font-weight="900" font-size="48" fill="#FFD54F" opacity="0.08" style="animation: float-slow 14s ease-in-out 4s infinite;">C</text>

        <!-- Speech bubble -->
        <g opacity="0.07" transform="translate(180, 120) scale(0.7)" fill="none" stroke="#0F4C81" stroke-width="2" stroke-linejoin="round">
          <path d="M20,20 h100 a10,10 0 0 1 10,10 v50 a10,10 0 0 1 -10,10 h-30 l-20,20 l-10,-20 h-50 a10,10 0 0 1 -10,-10 v-50 a10,10 0 0 1 10,-10 z" fill="#ffffff" />
          <line x1="45" y1="45" x2="95" y2="45" stroke="#1E88E5" stroke-width="3" stroke-linecap="round" />
          <line x1="45" y1="60" x2="115" y2="60" stroke="#1E88E5" stroke-width="3" stroke-linecap="round" />
        </g>

        <!-- Book icon -->
        <g opacity="0.06" transform="translate(1080, 520) scale(0.8)" fill="none" stroke="#0F4C81" stroke-width="2">
          <path d="M10,30 Q45,10 80,30 L80,95 Q45,75 10,95 Z" fill="#ffffff" />
          <path d="M80,30 Q115,10 150,30 L150,95 Q115,75 80,95 Z" fill="#ffffff" />
          <line x1="80" y1="30" x2="80" y2="95" />
        </g>

        <!-- Graduation cap -->
        <g opacity="0.07" transform="translate(850, 80) scale(0.9)" fill="none" stroke="#0F4C81" stroke-width="2">
          <polygon points="100,30 160,50 100,70 40,50" fill="#ffffff" />
          <path d="M60,60 v25 c0,15 80,15 80,0 v-25" fill="#ffffff" />
          <path d="M100,50 L145,68 v20" />
        </g>

        <!-- Globe -->
        <g opacity="0.06" transform="translate(150, 220) scale(0.75)" fill="none" stroke="#0F4C81" stroke-width="2">
          <circle cx="50" cy="50" r="35" fill="#ffffff" />
          <path d="M20,50 Q50,70 80,50" />
          <path d="M20,50 Q50,30 80,50" />
          <path d="M50,15 Q30,50 50,85" />
          <path d="M50,15 Q70,50 50,85" />
        </g>
      </svg>
    </div>

    <div class="form-container">
      <div class="section-header">
        <span class="section-icon">📋</span>
        <h2 class="section-title">نموذج حجز الدرس</h2>
        <p class="section-subtitle">يرجى ملء البيانات التالية بدقة لحجز مكانك في دروس اللغة الإنجليزية مع مستر محمد العوضي العشري</p>
      </div>

      <!-- Main Form / Status Card -->
      <div class="form-card">

        <!-- Already Registered State -->
        <div v-if="isAlreadyRegistered && !showFormAnyway" class="status-card registered-card">
          <div class="status-icon">🎉</div>
          <h3>لديك حجز بالفعل</h3>
          <p class="registered-student">
            مرحباً بك يا <strong>{{ registeredName }}</strong>، تم حفظ بيانات حجزك بنجاح.
          </p>
          <div class="registered-details">
            <span class="status-badge">✅ تم التأكيد</span>
            <p class="details-note">سنقوم بالتواصل معك لتحديد موعد الدرس.</p>
          </div>
          <button @click="showFormAnyway = true" class="btn-secondary">
            حجز طالب آخر 👤
          </button>
        </div>

        <!-- Submission Success State -->
        <div v-else-if="showSuccess" class="status-card success-card">
          <div class="status-icon-circle success-bg">
            <span class="status-symbol">✓</span>
          </div>
          <h3>تم حجزك بنجاح!</h3>
          <p>شكراً لك <strong>{{ name }}</strong>. تم حجز مكانك في درس اللغة الإنجليزية بنجاح وسنتواصل معك قريباً لتأكيد الموعد.</p>
          <div class="summary-details">
            <p><strong>الاسم:</strong> {{ name }}</p>
            <p><strong>البلد:</strong> {{ villageName(village) }}</p>
            <p><strong>المرحلة الدراسية:</strong> {{ grade }}</p>
            <p><strong>الهاتف:</strong> {{ phone }}</p>
          </div>
          <button @click="resetForm" class="btn-primary-reset">
            حجز طالب آخر
          </button>
        </div>

        <!-- Main Form Input State -->
        <form v-else @submit.prevent="submitForm" class="registration-form">
          <!-- Error alert -->
          <div v-if="showError" class="alert-box error-alert">
            <span class="alert-icon">⚠️</span>
            <div class="alert-content">
              <strong>حدث خطأ أثناء الحجز:</strong>
              <p>يرجى التحقق من اتصالك بالإنترنت وإعادة المحاولة. إذا استمرت المشكلة، يرجى المحاولة لاحقاً.</p>
            </div>
          </div>

          <div v-if="validationError" class="alert-box warning-alert">
            <span class="alert-icon">⚡</span>
            <div class="alert-content">
              <strong>تنبيه:</strong>
              <p>{{ validationError }}</p>
            </div>
          </div>

          <!-- Input Group: Full Name -->
          <div class="form-group">
            <label for="name" class="form-label">
              <span>الاسم الكامل للطالب / الطالبة</span>
              <span class="required">*</span>
            </label>
            <div class="input-wrapper">
              <span class="input-icon">👤</span>
              <input
                id="name"
                type="text"
                v-model.trim="name"
                class="form-input"
                placeholder="اكتب اسمك الرباعي هنا"
                required
                :disabled="isLoading"
              />
            </div>
          </div>

          <!-- Input Group: Phone -->
          <div class="form-group">
            <label for="phone" class="form-label">
              <span>رقم التليفون (الواتساب إن أمكن)</span>
              <span class="required">*</span>
            </label>
            <div class="input-wrapper">
              <span class="input-icon">📱</span>
              <input
                id="phone"
                type="tel"
                v-model.trim="phone"
                class="form-input"
                placeholder="01xxxxxxxxx"
                required
                pattern="01[0-9]{9}"
                maxlength="11"
                :disabled="isLoading"
              />
            </div>
            <small class="input-help">يجب أن يبدأ بـ 01 ويتكون من 11 رقماً</small>
          </div>

          <!-- Input Group: Village -->
          <div class="form-group">
            <label for="village" class="form-label">
              <span>البلد</span>
              <span class="required">*</span>
            </label>
            <div class="input-wrapper">
              <span class="input-icon">📍</span>
              <select
                id="village"
                v-model="village"
                class="form-select"
                required
                :disabled="isLoading"
              >
                <option value="" disabled selected>اختر بلدك</option>
                <option value="أخطاب">أخطاب</option>
                <option value="الإنشاصية">الإنشاصية</option>
                <option value="دروة">دروة</option>
                <option value="ميت أبو الحسين">ميت أبو الحسين</option>
                <option value="ميت مسعود">ميت مسعود</option>
                <option value="ميت معاند">ميت معاند</option>
                <option value="جلموه">جلموه</option>
                <option value="ميت فضالة">ميت فضالة</option>
                <option value="شنشاوالغراقة">شنشاوالغراقة</option>
                <option value="أخرى">أخرى (بلد أخرى)</option>
              </select>
            </div>

            <!-- Custom village input: shown only when أخرى is selected -->
            <div v-if="village === 'أخرى'" class="input-wrapper" style="margin-top: 12px;">
              <span class="input-icon">✏️</span>
              <input
                id="customVillage"
                type="text"
                v-model.trim="customVillage"
                class="form-input"
                placeholder="اكتب اسم بلدك"
                required
                :disabled="isLoading"
              />
            </div>
          </div>

          <!-- Input Group: Grade / Stage -->
          <div class="form-group">
            <label for="grade" class="form-label">
              <span>المرحلة الدراسية</span>
              <span class="required">*</span>
            </label>
            <div class="input-wrapper">
              <span class="input-icon">🎓</span>
              <select
                id="grade"
                v-model="grade"
                class="form-select"
                required
                :disabled="isLoading"
              >
                <option value="" disabled selected>اختر المرحلة الدراسية</option>
                <option value="أولى ثانوي">أولى ثانوي</option>
                <option value="تانية ثانوي عام">تانية ثانوي عام</option>
                <option value="تانية ثانوي بكالوريا">تانية ثانوي بكالوريا</option>
                <option value="تانية ثانوي أزهر">تانية ثانوي أزهر</option>
                <option value="تالتة ثانوي عام">تالتة ثانوي عام</option>
                <option value="تالتة ثانوي أزهر">تالتة ثانوي أزهر</option>
              </select>
            </div>
          </div>

          <!-- Submit Button -->
          <button
            type="submit"
            class="submit-btn"
            :disabled="isLoading"
          >
            <span v-if="isLoading" class="spinner"></span>
            <span v-else>إرسال طلب الحجز 📤</span>
          </button>
        </form>

      </div>
    </div>

    <!-- Signature Badge -->
    <div class="signature-wrapper">
      <a
        href="https://mohamedasal-portfolio.vercel.app/"
        target="_blank"
        rel="noopener noreferrer"
        class="signature-badge"
        aria-label="Mohamed Ibrahim Asal Portfolio"
      >
        <span class="sig-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="10"/>
            <path d="M2 12h20M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/>
          </svg>
        </span>
        <span class="sig-text">© All Rights Reserved to Eng. Mohamed Ibrahim Asal</span>
      </a>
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
import { ref, onMounted } from 'vue'

const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbzG5yDAQfJqQFk57lAnhqFnwelUDfZv9F-4iM8U_w6u2qM3CgpQ-oFQ0sMdBUdcB9dKNw/exec'
const name = ref('')
const phone = ref('')
const village = ref('')
const customVillage = ref('')
const grade = ref('')

const isLoading = ref(false)
const showSuccess = ref(false)
const showError = ref(false)
const validationError = ref('')

const isAlreadyRegistered = ref(false)
const registeredName = ref('')
const showFormAnyway = ref(false)

onMounted(() => {
  checkRegistrationStatus()
})

const checkRegistrationStatus = () => {
  const registered = localStorage.getItem('english_lesson_booked')
  if (registered === 'true') {
    isAlreadyRegistered.value = true
    registeredName.value = localStorage.getItem('english_lesson_name') || ''
  }
}

const villageName = (val) => {
  if (val === 'أخرى') return customVillage.value || 'غير محدد'
  return val || 'غير محدد'
}

const validatePhone = (p) => {
  const phoneRegex = /^01[0-9]{9}$/
  return phoneRegex.test(p)
}

const submitForm = async () => {
  validationError.value = ''
  showError.value = false

  // Resolve actual village value before sending
  const resolvedVillage = village.value === 'أخرى' ? customVillage.value : village.value

  if (!name.value || !phone.value || !village.value || !grade.value) {
    validationError.value = 'الرجاء تعبئة جميع الحقول المطلوبة.'
    return
  }

  if (village.value === 'أخرى' && !customVillage.value) {
    validationError.value = 'الرجاء كتابة اسم بلدك.'
    return
  }

  if (!validatePhone(phone.value)) {
    validationError.value = 'رقم الهاتف غير صحيح. يجب أن يبدأ بـ 01 ويتكون من 11 رقماً.'
    return
  }

  isLoading.value = true

  try {
    await fetch(GOOGLE_SCRIPT_URL, {
      method: 'POST',
      mode: 'no-cors',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        name: name.value,
        phone: phone.value,
        village: resolvedVillage,
        grade: grade.value
      })
    })

    localStorage.setItem('english_lesson_booked', 'true')
    localStorage.setItem('english_lesson_name', name.value)

    showSuccess.value = true
    isAlreadyRegistered.value = true
    registeredName.value = name.value
  } catch (e) {
    console.error('Registration error:', e)
    showError.value = true
  } finally {
    isLoading.value = false
  }
}

const resetForm = () => {
  name.value = ''
  phone.value = ''
  village.value = ''
  customVillage.value = ''
  grade.value = ''
  showSuccess.value = false
  showFormAnyway.value = true
}
</script>

<style scoped>
/* section التسجيل */
.registration-section {
  position: relative;
  width: 100%;
  padding: 80px 20px;
  direction: rtl;
  overflow: hidden;
}

/* Background base: matching the Hero base radial gradient */
.reg-bg-base {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 80% 20%, rgba(255, 255, 255, 1) 0%, rgba(240, 247, 255, 0.95) 40%, rgba(224, 242, 254, 0.85) 80%, rgba(243, 244, 246, 0.95) 100%);
  z-index: 1;
}

/* Glowing background orbs */
.reg-bg-glows {
  position: absolute;
  inset: 0;
  overflow: hidden;
  z-index: 2;
  pointer-events: none;
}

.reg-glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(120px);
  opacity: 0.14;
  animation: blob-bounce 25s infinite alternate ease-in-out;
}

.glow-1 {
  width: 500px;
  height: 500px;
  background: #64B5F6;
  bottom: -10%;
  left: 5%;
}

.glow-2 {
  width: 600px;
  height: 600px;
  background: #0F4C81;
  top: -15%;
  right: 5%;
  animation-delay: 5s;
}

.glow-3 {
  width: 400px;
  height: 400px;
  background: #FFD54F;
  top: 40%;
  left: 40%;
  animation-delay: 10s;
}

@keyframes blob-bounce {
  0% { transform: translate(0, 0) scale(1); }
  33% { transform: translate(30px, -45px) scale(1.1); }
  66% { transform: translate(-25px, 30px) scale(0.95); }
  100% { transform: translate(0, 0) scale(1); }
}

/* Subtle Grid Overlay */
.reg-bg-grid {
  position: absolute;
  inset: 0;
  background-image: 
    linear-gradient(rgba(15, 76, 129, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(15, 76, 129, 0.03) 1px, transparent 1px);
  background-size: 50px 50px;
  background-position: center center;
  z-index: 3;
}

/* SVG illustrations container */
.reg-bg-decorations {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 4;
}

/* Simple animation for floating letters */
@keyframes float-slow {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-12px); }
}

.form-container {
  max-width: 800px;
  margin: 0 auto;
  position: relative;
  z-index: 10;
}

.section-header {
  text-align: center;
  margin-bottom: 48px;
}

.section-title {
  font-size: 2.2rem;
  font-weight: 900;
  color: var(--dark);
  margin-bottom: 12px;
}

.section-subtitle {
  color: var(--text-muted);
  font-size: 1.1rem;
}

.form-card {
  max-width: 580px;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-radius: 24px;
  padding: 48px 40px;
  box-shadow: 0 20px 40px rgba(15, 76, 129, 0.06), 0 1px 3px rgba(0, 0, 0, 0.05);
  border: 1px solid rgba(15, 76, 129, 0.12);
  border-top: 4px solid var(--primary);
  position: relative;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.form-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 24px 48px rgba(15, 76, 129, 0.09);
}

/* الـ inputs */
.form-group {
  margin-bottom: 26px;
  text-align: right;
}

.form-label {
  display: inline-flex;
  align-items: center;
  font-weight: 700;
  color: #0F4C81;
  margin-bottom: 10px;
  font-size: 0.92rem;
  letter-spacing: -0.2px;
}

.input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.input-icon {
  position: absolute;
  right: 18px;
  font-size: 1.15rem;
  color: #64748B;
  pointer-events: none;
  z-index: 2;
}

.form-input, .form-select {
  width: 100%;
  padding: 15px 48px 15px 16px;
  border: 1.5px solid rgba(15, 76, 129, 0.15);
  border-radius: 12px;
  font-family: 'Tajawal', sans-serif;
  font-size: 0.98rem;
  color: var(--text-main);
  direction: rtl;
  background: rgba(255, 255, 255, 0.85);
  outline: none;
  transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.form-input::placeholder {
  color: #94A3B8;
  font-size: 0.92rem;
}

.form-input:hover, .form-select:hover {
  border-color: rgba(30, 136, 229, 0.4);
  background: rgba(255, 255, 255, 0.95);
}

.form-input:focus, .form-select:focus {
  border-color: #1E88E5;
  box-shadow: 0 0 0 4px rgba(30, 136, 229, 0.12);
  background: #ffffff;
}

.form-select {
  appearance: none;
  cursor: pointer;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%230f4c81' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: left 16px center;
  background-size: 16px;
}

.input-help {
  font-size: 0.82rem;
  color: #64748B;
  margin-top: 6px;
  display: block;
}

.required {
  color: #EF4444;
  margin-right: 4px;
}

/* زر الإرسال */
.submit-btn {
  width: 100%;
  padding: 16px;
  background: linear-gradient(135deg, #0F4C81 0%, #1E88E5 100%);
  color: white;
  font-family: 'Tajawal', sans-serif;
  font-size: 1.05rem;
  font-weight: 700;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(15, 76, 129, 0.2);
  transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
  margin-top: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 12px 28px rgba(15, 76, 129, 0.3);
  filter: brightness(1.05);
}

.submit-btn:active:not(:disabled) {
  transform: translateY(-0.5px);
}

.submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

/* Spinner */
.spinner {
  width: 22px;
  height: 22px;
  border: 3px solid rgba(255, 255, 255, 0.3);
  border-radius: 50%;
  border-top-color: white;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Status Cards (Success / Registered) */
.status-card {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  padding: 10px 0;
}

.status-icon {
  font-size: 4rem;
  animation: float-slow 4s ease-in-out infinite;
}

.status-icon-circle {
  width: 76px;
  height: 76px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 6px;
}

.success-bg {
  background-color: rgba(16, 185, 129, 0.1);
  border: 2px solid #10B981;
}

.status-symbol {
  font-size: 2.2rem;
  color: #10B981;
  font-weight: bold;
}

.registered-card h3 {
  color: #0F4C81;
  font-size: 1.5rem;
  font-weight: 900;
}

.success-card h3 {
  color: #10B981;
  font-size: 1.5rem;
  font-weight: 900;
}

.registered-student {
  font-size: 1.1rem;
  color: #334155;
  line-height: 1.6;
}

.registered-details {
  background-color: rgba(15, 76, 129, 0.02);
  border: 1px dashed rgba(15, 76, 129, 0.25);
  padding: 18px;
  border-radius: 14px;
  max-width: 450px;
  margin: 8px 0;
  width: 100%;
}

.status-badge {
  display: inline-block;
  background-color: rgba(16, 185, 129, 0.12);
  color: #10B981;
  padding: 6px 14px;
  border-radius: 50px;
  font-weight: 700;
  font-size: 0.88rem;
  margin-bottom: 8px;
}

.details-note {
  font-size: 0.92rem;
  color: #64748B;
  line-height: 1.5;
}

.summary-details {
  background-color: rgba(16, 185, 129, 0.02);
  padding: 20px;
  border-radius: 14px;
  width: 100%;
  max-width: 450px;
  text-align: right;
  display: flex;
  flex-direction: column;
  gap: 8px;
  border-right: 4px solid #10B981;
  margin-bottom: 16px;
}

.summary-details p {
  font-size: 0.95rem;
  color: #334155;
}

.btn-secondary {
  background: transparent;
  color: #0F4C81;
  border: 1.5px solid rgba(15, 76, 129, 0.3);
  font-size: 0.95rem;
  font-weight: 700;
  padding: 12px 28px;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.25s ease;
  margin-top: 12px;
}

.btn-secondary:hover {
  background-color: rgba(15, 76, 129, 0.05);
  border-color: #0F4C81;
}

.btn-primary-reset {
  background: linear-gradient(135deg, #0F4C81 0%, #1E88E5 100%);
  color: white;
  font-family: 'Tajawal', sans-serif;
  font-size: 1rem;
  font-weight: 700;
  border: none;
  border-radius: 12px;
  padding: 14px 32px;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(15, 76, 129, 0.2);
  transition: all 0.25s;
}

.btn-primary-reset:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 28px rgba(15, 76, 129, 0.3);
}

/* Alert Boxes */
.alert-box {
  display: flex;
  gap: 12px;
  padding: 16px;
  border-radius: 12px;
  text-align: right;
  margin-bottom: 18px;
}

.error-alert {
  background-color: rgba(239, 68, 68, 0.08);
  border-right: 4px solid #EF4444;
  color: #7f1d1d;
}

.warning-alert {
  background-color: rgba(255, 213, 79, 0.08);
  border-right: 4px solid #FFD54F;
  color: #78350f;
}

.alert-icon {
  font-size: 1.3rem;
}

.alert-content p {
  font-size: 0.88rem;
  margin-top: 4px;
}

/* ============================================================
   SIGNATURE BADGE
   ============================================================ */
.signature-wrapper {
  display: flex;
  justify-content: center;
  padding-top: 48px;
  position: relative;
  z-index: 10;
}

.signature-badge {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 10px 22px;
  background: rgba(6, 18, 35, 0.65);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(201, 148, 42, 0.25);
  border-radius: 50px;
  text-decoration: none;
  cursor: pointer;
  transition:
    padding 0.35s cubic-bezier(0.25, 0.8, 0.25, 1),
    border-color 0.35s ease,
    background 0.35s ease,
    box-shadow 0.35s ease;
}

.signature-badge:hover {
  padding: 10px 30px;
  border-color: rgba(201, 148, 42, 0.7);
  background: rgba(6, 18, 35, 0.85);
  box-shadow:
    0 0 0 1px rgba(201, 148, 42, 0.15),
    0 0 24px rgba(201, 148, 42, 0.18),
    0 8px 32px rgba(0, 0, 0, 0.3);
}

/* Globe icon */
.sig-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  color: rgba(201, 148, 42, 0.6);
  width: 16px;
  height: 16px;
  transition: color 0.35s ease, filter 0.35s ease;
}

.sig-icon svg {
  width: 100%;
  height: 100%;
}

.signature-badge:hover .sig-icon {
  color: #E8B84B;
  filter: drop-shadow(0 0 6px rgba(232, 184, 75, 0.8));
}

/* Copyright text */
.sig-text {
  font-size: 0.75rem;
  font-weight: 500;
  color: rgba(201, 148, 42, 0.5);
  white-space: nowrap;
  letter-spacing: 0.02em;
  transition: color 0.35s ease, text-shadow 0.35s ease;
}

.signature-badge:hover .sig-text {
  color: rgba(232, 184, 75, 0.9);
  text-shadow: 0 0 12px rgba(232, 184, 75, 0.3);
}
</style>