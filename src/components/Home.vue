<script setup lang="ts">
import profileImg from "/src/assets/profile.jpg";
</script>

<template>
  <section class="px-6 md:px-12 lg:px-30 py-10  grid grid-cols-1 lg:grid-cols-2">
    <div class="flex flex-col justify-center gap-4">
      <h2 class="text-sm text-green-700 uppercase font-jet">Hello, I'm</h2>
      <h1 class="text-6xl font-bold font-space">Urgen Gyatso Tamang</h1>
      <p class="text-2xl">
        Full-stack developer crafting fast, maintainable web apps with Vue.js and Ruby on Rails.
      </p>
      <p class="text-gray text-base">
        4+ years designing, building and shipping scalable products — from pixel-perfect interfaces to secure REST APIs, tested and deployed with CI/CD.
      </p>
      <div class="flex space-x-4">
        <a type="button" href="#project" class="btn inline-flex items-center">
          View my work
        </a>
        <a type="button" href="#contact" class="btn-ghost inline-flex items-center">
          Get in touch
        </a>
      </div>
      <div>
        <h2 class="text-gray text-sm uppercase font-jet mb-1">Core stack</h2>
        <div class="flex flex-wrap gap-2 text-xs font-jet">
          <div class="chip">Vue.js</div>
          <div class="chip">Ruby on Rails</div>
          <div class="chip">TypeScript</div>
          <div class="chip">MySQL</div>
        </div>
      </div>
      <p class="text-gray text-xs font-jet">Kathmandu, Nepal - Remote with US-based teams</p>
    </div>

    <div class="flex  lg:items-center lg:justify-end my-10 lg:my-0 justify-center">
      <div class="w-full lg:w-100 p-0 md:p-4 border border-ghost bg-white rounded-3xl flex lg:flex-col gap-0 md:gap-2">
        <div class="w-full h-60 md:w-48 md:h-48 bg-ghost lg:w-full lg:h-75 shrink-0 rounded-2xl">
          <!-- <img :src="profileImg" alt="Profile" class="w-full h-full object-cover rounded-2xl"> -->
        </div>
        <div class="self-center hidden md:flex flex-col gap-3 flex-1 min-w-0 lg:w-full">
          <div class="text-sm border-b border-ghost w-full py-2.5">
            Open to new opportunities.
          </div>
          <div class="flex justify-between items-center">
            <div class="text-gray text-xs font-jet">Role</div>
            <div class="text-xs">Mid-level Developer</div>
          </div>
          <div class="flex justify-between items-center">
            <div class="text-gray text-xs font-jet">Stack</div>
            <div class="text-xs">Vue.js, Ruby on Rails</div>
          </div>
          <div class="flex justify-between items-center">
            <div class="text-gray text-xs font-jet">Timezone</div>
            <div class="text-xs">NPT (UTC+5:45)</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <div class="border-y border-ghost w-full px-6 md:px-12 lg:px-30 grid grid-cols-2 md:grid-cols-4 mt-auto">
    <div class="py-8 border-b border-ghost md:border-b-0">
      <h1 class="text-lg md:text-4xl text-brand font-space">4+</h1>
      <p class="text-xs text-gray">Years of Experience</p>
    </div>
    <div class="border-l border-b md:border-b-0 md:border-r border-ghost px-4 py-8">
      <h1 class="text-lg md:text-4xl font-space">4</h1>
      <p class="text-xs text-gray">Teams across Nepal & the US</p>
    </div>
    <div class="pl-0 md:pl-4 py-8">
      <h1 class="text-lg md:text-4xl text-brand font-space">Vue - Rails</h1>
      <p class="text-xs text-gray font-jet">Core full-stack toolkit</p>
    </div>
    <div class="border-l border-ghost pl-4 py-8">
      <h1 class="text-lg md:text-4xl font-space">iOS + Android</h1>
      <p class="text-xs text-gray font-jet">Apps packaged & released</p>
    </div>

  </div>
</template>
