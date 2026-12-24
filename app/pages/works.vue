<template>
  <div class="works-page">
    <div class="content-container">
      <Header :languagePortuguese="languagePortuguese" :updateLanguage="() => languagePortuguese=!languagePortuguese" />
      <main class="works-content">
        <Projects :languagePortuguese="languagePortuguese" />
      </main>
    </div>
    <Footer :languagePortuguese="languagePortuguese" :updateLanguage="() => languagePortuguese=!languagePortuguese" />
  </div>
</template>

<script setup lang="ts">
const languagePortuguese = ref(true);

onMounted(() => {
  languagePortuguese.value = navigator.language == 'pt-BR'
})
</script>

<style scoped>
.works-content {
  min-height: 100vh;
  padding-top: 12vh;
  position: relative;
  z-index: 1;
}
</style>
