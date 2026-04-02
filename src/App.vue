<script setup>
  import { ref } from 'vue'
  const name = ref('')
</script>

<template>
  <input v-model="name" placeholder="이름 입력">
  <h1>안녕하세요, {{ name }}</h1>그래 계산됏을떄
</template>

<style scoped></style>
