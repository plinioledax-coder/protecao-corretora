<script setup>
import { ArrowUpRight, Instagram, Facebook, MessageCircle, MapPin, Mail, Phone } from 'lucide-vue-next'

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <footer class="relative overflow-hidden border-t border-white/10 bg-[#0E1C15] text-white">
    <div class="absolute inset-0 opacity-[0.05]" style="background-image: linear-gradient(rgba(255,255,255,.08) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,.08) 1px, transparent 1px); background-size: 42px 42px;" />

    <div class="container relative z-10 mx-auto px-5 py-16 md:px-8">
      <div class="grid gap-10 lg:grid-cols-[1.15fr_0.85fr_0.9fr_0.9fr]">
        <div>
          <button class="group inline-flex items-center gap-3" aria-label="Voltar ao topo" @click="scrollToTop">
            <div class="grid h-12 w-12 place-items-center rounded-2xl bg-[linear-gradient(135deg,#F2D16B_0%,#F2B705_100%)] text-[#13281F] shadow-[0_12px_28px_rgba(242,183,5,0.2)]">
              <ArrowUpRight class="h-5 w-5 transition-transform duration-300 group-hover:-translate-y-0.5 group-hover:translate-x-0.5" />
            </div>
            <div class="text-left">
              <p class="text-sm font-black uppercase tracking-[0.22em] text-white">Proteção</p>
              <p class="mt-1 text-[10px] font-semibold uppercase tracking-[0.32em] text-[#F2D16B]">Corretora de Seguros</p>
            </div>
          </button>

          <p class="mt-6 max-w-md text-sm leading-8 text-white/70">
            Uma presença digital mais sofisticada, mais forte e mais confiável para captar clientes e valorizar a percepção da marca.
          </p>

          <div class="mt-6 flex flex-wrap gap-3">
            <a href="https://instagram.com/protecaocorretora" target="_blank" rel="noopener noreferrer" class="social-link" aria-label="Instagram">
              <Instagram class="h-4 w-4" />
            </a>
            <a href="https://facebook.com/protecaocorretora" target="_blank" rel="noopener noreferrer" class="social-link" aria-label="Facebook">
              <Facebook class="h-4 w-4" />
            </a>
            <a href="https://wa.me/5571991639695" target="_blank" rel="noopener noreferrer" class="social-link" aria-label="WhatsApp">
              <MessageCircle class="h-4 w-4" />
            </a>
          </div>
        </div>

        <div>
          <p class="text-[11px] font-black uppercase tracking-[0.24em] text-[#F2D16B]">Navegação</p>
          <ul class="mt-5 space-y-3 text-sm text-white/70">
            <li><a href="#sobre" class="footer-link">Sobre</a></li>
            <li><a href="#servicos" class="footer-link">Soluções</a></li>
            <li><a href="#diferenciais" class="footer-link">Diferenciais</a></li>
            <li><a href="#depoimentos" class="footer-link">Depoimentos</a></li>
            <li><a href="#contato" class="footer-link">Contato</a></li>
          </ul>
        </div>

        <div>
          <p class="text-[11px] font-black uppercase tracking-[0.24em] text-[#F2D16B]">Soluções</p>
          <ul class="mt-5 space-y-3 text-sm text-white/70">
            <li><a href="#servicos" class="footer-link">Seguro Automotivo</a></li>
            <li><a href="#servicos" class="footer-link">Seguro de Vida</a></li>
            <li><a href="#servicos" class="footer-link">Seguro Empresarial</a></li>
            <li><a href="#servicos" class="footer-link">Plano de Saúde</a></li>
            <li><a href="#servicos" class="footer-link">Consórcio</a></li>
          </ul>
        </div>

        <div>
          <p class="text-[11px] font-black uppercase tracking-[0.24em] text-[#F2D16B]">Contato</p>
          <div class="mt-5 space-y-4 text-sm text-white/70">
            <div class="flex items-start gap-3">
              <MapPin class="mt-1 h-4 w-4 shrink-0 text-[#F2D16B]" />
              <span>Salvador · Bahia</span>
            </div>
            <div class="flex items-start gap-3">
              <Phone class="mt-1 h-4 w-4 shrink-0 text-[#F2D16B]" />
              <a href="https://wa.me/5571991639695" target="_blank" rel="noopener noreferrer" class="footer-link">(71) 99163-9695</a>
            </div>
            <div class="flex items-start gap-3">
              <Mail class="mt-1 h-4 w-4 shrink-0 text-[#F2D16B]" />
              <a href="mailto:contato@protecaocorretora.com" class="footer-link">contato@protecaocorretora.com</a>
            </div>
          </div>
        </div>
      </div>

      <div class="mt-12 border-t border-white/10 pt-6 text-xs uppercase tracking-[0.18em] text-white/42">
        © 2026 Proteção Corretora de Seguros · Layout redesenhado para reforçar autoridade, SEO e conversão.
      </div>
    </div>
  </footer>
</template>

<style scoped>
.social-link {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 2.75rem;
  height: 2.75rem;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  background: rgba(255, 255, 255, 0.04);
  color: rgba(255, 255, 255, 0.82);
  transition: all 0.25s ease;
}

.social-link:hover,
.footer-link:hover {
  color: #f2d16b;
}

.social-link:hover {
  border-color: rgba(242, 183, 5, 0.3);
  background: rgba(242, 183, 5, 0.08);
  transform: translateY(-2px);
}

.footer-link {
  transition: color 0.22s ease;
}
</style>
