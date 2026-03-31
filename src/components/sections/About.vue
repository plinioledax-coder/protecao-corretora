<script setup>
import { Award, Users, Shield, TrendingUp } from 'lucide-vue-next'

const profile = {
  name: 'Adroaldo Mendonça Jr.',
  role: 'Corretor de Seguros · SUSEP',
  susep: 'SUSEP Nº XXXXXX',
  bio: [
    'A Proteção Corretora nasceu de uma inquietação: por que os clientes eram bem atendidos na contratação, mas abandonados na hora do sinistro?',
    'Fundada por Adroaldo Mendonça Jr., com experiência desde 1998 e formação pela FUNENSEG, a Proteção existe para ser diferente: presente em cada etapa, do primeiro contato à resolução de qualquer ocorrência.',
    'Hoje, somos referência em Salvador e região metropolitana em atendimento personalizado, com as melhores seguradoras do Brasil no nosso portfólio.',
  ],
  quote: 'Não vendemos apólices. Construímos a segurança que nossos clientes merecem.',
  diferenciais: [
    'Seguro Auto', 'Seguro de Vida', 'Seguro Residencial',
    'Seguro Empresarial', 'Seguro Viagem', 'Plano de Saúde',
    'Plano Odontológico', 'Consórcio', 'Seguro de Condomínio',
  ],
}

const stats = [
  { icon: TrendingUp, value: '+25', label: 'anos de mercado' },
  { icon: Users,     value: 'Milhares', label: 'de clientes protegidos' },
  { icon: Shield,    value: '9+', label: 'produtos disponíveis' },
  { icon: Award,     value: '100%', label: 'comprometimento' },
]
</script>

<template>
  <!--
    SEO: seção "Sobre" com texto rico em keywords:
    "corretora de seguros Salvador", "FUNENSEG", "SUSEP", "seguros personalizados"
  -->
  <section id="sobre" class="py-24 relative overflow-hidden" style="background: #F2F7F0;">

    <!-- Divisor topo -->
    <div class="absolute top-0 left-0 w-full h-px"
      style="background: linear-gradient(to right, transparent, #C9A84C40, transparent);">
    </div>

    <!-- Textura discreta de losangos -->
    <div class="absolute inset-0 opacity-[0.025] pointer-events-none"
      style="background-image: repeating-linear-gradient(45deg, #1E3A1A 0, #1E3A1A 1px, transparent 0, transparent 50%);
             background-size: 30px 30px;">
    </div>

    <div class="container mx-auto px-6 relative z-10">
      <div class="flex flex-col lg:flex-row gap-16 items-center justify-center">

        <!-- Coluna visual: stats + imagem placeholder -->
        <div class="w-full lg:w-2/5 max-w-md relative shrink-0">

          <!-- Grid de estatísticas empilhadas -->
          <div class="grid grid-cols-2 gap-4">
            <div v-for="stat in stats" :key="stat.label"
              class="group p-6 border border-[#1E3A1A]/10 bg-white transition-all duration-300 hover:border-[#C9A84C] hover:shadow-md flex flex-col gap-3">
              <component :is="stat.icon" class="w-6 h-6 text-[#C9A84C]" />
              <p class="text-3xl font-bold text-[#1E3A1A] leading-none"
                style="font-family: 'Playfair Display', Georgia, serif;">
                {{ stat.value }}
              </p>
              <p class="text-[11px] uppercase tracking-[0.2em] font-semibold text-[#1E3A1A]/45">
                {{ stat.label }}
              </p>
            </div>
          </div>

          <!-- Imagem do fundador ou escritório -->
          <div class="mt-4 relative group overflow-hidden" style="aspect-ratio: 16/9;">
            <img
              src="https://images.unsplash.com/photo-1521791136064-7986c2920216?auto=format&fit=crop&q=80&w=800"
              alt="Adroaldo Mendonça Jr. – Fundador da Proteção Corretora de Seguros em Salvador"
              class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
            />
            <div class="absolute inset-0"
              style="background: linear-gradient(to top, rgba(30,58,26,0.5), transparent 60%);">
            </div>
            <!-- Badge SUSEP -->
            <div class="absolute bottom-4 left-4 bg-[#1E3A1A]/90 backdrop-blur-sm border-l-2 border-[#C9A84C] px-4 py-2">
              <p class="text-[10px] font-bold tracking-[0.3em] uppercase text-white">Credenciado</p>
              <p class="text-[10px] uppercase tracking-wide text-[#C9A84C] mt-0.5">SUSEP · FUNENSEG</p>
            </div>
          </div>
        </div>

        <!-- Coluna de texto -->
        <div class="w-full lg:w-1/2 max-w-xl space-y-8">

          <div>
            <div class="flex items-center gap-3 mb-4">
              <div class="h-px w-10 bg-[#C9A84C]"></div>
              <span class="text-[#C9A84C] text-[10px] font-bold tracking-[0.4em] uppercase">Sobre a Empresa</span>
            </div>

            <h2 class="text-4xl lg:text-5xl font-bold mb-3 leading-tight text-[#1E3A1A]"
              style="font-family: 'Playfair Display', Georgia, serif;">
              Proteção Corretora
            </h2>

            <p class="text-sm tracking-[0.2em] uppercase font-semibold text-[#C9A84C]">
              {{ profile.role }} · Salvador, BA
            </p>
          </div>

          <!-- Bio com texto rico para SEO -->
          <div class="space-y-5 leading-relaxed text-base text-[#1E3A1A]/65">
            <p class="font-medium text-[#1E3A1A]">{{ profile.bio[0] }}</p>
            <p>{{ profile.bio[1] }}</p>
            <p>{{ profile.bio[2] }}</p>
          </div>

          <!-- Quote -->
          <div class="relative pl-6 py-4 border-l-2" style="border-color: rgba(201,168,76,0.35);">
            <p class="italic text-xl leading-relaxed text-[#1E3A1A]"
              style="font-family: 'Playfair Display', Georgia, serif;">
              "{{ profile.quote }}"
            </p>
            <p class="text-xs mt-2 font-semibold text-[#C9A84C] tracking-wider uppercase">
              — {{ profile.name }}, fundador
            </p>
          </div>

          <!-- Credencial -->
          <div class="inline-block px-4 py-2 border text-[10px] font-bold tracking-[0.3em] uppercase"
            style="border-color: rgba(30,58,26,0.15); color: rgba(30,58,26,0.5);">
            {{ profile.susep }}
          </div>

          <!-- Portfólio de seguros -->
          <div class="pt-2">
            <p class="text-[10px] font-bold uppercase tracking-[0.3em] mb-4 text-[#1E3A1A]/40">
              Nossos Produtos
            </p>
            <div class="flex flex-wrap gap-2">
              <span v-for="item in profile.diferenciais" :key="item"
                class="px-4 py-2 border text-xs font-semibold tracking-wider uppercase transition-all duration-300 cursor-default hover:bg-[#C9A84C] hover:text-white hover:border-[#C9A84C]"
                style="border-color: rgba(30,58,26,0.12); color: #1E3A1A;">
                {{ item }}
              </span>
            </div>
          </div>

        </div>
      </div>
    </div>
  </section>
</template>
