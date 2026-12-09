<script setup lang="ts">
</script>

<template>
  <section class="px-30 py-10  grid grid-cols-1 md:grid-cols-2">
    <div class="flex flex-col justify-center gap-4">
      <h2 class="text-sm text-green-700 uppercase mb-4 font-jet">Hello, I'm</h2>
      <h1 class="text-7xl font-bold mb-4 font-space">Urgen Gyatso Tamang</h1>
      <p class="text-gray-700 mb-4 text-2xl">
        Full-stack developer crafting fast, maintainable web apps with Vue.js and Ruby on Rails.
      </p>
      <p class="text-gray-400 text-lg mb-4">
        4+ years designing, building and shipping scalable products — from pixel-perfect interfaces to secure REST APIs, tested and deployed with CI/CD.
      </p>
      <div class="flex space-x-4 mb-4">
        <button class="btn">
          View my work
        </button>
        <button class="btn-ghost">
          Get in touch
        </button>
      </div>
      <h2 class="text-gray-400 text-sm mb-4 uppercase font-jet">Core stack</h2>
      <div class="flex space-x-4 text-xs mb-4 font-jet">
        <div class="chip">Vue.js</div>
        <div class="chip">Ruby on Rails</div>
        <div class="chip">TypeScript</div>
        <div class="chip">MySQL</div>
      </div>
      <p class="text-gray-400 text-xs mb-4 font-jet">Kathmandu, Nepal - Remote with US-based teams</p>
    </div>

    <div class="flex items-center justify-end">
      <div class="card p-4 border border-gray-300 bg-white rounded-xl flex flex-col gap-2">
        <div class="card w-62 h-62 bg-gray-100 rounded-xl p-2">Profile Image</div>
        <div class="text-gray-600 text-sm border-b border-gray-300 w-full py-2">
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
    <div class="py-10">
      <h1 class="text-4xl text-brand font-space">4+</h1>
      <p class="text-xs text-gray-300">Years of Experience</p>
    </div>
    <div class="border-x border-gray-300 p-4 py-10">
      <h1 class="text-4xl font-space">4</h1>
      <p class="text-xs text-gray-300">Teams across Nepal & the US</p>
    </div>
    <div class="border-r border-gray-300 pl-4 py-10">
      <h1 class="text-4xl text-brand font-space">Vue - Rails</h1>
      <p class="text-xs text-gray-300 font-jet">Core full-stack toolkit</p>
    </div>
    <div class="pl-4 py-10">
      <h1 class="text-4xl font-space">iOS + Android</h1>
      <p class="text-xs text-gray-300 font-jet">Apps packages & released</p>
    </div>

  </div>
</template>
