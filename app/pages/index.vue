<template>
  <div
    class="relative min-h-screen selection:bg-rose-500 selection:text-white font-sans transition-colors duration-500 bg-slate-50 dark:bg-[#060609] text-slate-900 dark:text-slate-100 overflow-x-hidden"
    :class="{ 'festive-mode': isFestive }"
  >
    <!-- Canvas: Only renders and draws when Festive mode is enabled (Performance = 100) -->
    <canvas
      v-if="isFestive"
      ref="snowCanvas"
      aria-hidden="true"
      class="fixed inset-0 z-[60] pointer-events-none opacity-65 dark:opacity-45"
    ></canvas>

    <!-- Lightweight GPU-Friendly Background Layer -->
    <div aria-hidden="true" class="fixed inset-0 z-0 pointer-events-none overflow-hidden">
      <div
        class="absolute inset-0 bg-[linear-gradient(to_right,#8080800d_1px,transparent_1px),linear-gradient(to_bottom,#8080800d_1px,transparent_1px)] bg-[size:48px_48px] [mask-image:radial-gradient(ellipse_at_top,black,transparent_75%)]"
      ></div>
      <div
        class="absolute -top-40 left-1/2 -translate-x-1/2 w-[90vw] max-w-[900px] h-[420px] rounded-full blur-[90px] transition-colors duration-700"
        :class="
          isFestive
            ? 'bg-gradient-to-r from-red-600/20 via-amber-400/15 to-emerald-600/20'
            : 'bg-gradient-to-r from-rose-500/15 via-indigo-500/10 to-cyan-500/15'
        "
      ></div>
    </div>

    <!-- Top Navigation -->
    <header class="fixed top-4 md:top-6 inset-x-0 z-50 flex justify-center px-3 md:px-4">
      <nav
        aria-label="Primary Navigation"
        class="relative bg-white/75 dark:bg-zinc-950/75 backdrop-blur-xl border border-slate-200/70 dark:border-white/10 rounded-full py-2 pl-4 pr-2 md:pl-6 md:pr-3 flex items-center justify-between w-full max-w-5xl shadow-lg shadow-slate-900/5 dark:shadow-black/40 transition-colors"
      >
        <!-- Minimal Holiday Light Strip Under Navbar -->
        <div
          v-if="isFestive"
          aria-hidden="true"
          class="absolute -bottom-[3px] inset-x-8 h-[2px] flex justify-between pointer-events-none"
        >
          <span
            v-for="n in 9"
            :key="n"
            class="w-1.5 h-1.5 rounded-full animate-twinkle"
            :class="bulbColor(n)"
            :style="{ animationDelay: `${n * 0.25}s` }"
          ></span>
        </div>

        <NuxtLink
          to="/"
          class="flex items-center gap-3 group focus:outline-none focus-visible:ring-2 focus-visible:ring-rose-500 rounded-full"
        >
          <div
            class="w-8 h-8 flex items-center justify-center rounded-full font-black text-xs transition-transform duration-300 group-hover:scale-105"
            :class="isFestive ? 'bg-red-600 text-amber-200' : 'bg-rose-500 dark:bg-white text-white dark:text-black'"
          >
            {{ isFestive ? '✦' : 'Δ' }}
          </div>
          <div class="flex flex-col leading-none">
            <span class="font-black tracking-[0.18em] text-xs uppercase">DREAM41</span>
            <span
              class="text-[8px] font-bold tracking-[0.28em] uppercase mt-0.5"
              :class="isFestive ? 'text-emerald-600 dark:text-emerald-400' : 'text-rose-500'"
            >
              {{ isFestive ? 'Winter 2027' : 'Core Systems' }}
            </span>
          </div>
        </NuxtLink>

        <div class="flex items-center gap-1.5">
          <a
            href="#projects"
            class="hidden sm:inline-flex px-3.5 py-2 text-[10px] font-bold uppercase tracking-widest text-slate-600 dark:text-zinc-300 hover:text-rose-500 dark:hover:text-white transition-colors"
          >
            Projects
          </a>
          <a
            href="#contact"
            class="hidden sm:inline-flex px-3.5 py-2 text-[10px] font-bold uppercase tracking-widest text-slate-600 dark:text-zinc-300 hover:text-rose-500 dark:hover:text-white transition-colors"
          >
            Contact
          </a>

          <!-- Festive Mode Toggle -->
          <button
            type="button"
            @click="toggleFestive"
            :aria-pressed="isFestive"
            :aria-label="isFestive ? 'Disable holiday mode' : 'Enable holiday mode'"
            title="Holiday / Snow Mode"
            class="min-w-[40px] min-h-[40px] flex items-center justify-center rounded-full border transition-all active:scale-95"
            :class="
              isFestive
                ? 'bg-red-600 border-red-500 text-white shadow-md shadow-red-600/30'
                : 'bg-slate-100 dark:bg-zinc-900 border-slate-200 dark:border-white/10 text-slate-600 dark:text-zinc-300 hover:text-rose-500'
            "
          >
            <SparklesIcon class="w-4 h-4" />
          </button>

          <!-- Theme Toggle -->
          <button
            type="button"
            @click="toggleTheme"
            :aria-label="colorMode.value === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'"
            class="min-w-[40px] min-h-[40px] flex items-center justify-center rounded-full bg-slate-100 dark:bg-zinc-900 border border-slate-200 dark:border-white/10 text-slate-700 dark:text-zinc-200 transition-all active:scale-95"
          >
            <SunIcon v-if="colorMode.value === 'light'" class="w-4 h-4" />
            <MoonIcon v-else class="w-4 h-4" />
          </button>
        </div>
      </nav>
    </header>

    <main class="relative z-10 pt-28 md:pt-36 pb-20 px-4 max-w-5xl mx-auto space-y-24 md:space-y-32">
      <!-- HERO SECTION -->
      <section class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-end">
        <div class="lg:col-span-8 space-y-6">
          <div class="flex flex-wrap items-center gap-2.5">
            <div
              class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full border text-[10px] font-black uppercase tracking-[0.2em]"
              :class="
                isFestive
                  ? 'bg-emerald-500/10 border-emerald-500/30 text-emerald-700 dark:text-emerald-300'
                  : 'bg-rose-500/10 border-rose-500/20 text-rose-600 dark:text-rose-400'
              "
            >
              <span class="w-1.5 h-1.5 rounded-full animate-pulse" :class="isFestive ? 'bg-emerald-500' : 'bg-rose-500'"></span>
              <span>{{ isFestive ? 'Happy New Year • 2027 Ready' : 'System Architect & Creator' }}</span>
            </div>

            <div
              v-if="isFestive"
              class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-amber-500/10 border border-amber-500/30 text-amber-700 dark:text-amber-300 text-[10px] font-bold uppercase tracking-widest"
            >
              <span>{{ daysToNewYear }}</span>
            </div>
          </div>

          <h1 class="text-4xl sm:text-6xl md:text-7xl font-black tracking-tight leading-[0.95] uppercase">
            Sculpting <br />
            <span
              class="bg-clip-text text-transparent bg-gradient-to-r"
              :class="
                isFestive
                  ? 'from-red-500 via-amber-400 to-emerald-500'
                  : 'from-rose-500 via-indigo-500 to-cyan-500'
              "
            >
              Digital Reality
            </span>
            <br />
            With Precision.
          </h1>
        </div>

        <div class="lg:col-span-4 space-y-6">
          <p class="text-sm sm:text-base text-slate-600 dark:text-zinc-400 leading-relaxed">
            Engineering high-performance digital pipelines, scalable API architectures, and ultra-fluid interfaces.
          </p>

          <div class="flex flex-wrap items-center gap-3">
            <a
              href="#projects"
              class="min-h-[44px] px-6 bg-slate-900 dark:bg-white text-white dark:text-black rounded-full font-bold uppercase text-[10px] tracking-widest hover:bg-rose-500 hover:text-white dark:hover:bg-rose-500 dark:hover:text-white transition-colors inline-flex items-center gap-2"
            >
              Explore Projects <ArrowRightIcon class="w-3.5 h-3.5" />
            </a>
            <a
              href="mailto:contact@dream41.dev"
              class="min-h-[44px] px-6 rounded-full border border-slate-300 dark:border-white/15 font-bold uppercase text-[10px] tracking-widest hover:border-slate-900 dark:hover:border-white transition-colors inline-flex items-center"
            >
              Get in Touch
            </a>
          </div>
        </div>
      </section>

      <!-- BENTO GRID: Live Discord Status + Quick Stats -->
      <section aria-label="Live Status and Metrics" class="grid grid-cols-1 md:grid-cols-12 gap-4">
        <div
          class="md:col-span-7 flex items-center gap-4 p-4 sm:p-5 rounded-3xl bg-white dark:bg-zinc-900/70 border border-slate-200/80 dark:border-white/10 shadow-sm"
        >
          <div class="relative shrink-0">
            <img
              :src="discordAvatarUrl"
              width="52"
              height="52"
              loading="eager"
              decoding="async"
              class="w-13 h-13 rounded-2xl object-cover border border-slate-200 dark:border-white/10"
              alt="Dream41 Profile Avatar"
            />
            <span
              class="absolute -bottom-1 -right-1 w-4 h-4 rounded-full border-2 border-white dark:border-zinc-900"
              :class="statusColor"
            ></span>
          </div>

          <div class="flex-1 min-w-0">
            <div class="flex items-center gap-1.5 text-[9px] font-black uppercase tracking-[0.2em]">
              <span v-if="discordData?.listening_to_spotify" class="text-emerald-600 dark:text-emerald-400">Spotify Live</span>
              <span v-else class="text-rose-500">Live Telemetry</span>
            </div>
            <h2 class="text-sm font-black truncate uppercase tracking-wide mt-0.5">
              {{ discordData?.listening_to_spotify ? discordData.spotify.song : discordStatusText }}
            </h2>
            <p class="text-xs text-slate-500 dark:text-zinc-400 truncate font-mono">
              {{ discordData?.listening_to_spotify ? `by ${discordData.spotify.artist}` : 'Awaiting Compile' }}
            </p>
          </div>
        </div>

        <div class="md:col-span-5 grid grid-cols-2 gap-4">
          <div class="p-5 rounded-3xl bg-white dark:bg-zinc-900/70 border border-slate-200/80 dark:border-white/10 flex flex-col justify-between">
            <span class="text-[9px] font-black uppercase tracking-[0.2em] text-slate-400">Lighthouse</span>
            <p class="text-3xl font-black tracking-tight mt-2 text-emerald-600 dark:text-emerald-400">
              100<span class="text-sm font-bold text-slate-400">/100</span>
            </p>
          </div>
          <div class="p-5 rounded-3xl bg-white dark:bg-zinc-900/70 border border-slate-200/80 dark:border-white/10 flex flex-col justify-between">
            <span class="text-[9px] font-black uppercase tracking-[0.2em] text-slate-400">Uptime</span>
            <p class="text-3xl font-black tracking-tight mt-2">99.9<span class="text-sm font-bold text-rose-500">%</span></p>
          </div>
        </div>
      </section>

      <!-- TECH STACK MARQUEE -->
      <section aria-label="Technology Stack" class="py-8 border-y border-slate-200 dark:border-white/10 overflow-hidden">
        <div class="flex gap-12 sm:gap-16 animate-marquee whitespace-nowrap will-change-transform hover:[animation-play-state:paused]">
          <div v-for="n in 2" :key="n" class="flex gap-12 sm:gap-16 items-center shrink-0" :aria-hidden="n === 2">
            <div v-for="skill in skills" :key="`${skill.name}-${n}`" class="flex items-center gap-3 group">
              <div class="w-9 h-9 p-2 rounded-xl bg-white dark:bg-zinc-900 border border-slate-200 dark:border-white/10 flex items-center justify-center">
                <img
                  :src="skill.icon"
                  :alt="skill.name"
                  width="20"
                  height="20"
                  loading="lazy"
                  decoding="async"
                  class="w-5 h-5 object-contain"
                />
              </div>
              <span class="text-lg sm:text-xl font-black tracking-tight text-slate-400 dark:text-zinc-600 group-hover:text-rose-500 transition-colors uppercase font-mono">
                {{ skill.name }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- PROJECTS -->
      <section id="projects" class="space-y-10 scroll-mt-28">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
          <div class="space-y-1">
            <span class="text-[10px] font-black tracking-[0.35em] text-rose-500 uppercase">Selected Archetypes</span>
            <h2 class="text-3xl md:text-4xl font-black uppercase tracking-tight">Engineering Index</h2>
          </div>
          <p class="text-xs text-slate-500 dark:text-zinc-400 max-w-xs font-mono">
            // Real-time operations, high-throughput API architectures.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-12 gap-6">
          <article class="md:col-span-7 group relative overflow-hidden rounded-3xl bg-slate-900 border border-slate-200/70 dark:border-white/10 shadow-sm">
            <div class="aspect-[16/10] overflow-hidden relative">
              <img
                src="/images/grafiklab.png"
                width="800"
                height="500"
                loading="lazy"
                decoding="async"
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
                alt="GrafikLab.NET Platform Screenshot"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-950/50 to-transparent flex flex-col justify-end p-6 sm:p-8">
                <span class="text-[9px] font-mono tracking-widest text-rose-400 uppercase mb-1">[ Cluster Project 01 ]</span>
                <h3 class="text-2xl font-black uppercase tracking-tight text-white">GrafikLab.NET</h3>
                <p class="text-zinc-300 text-xs sm:text-sm max-w-md mt-2 leading-relaxed">
                  High-scale API distribution platform tailored for automated graphics delivery and multi-tenant management.
                </p>
                <a
                  href="https://grafiklab.net"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="mt-4 min-h-[40px] inline-flex items-center gap-1.5 text-[10px] font-black uppercase tracking-widest text-white bg-rose-600 px-5 rounded-full w-max hover:bg-white hover:text-black transition-colors"
                >
                  Launch Core <ArrowUpRightIcon class="w-3.5 h-3.5" />
                </a>
              </div>
            </div>
          </article>

          <article class="md:col-span-5 flex flex-col justify-between bg-white dark:bg-zinc-900/70 p-6 sm:p-7 rounded-3xl border border-slate-200/80 dark:border-white/10 shadow-sm">
            <div class="space-y-4">
              <div class="aspect-[4/3] rounded-2xl overflow-hidden border border-slate-200 dark:border-white/10 bg-slate-100 dark:bg-zinc-900">
                <img
                  src="/images/sporapi.png"
                  width="600"
                  height="450"
                  loading="lazy"
                  decoding="async"
                  class="w-full h-full object-cover transition-transform duration-700 hover:scale-105"
                  alt="Spor.GrafikLab Interface Screenshot"
                />
              </div>
              <div class="space-y-1.5">
                <span class="text-[9px] font-mono tracking-widest text-slate-400 uppercase">// Streaming Engine</span>
                <h3 class="text-xl font-black uppercase tracking-tight">Spor.GrafikLab</h3>
                <p class="text-slate-600 dark:text-zinc-400 text-xs sm:text-sm leading-relaxed">
                  Reactive WebSocket interface engineered for millisecond-precision sports data broadcasts.
                </p>
              </div>
            </div>
            <a
              href="https://spor.grafiklab.net"
              target="_blank"
              rel="noopener noreferrer"
              class="mt-6 min-h-[44px] border border-slate-300 dark:border-white/15 rounded-xl flex items-center justify-center gap-2 hover:bg-slate-900 hover:text-white dark:hover:bg-white dark:hover:text-black transition-colors font-bold uppercase tracking-widest text-[10px]"
            >
              Access Simulation <ArrowRightIcon class="w-3.5 h-3.5" />
            </a>
          </article>
        </div>
      </section>

      <!-- CONTACT -->
      <section id="contact" class="scroll-mt-28">
        <div
          class="relative p-8 sm:p-14 rounded-[2rem] text-white overflow-hidden shadow-xl border border-white/10"
          :class="
            isFestive
              ? 'bg-gradient-to-tr from-[#0b1f17] via-zinc-950 to-[#3a0d12]'
              : 'bg-gradient-to-tr from-slate-950 via-zinc-900 to-rose-950'
          "
        >
          <div class="relative z-10 max-w-2xl mx-auto text-center space-y-6">
            <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight leading-none">
              {{ isFestive ? 'Initiate Your' : 'Initiate The' }} <br />
              <span class="bg-clip-text text-transparent bg-gradient-to-r from-rose-400 to-amber-300">
                {{ isFestive ? '2027 Convergence.' : 'Next Convergence.' }}
              </span>
            </h2>
            <p class="text-xs sm:text-sm text-zinc-300 max-w-md mx-auto leading-relaxed">
              Accepting global directives, core refactoring engagements, and high-performance application architecture requests.
            </p>
            <div class="flex flex-wrap justify-center gap-3 pt-2">
              <a
                href="mailto:contact@dream41.dev"
                class="min-h-[46px] px-8 bg-rose-600 hover:bg-white hover:text-black text-white rounded-full font-black uppercase tracking-widest text-[10px] transition-colors inline-flex items-center"
              >
                Establish Direct Link
              </a>
              <a
                href="https://discord.com/users/1147956655384956978"
                target="_blank"
                rel="noopener noreferrer"
                class="min-h-[46px] px-8 bg-white/10 border border-white/20 hover:bg-white/20 text-white rounded-full font-black uppercase tracking-widest text-[10px] transition-colors inline-flex items-center"
              >
                Secure Discord Uplink
              </a>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="py-10 border-t border-slate-200 dark:border-white/10 px-4 bg-slate-100/60 dark:bg-zinc-950/40">
      <div class="max-w-5xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-4 text-center sm:text-left">
        <div>
          <p class="text-sm font-black tracking-widest uppercase">Dream41 Matrix v4.0</p>
          <p class="text-[10px] font-mono uppercase tracking-[0.25em] text-slate-500 dark:text-zinc-400">Autonomous Node</p>
        </div>
        <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-slate-500 dark:text-zinc-400">
          Full-Stack Architecture • © {{ currentYear }}
        </p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import {
  SunIcon,
  MoonIcon,
  ArrowRightIcon,
  ArrowUpRightIcon,
  SparklesIcon,
} from '@heroicons/vue/24/outline'
import { useDocumentVisibility, useWindowSize } from '@vueuse/core'
import { computed, ref, nextTick, onMounted, onUnmounted } from 'vue'

const colorMode = useColorMode()
const toggleTheme = () => {
  colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark'
}

const visibility = useDocumentVisibility()
const { width: windowWidth } = useWindowSize()
const currentYear = new Date().getFullYear()

const isFestive = ref(true)
const snowCanvas = ref(null)
let animationFrame = null
let particles = []

const daysToNewYear = computed(() => {
  const now = new Date()
  const nextYear = new Date(now.getFullYear() + 1, 0, 1)
  const diff = Math.ceil((nextYear - now) / (1000 * 60 * 60 * 24))
  return diff > 0 ? `${diff} days to 2027` : 'Welcome 2027!'
})

const bulbColor = (n) => {
  const colors = [
    'bg-red-500 shadow-[0_0_6px_#ef4444]',
    'bg-amber-400 shadow-[0_0_6px_#fbbf24]',
    'bg-emerald-500 shadow-[0_0_6px_#10b981]',
  ]
  return colors[n % colors.length]
}

const toggleFestive = () => {
  isFestive.value = !isFestive.value
  if (isFestive.value) {
    nextTick(() => initSnow())
  } else {
    stopSnow()
  }
}

const stopSnow = () => {
  if (animationFrame) {
    cancelAnimationFrame(animationFrame)
    animationFrame = null
  }
}

const initSnow = () => {
  if (!import.meta.client) return
  stopSnow()
  const canvas = snowCanvas.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  const resize = () => {
    canvas.width = window.innerWidth
    canvas.height = window.innerHeight
  }
  resize()

  const particleCount = windowWidth.value < 768 ? 22 : 55
  particles = Array.from({ length: particleCount }, () => ({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    r: Math.random() * 1.6 + 0.6,
    sy: Math.random() * 0.7 + 0.25,
    sx: Math.random() * 0.4 - 0.2,
  }))

  const draw = () => {
    if (!isFestive.value) return
    if (visibility.value === 'visible') {
      ctx.clearRect(0, 0, canvas.width, canvas.height)
      ctx.fillStyle = colorMode.value === 'dark' ? 'rgba(255,255,255,0.75)' : 'rgba(100,116,139,0.5)'
      ctx.beginPath()
      for (let i = 0; i < particles.length; i++) {
        const p = particles[i]
        ctx.moveTo(p.x, p.y)
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2, true)
        p.y += p.sy
        p.x += p.sx
        if (p.y > canvas.height) {
          p.y = -2
          p.x = Math.random() * canvas.width
        }
      }
      ctx.fill()
    }
    animationFrame = requestAnimationFrame(draw)
  }
  draw()
}

