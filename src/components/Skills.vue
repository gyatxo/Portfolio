<script setup lang="ts">

const skills = [
  {
    title: "Frontend",
    description: "Responsive, componentised interfaces with modern Vue tooling.",
    items: [
      {
        title: "Vue.js 2/3",
        status: true
      },
      {
        title: "Nuxt",
        status: false
      },
      {
        title: "Tailwind CSS",
        status: true
      },
      {
        title: "React",
        status: false
      },
      {
        title: "TypeScript",
        status: true
      },
      {
        title: "JavaScript (ES6+)",
        status: true
      },
      {
        title: "HTML / CSS",
        status: false
      },
      {
        title: "Vuetify",
        status: false
      },
      {
        title: "Bootstrap",
        status: false
      },
      {
        title: "Pinia",
        status: false
      },
      {
        title: "Vuex",
        status: false
      }
    ]
  },  
  {
    title: "Backend & Databases",
    description: "Secure REST APIs and data integrity you can trust.",
    items: [
      {
        title: "Ruby on Rails",
        status: true
      },
      {
        title: "RESTFul APIs",
        status: false
      },
      {
        title: "MySQL",
        status: true
      },
      {
        title: "Schema Migrations",
        status: false
      },
      {
        title: "Server-side Validation",
        status: false
      },
      {
        title: "Node.js",
        status: false
      },
      {
        title: "Laravel",
        status: false
      }
    ]
  },
  {
    title: "Testing & Build",
    description: "Confidence at every layer of the stack.",
    items: [
      {
        title: "Vitest",
        status: true
      },
      {
        title: "Rspec",
        status: false
      },
      {
        title: "Cypress",
        status: true
      },
      {
        title: "Capybara",
        status: false
      },
      {
        title: "Vue Test Utils",
        status: false
      },
      {
        title: "Vite",
        status: false
      }
    ]
  },
  {
    title: "DevOps & Design Tools",
    description: "Smooth releases and tight design hand-off.",
    items: [
      {
        title: "Git",
        status: true
      },
      {
        title: "Github Actions",
        status: false
      },
      {
        title: "Docker",
        status: true
      },
      {
        title: "Kamal",
        status: false
      },
      {
        title: "Figma",
        status: false
      },
      {
        title: "CI/CD",
        status: false
      },
      {
        title: "AWS",
        status: false
      },
      {
        title: "Adobe XD",
        status: false
      }
    ]
  },
]
</script>

<template>
  <section id="skills" class="px-30 bg-white py-15 min-h-dvh">
    <div class="mb-14 flex flex-col gap-4 w-3/4">
      <h2 class="text-sm text-green-700 uppercase font-jet">Skills</h2>
      <p class="text-5xl text-bold text-black font-space">
        A full-stack toolkit, from interface to database to deploy.
      </p>
      <span class="text-gray-400 text-xs font-jet">Core strengths</span>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
      <div class="card bg-primary p-6 rounded-2xl" v-for="(item, index) in skills" :key="index">
        <div class="card-title font-space text-2xl">
          {{ item.title }}
        </div>
        <div class="card-text text-gray-400 mb-2 text-sm">
          {{ item.description }}
        </div>
        <div class="flex flex-wrap gap-2 font-jet text-xs">
          <template v-for="(skill, index) in item.items" :key="index">
            <div class="chip-green" v-if="skill.status">
              {{ skill.title }}
            </div>
            <div class="chip-solid" v-else>
              {{ skill.title }}
            </div>
          </template>
        </div>
      </div>
    </div>
  </section>
</template>