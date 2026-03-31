<script setup>
import { Car, HeartPulse, Home, Briefcase, Plane, Building2, Smile, PiggyBank, CheckCircle2 } from 'lucide-vue-next'

const services = [
  {
    id: 'auto',
    title: 'Seguro Automotivo',
    desc: 'Proteção completa para seu veículo contra colisão, roubo, furto, terceiros e assistência 24h em todo o Brasil.',
    icon: Car,
    gridClass: 'md:col-span-2 md:row-span-2 order-0',
    bgClass: '',
    dark: true,
    keyword: 'seguro auto salvador',
  },
  {
    id: 'vida',
    title: 'Seguro de Vida',
    desc: 'Proteção financeira para você e sua família nos momentos mais difíceis.',
    icon: HeartPulse,
    gridClass: 'col-span-1 order-1',
    dark: false,
  },
  {
    id: 'residencial',
    title: 'Seguro Residencial',
    desc: 'Sua casa protegida contra incêndio, roubo, danos elétricos e muito mais.',
    icon: Home,
    gridClass: 'col-span-1 order-2',
    dark: false,
    accent: true,
  },
  {
    id: 'empresarial',
    title: 'Seguro Empresarial',
    desc: 'Cobertura sob medida para proteger o patrimônio e a operação do seu negócio.',
    icon: Briefcase,
    gridClass: 'col-span-1 order-3',
    dark: false,
  },
  {
    id: 'viagem',
    title: 'Seguro Viagem',
    desc: 'Viaje tranquilo com assistência médica, cancelamento e extravio de bagagem.',
    icon: Plane,
    gridClass: 'col-span-1 order-4',
    dark: false,
  },
  {
    id: 'condominio',
    title: 'Seguro Condomínio',
    desc: 'Cobertura completa para condomínios residenciais e comerciais.',
    icon: Building2,
    gridClass: 'col-span-1 order-5',
    dark: true,
    mini: true,
  },
  {
    id: 'saude',
    title: 'Plano de Saúde',
    desc: 'Os melhores planos de saúde individuais, familiares e empresariais.',
    icon: HeartPulse,
    gridClass: 'col-span-1 order-6',
    dark: false,
    green: true,
  },
  {
    id: 'odonto',
    title: 'Plano Odontológico',
    desc: 'Cuide do sorriso da família com planos odontológicos acessíveis.',
    icon: Smile,
    gridClass: 'col-span-1 order-7',
    dark: false,
  },
  {
    id: 'consorcio',
    title: 'Consórcio',
    desc: 'Realize seus sonhos com planejamento: imóveis, veículos e muito mais.',
    icon: PiggyBank,
    gridClass: 'col-span-1 order-8',
    dark: false,
  },
]

const diferenciais = [
  'Cotação gratuita e sem compromisso',
  'Parceiros com as maiores seguradoras do Brasil',
  'Atendimento durante todo o período da apólice',
  'Suporte ágil em caso de sinistro',
]
</script>

