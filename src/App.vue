<script setup>
const links = [
  {
    label: 'Personal Portfolio',
    url: 'https://oliverberman.net',
  },
  {
    label: 'Company Site',
    url: 'https://greencrown.studio',
  },
    {
    label: 'LinkedIn',
    url: 'https://www.linkedin.com/in/oliver-berman-9b199939/',
    icon: 'linkedin',
  },
  
]

const links2 = [
{
    label: 'Explore Bath & Bristol',
    url: 'https://www.bath2bristol.co.uk',
  },
]
</script>

<template>
  <div id="center">
    <img id="logo" src="/logo-white.png" alt="Oliver Berman" />
    <p id="blurb">Web developer based in Bath and Bristol</p>
    <ul id="links">
      <li v-for="link in links" :key="link.url">
        <a :href="link.url" target="_blank" rel="noopener noreferrer">
          <svg v-if="link.icon === 'linkedin'" class="link-icon" viewBox="0 0 24 24" aria-hidden="true">
            <mask id="linkedin-cutout">
              <rect width="24" height="24" rx="6" fill="#fff"/>
              <text x="12" y="16.5" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-weight="700" font-size="12" fill="#000">in</text>
            </mask>
            <rect width="24" height="24" rx="6" fill="#05201f" mask="url(#linkedin-cutout)"/>
          </svg>
          {{ link.label }}
        </a>
      </li>
    </ul>
    <hr>
    <ul id="other-links">
      <li v-for="link in links2" :key="link.url">
        <a :href="link.url" target="_blank" rel="noopener noreferrer">
          {{ link.label }}
        </a>
      </li>
    </ul>
  </div>
</template>
