<script setup>
/*
  SEO: Seção de parceiros reforça autoridade e E-E-A-T (Expertise, Authority, Trust).
  Citar seguradoras conhecidas sinaliza ao Google que o negócio é legítimo e estabelecido.
  Os nomes das seguradoras também funcionam como keywords de cauda longa.
*/

const partners = [
  {
    name: 'Porto Seguro',
    category: 'Auto · Vida · Residencial',
    logo: 'P',   // substituir por <img> com logo real em produção
    color: '#003087',
  },
  {
    name: 'Bradesco Seguros',
    category: 'Saúde · Vida · Empresarial',
    logo: 'B',
    color: '#CC0000',
  },
  {
    name: 'SulAmérica',
    category: 'Saúde · Auto · Empresarial',
    logo: 'S',
    color: '#E30613',
  },
  {
    name: 'Allianz',
    category: 'Auto · Residencial · Viagem',
    logo: 'A',
    color: '#003781',
  },
  {
    name: 'Tokio Marine',
    category: 'Auto · Empresarial · Vida',
    logo: 'T',
    color: '#003087',
  },
  {
    name: 'Mapfre',
    category: 'Auto · Residencial · Viagem',
    logo: 'M',
    color: '#C8102E',
  },
  {
    name: 'HDI Seguros',
    category: 'Auto · Empresarial',
    logo: 'H',
    color: '#005CA9',
  },
  {
    name: 'Unimed',
    category: 'Plano de Saúde',
    logo: 'U',
    color: '#00843D',
  },
]

const destaques = [
  { value: '8+', label: 'seguradoras parceiras' },
  { value: 'AAA', label: 'rating das parceiras' },
  { value: '100%', label: 'regulamentadas SUSEP' },
]
</script>

