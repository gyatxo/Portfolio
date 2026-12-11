<script setup lang="ts">
import { ref, watch } from 'vue'

const isMenuOpen = ref(false)

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Skills', href: '#skills' },
  { label: 'Experience', href: '#experience' },
  { label: 'Project', href: '#project' },
  { label: 'Contact', href: '#contact' },
]

const closeMenu = () => {
  isMenuOpen.value = false
}

// Lock background scrolling while the full-screen menu is open
watch(isMenuOpen, (open) => {
  document.body.style.overflow = open ? 'hidden' : ''
})
</script>

<template>
  <nav class="relative text-black px-6 md:px-12 lg:px-30 py-3 border-b border-ghost">
    <div class="flex justify-between items-center">
      <!-- Brand Name -->
      <a href="#" class="text-xl font-bold font-space">Urgen Gyatso</a>

      <!-- Desktop Navigation Links -->
      <ul class="hidden md:flex space-x-6 text-sm text-gray font-jet">
        <li v-for="link in navLinks" :key="link.href">
          <a :href="link.href" class="hover:text-gray-700 transition-colors">
            {{ link.label }}
          </a>
        </li>
      </ul>

      <!-- Right Actions: CV Button + Mobile Hamburger -->
      <div class="flex items-center space-x-4">
        <a
          class="btn-ghost"
          href="/UrgenGyatsoTamangCV.pdf"
          target="_blank"
          rel="noopener noreferrer"
        >
          <span class="hidden lg:inline">Download</span> CV
        </a>

        <!-- Mobile Hamburger / Close Button -->
        <button
          type="button"
          @click="isMenuOpen = true"
          class="md:hidden p-2 -mr-2 text-black hover:opacity-70 transition-opacity cursor-pointer"
          aria-label="Toggle navigation menu"
          :aria-expanded="isMenuOpen"
        >
          <svg
            xmlns="http://w3.org"
            class="w-6 h-6"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
          >
            <line x1="4" y1="9" x2="20" y2="9" />
            <line x1="10" y1="15" x2="20" y2="15" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Full-Screen Mobile Menu Overlay -->
    <Teleport to="body">
      <div
        v-if="isMenuOpen"
        class="fixed inset-0 z-50 md:hidden flex flex-col justify-between bg-primary px-6 py-5 overflow-y-auto"
      >
        <!-- Top Header -->
        <div>
          <div class="flex items-center justify-between pb-5 border-b border-ghost">
            <a href="#" @click="closeMenu" class="flex items-center gap-3">
              <span class="text-xl font-bold font-space">
                Urgen Gyatso
              </span>
            </a>

            <!-- Circular Close Button -->
            <button
              type="button"
              @click="closeMenu"
              class="w-10 h-10 rounded-full bg-white border border-ghost shadow-xs flex items-center justify-center text-neutral-700 hover:text-black transition-colors cursor-pointer"
              aria-label="Close menu"
            >
              <svg
                xmlns="http://w3.org"
                class="w-4 h-4"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <path d="M18 6 6 18" />
                <path d="m6 6 12 12" />
              </svg>
            </button>
          </div>

          <!-- Numbered Navigation Links -->
          <ul class="divide-y divide-ghost border-b border-ghost">
            <li v-for="link in navLinks" :key="link.href">
              <a
                :href="link.href"
                @click="closeMenu"
                class="group flex items-center justify-between py-5 transition-colors"
              >
                <div class="flex items-baseline gap-4">
                  <span class="font-space text-2xl font-bold text-neutral-900 group-hover:text-brand transition-colors">
                    {{ link.label }}
                  </span>
                </div>

                <!-- Right Arrow -->
                <svg
                  xmlns="http://w3.org"
                  class="w-4 h-4 text-neutral-400 group-hover:text-brand group-hover:translate-x-1 transition-all"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="M5 12h14" />
                  <path d="m12 5 7 7-7 7" />
                </svg>
              </a>
            </li>
          </ul>
        </div>

        <!-- Bottom Email CTA & Contact Info -->
        <div class="pt-8 pb-2 space-y-4">
          <a
            href="mailto:ugyatso14@gmail.com"
            class="flex items-center justify-center w-full py-3.5 px-6 rounded-full bg-brand hover:bg-brand/80 text-white font-sans text-sm font-medium transition-colors"
          >
            ugyatso14@gmail.com
          </a>

          <p class="text-center font-jet text-xs text-neutral-500 tracking-tight">
            Kathmandu, Nepal &nbsp;&bull;&nbsp; +977 9813817522
          </p>
        </div>
      </div>
    </Teleport>
  </nav>
</template>