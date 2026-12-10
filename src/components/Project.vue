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
  <section id="project" class="px-30 py-15 min-h-dvh bg-white">
    <div class="mb-14 flex flex-col gap-4">
      <h2 class="text-sm text-brand uppercase font-jet">Projects</h2>
      <p class="text-5xl text-bold font-space">
        A collection of my work, from early experiments to production-ready systems.
      </p>
      <span class="text-gray font-jet text-xs">See my favourite works</span>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
      <div class="card bg-primary rounded-3xl shadow-sm flex flex-col justify-between" v-for="(item, index) in skills" :key="index">
        <div>
          <div class="w-full h-60 bg-ghost rounded-t-lg">
            <!-- <img :src="item.img" alt="Profile" class="w-full h-full object-cover rounded-t-lg"> -->
          </div>
          <div class="px-4 pt-2 card-title font-bold font-space text-xl">
            {{ item.title }}
          </div>
          <div class="px-4 py-2 card-text text-gray mb-2 text-sm">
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
        </div>
        <div class="text-brand cursor-pointer mx-4 my-4 hover:text-brand-dark text-sm">View Project -></div>
      </div>
    </div>
  </section>
</template>