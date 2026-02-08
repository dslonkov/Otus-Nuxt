<template>
  <div>
    <h1>Главная</h1>
    <p v-if="pending">Загрузка...</p>
    <p v-else-if="data">Загружено на сервере: {{ data.title }}</p>
    <p><NuxtLink to="/item/1">Товар 1</NuxtLink></p>
    <p><NuxtLink to="/catalog">Каталог</NuxtLink></p>
  </div>
</template>

<script setup lang="ts">
const { data, pending } = await useAsyncData('main', () =>
  $fetch<{ title: string }>('https://jsonplaceholder.typicode.com/posts/1')
)
</script>
