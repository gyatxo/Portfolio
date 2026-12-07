<script setup lang="ts">
</script>

<template>
  <section class="px-30 py-10  grid grid-cols-1 md:grid-cols-2">
    <div class="flex flex-col justify-center gap-4">
      <h2 class="text-2xl text-green-700 uppercase mb-4">Hello, I'm</h2>
      <h1 class="text-5xl font-bold mb-4">Urgen Gyatso Tamang</h1>
      <p class="text-gray-700 mb-4">
        Full-stack developer crafting fast, maintainable web apps with Vue.js and Ruby on Rails.
      </p>
      <p class="text-gray-400 text-xs mb-4">
        4+ years designing, building and shipping scalable products — from pixel-perfect interfaces to secure REST APIs, tested and deployed with CI/CD.
      </p>
      <div class="flex space-x-4 mb-4">
        <button class="bg-green-700 text-white hover:bg-green-600 py-2 px-4 rounded-full">
          View my work
        </button>
        <button class="border border-gray-300 text-gray-600 hover:bg-gray-300 hover:text-white py-2 px-4 rounded-full">
          Get in touch
        </button>
      </div>
      <h2 class="text-gray-400 text-sm mb-4 uppercase">Core stack</h2>
      <div class="flex space-x-4 text-xs mb-4">
        <div class="bg-gray-300 text-gray-700 px-4 py-2 rounded-full">Vue.js</div>
        <div class="bg-gray-300 text-gray-700 px-4 py-2 rounded-full">Ruby on Rails</div>
        <div class="bg-gray-300 text-gray-700 px-4 py-2 rounded-full">TypeScript</div>
        <div class="bg-gray-300 text-gray-700 px-4 py-2 rounded-full">MySQL</div>
      </div>
      <p class="text-gray-400 text-xs mb-4">Kathmandu, Nepal - Remote with US-based teams</p>
    </div>

    <div class="flex items-center justify-end">
      <div class="card p-4 border border-gray-300 bg-white rounded-xl flex flex-col gap-2">
        <div class="card w-62 h-62 bg-gray-100 rounded-xl p-2">Profile Image</div>
        <div class="text-gray-600 text-xs border-b border-gray-300 w-full py-2">
          Open to new opportunities.
        </div>
        <div class="flex justify-between items-center">
          <div class="text-gray-400 text-xs">Role</div>
          <div class="text-gray-600 text-xs">Mid-level Developer</div>
        </div>
        <div class="flex justify-between items-center">
          <div class="text-gray-400 text-xs">Stack</div>
          <div class="text-gray-600 text-xs">Vue.js, Ruby on Rails</div>
        </div>
        <div class="flex justify-between items-center">
          <div class="text-gray-400 text-xs">Timezone</div>
          <div class="text-gray-600 text-xs">NPT (UTC+5:45)</div>
        </div>
      </div>
    </div>
  </section>

  <div class="border-y border-gray-300 w-full px-30 py-4 grid grid-cols-1 md:grid-cols-4 mt-auto">
    <div>
      <h1 class="text-2xl text-green-700">4+</h1>
      <p class="text-xs text-gray-300">Years of Experience</p>
    </div>
    <div class="border-x border-gray-300 pl-4">
      <h1 class="text-2xl">4</h1>
      <p class="text-xs text-gray-300">Teams across Nepal & the US</p>
    </div>
    <div class="border-r border-gray-300 pl-4">
      <h1 class="text-2xl text-green-700">Vue - Rails</h1>
      <p class="text-xs text-gray-300">Core full-stack toolkit</p>
    </div>
    <div class="pl-4">
      <h1>iOS & Android</h1>
      <p class="text-xs text-gray-300">Apps packages & released</p>
    </div>

  </div>
</template>
