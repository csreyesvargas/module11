<template>
  <div id="app">
    <nav>
      <router-link to="/about">About</router-link> |
      <a href="https://csreyesvargas.github.io/vue-pages/" target="_blank">Random Quotes</a> |
      <router-link to="/contact">Contact</router-link>
    </nav>
    <router-view/>
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>

<style>
#app {
  font-family: Arial, sans-serif;
  text-align: center;
  margin-top: 20px;
}

nav {
  padding: 20px;
}

nav a {
  padding: 10px;
  text-decoration: none;
  color: #42b983;
}

nav a:hover {
  text-decoration: underline;
}
</style>
