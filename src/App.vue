<script setup>
  import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
 
  <RouterLink class="a" to="/">Главная</RouterLink>
  <RouterLink class="a" to="/about">O нас</RouterLink>
  <RouterLink class="a" to="/bascet">Баскет</RouterLink>
  
  

  <RouterView />
</template>

<style scoped>
  *{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }
  .a{
    display: flex;
    flex-direction: row;
    justify-content: start;
    gap: 24px;
    color: black;
    font-size: 24px;
    text-decoration: none;
  }
</style>
