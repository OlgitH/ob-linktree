<script setup>
import { ref } from 'vue'

const isDark = ref(document.documentElement.classList.contains('dark'))

function toggleTheme() {
  isDark.value = !isDark.value
  document.documentElement.classList.toggle('dark', isDark.value)
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
}

const links = [
  {
    label: "Personal Portfolio",
    url: "https://oliverberman.net",
  },
  {
    label: "Company Site",
    url: "https://greencrown.studio",
  },
  {
    label: "LinkedIn",
    url: "https://www.linkedin.com/in/oliver-berman-9b199939/",
    icon: "linkedin",
  },
];

const links2 = [
  {
    label: "Explore Bath & Bristol",
    url: "https://www.bath2bristol.co.uk",
  },
];
</script>

<template>
  <div id="center">
    <button
      id="theme-toggle"
      type="button"
      @click="toggleTheme"
      :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
    >
      <svg v-if="isDark" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <circle cx="12" cy="12" r="4" />
        <path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41" />
      </svg>
      <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79Z" />
      </svg>
    </button>
    <img id="logo" :src="isDark ? '/logo-white.png' : '/logo-dark.png'" alt="Oliver Berman" />
    <p id="blurb">Web developer based near Bath and Bristol</p>
    <ul id="links">
      <li v-for="link in links" :key="link.url">
        <a :href="link.url" target="_blank" rel="noopener noreferrer">
          <svg
            v-if="link.icon === 'linkedin'"
            class="link-icon"
            viewBox="0 0 24 24"
            aria-hidden="true"
          >
            <mask id="linkedin-cutout">
              <rect width="24" height="24" rx="6" fill="#fff" />
              <text
                x="12"
                y="16.5"
                text-anchor="middle"
                font-family="Arial, Helvetica, sans-serif"
                font-weight="700"
                font-size="12"
                fill="#000"
              >
                in
              </text>
            </mask>
            <rect
              width="24"
              height="24"
              rx="6"
              fill="#05201f"
              mask="url(#linkedin-cutout)"
            />
          </svg>
          {{ link.label }}
        </a>
      </li>
    </ul>
    <hr />
    <ul id="other-links">
      <li v-for="link in links2" :key="link.url">
        <a :href="link.url" target="_blank" rel="noopener noreferrer">
          {{ link.label }}
        </a>
      </li>
    </ul>
  </div>
</template>
