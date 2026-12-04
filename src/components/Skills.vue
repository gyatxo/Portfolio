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
  <section id="skills" class="p-20 bg-white">
    <div class="mb-14 gap-2">
      <h2 class="text-xl text-green-700 uppercase">Skills</h2>
      <p class="leading-relaxed text-4xl text-bold text-black">
        A full-stack toolkit, from interface to database to deploy.
      </p>
      <span class="text-gray-400">Core strengths</span>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <div class="card bg-gray-200 p-4 rounded-md " v-for="(item, index) in skills" :key="index">
        <div class="card-title">
          {{ item.title }}
        </div>
        <div class="card-text text-gray-400 mb-2">
          {{ item.description }}
        </div>
        <div class="flex flex-wrap gap-2">
          <template v-for="(skill, index) in item.items" :key="index">
            <div class="rounded-full border border-green-600 bg-green-200 text-green-600 px-2 py-1 w-fit" v-if="skill.status">
              {{ skill.title }}
            </div>
            <div class="rounded-full bg-gray-300 text-gray-500 px-2 py-1 w-fit" v-else>
              {{ skill.title }}
            </div>
          </template>
        </div>
      </div>
    </div>
  </section>
</template>