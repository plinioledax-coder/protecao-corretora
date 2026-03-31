<script setup>
import { ref, onMounted } from 'vue'
import { ArrowRight, ChevronDown, Shield, Star, Award } from 'lucide-vue-next'

const scrollTo = (id) => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}

const loaded = ref(false)
onMounted(() => {
  setTimeout(() => { loaded.value = true }, 100)
})
</script>

<template>
  <!--
    SEO: H1 com keyword principal "corretora de seguros em Salvador"
    Hero com schema.org LocalBusiness implícito via conteúdo semântico
  -->
  <header class="relative w-full min-h-screen overflow-hidden">

    <!-- Imagem de fundo: cidade / proteção / profissional -->
    <div class="absolute inset-0 z-0">
      <img src="https://images.unsplash.com/photo-1600880292203-757bb62b4baf?auto=format&fit=crop&q=80&w=1800"
        alt="Corretor de seguros profissional atendendo cliente em Salvador"
        class="w-full h-full object-cover object-center" loading="eager" fetchpriority="high" />

      <!-- Overlay em gradiente verde-escuro direcional (cor da logo) -->
      <div class="absolute inset-0" style="background: linear-gradient(
          110deg,
          rgba(30,58,26,0.97) 0%,
          rgba(30,58,26,0.93) 28%,
          rgba(30,58,26,0.72) 55%,
          rgba(30,58,26,0.18) 80%,
          rgba(30,58,26,0.04) 100%
        );">
      </div>

      <!-- Textura sutil de grade diagonal -->
      <div class="absolute inset-0 opacity-[0.03] pointer-events-none"
        style="background-image: repeating-linear-gradient(45deg, transparent, transparent 60px, #C9A84C 60px, #C9A84C 61px);">
      </div>
    </div>

    <!-- Barra lateral dourada -->
    <div class="absolute left-0 top-0 h-full w-[3px] z-20"
      style="background: linear-gradient(to bottom, transparent, #C9A84C 15%, #C9A84C 85%, transparent);">
    </div>

    <!-- Conteúdo principal -->
    <div class="relative z-10 min-h-screen flex flex-col justify-center px-10 md:px-20 lg:px-28 pt-28 pb-20">
      <div class="max-w-xl tracking-tight" :class="loaded ? 'content-in' : 'content-out'">

        <!-- Tag SEO-friendly / breadcrumb visual -->
        <div class="tag flex items-center gap-3 mb-7">
          <div class="w-6 h-px bg-[#C9A84C]"></div>
          <span class="text-[10px] font-bold tracking-[0.45em] uppercase text-[#C9A84C]">
            Salvador · BA — Corretora SUSEP
          </span>
        </div>

        <!-- H1 – palavra-chave principal no início -->
        <h1 class="headline font-bold mb-6 leading-[1.06] text-white"
          style="font-family: 'Playfair Display', Georgia, serif; font-size: clamp(2.4rem, 5vw, 4.6rem);">
          Seguros que<br>
          <span class="italic font-light" style="color: #C9A84C;">realmente protegem.</span>
        </h1>

        <!-- Subtítulo com palavras-chave secundárias -->
        <p class="subtitle text-base lg:text-lg leading-relaxed mb-10 max-w-md text-white/65">
          Corretora de seguros em Salvador com mais de 25 anos de experiência — seguro auto, vida, residencial,
          empresarial, viagem, saúde e consórcio.
        </p>

        <!-- CTAs -->
        <div class="ctas flex flex-wrap gap-4 mb-10">

          <!-- CTA primário: conversão principal -->
          <a href="#cotacao"
            class="group flex items-center gap-3 px-9 py-4 text-[11px] font-bold tracking-[0.25em] uppercase text-[#1E3A1A] transition-all duration-300 hover:-translate-y-1 hover:scale-[1.02] hover:shadow-[0_8px_28px_rgba(201,168,76,0.42)]"
            style="background:#C9A84C; box-shadow:0 6px 24px rgba(201,168,76,0.28);">
            Solicitar Cotação Grátis
            <ArrowRight class="w-4 h-4 group-hover:translate-x-1.5 transition-transform" />
          </a>

          <!-- CTA secundário: engajamento -->
          <a href="#servicos"
            class="px-8 py-4 text-[11px] font-bold tracking-[0.25em] uppercase transition-all duration-300 border text-white/80 hover:border-[#C9A84C] hover:text-[#C9A84C]"
            style="border-color: rgba(255,255,255,0.2);">
            Ver Coberturas
          </a>
        </div>

        <!-- Trust badges -->
        <div class="badges flex flex-wrap gap-4 pt-8 border-t" style="border-color: rgba(255,255,255,0.1);">
          <div v-for="b in ['+25 anos de mercado', 'Credenciado SUSEP', 'Atendimento personalizado']" :key="b"
            class="flex items-center gap-2 px-3 py-2 rounded-md bg-white/10 backdrop-blur-sm border border-white/15">
            <div class="w-1.5 h-1.5 rounded-full bg-[#C9A84C]"></div>
            <span class="text-[11px] font-semibold text-white/90">{{ b }}</span>
          </div>
        </div>

      </div>
    </div>

    <!-- Cartões flutuantes de estatísticas (social proof) -->
    <div class="absolute bottom-24 right-12 z-20 hidden lg:flex flex-col gap-4 stat-float">

      <!-- Card 1 -->
      <div class="bg-[#1E3A1A]/75 backdrop-blur-md border border-white/10 p-5 flex items-center gap-4"
        style="min-width: 220px; border-left: 3px solid #C9A84C; box-shadow: 0 8px 30px rgba(0,0,0,0.25);">
        <Award class="w-8 h-8 text-[#C9A84C] shrink-0" />
        <div>
          <p class="text-2xl font-bold text-white leading-none"
            style="font-family: 'Playfair Display', Georgia, serif;">
            +25
          </p>
          <p class="text-[10px] uppercase tracking-[0.2em] text-white/70 mt-1">
            Anos de experiência
          </p>
        </div>
      </div>

      <!-- Card 2 -->
      <div class="bg-[#1E3A1A]/75 backdrop-blur-md border border-white/10 p-5 flex items-center gap-4"
        style="min-width: 220px; border-left: 3px solid #C9A84C; box-shadow: 0 8px 30px rgba(0,0,0,0.25);">
        <Shield class="w-8 h-8 text-[#C9A84C] shrink-0" />
        <div>
          <p class="text-2xl font-bold text-white leading-none"
            style="font-family: 'Playfair Display', Georgia, serif;">
            9+
          </p>
          <p class="text-[10px] uppercase tracking-[0.2em] text-white/70 mt-1">
            Tipos de seguros
          </p>
        </div>
      </div>

    </div>

    <!-- Scroll hint -->
    <button @click="scrollTo('sobre')"
      class="absolute bottom-7 left-1/2 -translate-x-1/2 z-20 flex flex-col items-center gap-1 opacity-40 hover:opacity-100 transition-opacity"
      aria-label="Role para conhecer mais">
      <span class="text-[9px] tracking-[0.4em] uppercase text-white">Conheça</span>
      <ChevronDown class="w-4 h-4 animate-bounce text-[#C9A84C]" />
    </button>

  </header>
</template>

<style scoped>
.content-out .tag,
.content-out .headline,
.content-out .subtitle,
.content-out .ctas,
.content-out .badges {
  opacity: 0;
  transform: translateY(20px);
}

.content-in .tag,
.content-in .headline,
.content-in .subtitle,
.content-in .ctas,
.content-in .badges {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 0.65s ease, transform 0.65s ease;
}

.content-in .tag {
  transition-delay: 0.05s;
}

.content-in .headline {
  transition-delay: 0.18s;
}

.content-in .subtitle {
  transition-delay: 0.32s;
}

.content-in .ctas {
  transition-delay: 0.46s;
}

.content-in .badges {
  transition-delay: 0.60s;
}

.stat-float {
  animation: floatUp 0.7s 0.85s ease both;
}

@keyframes floatUp {
  from {
    opacity: 0;
    transform: translateY(14px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
