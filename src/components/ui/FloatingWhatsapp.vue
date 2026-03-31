<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { MessageCircleMore } from 'lucide-vue-next'

const visible = ref(false)

const link = computed(() => 'https://wa.me/5571991639695?text=Olá! Visitei o site da Proteção Corretora e gostaria de solicitar uma cotação.')

const handleScroll = () => {
  visible.value = window.scrollY > 160
}

onMounted(() => {
  handleScroll()
  window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <Transition name="whatsapp-float">
    <a
      v-if="visible"
      :href="link"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Falar com a Proteção Corretora no WhatsApp"
      class="group fixed bottom-6 right-6 z-50 inline-flex items-center gap-3 rounded-full border border-[#1F3D2B]/10 bg-white px-4 py-3 text-[#13281F] shadow-[0_18px_45px_rgba(0,0,0,0.16)] transition-all duration-300 hover:-translate-y-1 hover:shadow-[0_24px_60px_rgba(0,0,0,0.22)]"
    >
      <span class="inline-flex h-12 w-12 items-center justify-center rounded-full bg-[linear-gradient(135deg,#1F3D2B_0%,#4F6F3C_100%)] text-white shadow-[0_14px_26px_rgba(31,61,43,0.24)]">
        <MessageCircleMore class="h-6 w-6" />
      </span>

      <span class="hidden pr-2 text-left sm:block">
        <span class="block text-[10px] font-black uppercase tracking-[0.22em] text-[#4F6F3C]">Atendimento rápido</span>
        <span class="mt-1 block text-sm font-semibold text-[#13281F]">Fale no WhatsApp</span>
      </span>
    </a>
  </Transition>
</template>

<style scoped>
.whatsapp-float-enter-active,
.whatsapp-float-leave-active {
  transition: all 0.28s ease;
}

.whatsapp-float-enter-from,
.whatsapp-float-leave-to {
  opacity: 0;
  transform: translateY(16px) scale(0.96);
}
</style>
