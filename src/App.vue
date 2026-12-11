<template>

  <!-- інтро екран з привітанням -->
  <WelcomeIntro @finished="finishIntro" />

<!-- навігаційна панель відображається після інтро -->
  <Navbar v-if="showSite" />

<!-- основний контент сайту -->
  <div :class="{ 'site-visible': showSite }" class="site">

<!-- маршрути програми (домашня сторінка тощо) -->
    <router-view :showSite="showSite" />

<!-- футер наприкінці сайту -->
    <Footer />

  </div>

</template>

<script setup>
import { ref } from 'vue'

import WelcomeIntro from './components/WelcomeIntro.vue'
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'

// сайт прихований поки що йде інтро
const showSite = ref(false)

// показати сайт після інтро
const finishIntro = () => {
  showSite.value = true
}
</script>

<style>

/* основной контейнер с минимальной высотой экрана */
.site {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* контент растягивается чтобы займать доступное место */
.site > *:not(footer) {
  flex: 1;
}

/* начальное состояние - сайт невидим */
.site {
  opacity: 0;
  transition: opacity 1.2s ease;
}

/* сайт становится видим после интро */
.site-visible {
  opacity: 1;
}

</style>