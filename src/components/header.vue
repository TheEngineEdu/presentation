<script setup>
import { ref } from 'vue'

const activeTheme = ref('home')
const setTheme = (theme) => {
  activeTheme.value = theme
}

// Convertimos tu título en un array de letras para animarlas de forma secuencial
const titleText = "THE CAPIENGINE"
const letters = titleText.split('')
</script>

<template>
  <header
      class="fixed top-4 left-4 right-4 px-8 py-4 rounded-2xl transition-all duration-500 shadow-lg backdrop-blur-md z-50 border border-slate-700"
      :class="{
      'bg-slate-900/90 text-white': activeTheme === 'home',
      'bg-amber-500/90 text-slate-950 font-semibold': activeTheme === 'about',
      'bg-emerald-600/90 text-white': activeTheme === 'projects'
    }"  >
    <nav class="flex justify-between items-center w-full px-2">

      <!-- LOGO CON ANIMACIÓN SECUENCIAL -->
      <div class="crash-logo-container flex overflow-hidden">
        <span
            v-for="(letter, index) in letters"
            :key="index"
            class="crash-letter font-extrabold text-5xl tracking-wider"
            :style="{ animationDelay: `${index * 0.05}s` }"
        >
          <!-- Si es espacio, ponemos un espacio en blanco que no colapse -->
          {{ letter === ' ' ? '&nbsp;' : letter }}
        </span>
      </div>

      <ul class="flex gap-8 list-none m-0 p-0">
        <li>
          <a href="#home" @mouseenter="setTheme('home')" class="cursor-pointer hover:opacity-75 transition">
            Dashboard
          </a>
        </li>
        <li>
          <a href="#about" @mouseenter="setTheme('about')" class="cursor-pointer hover:opacity-75 transition">
            About Me
          </a>
        </li>
        <li>
          <a href="#projects" @mouseenter="setTheme('projects')" class="cursor-pointer hover:opacity-75 transition">
            Projects
          </a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<style scoped>
/* Animación de entrada letra por letra estilo Crash / Rebote */
@keyframes letterBounce {
  0% {
    opacity: 0;
    transform: translateY(-20px) scale(0.5);
  }
  60% {
    opacity: 1;
    transform: translateY(5px) scale(1.1);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.crash-letter {
  display: inline-block;
  opacity: 0;
  animation: letterBounce 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
  text-shadow: 2px 2px 0px #f97316, 4px 4px 0px #000000;


  font-family: 'icomoon', sans-serif;
}
</style>