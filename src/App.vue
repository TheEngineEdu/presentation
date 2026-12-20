<script setup>
import { ref } from 'vue'
import Header from './components/header.vue'
import Bienvenida from './components/Bienvenida.vue'
import AcercaDeMi from './components/acercaDeMi.vue'
import Proyectos from './components/proyectos.vue'
import Footer from './components/footer.vue'

const activeTheme = ref('home')
</script>

<template>
  <!-- Barra de navegación fija arriba -->
  <Header />

  <!-- Contenido principal con las secciones -->
  <main class="pt-24"> <!-- pt-24 para que el contenido no quede debajo del header fijo -->
    <section id="home" class="min-h-screen flex items-center justify-center">
      <Bienvenida />
    </section>

    <section id="about" class="min-h-screen flex items-center justify-center">
      <AcercaDeMi />
    </section>

    <section id="projects" class="min-h-screen flex items-center justify-center">
      <Proyectos />
    </section>
  </main>

  <!-- Footer con el video del abismo al final -->
  <Footer />
</template>