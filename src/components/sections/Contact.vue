<script setup>
import { computed, ref } from 'vue'
import { CheckCircle2, MessageCircle, Phone, Mail, Clock3 } from 'lucide-vue-next'

const tipos = [
  'Seguro Automotivo',
  'Seguro de Vida',
  'Seguro Residencial',
  'Seguro Empresarial',
  'Seguro Viagem',
  'Seguro de Condomínio',
  'Plano de Saúde',
  'Plano Odontológico',
  'Consórcio',
  'Outro / preciso de orientação',
]

const form = ref({ name: '', phone: '', email: '', tipo: '', message: '' })
const status = ref({ submitting: false, success: false })

const whatsappLink = computed(() => 'https://wa.me/5571991639695?text=Olá! Gostaria de solicitar uma cotação com a Proteção Corretora.')

const handleSubmit = async () => {
  status.value.submitting = true
  await new Promise((resolve) => setTimeout(resolve, 1200))
  status.value.submitting = false
  status.value.success = true
  form.value = { name: '', phone: '', email: '', tipo: '', message: '' }

  window.setTimeout(() => {
    status.value.success = false
  }, 5000)
}
</script>

<template>
  <section id="cotacao" class="relative overflow-hidden bg-[#F7F8F4] py-24 text-[#13281F] md:py-28">
    <div class="absolute inset-0 opacity-[0.05]" style="background-image: linear-gradient(rgba(19,40,31,.07) 1px, transparent 1px), linear-gradient(90deg, rgba(19,40,31,.07) 1px, transparent 1px); background-size: 48px 48px;" />

    <div id="contato" class="container relative z-10 mx-auto px-5 md:px-8">
      <div class="mx-auto max-w-3xl text-center">
        <div class="inline-flex items-center gap-2 rounded-full border border-[#6F8E43]/16 bg-white px-4 py-2 text-[11px] font-bold uppercase tracking-[0.22em] text-[#4F6F3C] shadow-sm">
          <span class="inline-block h-2 w-2 rounded-full bg-[#F2B705]" />
          Conversão com imagem premium
        </div>
        <h2 class="mt-6 text-3xl font-black leading-tight md:text-5xl">
          Um formulário que parece premium,
          <span class="text-[#4F6F3C]">mas converte com objetividade.</span>
        </h2>
        <p class="mt-6 text-base leading-8 text-[#13281F]/72 md:text-lg">
          Aqui o visual ajuda a vender confiança e o conteúdo conduz o usuário com clareza para a cotação.
        </p>
      </div>

      <div class="mx-auto mt-14 grid max-w-6xl gap-6 lg:grid-cols-[0.92fr_1.08fr]">
        <aside class="overflow-hidden rounded-[34px] border border-[#13281F]/8 bg-[linear-gradient(135deg,#13281F_0%,#1F3D2B_70%,#2E4A35_100%)] p-7 text-white shadow-[0_30px_90px_rgba(19,40,31,0.18)] md:p-8">
          <div class="inline-flex items-center gap-2 rounded-full border border-[#F2B705]/30 bg-white/[0.06] px-4 py-2 text-[11px] font-bold uppercase tracking-[0.22em] text-[#F2D16B]">
            <span class="inline-block h-2 w-2 rounded-full bg-[#F2B705]" />
            Atendimento rápido
          </div>

          <h3 class="mt-6 text-3xl font-black leading-tight">
            Solicite sua cotação com uma apresentação muito mais profissional.
          </h3>

          <p class="mt-5 text-sm leading-8 text-white/72">
            O objetivo é simples: fazer o visitante sentir confiança imediatamente e facilitar o contato com a corretora sem fricção.
          </p>

          <div class="mt-8 grid gap-4">
            <div class="flex items-start gap-4 rounded-2xl border border-white/10 bg-white/[0.05] px-5 py-4">
              <MessageCircle class="mt-0.5 h-5 w-5 shrink-0 text-[#F2D16B]" />
              <div>
                <p class="text-[11px] font-black uppercase tracking-[0.2em] text-[#F2D16B]">WhatsApp</p>
                <a :href="whatsappLink" target="_blank" rel="noopener noreferrer" class="mt-2 inline-block text-sm leading-7 text-white/74 transition hover:text-[#F2D16B]">
                  Iniciar atendimento agora
                </a>
              </div>
            </div>

            <div class="flex items-start gap-4 rounded-2xl border border-white/10 bg-white/[0.05] px-5 py-4">
              <Phone class="mt-0.5 h-5 w-5 shrink-0 text-[#F2D16B]" />
              <div>
                <p class="text-[11px] font-black uppercase tracking-[0.2em] text-[#F2D16B]">Telefone</p>
                <p class="mt-2 text-sm leading-7 text-white/74">(71) 99163-9695</p>
              </div>
            </div>

            <div class="flex items-start gap-4 rounded-2xl border border-white/10 bg-white/[0.05] px-5 py-4">
              <Mail class="mt-0.5 h-5 w-5 shrink-0 text-[#F2D16B]" />
              <div>
                <p class="text-[11px] font-black uppercase tracking-[0.2em] text-[#F2D16B]">E-mail</p>
                <p class="mt-2 text-sm leading-7 text-white/74">contato@protecaocorretora.com</p>
              </div>
            </div>

            <div class="flex items-start gap-4 rounded-2xl border border-white/10 bg-white/[0.05] px-5 py-4">
              <Clock3 class="mt-0.5 h-5 w-5 shrink-0 text-[#F2D16B]" />
              <div>
                <p class="text-[11px] font-black uppercase tracking-[0.2em] text-[#F2D16B]">Retorno</p>
                <p class="mt-2 text-sm leading-7 text-white/74">Atendimento em horário comercial com retorno rápido.</p>
              </div>
            </div>
          </div>
        </aside>

        <div class="rounded-[34px] border border-[#13281F]/8 bg-white p-7 shadow-[0_30px_90px_rgba(19,40,31,0.08)] md:p-8">
          <form class="grid gap-5" @submit.prevent="handleSubmit">
            <div class="grid gap-5 md:grid-cols-2">
              <div>
                <label for="name" class="mb-2 block text-[11px] font-black uppercase tracking-[0.2em] text-[#4F6F3C]">Nome</label>
                <input id="name" v-model="form.name" type="text" required class="field" placeholder="Seu nome" />
              </div>
              <div>
                <label for="phone" class="mb-2 block text-[11px] font-black uppercase tracking-[0.2em] text-[#4F6F3C]">Telefone</label>
                <input id="phone" v-model="form.phone" type="tel" required class="field" placeholder="(71) 99999-9999" />
              </div>
            </div>

            <div class="grid gap-5 md:grid-cols-2">
              <div>
                <label for="email" class="mb-2 block text-[11px] font-black uppercase tracking-[0.2em] text-[#4F6F3C]">E-mail</label>
                <input id="email" v-model="form.email" type="email" class="field" placeholder="voce@empresa.com" />
              </div>
              <div>
                <label for="tipo" class="mb-2 block text-[11px] font-black uppercase tracking-[0.2em] text-[#4F6F3C]">Tipo de seguro</label>
                <select id="tipo" v-model="form.tipo" class="field" required>
                  <option disabled value="">Selecione</option>
                  <option v-for="tipo in tipos" :key="tipo" :value="tipo">{{ tipo }}</option>
                </select>
              </div>
            </div>

            <div>
              <label for="message" class="mb-2 block text-[11px] font-black uppercase tracking-[0.2em] text-[#4F6F3C]">Mensagem</label>
              <textarea id="message" v-model="form.message" rows="5" class="field resize-none" placeholder="Conte brevemente o que você precisa proteger." />
            </div>

            <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
              <div v-if="status.success" class="inline-flex items-center gap-2 rounded-full border border-emerald-200 bg-emerald-50 px-4 py-2 text-sm font-medium text-emerald-700">
                <CheckCircle2 class="h-4 w-4" />
                Solicitação enviada com sucesso.
              </div>
              <div v-else class="text-sm text-[#13281F]/56">
                Preencha seus dados e solicite sua cotação sem compromisso.
              </div>

              <button
                type="submit"
                :disabled="status.submitting"
                class="inline-flex items-center justify-center rounded-full bg-[#F2B705] px-7 py-4 text-[11px] font-black uppercase tracking-[0.22em] text-[#13281F] transition-all duration-300 hover:-translate-y-0.5 hover:shadow-[0_16px_34px_rgba(242,183,5,0.24)] disabled:cursor-not-allowed disabled:opacity-70"
              >
                {{ status.submitting ? 'Enviando...' : 'Solicitar cotação' }}
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.field {
  width: 100%;
  border-radius: 1.15rem;
  border: 1px solid rgba(19, 40, 31, 0.1);
  background: #f9faf7;
  padding: 1rem 1rem;
  color: #13281f;
  outline: none;
  transition: border-color 0.22s ease, box-shadow 0.22s ease, background-color 0.22s ease;
}

.field:focus {
  border-color: rgba(242, 183, 5, 0.75);
  box-shadow: 0 0 0 4px rgba(242, 183, 5, 0.12);
  background: #fff;
}
</style>