const { data: discordData, refresh } = await useFetch(
  'https://api.lanyard.rest/v1/users/1147956655384956978',
  {
    transform: (res) => res?.data || null,
    server: false,
    lazy: true,
  }
)

let intervalId = null
onMounted(() => {
  if (isFestive.value) initSnow()
  intervalId = setInterval(() => {
    if (visibility.value === 'visible') refresh()
  }, 15000)
})

onUnmounted(() => {
  stopSnow()
  if (intervalId) clearInterval(intervalId)
})

const discordAvatarUrl = computed(() => {
  if (discordData.value?.discord_user?.avatar) {
    return `https://cdn.discordapp.com/avatars/${discordData.value.discord_user.id}/${discordData.value.discord_user.avatar}.webp?size=128`
  }
  return 'https://cdn.discordapp.com/avatars/1147956655384956978/a_ee458fb26071339fd1b73c49e0e15832.webp?size=128'
})

const statusColor = computed(() => {
  switch (discordData.value?.discord_status) {
    case 'online':
      return 'bg-emerald-500'
    case 'idle':
      return 'bg-amber-500'
    case 'dnd':
      return 'bg-rose-500'
    default:
      return 'bg-slate-400'
  }
})

const discordStatusText = computed(() => {
  const status = discordData.value?.discord_status
  if (!status) return 'Offline Matrix'
  return `${status.charAt(0).toUpperCase()}${status.slice(1)} Hub`
})

