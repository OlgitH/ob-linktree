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
  },
  
]

const links2 = [
{
    label: 'Explore Bath & Bristol',
    url: 'https://www.bath2bristol.co.uk',
  },
  {
    label: 'Handyman Services',
    url: 'https://www.greencrownservices.co.uk',
  },

]
</script>

<template>
  <div id="center">
    <h1>Oliver Berman</h1>
    <p id="blurb">I am a web developer based in Bath and Bristol</p>
    <ul id="links">
      <li v-for="link in links" :key="link.url">
        <a :href="link.url" target="_blank" rel="noopener noreferrer">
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
