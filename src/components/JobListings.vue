<script setup>
import { ref } from 'vue'
import jobData from '../jobs.json'
import JobCard from './JobCard.vue';

const jobs = ref(jobData)
console.log(jobs.value)
</script>

<template>
    <section class="bg-blue-50 px-4 py-10" >
        <div class = 'container-xl lg:container m-auto' >
            <h2 class="text-3xl font-bold mb-6 text-green-500 text-center">Browse Jobs</h2>
            <div class = 'grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6'>
                <JobCard v-for="job in jobs" :key="job.id" :job="job" />
            </div>
        </div>
    </section>
</template>