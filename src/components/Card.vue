<script setup>
import { defineProps } from 'vue';

const props = defineProps({

  class: {
    type: String,
    default: 'bg-green-100 p-6 rounded-lg shadow-md',
    required: false
  }
});
</script>


<template>
    <div :class="class">
        <slot></slot>
    </div>
</template>