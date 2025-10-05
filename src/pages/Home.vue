<template>
  <div class="bg-black text-white min-h-screen relative overflow-hidden">
    
    <!-- Animated Background Particles -->
    <div class="fixed inset-0 pointer-events-none z-0">
      <div 
        v-for="particle in particles" 
        :key="particle.id"
        class="absolute w-1 h-1 bg-purple-400/30 rounded-full animate-float-particle"
        :style="{
          left: particle.x + '%',
          top: particle.y + '%',
          animationDelay: particle.delay + 's',
          animationDuration: particle.duration + 's'
        }"
      ></div>
    </div>

    <!-- Navigation -->
    <nav class="bg-black/95 border-purple-500/20 sticky top-0 z-50 backdrop-blur-xl border-b transition-all duration-500">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16">
          <div class="flex items-center space-x-3 group cursor-pointer" @click="scrollTo('home')">
           
            <span class="text-2xl font-bold bg-gradient-to-r from-purple-400 via-pink-400 to-blue-400 bg-clip-text text-transparent animate-gradient-x">FikraWeb</span>

          </div>
          
          <!-- Desktop Menu -->
          <div class="hidden md:flex items-center space-x-8">
            <a 
              v-for="item in navItems" 
              :key="item.id"
              :href="'#' + item.id" 
              @click="scrollTo(item.id)" 
              class="relative text-gray-300 hover:text-purple-400 transition-all duration-300 group py-2"
            >
              {{ item.label }}
              <span class="bg-gradient-to-r from-purple-500 to-pink-500 absolute -bottom-1 left-0 w-full h-0.5 transform scale-x-0 group-hover:scale-x-100 transition-transform duration-300 rounded-full"></span>
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <button 
            @click="toggleMobileMenu" 
            class="md:hidden p-2 rounded-xl border bg-gray-900/80 border-purple-500/50 hover:bg-gray-800/80 transition-all duration-300"
          >
            <!-- Replaced custom SVG with Lucide Menu icon -->
            <Menu 
              class="w-6 h-6 text-gray-300 transition-transform duration-300" 
              :class="{ 'rotate-90': showMobileMenu }"
            />
          </button>
        </div>

        <!-- Mobile Menu -->
        <Transition
          enter-active-class="transition-all duration-300 ease-out"
          enter-from-class="opacity-0 transform -translate-y-4"
          enter-to-class="opacity-100 transform translate-y-0"
          leave-active-class="transition-all duration-200 ease-in"
          leave-from-class="opacity-100 transform translate-y-0"
          leave-to-class="opacity-0 transform -translate-y-4"
        >
          <div v-if="showMobileMenu" class="md:hidden py-4 space-y-2 backdrop-blur-md rounded-2xl mt-2 border bg-gray-900/95 border-purple-500/30">
            <a 
              v-for="item in navItems" 
              :key="item.id"
              :href="'#' + item.id" 
              @click="scrollTo(item.id)" 
              class="block px-4 py-3 text-gray-300 hover:text-purple-400 hover:bg-purple-500/10 transition-all duration-300 rounded-xl mx-2"
            >
              {{ item.label }}
            </a>
          </div>
        </Transition>
      </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="relative min-h-screen flex items-center justify-center px-4 sm:px-6 lg:px-8 overflow-hidden">
      <!-- Animated Background Elements -->
      <div class="absolute inset-0 overflow-hidden">
        <div class="absolute top-1/4 left-1/4 w-96 h-96 bg-purple-500/10 rounded-full blur-3xl animate-pulse-slow"></div>
        <div class="absolute bottom-1/4 right-1/4 w-[500px] h-[500px] bg-blue-500/8 rounded-full blur-3xl animate-pulse-slow" style="animation-delay: 2s;"></div>
        <div class="absolute top-1/2 left-1/2 w-64 h-64 bg-pink-500/6 rounded-full blur-3xl animate-pulse-slow" style="animation-delay: 4s;"></div>
      </div>

      <div class="relative z-10 max-w-7xl mx-auto">
        <div class="grid lg:grid-cols-2 gap-16 items-center">
          <!-- Left Content -->
          <div class="space-y-10" :class="{ 'animate-fade-in-up': isVisible }">
            <div class="space-y-6">
              
              <h1 class="text-white text-5xl sm:text-6xl lg:text-7xl xl:text-8xl font-bold leading-tight">
                
                Build Your Dream 
                <span class="bg-gradient-to-r from-purple-400 via-pink-400 to-blue-400 bg-clip-text text-transparent animate-gradient-x">Website</span>
              </h1>
              <p class="text-gray-300 text-lg sm:text-xl leading-relaxed max-w-lg">
                Transform your vision into stunning digital experiences with cutting-edge technology and creative excellence.
              </p>
            </div>
            <div class="flex flex-col sm:flex-row gap-6">
              <button 
                @click="scrollTo('contact')" 
                class="group px-8 sm:px-12 py-4 sm:py-6 bg-gradient-to-r from-purple-600 to-pink-600 hover:from-purple-500 hover:to-pink-500 text-white rounded-2xl font-semibold text-lg shadow-lg transform hover:-translate-y-1 hover:shadow-purple-500/25 transition-all duration-300"
              >
                <span class="flex items-center justify-center gap-2">
                  Start Your Project
                  <!-- Replaced custom SVG with Lucide ArrowRight icon -->
                  <ArrowRight class="w-5 h-5 transform group-hover:translate-x-1 transition-transform duration-300" />
                </span>
              </button>
              <button 
                @click="scrollTo('services')" 
                class="group px-8 sm:px-12 py-4 sm:py-6 bg-gray-900/80 text-gray-300 border border-purple-500/50 rounded-2xl font-semibold text-lg shadow-lg hover:-translate-y-1 hover:bg-gray-800/80 hover:border-purple-400/70 transition-all duration-300"
              >
                <span class="flex items-center justify-center gap-2">
                  View Our Work
                  <!-- Replaced custom SVG with Lucide Eye icon -->
                  <Eye class="w-5 h-5 transform group-hover:scale-110 transition-transform duration-300" />
                </span>
              </button>
            </div>
          </div>

          <!-- Right Content -->
         <div class="relative group h-full w-full">
  <!-- Mockup Image -->
  <img 
    src="/images/mockup.png" 
    alt="Project Preview"
    class="w-full h-full object-cover rounded-3xl opacity-90 group-hover:scale-105 transition-transform duration-700"
  />

  <!-- Overlay Gradient -->
  <div class="absolute inset-0 bg-gradient-to-t from-black/50 via-black/20 to-transparent rounded-3xl opacity-80 group-hover:opacity-60 transition-opacity duration-500"></div>

  <!-- CTA Button -->
  <div class="absolute bottom-6 left-1/2 -translate-x-1/2">
    <a href="#services"
       class="px-6 py-3 bg-gradient-to-r from-purple-600 to-pink-600 text-white rounded-2xl font-semibold text-sm sm:text-base shadow-lg hover:from-purple-500 hover:to-pink-500 transition-all duration-300">
      View Demo
    </a>
  </div>
