<script setup lang="ts">
import projectImg from "/src/assets/project.png"

const skills = [
  {
    title: "Project One - Full-stack web app",
    description: "A short line on the problem you solved and the outcome. Replace with a real project from Aruna Software.",
    img: projectImg,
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
    img: projectImg,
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
    img: projectImg,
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
  <section id="project" class="px-6 md:px-12 lg:px-30 py-15 min-h-dvh bg-white">
    <div class="mb-14 flex flex-col gap-4">
      <h2 class="text-sm text-brand uppercase font-jet">Projects</h2>
      <p class="text-xl md:text-5xl font-bold font-space">
        A collection of my work, from early experiments to production-ready systems.
      </p>
      <span class="text-gray font-jet text-xs">See my favourite works</span>
    </div>
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
      <div class="bg-primary rounded-3xl shadow-sm flex flex-col justify-between" v-for="(item, index) in skills" :key="index">
        <div class="flex flex-col md:flex-row lg:flex-col">
          <div class="w-full h-58 md:w-58 md:h-full lg:w-full lg:h-60 bg-ghost rounded-s-none rounded-t-3xl  md:rounded-s-3xl lg:rounded-s-none lg:rounded-t-3xl">
            <!-- <img :src="item.img" alt="Profile" class="w-full h-full object-cover rounded-t-lg"> -->
          </div>
          <div class="flex-1 min-w-0">
            <div class="px-4 pt-2 font-bold font-space text-xl">
              {{ item.title }}
            </div>
            <div class="px-4 py-2 text-gray mb-2 text-sm">
              {{ item.description }}
            </div>
            <div class="px-4 py-2 flex flex-wrap gap-2 font-jet text-xs">
              <template v-for="(skill, index) in item.items" :key="index">
                <div class="chip-green" v-if="skill.status">
                  {{ skill.title }}
                </div>
                <div class="chip-solid" v-else>
                  {{ skill.title }}
                </div>
              </template>
            </div>
            <div class="text-brand cursor-pointer mx-4 my-4 hover:text-brand-dark text-sm">View Project -></div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>