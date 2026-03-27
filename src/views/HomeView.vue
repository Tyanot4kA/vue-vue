<script setup>
  import { useCounterStore } from '@/stores/counter';

  const CounterStore = useCounterStore()
</script>

<template>
  <div class="wrapper">
    
    <button @click="CounterStore.increment">increment</button>
  </div>
  {{ CounterStore.count }}
  
</template>

<style scoped>

.wrapper{
  display: flex;
  /* flex-direction: column; */
}
</style>
