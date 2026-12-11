<script setup lang="ts">
</script>

<template>
  <nav class="text-black px-30 py-2 flex justify-between items-center border-b border-ghost">
    <div class="text-xl font-bold font-space">Urgen Gyatso</div>
    <ul class="flex space-x-6 text-sm text-gray font-jet">
      <li><a type="button" href="#about" class="hover:text-gray-700">About</a></li>
      <li><a type="button" href="#skills" class="hover:text-gray-700">Skills</a></li>
      <li><a type="button" href="#experience" class="hover:text-gray-700">Experience</a></li>
      <li><a type="button" href="#project" class="hover:text-gray-700">Project</a></li>
      <li><a type="button" href="#contact" class="hover:text-gray-700">Contact</a></li>
    </ul>
    <div class="flex space-x-4">
      <a class="btn-ghost"
        href="/UrgenGyatsoTamangCV.pdf"
        target="_blank"
        rel="noopener noreferrer"
      >
        <span class="hidden lg:inline">Download</span> CV
      </a>
    </div>
  </nav>
</template>