<template>
  <!--
    SEO: "seguradoras parceiras Salvador" / "Porto Seguro Salvador" / "Bradesco Seguros Salvador"
    Nomes das seguradoras aumentam a relevância topical e o E-E-A-T da página.
  -->
  <section id="parceiros" class="py-24 relative overflow-hidden" style="background: #1E3A1A;">

    <!-- Textura diagonal suave -->
    <div class="absolute inset-0 opacity-[0.04] pointer-events-none"
      style="background-image: repeating-linear-gradient(
        -45deg,
        transparent,
        transparent 40px,
        #C9A84C 40px,
        #C9A84C 41px
      );">
    </div>

    <!-- Divisor topo -->
    <div class="absolute top-0 left-0 w-full h-px"
      style="background: linear-gradient(to right, transparent, rgba(201,168,76,0.35), transparent);">
    </div>

    <!-- Barra lateral dourada -->
    <div class="absolute left-0 top-0 h-full w-[3px]"
      style="background: linear-gradient(to bottom, transparent, #C9A84C 20%, #C9A84C 80%, transparent);">
    </div>

    <div class="container mx-auto px-6 md:px-12 relative z-10 max-w-7xl">

      <!-- Cabeçalho -->
      <div class="text-center max-w-2xl mx-auto mb-16">
        <div class="flex items-center justify-center gap-3 mb-4">
          <div class="w-8 h-px bg-[#C9A84C]"></div>
          <span class="text-[10px] font-bold tracking-[0.4em] uppercase text-[#C9A84C]">
            Empresas Parceiras
          </span>
          <div class="w-8 h-px bg-[#C9A84C]"></div>
        </div>

        <h2 class="font-bold text-4xl md:text-5xl mb-5 leading-tight text-white"
          style="font-family: 'Playfair Display', Georgia, serif;">
          As maiores seguradoras
          <span class="italic font-light text-[#C9A84C]"> do Brasil, ao seu lado.</span>
        </h2>

        <p class="text-base leading-relaxed text-white/55">
          Trabalhamos com um portfólio selecionado das seguradoras mais sólidas e regulamentadas do país — para que você tenha sempre a melhor cobertura pelo melhor preço.
        </p>
      </div>

      <!-- Stats de credibilidade -->
      <div class="grid grid-cols-3 gap-4 max-w-2xl mx-auto mb-16">
        <div v-for="d in destaques" :key="d.label"
          class="text-center border border-[#C9A84C]/20 p-5 bg-white/5">
          <p class="text-3xl font-bold text-[#C9A84C] leading-none mb-1"
            style="font-family: 'Playfair Display', Georgia, serif;">
            {{ d.value }}
          </p>
          <p class="text-[10px] uppercase tracking-[0.25em] font-semibold text-white/40">
            {{ d.label }}
          </p>
        </div>
      </div>

      <!-- Grid de logos dos parceiros -->
      <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-4 mb-16">
        <div
          v-for="partner in partners"
          :key="partner.name"
          class="group relative bg-white/5 border border-white/10 p-6 flex flex-col items-center justify-center gap-3
                 transition-all duration-400 hover:bg-white/10 hover:border-[#C9A84C]/40
                 hover:-translate-y-1 hover:shadow-[0_16px_40px_-10px_rgba(0,0,0,0.5)] cursor-default"
        >
          <!-- Glow hover -->
          <div class="absolute inset-0 opacity-0 group-hover:opacity-100 transition duration-400"
            style="background: radial-gradient(circle at top, rgba(201,168,76,0.08), transparent 70%);">
          </div>

          <!--
            Em produção: substituir este placeholder pela tag <img> real da seguradora.
            Ex: <img src="/images/parceiros/porto-seguro.svg" :alt="partner.name" class="h-10 object-contain" />
          -->
          <div class="relative z-10 w-14 h-14 flex items-center justify-center text-xl font-bold text-white border border-white/15 transition-all duration-300 group-hover:border-[#C9A84C] group-hover:text-[#C9A84C]"
            style="font-family: 'Playfair Display', Georgia, serif;">
            {{ partner.logo }}
          </div>

          <div class="relative z-10 text-center">
            <p class="text-sm font-bold text-white/85 tracking-wide">{{ partner.name }}</p>
            <p class="text-[10px] uppercase tracking-[0.2em] text-white/35 mt-1 font-medium">
              {{ partner.category }}
            </p>
          </div>
        </div>
      </div>

      <!-- Callout final -->
      <div class="border border-[#C9A84C]/20 bg-white/5 backdrop-blur-sm p-8 md:p-10 flex flex-col md:flex-row items-center justify-between gap-6">
        <div>
          <p class="text-white font-bold text-lg mb-1"
            style="font-family: 'Playfair Display', Georgia, serif;">
            Não sabe qual seguradora escolher?
          </p>
          <p class="text-white/50 text-sm leading-relaxed max-w-lg">
            Nossa equipe compara as opções disponíveis e apresenta as melhores coberturas para o seu perfil — sem custo adicional.
          </p>
        </div>
        <a href="#cotacao"
          class="shrink-0 px-8 py-3 text-[11px] font-bold tracking-[0.25em] uppercase text-[#1E3A1A] transition-all hover:shadow-[0_8px_24px_rgba(201,168,76,0.4)] hover:scale-105"
          style="background: #C9A84C;">
          Comparar Seguradoras →
        </a>
      </div>

    </div>
  </section>
</template>

<style scoped>
/* Animação suave de entrada dos cards */
.grid > div {
  animation: fadeUp 0.5s ease both;
}
.grid > div:nth-child(1)  { animation-delay: 0.05s; }
.grid > div:nth-child(2)  { animation-delay: 0.10s; }
.grid > div:nth-child(3)  { animation-delay: 0.15s; }
.grid > div:nth-child(4)  { animation-delay: 0.20s; }
.grid > div:nth-child(5)  { animation-delay: 0.25s; }
.grid > div:nth-child(6)  { animation-delay: 0.30s; }
.grid > div:nth-child(7)  { animation-delay: 0.35s; }
.grid > div:nth-child(8)  { animation-delay: 0.40s; }

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: translateY(0); }
}
</style>
