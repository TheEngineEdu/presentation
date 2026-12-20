<script setup>
// Footer con video de abismo adaptado
</script>

<template>
  <footer class="relative w-full bg-black text-slate-300 pt-24 pb-20 px-6 overflow-hidden border-t border-slate-900">

    <!-- VIDEO DE FONDO CON BLEND MODE MULTIPLY -->
    <div class="absolute inset-x-0 -top-16 bottom-0 z-0 opacity-80 pointer-events-none overflow-hidden flex justify-center items-center">
      <video
          autoplay
          muted
          loop
          playsinline
          class="w-full h-full object-cover scale-125 mix-blend-multiply filter contrast-150"
      >
        <source src="/videos/footer.webm" type="video/webm" />
        Tu navegador no soporta videos en este formato.
      </video>
    </div>

    <!-- Degradados para fundir los bordes -->
    <div class="absolute inset-x-0 top-0 h-20 bg-gradient-to-b from-black via-black/80 to-transparent pointer-events-none z-10"></div>
    <div class="absolute inset-x-0 bottom-0 h-20 bg-gradient-to-t from-black via-black/80 to-transparent pointer-events-none z-10"></div>

    <!-- CONTENIDO DEL FOOTER -->
    <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-6 relative z-20">

      <!-- Lado izquierdo: Marca -->
      <div class="text-center md:text-left">
        <p class="font-mono tracking-widest text-sm text-white drop-shadow-[0_0_12px_rgba(255,255,255,0.8)]">
          THE CAPIENGINE <span class="text-slate-600">//</span> ABYSS EDITION
        </p>
        <p class="text-xs text-slate-400 mt-1">
          Forjado en la oscuridad &copy; 2026. Todos los derechos reservados.
        </p>
      </div>

      <!-- Lado derecho: Enlaces -->
      <ul class="flex gap-8 list-none m-0 p-0 text-sm">
        <li>
          <a href="https://github.com" target="_blank" class="hollow-link transition-all">
            GitHub
          </a>
        </li>
        <li>
          <a href="https://linkedin.com" target="_blank" class="hollow-link transition-all">
            LinkedIn
          </a>
        </li>
        <li>
          <a href="mailto:tu-correo@thecapiengine.online" class="hollow-link transition-all">
            Contacto
          </a>
        </li>
      </ul>
    </div>
  </footer>
</template>

<style scoped>
.hollow-link {
  color: #94a3b8;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  position: relative;
  font-weight: 500;
}

.hollow-link:hover {
  color: #ffffff;
  text-shadow: 0 0 10px rgba(255, 255, 255, 0.9), 0 0 25px rgba(255, 255, 255, 0.5);
}
</style>