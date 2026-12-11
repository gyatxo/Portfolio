<script setup lang="ts">
const experience = [
    {
        title: "Mid-Level Full Stack Engineer",
        company: "Aruna Software",
        date: "May 2024 - Present",
        location: "Remote (USA)",
        responsibilities: [
            "Architected full-stack apps with Vue.js and Ruby on Rails, focused on scalability and performance.",
            "Built secure REST APIs with strict server-side validation, MySQL migrations and transaction controls.",
            "Wrote unit, component and E2E tests (Vitest, Vue Test Utils, Cypress); set up CI/CD with GitHub Actions and Docker.",
            "Partnered with US clients and designers in Agile sprints while mentoring junior developers."
        ]
    },
    {
        title: "Jr. Frontend / Mobile App Developer",
        company: "ViaSoft Solutions",
        date: "May 2022 - June 2023",
        location: "Jawalakhel, Lalitpur",
        responsibilities: [
            "Built responsive Vue.js + Tailwind CSS interfaces with strong cross-browser support.",
            "Led REST API integrations and feature delivery across web and mobile apps.",
            "Managed Android & iOS build and release cycles with Android Studio and Xcode."
        ]
    },
    {
        title: "Frontend Developer Trainee (Vue.js)",
        company: "Info Developers",
        date: "Jan 2022 - Mar 2022",
        location: "Sanepa, Nepal",
        responsibilities: [
            "Built SPA components in Vue.js with REST API integrations and client-side validation.",
        ]
    },
    {
        title: "Frontend Developer Intern",
        company: "Bitpoint Nepal Pvt. Ltd",
        date: "Oct 2021 - Jan 2022",
        location: "Maitidevi, Kathmandu",
        responsibilities: [
            "Developed responsive layouts and UI components with HTML5, CSS3 and JavaScript.",
        ]
    },
]
</script>

<template>
  <section id="experience" class="px-6 md:px-12 lg:px-30 py-15 min-h-dvh">
    <h2 class="text-sm text-brand uppercase mb-2 font-jet">Experience</h2>
    <p class="text-xl md:text-5xl font-bold mb-14 font-space">
      Building products people enjoy using and teams enjoy maintaining.
    </p>
    <div class="flex flex-col md:flex-row w-full gap-4 border-t border-ghost py-10" v-for="item in experience" :key="item.date">
        <div class="w-full md:w-1/4 text-sm">
          <h1 class="font-jet">{{ item.date }}</h1>
          <span>{{ item.location }}</span>
        </div>
        <div class="w-full md:w-3/4">
          <h1 class="mb-2 font-space font-bold text-2xl">
            {{ item.title }} <br/>
            <span class="text-brand text-base">{{ item.company }}</span>
          </h1>
          <ul class="list-disc list-inside space-y-1 text-sm">
            <li v-for="(responsibility, index) in item.responsibilities" :key="index">{{ responsibility }}</li>
          </ul>
        </div>    
    </div>    
    <div class="flex flex-col md:flex-row w-full gap-4 border-t border-ghost py-10">
        <div class="w-full md:w-1/4 text-sm">
          <h1 class="font-jet">Graduated 2021</h1>
          <span>Kathmandu, Nepal</span>
        </div>
        <div class="w-full md:w-3/4">
          <h1 class="mb-2 font-space font-bold text-2xl">
            Bachelor in Computer Application (BCA) <br/>
            <span class="text-brand text-base">Kantipur City College</span>
          </h1>
        </div>    
    </div>
  </section>
</template>