<template>
  <div>
    <h1>Page Not Found</h1>
    <p>The page you are looking for was not found</p>
    <GoBack />
  </div>
</template>

<script>
import GoBack from '../components/GoBack.vue'

export default {
  name: 'NotFound',
  components: {
    GoBack
  }
}
</script>
