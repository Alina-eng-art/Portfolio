<template>
  <div class="portfolio-card">

    <!-- зображення проекту -->
    <img :src="image" alt="project" />

    <!-- заголовок проекту -->
    <h3>{{ title }}</h3>
    <!-- опис проекту -->
    <p>{{ description }}</p>
<!-- технології, що використовуються -->
    <span class="tech">{{ tech }}</span>

   <!-- блок із кнопками для проекту -->
    <div class="buttons">
<!-- кнопка для відкриття повного проекту -->
      <a :href="link" target="_blank">
        <button class="details">
          {{ t().portfolio.details }}
        </button>
      </a>

<!-- кнопка для відкриття github репозиторія -->
      <a :href="github" target="_blank">
        <button class="github">GitHub</button>
      </a>
    </div>

  </div>
</template>

<script setup>
// импортируем функцию для получения переводов
import { t } from '../i18n'

// определяем пропсы которые получает компонент
defineProps({
  title: String, // название проекта
  description: String, // описание проекта
  image: String, // путь к изображению проекта
  tech: String, // используемые технологии
  link: String, // ссылка на проект
  github: String // ссылка на github репозиторий
})
</script>