const skills = [
  { name: 'Nuxt / Vue', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nuxtjs/nuxtjs-original.svg' },
  { name: 'TypeScript', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg' },
  { name: 'Next.js', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg' },
  { name: 'React', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg' },
  { name: 'Node.js', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg' },
  { name: 'Tailwind', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original.svg' },
  { name: 'PostgreSQL', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg' },
  { name: 'MongoDB', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg' },
  { name: 'PHP', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg' },
  { name: 'Git', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg' },
]

useHead({
  htmlAttrs: { lang: 'en' },
  title: 'Dream41 | Full-Stack Developer Portfolio',
  meta: [
    { charset: 'utf-8' },
    { name: 'viewport', content: 'width=device-width, initial-scale=1' },
    { name: 'author', content: 'Dream41' },
    { name: 'robots', content: 'index, follow' },
    { name: 'theme-color', content: '#F43F5E' },
    {
      name: 'description',
      content: 'Premium portfolio of Dream41, a full-stack developer specializing in modern, scalable web applications, clean code, and high performance.',
    },
    { property: 'og:title', content: 'Dream41 | Full-Stack Developer Portfolio' },
    {
      property: 'og:description',
      content: 'Premium portfolio of Dream41, a full-stack developer specializing in modern, scalable web applications, clean code, and high performance.',
    },
    { property: 'og:type', content: 'website' },
    { property: 'og:url', content: 'https://dream41.dev' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:title', content: 'Dream41 | Full-Stack Developer' },
  ],
  link: [
    { rel: 'canonical', href: 'https://dream41.dev' },
    { rel: 'preconnect', href: 'https://cdn.jsdelivr.net', crossorigin: '' },
    { rel: 'preconnect', href: 'https://cdn.discordapp.com', crossorigin: '' },
    {
      rel: 'icon',
      type: 'image/png',
      href: 'https://cdn.discordapp.com/avatars/1147956655384956978/a_ee458fb26071339fd1b73c49e0e15832.png?size=64',
    },
  ],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'Person',
        name: 'Dream41',
        url: 'https://dream41.dev',
        jobTitle: 'Full-Stack Developer',
        sameAs: ['https://grafiklab.net'],
      }),
    },
  ],
})
</script>

<style>
.animate-marquee {
  animation: marquee 32s linear infinite;
}
@keyframes marquee {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}

.animate-twinkle {
  animation: twinkle 1.8s ease-in-out infinite alternate;
}
@keyframes twinkle {
  from {
    opacity: 0.35;
    transform: scale(0.85);
  }
  to {
    opacity: 1;
    transform: scale(1.15);
  }
}

@media (prefers-reduced-motion: reduce) {
  .animate-marquee,
  .animate-twinkle {
    animation: none;
  }
}

html {
  scroll-behavior: smooth;
  -webkit-font-smoothing: antialiased;
}
</style>