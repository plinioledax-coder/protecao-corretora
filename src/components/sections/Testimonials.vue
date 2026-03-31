<script setup>
import { Quote, Star } from 'lucide-vue-next'

const testimonials = [
  {
    id: 1,
    text: 'Quando bati meu carro, achei que ia ter dor de cabeça. A Proteção Corretora resolveu tudo em menos de 48h. Serviço impecável do início ao fim.',
    author: 'Carlos Henrique',
    role: 'Seguro Automotivo',
    image: 'https://images.unsplash.com/photo-1500648767791-00dcc994a43e?q=80&w=150&h=150&auto=format&fit=crop',
  },
  {
    id: 2,
    text: 'Já tentei contratar seguro em outros lugares e sempre me sentia perdido com tantos termos. Aqui me explicaram tudo com clareza. Recomendo demais!',
    author: 'Fernanda Rocha',
    role: 'Seguro Residencial',
    image: 'https://images.unsplash.com/photo-1580489944761-15a19d654956?q=80&w=150&h=150&auto=format&fit=crop',
  },
  {
    id: 3,
    text: 'Contratei o plano de saúde para toda minha empresa. O Adroaldo foi extremamente atencioso, encontrou a melhor opção pelo melhor custo-benefício.',
    author: 'Roberto Mendes',
    role: 'Plano de Saúde Empresarial',
    image: 'https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?q=80&w=150&h=150&auto=format&fit=crop',
  },
]
</script>

<template>
  <!--
    SEO: Depoimentos com schema.org Review implícito.
    Texto com variações de "corretora de seguros Salvador", "seguro auto", "plano de saúde"
  -->
  <section id="depoimentos" class="py-28 relative overflow-hidden" style="background: #1E3A1A;">

    <!-- Glow decorativo -->
    <div class="absolute top-[-10%] left-[-10%] w-[40%] h-[40%] rounded-full blur-[140px] opacity-15 pointer-events-none"
      style="background: #C9A84C;"></div>
    <div class="absolute bottom-[-10%] right-[-5%] w-[30%] h-[40%] rounded-full blur-[100px] opacity-10 pointer-events-none"
      style="background: #ffffff;"></div>

    <!-- Padrão de grade sutil -->
    <div class="absolute inset-0 opacity-[0.03] pointer-events-none"
      style="background-image: repeating-linear-gradient(0deg, transparent, transparent 60px, #C9A84C 60px, #C9A84C 61px),
             repeating-linear-gradient(90deg, transparent, transparent 60px, #C9A84C 60px, #C9A84C 61px);">
    </div>

    <div class="container mx-auto px-6 relative z-10">

      <!-- Cabeçalho -->
      <div class="text-center mb-20">
        <div class="flex items-center justify-center gap-3 mb-5">
          <div class="h-px w-10 bg-[#C9A84C]"></div>
          <span class="text-[#C9A84C] text-[10px] font-bold tracking-[0.4em] uppercase">Depoimentos</span>
          <div class="h-px w-10 bg-[#C9A84C]"></div>
        </div>

        <h2 class="text-4xl md:text-5xl font-bold text-white leading-tight"
          style="font-family: 'Playfair Display', Georgia, serif;">
          Quem escolheu a Proteção,
          <span class="italic font-light text-[#C9A84C]"> não se arrependeu.</span>
        </h2>

        <p class="mt-5 text-lg max-w-xl mx-auto text-white/55">
          Clientes reais que vivenciaram a diferença de ter uma corretora comprometida do lado deles.
        </p>
      </div>

      <!-- Cards -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">

        <div v-for="item in testimonials" :key="item.id"
          class="group p-8 bg-white/5 backdrop-blur-md border border-white/10 hover:border-[#C9A84C]/40 hover:-translate-y-1 hover:shadow-[0_20px_60px_-15px_rgba(0,0,0,0.6)] transition-all duration-500 flex flex-col relative overflow-hidden"
          itemscope itemtype="https://schema.org/Review">

          <!-- Glow hover -->
          <div class="absolute inset-0 opacity-0 group-hover:opacity-100 transition duration-500"
            style="background: radial-gradient(circle at top left, rgba(201,168,76,0.12), transparent 60%);">
          </div>

          <Quote class="absolute top-6 right-6 w-10 h-10 rotate-180 text-white/8" />

          <!-- Stars -->
          <div class="flex gap-1 mb-6">
            <Star v-for="n in 5" :key="n" class="w-4 h-4 text-[#C9A84C] fill-[#C9A84C]" />
          </div>

          <p class="text-base leading-relaxed mb-8 text-white/70 grow" itemprop="reviewBody">
            "{{ item.text }}"
          </p>

          <div class="flex items-center gap-4 pt-6 mt-auto border-t border-white/10">
            <img :src="item.image" :alt="item.author"
              class="w-12 h-12 object-cover border-2 border-white/20 group-hover:border-[#C9A84C] transition-colors"
              loading="lazy" />
            <div itemprop="author" itemscope itemtype="https://schema.org/Person">
              <p class="text-sm font-bold text-white tracking-wide" itemprop="name">{{ item.author }}</p>
              <span class="text-[10px] uppercase tracking-[0.2em] font-semibold text-[#C9A84C] block mt-0.5">
                {{ item.role }}
              </span>
            </div>
          </div>
        </div>

      </div>

      <!-- CTA -->
      <div class="text-center mt-16">
        <p class="text-white/45 text-sm mb-4">Quer ter a mesma experiência?</p>
        <a href="#cotacao"
          class="inline-block px-8 py-3 font-semibold tracking-wide text-[#1E3A1A] transition-all hover:scale-105 hover:shadow-[0_8px_24px_rgba(201,168,76,0.4)]"
          style="background: #C9A84C;">
          Solicitar Cotação Gratuita
        </a>
      </div>

    </div>
  </section>
</template>
