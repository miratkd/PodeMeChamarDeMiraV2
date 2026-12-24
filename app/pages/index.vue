<template>
  <div>
    <div class="content-container">
      <Header :languagePortuguese="languagePortuguese" :updateLanguage="() => languagePortuguese=!languagePortuguese" />
      <Introduction :languagePortuguese="languagePortuguese"/>
      <Skills :languagePortuguese="languagePortuguese"/>
      <Projects :languagePortuguese="languagePortuguese" :compact="true"/>
    </div>
    <Footer :languagePortuguese="languagePortuguese" :updateLanguage="() => languagePortuguese=!languagePortuguese"/>

    
  </div>
</template>

<script setup lang="ts">
const languagePortuguese = ref(true);

onMounted(() => {
  languagePortuguese.value = navigator.language == 'pt-BR'
})
</script>


