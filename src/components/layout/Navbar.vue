<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import { Menu, X } from 'lucide-vue-next'

const isScrolled = ref(false)
const isMenuOpen = ref(false)

const checkScroll = () => { isScrolled.value = window.scrollY > 40 }
const closeMenu = () => { isMenuOpen.value = false }

watch(isMenuOpen, (val) => {
  document.body.style.overflow = val ? 'hidden' : ''
})

onMounted(() => window.addEventListener('scroll', checkScroll))
onUnmounted(() => {
  window.removeEventListener('scroll', checkScroll)
  document.body.style.overflow = ''
})

const links = [
  { label: 'Sobre', href: '#sobre' },
  { label: 'Serviços', href: '#servicos' },
  { label: 'Parceiros', href: '#parceiros' },
  { label: 'Depoimentos', href: '#depoimentos' },
  { label: 'Localização', href: '#localizacao' },
  { label: 'Contato', href: '#contato' },
]
</script>

<template>
  <!-- SEO: nav com role semântico e aria-label -->
  <nav role="navigation" aria-label="Navegação principal – Proteção Corretora de Seguros"
    class="fixed top-0 left-0 right-0 z-50 transition-all duration-400" :class="isScrolled || isMenuOpen
      ? 'py-3 bg-[#1E3A1A] border-b border-[#C9A84C]/20 shadow-lg'
      : 'py-5 bg-transparent border-none'">
    <div class="container mx-auto px-8 flex items-center justify-between">

      <!-- Logo -->
      <a href="/" @click="closeMenu" class="flex items-center gap-3 z-50"
        aria-label="Proteção Corretora – página inicial">
        <img src="/images/protecao.png" alt="Proteção Corretora de Seguros" class="h-8 md:h-10 object-contain" />
      </a>

      <!-- Desktop links -->
      <div class="hidden md:flex items-center gap-8">
        <a v-for="link in links" :key="link.label" :href="link.href"
          class="nav-link text-[11px] font-semibold tracking-[0.2em] uppercase transition-colors duration-300 text-white/70 hover:text-[#C9A84C]">
          {{ link.label }}
        </a>

        <a href="#cotacao"
          class="px-6 py-2.5 text-[10px] font-bold tracking-[0.25em] uppercase text-[#1E3A1A] transition-all duration-300 hover:shadow-[0_4px_20px_rgba(201,168,76,0.5)] hover:-translate-y-px"
          style="background: #C9A84C;">
          Solicitar Cotação
        </a>
      </div>

      <!-- Mobile burger -->
      <button @click="isMenuOpen = !isMenuOpen" class="md:hidden z-50 transition-colors duration-300 focus:outline-none"
        :style="isMenuOpen ? 'color: #C9A84C;' : 'color: white;'"
        :aria-label="isMenuOpen ? 'Fechar menu' : 'Abrir menu'">
        <X v-if="isMenuOpen" class="w-6 h-6" />
        <Menu v-else class="w-6 h-6" />
      </button>
    </div>

    <!-- Mobile overlay -->
    <Transition name="menu">
      <div v-if="isMenuOpen" class="fixed inset-0 z-40 flex flex-col justify-center items-center bg-[#1E3A1A]">

        <div class="absolute left-0 top-0 h-full w-[3px]"
          style="background: linear-gradient(to bottom, transparent, #C9A84C 20%, #C9A84C 80%, transparent);">
        </div>

        <div class="text-center space-y-8">
          <div class="mb-10 flex flex-col items-center gap-3">
            <svg viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-12 h-12">
              <path d="M20 2L4 9v12c0 8 7 15.4 16 18 9-2.6 16-10 16-18V9L20 2z" fill="#C9A84C" opacity="0.2" />
              <path d="M20 4L6 10.5V21c0 7.5 6.2 14 14 16.5C27.8 35 34 28.5 34 21V10.5L20 4z" stroke="#C9A84C"
                stroke-width="1.5" fill="none" />
              <path d="M14 20l4 4 8-8" stroke="#C9A84C" stroke-width="2" stroke-linecap="round"
                stroke-linejoin="round" />
            </svg>
            <span class="text-3xl font-bold tracking-widest text-white"
              style="font-family: 'Playfair Display', Georgia, serif;">Proteção</span>
            <p class="text-[9px] tracking-[0.4em] uppercase" style="color: #C9A84C;">Corretora de Seguros</p>
          </div>

          <div class="flex flex-col gap-6">
            <a v-for="link in links" :key="link.label" :href="link.href" @click="closeMenu"
              class="text-2xl font-light tracking-[0.15em] uppercase transition-colors duration-200 text-white/70 hover:text-[#C9A84C]"
              style="font-family: 'Playfair Display', Georgia, serif;">
              {{ link.label }}
            </a>

            <a href="#cotacao" @click="closeMenu"
              class="mt-4 inline-block px-10 py-3 text-sm font-bold tracking-[0.3em] uppercase text-[#1E3A1A] transition-all duration-300"
              style="background: #C9A84C;">
              Solicitar Cotação
            </a>
          </div>
        </div>

        <div class="absolute bottom-8 text-[9px] uppercase tracking-[0.4em] text-white/25">
          SUSEP · Proteção Corretora de Seguros
        </div>
      </div>
    </Transition>
  </nav>
</template>

<style scoped>
.nav-link {
  position: relative;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -3px;
  left: 0;
  width: 0;
  height: 1.5px;
  background: #C9A84C;
  transition: width 0.28s ease;
}

.nav-link:hover::after {
  width: 100%;
}

.menu-enter-active,
.menu-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}

.menu-enter-from,
.menu-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>
