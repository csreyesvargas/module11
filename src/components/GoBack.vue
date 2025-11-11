<template>
  <button @click="goBack">Go Back</button>
</template>

<script>
export default {
  name: 'GoBack',
  methods: {
    goBack() {
      this.$router.go(-1)
    }
  }
}
</script>

<style scoped>
button {
  margin-top: 20px;
  padding: 10px 20px;
}
</style>
