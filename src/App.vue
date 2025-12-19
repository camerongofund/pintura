<script setup>
import ProfileImageEditor from "./ProfileImageEditor.vue";
</script>

<template>
  <div class="app-container">
    <h1>Profile Image Editor Demo</h1>
    <ProfileImageEditor />
  </div>
</template>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Inter', '-apple-system', 'Helvetica Neue', Helvetica, Arial, sans-serif;
  background-color: #f8f8f8;
  color: #333;
}

.app-container {
  padding: 24px;
}

h1 {
  text-align: center;
  color: #333;
  font-size: 24px;
  font-weight: 600;
  margin-bottom: 32px;
}
</style>
