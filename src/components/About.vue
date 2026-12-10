<script setup lang="ts">

const points = [
  {
    number: "01", 
    title: "Clean, maintainable code", 
    description: "I write code that’s easy to read, test, and extend. This reduces bugs and speeds up future development."
  },
  {
    number: "02", 
    title: "Reliable by default", 
    description: "Unit, component and end-to-end tests with Vitest & Cypress."
  },
  {
    number: "03", 
    title: "Secure APIs", 
    description: "Strict server-side validation and transaction controls."
  },
  {
    number: "04", 
    title: "Collaborative", 
    description: "Clear communication across time zones and disciplines."
  },
]
</script>
<template>
  <section id="about" class="px-30 py-15 min-h-dvh">
    <h2 class="text-sm text-green-700 uppercase mb-2 font-jet">About Me</h2>
    <p class="leading-relaxed text-5xl text-bold text-black mb-14 font-space">
      Building products people enjoy using — and teams enjoy maintaining.
    </p>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-14 text-lg">
      <div>
        <h1 class="mb-8">
          I’m a full-stack developer based in Kathmandu with 4+ years of experience 
          designing, building and deploying scalable, responsive web applications. 
          My day-to-day is Vue.js and Ruby on Rails, backed by MySQL and a strong 
          habit of testing what I ship.
        </h1>
        <h1 class="text-bold text-gray-400 mb-4">I work directly with US-based clients, 
          product managers and designers in Agile sprints — gathering requirements, 
          delivering end-to-end features, and mentoring junior developers through 
          code reviews. I’m always keen to embrace new technologies and improve how we build.
        </h1>
      </div>
      <div class="flex flex-col gap-4.5">
        <div class="card p-4.5 border border-gray-200 rounded-2xl bg-white flex gap-4" v-for="point in points" :key="point.number">
          <span class="text-green-700 font-jet">{{ point.number }}</span>
          <div class="flex flex-col gap-1">
            <p class="text-xs">{{ point.title }}</p>
            <p class="text-xs text-gray-400">{{ point.description }}</p>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>