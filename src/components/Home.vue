<script setup lang="ts">
// import profileImg from "/src/assets/profile.jpg";
</script>

<template>
  <section class="px-30 py-10  grid grid-cols-1 md:grid-cols-2">
    <div class="flex flex-col justify-center gap-4">
      <h2 class="text-sm text-green-700 uppercase font-jet">Hello, I'm</h2>
      <h1 class="text-6xl font-bold font-space">Urgen Gyatso Tamang</h1>
      <p class="text-gray-700 text-2xl">
        Full-stack developer crafting fast, maintainable web apps with Vue.js and Ruby on Rails.
      </p>
      <p class="text-gray-400 text-base">
        4+ years designing, building and shipping scalable products — from pixel-perfect interfaces to secure REST APIs, tested and deployed with CI/CD.
      </p>
      <div class="flex space-x-4">
        <button class="btn">
          View my work
        </button>
        <button class="btn-ghost">
          Get in touch
        </button>
      </div>
      <div>
        <h2 class="text-gray-400 text-sm uppercase font-jet mb-1">Core stack</h2>
        <div class="flex space-x-4 text-xs font-jet">
          <div class="chip">Vue.js</div>
          <div class="chip">Ruby on Rails</div>
          <div class="chip">TypeScript</div>
          <div class="chip">MySQL</div>
        </div>
      </div>
      <p class="text-gray-400 text-xs font-jet">Kathmandu, Nepal - Remote with US-based teams</p>
    </div>

    <div class="flex items-center justify-end">
      <div class="card w-100 p-4 border border-gray-300 bg-white rounded-3xl flex flex-col gap-2">
        <div class="h-75">
          <!-- <img :src="profileImg" alt="Profile" class="w-full h-full object-cover rounded-2xl"> -->
        </div>
        <div class="text-gray-600 text-sm border-b border-gray-300 w-full py-2.5">
          Open to new opportunities.
        </div>
        <div class="flex justify-between items-center">
          <div class="text-gray-400 text-xs font-jet">Role</div>
          <div class="text-gray-600 text-xs">Mid-level Developer</div>
        </div>
        <div class="flex justify-between items-center">
          <div class="text-gray-400 text-xs font-jet">Stack</div>
          <div class="text-gray-600 text-xs">Vue.js, Ruby on Rails</div>
        </div>
        <div class="flex justify-between items-center">
          <div class="text-gray-400 text-xs font-jet">Timezone</div>
          <div class="text-gray-600 text-xs">NPT (UTC+5:45)</div>
        </div>
      </div>
    </div>
  </section>

  <div class="border-y border-gray-300 w-full px-30 grid grid-cols-1 md:grid-cols-4 mt-auto">
    <div class="py-8">
      <h1 class="text-4xl text-brand font-space">4+</h1>
      <p class="text-xs text-gray-300">Years of Experience</p>
    </div>
    <div class="border-x border-gray-300 p-4 py-8">
      <h1 class="text-4xl font-space">4</h1>
      <p class="text-xs text-gray-300">Teams across Nepal & the US</p>
    </div>
    <div class="border-r border-gray-300 pl-4 py-8">
      <h1 class="text-4xl text-brand font-space">Vue - Rails</h1>
      <p class="text-xs text-gray-300 font-jet">Core full-stack toolkit</p>
    </div>
    <div class="pl-4 py-8">
      <h1 class="text-4xl font-space">iOS + Android</h1>
      <p class="text-xs text-gray-300 font-jet">Apps packages & released</p>
    </div>

  </div>
</template>
