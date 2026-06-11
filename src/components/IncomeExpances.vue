<template>
  <div class="inc-exp-container">
    <div>
      <h4>Income</h4>
      <p class="money plus">{{ income }}</p>
    </div>
    <div>
      <h4>Expances</h4>
      <p class="money minus">{{ expances }}</p>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue';

const props = defineProps({
    income: {
        type:[Number, String],
        required: true
    },
    expances: {
        type:[Number,String],
        required: true
    }
})
</script>