<script setup lang="ts">

const skills = [
  {
    title: "Project One - Full-stack web app",
    description: "A short line on the problem you solved and the outcome. Replace with a real project from Aruna Software.",
    items: [
      {
        title: "Vue 3",
        status: false
      },
      {
        title: "Rails",
        status: false
      },
      {
        title: "MySQL",
        status: false
      },
    ]
  },  
  {
    title: "Project Two - Mobile & web app",
    description: "Highlight a ViaSoft project shipped on web, Android and iOS, and your role in it.",
    items: [
      {
        title: "Vue 3",
        status: false
      },
      {
        title: "RESTFul APIs",
        status: false
      },
      {
        title: "Swift/XCode",
        status: false
      },
    ]
  },
  {
    title: "Project Three - E-Commerce Platform",
    description: "Highlight a ViaSoft e-commerce project with full-stack features, your tech contributions, and the business impact.",
    items: [
      {
        title: "React",
        status: false
      },
      {
        title: "Tailwind CSS",
        status: false
      },
      {
        title: "Redux",
        status: false
      },
    ]
  }
]
</script>

<template>
  <section id="skills" class="p-20 bg-white">
    <div class="mb-14 gap-2">
      <h2 class="text-xl text-green-700 uppercase">Projects</h2>
      <p class="leading-relaxed text-4xl text-bold text-black">
        A collection of my work, from early experiments to production-ready systems.
      </p>
      <span class="text-gray-400">See my favourite works</span>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
      <div class="card bg-gray-200 rounded-lg shadow-sm flex flex-col justify-between" v-for="(item, index) in skills" :key="index">
        <div>
          <div class="w-full h-60 bg-gray-300 p-4 rounded-t-lg">
            Image Placeholder
          </div>
          <div class="px-4 pt-2 card-title font-bold">
            {{ item.title }}
          </div>
          <div class="px-4 py-2 card-text text-gray-400 mb-2">
            {{ item.description }}
          </div>
          <div class="px-4 py-2 flex flex-wrap gap-2">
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
        <div class="text-green-600 cursor-pointer mx-4 my-4 hover:text-green-800">View Project -></div>
      </div>
    </div>
  </section>
</template>