</div>

        </div>
      </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-16 sm:py-24 px-4 sm:px-6 lg:px-8">
      <div class="max-w-7xl mx-auto text-center mb-16">
        <div class="bg-gray-900/80 border-purple-500/50 text-purple-400 px-6 py-3 rounded-full text-sm font-medium inline-block mb-6">
          Our Expertise
        </div>
        <h2 class="text-white text-4xl sm:text-5xl lg:text-6xl font-bold mb-6">Our Services</h2>
        <p class="text-gray-300 text-lg sm:text-xl max-w-3xl mx-auto leading-relaxed">
          We deliver comprehensive web solutions tailored to your business needs with cutting-edge technology and creative excellence.
        </p>
      </div>

      <!-- Service Cards -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-8">
        <div 
          v-for="(service, index) in services" 
          :key="service.title" 
          class="service-card-4d bg-gray-900/80 border-purple-500/30 rounded-3xl p-6 sm:p-8 text-center hover:bg-gray-800/80 hover:border-purple-400/50 transition-all duration-500 group"
          :style="{ animationDelay: (index * 0.1) + 's' }"
        >
          <div class="mb-6 overflow-hidden rounded-2xl">
            <img 
              :src="service.image" 
              :alt="service.title" 
              class="service-image-4d rounded-2xl h-40 sm:h-48 w-full object-cover group-hover:scale-110 transition-transform duration-500"
            />
          </div>
          <div class="service-content">
            <div class="bg-gradient-to-r from-purple-600 to-pink-600 w-16 h-16 mx-auto mb-6 rounded-2xl flex items-center justify-center group-hover:rotate-12 transition-all duration-500 shadow-lg">
              <!-- Using Lucide icons directly instead of custom icon components -->
              <component :is="service.icon" class="w-8 h-8 text-white"/>
            </div>
            <h3 class="text-white text-xl sm:text-2xl font-bold mb-4">{{ service.title }}</h3>
            <p class="text-gray-300 mb-6 leading-relaxed">{{ service.description }}</p>
            <div class="flex flex-wrap justify-center gap-2">
              <span 
                v-for="tech in service.technologies" 
                :key="tech" 
                class="bg-purple-900/50 text-purple-300 px-3 py-1 rounded-full text-sm hover:bg-purple-800/50 transition-colors duration-300"
              >
                {{ tech }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- How It Works Section -->
    <section id="how-it-works" class="py-16 sm:py-20 px-4 sm:px-6 lg:px-8 bg-gradient-to-r from-purple-900/5 to-pink-900/5">
      <div class="max-w-6xl mx-auto text-center mb-16">
        <h2 class="text-4xl sm:text-5xl font-bold text-white mb-6">How It Works</h2>
        <p class="text-gray-300 text-lg sm:text-xl max-w-3xl mx-auto leading-relaxed">
          Our streamlined process ensures your project is delivered on time, within budget, and exceeds your expectations.
        </p>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 sm:gap-12">
        <div 
          v-for="(step, index) in steps" 
          :key="step.title" 
          class="text-center group"
          :style="{ animationDelay: (index * 0.2) + 's' }"
        >
          <div class="relative mb-8">
            <div class="w-20 sm:w-24 h-20 sm:h-24 bg-gray-900 rounded-3xl flex items-center justify-center mx-auto border border-purple-500/30 group-hover:border-purple-400/60 group-hover:bg-gray-800 transition-all duration-500 shadow-lg group-hover:shadow-purple-500/20">
              <!-- Using Lucide icons directly instead of custom icon components -->
              <component :is="step.icon" class="w-8 sm:w-10 h-8 sm:h-10 text-purple-400 group-hover:scale-110 transition-transform duration-300"/>
            </div>
            <!-- Step Number -->
            <div class="absolute -top-2 -right-2 w-8 h-8 bg-gradient-to-r from-purple-600 to-pink-600 rounded-full flex items-center justify-center text-white text-sm font-bold">
              {{ index + 1 }}
            </div>
          </div>
          <h3 class="text-white text-lg sm:text-xl font-bold mb-3">{{ step.title }}</h3>
          <p class="text-gray-400 leading-relaxed">{{ step.description }}</p>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-16 sm:py-20 px-4 sm:px-6 lg:px-8">
      <div class="max-w-4xl mx-auto text-center mb-16">
        <h2 class="text-white text-4xl sm:text-5xl font-bold mb-6">Start Your Project</h2>
        <p class="text-gray-300 text-lg sm:text-xl leading-relaxed">
          Ready to bring your vision to life? Fill out the form below and we'll get back to you within 24 hours.
        </p>
      </div>
      
      <div class="bg-gray-900/60 border-purple-500/30 rounded-3xl p-6 sm:p-8 shadow-xl backdrop-blur-xl">
        <form @submit.prevent="submitForm" class="space-y-6">
  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
    <input 
      v-model="form.fullName"
      type="text" 
      placeholder="Full Name" 
      required
      class="w-full px-4 py-4 rounded-2xl bg-gray-800/80 border border-purple-500/30 
             text-white placeholder-gray-400 focus:border-purple-400 focus:bg-gray-800 
             transition-all duration-300 focus:outline-none focus:ring-2 focus:ring-purple-500/20"
    />
    <input 
      v-model="form.email"
      type="email" 
      placeholder="Email Address" 
      required
      class="w-full px-4 py-4 rounded-2xl bg-gray-800/80 border border-purple-500/30 
             text-white placeholder-gray-400 focus:border-purple-400 focus:bg-gray-800 
             transition-all duration-300 focus:outline-none focus:ring-2 focus:ring-purple-500/20"
    />
  </div>

  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
    <input 
      v-model="form.phone"
      type="tel" 
      placeholder="Phone Number" 
      class="w-full px-4 py-4 rounded-2xl bg-gray-800/80 border border-purple-500/30 
             text-white placeholder-gray-400 focus:border-purple-400 focus:bg-gray-800 
             transition-all duration-300 focus:outline-none focus:ring-2 focus:ring-purple-500/20"
    />
    <select 
      v-model="form.projectType"
      required
      class="w-full px-4 py-4 rounded-2xl bg-gray-800/80 border border-purple-500/30 
             text-white focus:border-purple-400 focus:bg-gray-800 transition-all duration-300 
             focus:outline-none focus:ring-2 focus:ring-purple-500/20"
    >
      <option value="">Select project type</option>
      <option value="landing-page">Landing Page</option>
      <option value="e-commerce">E-commerce</option>
      <option value="portfolio">Portfolio</option>
      <option value="web-app">Web Application</option>
      <option value="custom">Custom Solution</option>
    </select>
  </div>

  <textarea 
    v-model="form.description"
    rows="4" 
    placeholder="Tell us about your project..." 
    required
    class="w-full px-4 py-4 rounded-2xl bg-gray-800/80 border border-purple-500/30 
           text-white placeholder-gray-400 focus:border-purple-400 focus:bg-gray-800 
           transition-all duration-300 focus:outline-none focus:ring-2 focus:ring-purple-500/20 resize-none"
  ></textarea>

  <button 
    type="submit" 
    :disabled="isSubmitting"
    class="w-full py-4 bg-gradient-to-r from-purple-600 to-pink-600 hover:from-purple-500 hover:to-pink-500 
           text-white rounded-2xl font-semibold text-lg shadow-lg hover:shadow-purple-500/25 
           transform hover:-translate-y-1 transition-all duration-300 
           disabled:opacity-50 disabled:cursor-not-allowed"
  >
    <span v-if="!isSubmitting">Send Message</span>
    <span v-else>Sending...</span>
  </button>
</form>


        <!-- Success Message -->
        <Transition
          enter-active-class="transition-all duration-300 ease-out"
          enter-from-class="opacity-0 transform translate-y-4"
          enter-to-class="opacity-100 transform translate-y-0"
          leave-active-class="transition-all duration-200 ease-in"
          leave-from-class="opacity-100 transform translate-y-0"
          leave-to-class="opacity-0 transform translate-y-4"
        >
          <div v-if="showSuccess" class="mt-6 p-4 bg-green-900/50 border border-green-500/50 rounded-2xl text-green-300 text-center">
            <!-- Replaced custom SVG with Lucide Check icon -->
            <Check class="w-6 h-6 mx-auto mb-2" />
            Thank you! We'll get back to you within 24 hours.
          </div>
        </Transition>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-black border-t border-purple-500/30 py-8 sm:py-12 px-4 sm:px-6 lg:px-8">
      <div class="max-w-6xl mx-auto text-center">
        <div class="flex items-center justify-center space-x-3 mb-6">
          
          <span class="text-white text-xl font-bold">FikraWeb</span>
          
        </div>
        <p class="text-gray-400 mb-4">© 2024 FikraWeb. All rights reserved.</p>
        <p class="text-gray-500 text-sm">Crafting digital experiences with passion and precision.</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { 
  Menu, 
  ArrowRight, 
  Eye, 
  Globe, 
  ShoppingCart, 
  Briefcase, 
  Layers, 
  Zap, 
  Smartphone,
  FileText,
  Phone,
  Hammer,
  Send,
  Loader2,
  Check
} from 'lucide-vue-next'
import { ref, reactive, onMounted, onUnmounted } from 'vue'

// Reactive data
const showMobileMenu = ref(false)
const isVisible = ref(false)
const isSubmitting = ref(false)
const showSuccess = ref(false)

// Navigation items
const navItems = [
  { id: 'home', label: 'Home' },
  { id: 'services', label: 'Services' },
  { id: 'how-it-works', label: 'How It Works' },
  { id: 'contact', label: 'Contact' }
]

// Form data
const form = reactive({
  fullName: '',
  email: '',
  phone: '',
  projectType: '',
  description: ''
})

// Floating particles
const particles = ref([])
const generateParticles = () => {
  particles.value = []
  for (let i = 0; i < 50; i++) {
    particles.value.push({
      id: i,
      x: Math.random() * 100,
      y: Math.random() * 100,
      delay: Math.random() * 10,
      duration: 20 + Math.random() * 30
    })
  }
}

// Services
const services = [
  {
    title: 'Landing Pages',
    description: 'Convert visitors into customers with stunning, high-converting landing pages designed to maximize your business impact.',
    image: '/images/landing.jpeg',
    technologies: ['Vue.js', 'Tailwind', 'Animation'],
    icon: Globe
  },
  {
    title: 'E-commerce',
    description: 'Build powerful online stores that drive sales with seamless user experience and secure payment integration.',
    image: '/images/ecommerce.jpeg',
    technologies: ['Shopify', 'WooCommerce', 'Stripe'],
    icon: ShoppingCart
  },
  {
    title: 'Portfolio Websites',
    description: 'Showcase your work with elegant portfolio websites that highlight your skills and attract potential clients.',
    image: '/images/portfolio.jpeg',
    technologies: ['React', 'Next.js', 'CMS'],
    icon: Briefcase
  },
  {
    title: 'Web Applications',
    description: 'Custom web applications tailored to your business needs with scalable architecture and modern technology.',
    image: '/images/web.jpeg',
    technologies: ['Vue.js', 'Node.js', 'Database'],
    icon: Layers
  },
  {
    title: 'Performance Optimization',
    description: 'Boost your website speed and performance with advanced optimization techniques and best practices.',
    image: '/images/opti.jpeg',
    technologies: ['Optimization', 'CDN', 'Caching'],
    icon: Zap
  },
  {
    title: 'Mobile Development',
    description: 'Responsive mobile-first designs that provide perfect user experience across all devices and screen sizes.',
    image: '/images/mobile.jpeg',
    technologies: ['Responsive', 'PWA', 'Mobile'],
    icon: Smartphone
  }
]

// Steps
const steps = [
  {
    title: 'Fill the Form',
    description: 'Tell us about your project requirements, goals, and vision. The more details you provide, the better we can serve you.',
    icon: FileText
  },
  {
    title: 'We Contact You',
    description: 'Our team will reach out within 24 hours to discuss your project, timeline, and provide a detailed proposal.',
    icon: Phone
  },
  {
    title: 'We Build Your Project',
    description: 'We bring your vision to life with regular updates, transparent communication, and exceptional attention to detail.',
    icon: Hammer
  }
]

// Methods
const toggleMobileMenu = () => {
  showMobileMenu.value = !showMobileMenu.value
}

const scrollTo = (elementId) => {
  const element = document.getElementById(elementId)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
  showMobileMenu.value = false
}

// ✅ Formspree integration
const submitForm = async () => {
  isSubmitting.value = true

  try {
    const formData = new FormData()
    formData.append("email", form.email)
    formData.append("fullName", form.fullName)
    formData.append("phone", form.phone)
    formData.append("projectType", form.projectType)
    formData.append("description", form.description)

    const response = await fetch("https://formspree.io/f/mqadrdja", {
      method: "POST",
      body: formData,
      headers: { "Accept": "application/json" } // مهم
    })

    if (response.ok) {
      Object.keys(form).forEach(key => { form[key] = '' })
      showSuccess.value = true
      setTimeout(() => { showSuccess.value = false }, 5000)
    } else {
      const errorData = await response.json()
      console.error("Formspree error:", errorData)
      alert("⚠️ Something went wrong: Email is not corect" )
    }
  } catch (err) {
    console.error("Error submitting form:", err)
    alert("⚠️ Error sending message.")
  } finally {
    isSubmitting.value = false
  }
}


const handleScroll = () => {
  const scrolled = window.scrollY
  if (scrolled > 100) {
    isVisible.value = true
  }
}

// Lifecycle
onMounted(() => {
  isVisible.value = true
  generateParticles()
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>


<style scoped>
/* Enhanced Professional 4D Animations */
@keyframes float-4d {
  0%, 100% { 
    transform: translateY(0px) translateX(0px) rotateX(0deg) rotateY(0deg) rotateZ(12deg);
  }
  25% { 
    transform: translateY(-15px) translateX(8px) rotateX(8deg) rotateY(8deg) rotateZ(18deg);
  }
  50% { 
    transform: translateY(-25px) translateX(-5px) rotateX(-5deg) rotateY(12deg) rotateZ(8deg);
  }
  75% { 
    transform: translateY(-12px) translateX(6px) rotateX(6deg) rotateY(-5deg) rotateZ(16deg);
  }
}

@keyframes float-particle {
  0%, 100% { 
    transform: translateY(0px) translateX(0px);
    opacity: 0.3;
  }
  50% { 
    transform: translateY(-20px) translateX(10px);
    opacity: 0.8;
  }
}

@keyframes pulse-slow {
  0%, 100% { 
    transform: scale(1);
    opacity: 0.4;
  }
  50% { 
    transform: scale(1.1);
    opacity: 0.6;
  }
}

@keyframes bounce-gentle {
  0%, 100% { 
    transform: translateY(0px);
  }
  50% { 
    transform: translateY(-5px);
  }
}

@keyframes gradient-x {
  0%, 100% {
    background-size: 200% 200%;
    background-position: left center;
  }
  50% {
    background-size: 200% 200%;
    background-position: right center;
  }
}

/* Animation Classes */
.animate-float-4d {
  animation: float-4d 8s ease-in-out infinite;
}

.animate-float-particle {
  animation: float-particle 15s ease-in-out infinite;
}

.animate-pulse-slow {
  animation: pulse-slow 4s ease-in-out infinite;
}

.animate-bounce-gentle {
  animation: bounce-gentle 3s ease-in-out infinite;
}

.animate-gradient-x {
  animation: gradient-x 3s ease infinite;
}

/* Enhanced Service Card 4D Effects */
.service-card-4d {
  transform-style: preserve-3d;
  perspective: 1200px;
  transition: all 0.6s cubic-bezier(0.23, 1, 0.320, 1);
}

.service-card-4d:hover {
  transform: rotateY(5deg) rotateX(5deg) translateZ(20px);
}

.service-image-4d {
  transition: all 0.6s cubic-bezier(0.23, 1, 0.320, 1);
  transform-style: preserve-3d;
}

.service-content {
  transition: all 0.5s cubic-bezier(0.23, 1, 0.320, 1);
  transform-style: preserve-3d;
}

.service-card-4d:hover .service-content {
  transform: translateZ(15px);
}

/* Professional fade-in animations */
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fade-in-right {
  from {
    opacity: 0;
    transform: translateX(40px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 1s ease-out forwards;
}

.animate-fade-in-right {
  animation: fade-in-right 1s ease-out forwards;
}

/* Smooth transitions */
* {
  transition-timing-function: cubic-bezier(0.23, 1, 0.320, 1);
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #1a1a1a;
}

::-webkit-scrollbar-thumb {
  background: linear-gradient(to bottom, #8b5cf6, #ec4899);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(to bottom, #7c3aed, #db2777);
}
</style>
