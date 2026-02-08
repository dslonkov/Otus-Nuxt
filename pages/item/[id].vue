<template>
  <div>
    <h1>Товар {{ route.params.id }}</h1>
    <NuxtLink to="/">Назад</NuxtLink>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
</script>
