<script setup lang="ts">
import Nav from './components/Nav.vue'
import Home from './components/Home.vue'
import About from './components/About.vue'
import Skills from './components/Skills.vue'
import Experience from './components/Experience.vue';
import Project from './components/Project.vue';
import Contact from './components/Contact.vue'

</script>

<template>
  <div class="bg-gray-100">
    <main class="min-h-dvh flex flex-col">
      <Nav />
      <Home />
    </main>
    <About />
    <Skills />
    <Experience />
    <Project />
    <Contact />
  </div>
</template>
