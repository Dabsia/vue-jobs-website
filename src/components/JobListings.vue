<script setup>
import { ref, defineProps } from 'vue'
import jobData from '../jobs.json'
import JobCard from './JobCard.vue';
import MoreBtn from './MoreBtn.vue';

const jobs = ref(jobData)

defineProps({
  limit: Number,
  showBtn: Boolean
});

</script>

<template>
    <section class="bg-blue-50 px-4 py-10" >
        <div class = 'container-xl lg:container m-auto' >
            <h2 class="text-3xl font-bold mb-6 text-green-500 text-center">Browse Jobs</h2>
            <div class = 'grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6'>
                <JobCard v-for="job in jobs.slice(0, limit || jobs.length)" :key="job.id" :job="job" />
            </div>
            <MoreBtn :showBtn="showBtn" />
        </div>
    </section>
</template>