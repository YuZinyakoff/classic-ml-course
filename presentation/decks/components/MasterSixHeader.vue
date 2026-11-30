<script setup>
import '../week11.css'
import '../masters-week06.css'

defineProps({ section: String, title: String, cover: Boolean })
</script>

<template>
  <header class="w11-header m06-header" :class="{ 'm06-cover': cover }">
    <div class="w11-service"><span>Классическое машинное обучение</span><span>Магистратура · Неделя 6</span></div>
    <div class="w11-section">{{ section }}</div>
    <h1>{{ title }}</h1>
  </header>
</template>