<template>
  <!--
    SEO: section com id e heading rico em keywords
    "seguro auto Salvador", "plano de saúde", "corretora de seguros"
  -->
  <section id="servicos" class="py-24 relative overflow-hidden" style="background: #F2F7F0;">

    <!-- Glow suave -->
    <div class="absolute top-[-5%] left-[-8%] w-[35%] h-[45%] rounded-full blur-[140px] opacity-20 pointer-events-none"
      style="background: #C9A84C;"></div>
    <div class="absolute bottom-[-5%] right-[-5%] w-[25%] h-[40%] rounded-full blur-[120px] opacity-10 pointer-events-none"
      style="background: #1E3A1A;"></div>

    <div class="container mx-auto px-6 md:px-12 relative z-10 max-w-7xl">

      <!-- Cabeçalho -->
      <div class="text-center max-w-2xl mx-auto mb-16">
        <div class="flex items-center justify-center gap-3 mb-4">
          <div class="w-8 h-px bg-[#C9A84C]"></div>
          <span class="text-[10px] font-bold tracking-[0.4em] uppercase text-[#C9A84C]">
            Coberturas & Produtos
          </span>
          <div class="w-8 h-px bg-[#C9A84C]"></div>
        </div>

        <h2 class="font-bold text-4xl md:text-5xl mb-6 leading-tight text-[#1E3A1A]"
          style="font-family: 'Playfair Display', Georgia, serif;">
          Proteção para cada etapa
          <span class="italic font-light text-[#C9A84C]"> da sua vida.</span>
        </h2>

        <p class="text-base leading-relaxed text-[#1E3A1A]/60">
          Da proteção do seu carro à saúde da sua família — trabalhamos com as melhores seguradoras para encontrar o plano ideal para você.
        </p>
      </div>

      <!-- Bento Grid de serviços -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 auto-rows-[minmax(160px,auto)] gap-4 md:gap-5 mb-12">

        <div v-for="service in services" :key="service.id"
          class="group cursor-default rounded-none p-7 flex flex-col justify-between transition-all duration-500 hover:-translate-y-1 relative overflow-hidden border"
          :class="[
            service.gridClass,
            service.dark && !service.mini   ? 'bg-[#1E3A1A] text-white border-transparent hover:shadow-[0_20px_50px_-10px_rgba(30,58,26,0.35)]' :
            service.accent                  ? 'bg-[#C9A84C] text-[#1E3A1A] border-transparent hover:shadow-[0_20px_50px_-10px_rgba(201,168,76,0.3)]' :
            service.mini                    ? 'bg-[#1E3A1A] text-white border-transparent' :
            service.green                   ? 'bg-white border-[#1E3A1A]/08 hover:border-[#C9A84C] hover:shadow-md' :
                                              'bg-white border-[#1E3A1A]/08 hover:border-[#C9A84C] hover:shadow-md'
          ]">

          <!-- Hover glow para dark cards -->
          <div v-if="service.dark && !service.mini"
            class="absolute inset-0 opacity-0 group-hover:opacity-100 transition duration-500"
            style="background: radial-gradient(circle at top left, rgba(201,168,76,0.12), transparent 60%);">
          </div>

          <div class="relative z-10">
            <!-- Ícone -->
            <div class="w-12 h-12 flex items-center justify-center mb-5 transition-transform duration-500 group-hover:scale-110 group-hover:rotate-6"
              :class="[
                service.dark && !service.mini ? 'bg-white/10 text-[#C9A84C]' :
                service.accent               ? 'bg-[#1E3A1A]/15 text-[#1E3A1A]' :
                                               'bg-[#F2F7F0] text-[#C9A84C]'
              ]">
              <component :is="service.icon" class="w-5 h-5" />
            </div>

            <h3 class="text-xl font-bold mb-2 tracking-tight"
              :style="service.id === 'auto' ? 'font-family: \'Playfair Display\', Georgia, serif; font-size: 2rem;' : ''"
              :class="service.dark || service.mini ? 'text-white' : service.accent ? 'text-[#1E3A1A]' : 'text-[#1E3A1A]'">
              {{ service.title }}
            </h3>

            <p class="text-sm leading-relaxed font-medium"
              :class="service.dark || service.mini ? 'text-white/70' : service.accent ? 'text-[#1E3A1A]/75' : 'text-[#1E3A1A]/60'">
              {{ service.desc }}
            </p>
          </div>

          <!-- CTA dentro do card principal -->
          <div v-if="service.id === 'auto'" class="relative z-10 mt-8 flex justify-between items-center">
            <a href="#cotacao" class="text-sm text-white/60 hover:text-[#C9A84C] transition-colors">Solicitar cotação</a>
            <div class="w-10 h-10 flex items-center justify-center text-[#1E3A1A] transition-transform duration-300 group-hover:translate-x-2"
              style="background: #C9A84C;">
              →
            </div>
          </div>

        </div>
      </div>

      <!-- CTA central -->
      <div class="text-center mb-16">
        <a href="#cotacao"
          class="inline-block px-10 py-4 font-bold uppercase tracking-[0.25em] text-xs text-[#1E3A1A] transition-all duration-300 hover:scale-105 hover:shadow-[0_8px_28px_rgba(201,168,76,0.4)]"
          style="background: #C9A84C;">
          Solicitar Cotação Gratuita
        </a>
      </div>

      <!-- Diferenciais -->
      <div class="bg-white border border-[#1E3A1A]/08 p-8 md:p-10 flex flex-col lg:flex-row items-center justify-between gap-8">
        <div class="lg:w-1/3 text-center lg:text-left">
          <h3 class="text-xl font-bold text-[#1E3A1A]" style="font-family: 'Playfair Display', Georgia, serif;">
            Por que escolher a Proteção?
          </h3>
          <p class="text-xs mt-2 text-[#1E3A1A]/45">
            25 anos de comprometimento com quem confia em nós.
          </p>
        </div>

        <div class="lg:w-2/3 w-full grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div v-for="diff in diferenciais" :key="diff"
            class="flex items-center gap-3 p-4 bg-[#F2F7F0] border border-transparent transition-all hover:border-[#C9A84C] hover:scale-[1.02]">
            <CheckCircle2 class="w-5 h-5 shrink-0 text-[#C9A84C]" />
            <p class="text-sm font-semibold text-[#1E3A1A]">{{ diff }}</p>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>
