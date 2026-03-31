<script setup>
import { MapPin, Clock, Phone, Car, Mail } from 'lucide-vue-next'

/*
  SEO: Dados NAP (Name, Address, Phone) consistentes em toda a página
  para Google Meu Negócio e schema.org LocalBusiness
*/
const info = {
  address: 'Salvador – BA',
  cep: 'Região Metropolitana',
  phone: '(71) 99163-9695',
  email: 'contato@protecaocorretora.com',
  hours: [
    { day: 'Segunda a Sexta', time: '08h às 18h' },
    { day: 'Sábado', time: '08h às 12h' },
    { day: 'Domingo', time: 'Fechado' },
  ],
  mapSrc: 'https://maps.google.com/maps?q=Salvador,+Bahia,+Brazil&t=&z=13&ie=UTF8&iwloc=&output=embed',
}
</script>

<template>
  <!--
    SEO: Dados locais visíveis para crawlers (NAP).
    Marcar com itemscope schema.org/LocalBusiness no layout pai em Nuxt.
  -->
  <section id="localizacao" class="relative overflow-hidden" style="background: #F2F7F0;">

    <div class="absolute top-0 left-0 right-0 h-px"
      style="background: linear-gradient(to right, transparent, rgba(201,168,76,0.35), transparent);">
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-2">

      <!-- Painel de informações -->
      <div class="relative flex flex-col justify-center px-8 md:px-14 py-14 z-10">

        <div class="absolute left-0 top-0 h-full w-[3px]"
          style="background: linear-gradient(to bottom, transparent, #C9A84C 20%, #C9A84C 80%, transparent);">
        </div>

        <div class="flex items-center gap-3 mb-4">
          <div class="w-6 h-px bg-[#C9A84C]"></div>
          <span class="text-[10px] font-bold tracking-[0.45em] uppercase text-[#C9A84C]">
            Onde estamos
          </span>
        </div>

        <h2 class="font-bold mb-3 leading-tight text-[#1E3A1A]"
          style="font-family: 'Playfair Display', Georgia, serif; font-size: clamp(1.75rem, 3.5vw, 2.5rem);">
          Atendemos em Salvador<br>e região metropolitana.
        </h2>
        <p class="text-sm leading-relaxed mb-8 max-w-sm text-[#1E3A1A]/60">
          Consulta presencial ou online — do jeito que for mais cômodo para você. Nossa equipe está disponível para atender em todo o território baiano.
        </p>

        <!-- Endereço -->
        <div class="flex items-start gap-4 mb-5 pb-5 border-b border-[#1E3A1A]/08">
          <div class="w-9 h-9 flex items-center justify-center flex-shrink-0 bg-[#C9A84C]/10">
            <MapPin class="w-4 h-4 text-[#C9A84C]" />
          </div>
          <div>
            <p class="text-[10px] font-bold uppercase tracking-[0.3em] mb-1 text-[#1E3A1A]/40">Localização</p>
            <p class="text-sm font-semibold text-[#1E3A1A]" itemprop="address">{{ info.address }}</p>
            <p class="text-xs mt-0.5 text-[#1E3A1A]/45">{{ info.cep }}</p>
          </div>
        </div>

        <!-- Horários -->
        <div class="flex items-start gap-4 mb-5 pb-5 border-b border-[#1E3A1A]/08">
          <div class="w-9 h-9 flex items-center justify-center flex-shrink-0 bg-[#C9A84C]/10">
            <Clock class="w-4 h-4 text-[#C9A84C]" />
          </div>
          <div class="w-full">
            <p class="text-[10px] font-bold uppercase tracking-[0.3em] mb-2 text-[#1E3A1A]/40">Horários de Atendimento</p>
            <div class="space-y-1">
              <div v-for="h in info.hours" :key="h.day"
                class="flex items-center justify-between text-sm"
                :class="h.day === 'Domingo' ? 'text-[#1E3A1A]/30' : 'text-[#1E3A1A]'">
                <span class="font-medium">{{ h.day }}</span>
                <span class="font-semibold">{{ h.time }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Contatos rápidos -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
          <div class="flex items-start gap-3">
            <div class="w-9 h-9 flex items-center justify-center flex-shrink-0 bg-[#C9A84C]/10">
              <Phone class="w-4 h-4 text-[#C9A84C]" />
            </div>
            <div>
              <p class="text-[10px] font-bold uppercase tracking-[0.3em] mb-1 text-[#1E3A1A]/40">Telefone / WhatsApp</p>
              <a :href="`https://wa.me/5571991639695`" target="_blank"
                class="text-sm font-semibold text-[#1E3A1A] transition-colors hover:text-[#C9A84C]" itemprop="telephone">
                {{ info.phone }}
              </a>
            </div>
          </div>

          <div class="flex items-start gap-3">
            <div class="w-9 h-9 flex items-center justify-center flex-shrink-0 bg-[#C9A84C]/10">
              <Mail class="w-4 h-4 text-[#C9A84C]" />
            </div>
            <div>
              <p class="text-[10px] font-bold uppercase tracking-[0.3em] mb-1 text-[#1E3A1A]/40">E-mail</p>
              <a :href="`mailto:${info.email}`"
                class="text-xs text-[#1E3A1A]/60 transition-colors hover:text-[#C9A84C] break-all">
                {{ info.email }}
              </a>
            </div>
          </div>
        </div>

        <div class="mt-8">
          <a href="https://www.google.com/maps/search/?api=1&query=Salvador+Bahia+Brasil"
            target="_blank"
            class="inline-flex items-center gap-2.5 px-6 py-3 text-[11px] font-bold tracking-[0.25em] uppercase text-[#1E3A1A] transition-all duration-300 hover:-translate-y-0.5 hover:shadow-[0_6px_20px_rgba(201,168,76,0.4)]"
            style="background: #C9A84C;" rel="noopener noreferrer">
            <MapPin class="w-3.5 h-3.5" />
            Abrir no Google Maps
          </a>
        </div>

      </div>

      <!-- Mapa -->
      <div class="relative min-h-[350px] lg:min-h-full">
        <iframe
          :src="info.mapSrc"
          class="absolute inset-0 w-full h-full border-0"
          allowfullscreen
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
          title="Localização da Proteção Corretora de Seguros – Salvador, BA"
          aria-label="Mapa de localização da Proteção Corretora em Salvador">
        </iframe>

        <div class="absolute top-4 right-4 z-10 bg-[#1E3A1A] px-4 py-2.5 shadow-md flex items-center gap-2.5 border-l-2 border-[#C9A84C]">
          <div class="w-2 h-2 flex-shrink-0 bg-[#C9A84C]"></div>
          <span class="text-[10px] font-bold uppercase tracking-wider text-white">
            Proteção Corretora
          </span>
        </div>
      </div>

    </div>
  </section>
</template>
