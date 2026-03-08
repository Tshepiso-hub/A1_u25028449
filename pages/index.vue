<!-- Tshepiso Sekoto u25028449-->
<script setup>
  const { data, pending, error } = await useFetch('https://dog.ceo/api/breeds/image/random')
</script>

<template>
    <div class="container">
        <h1>Tshepiso Sekoto</h1>

        <img src="/public/images/20260302_101942.jpg" class="profile">

        <p>
            I am a second year Bsc Information and Knowledge Systems student.
            I interests include reading as well as modelling. 
        </p>

        <h2>Random Dog Image</h2>
        <img v-if="data" :src="data.message" class="dog">
    </div>
</template>

<style scoped>
  .container {
    text-align: center;
  }

  .profile {
    width: 200px;
    border-radius: 50%;
    margin-bottom: 20px;
  }

  p {
    font-size: 18px;
    color: #444;
  }

  .dog {
    width: 300px;
    border-radius: 10px;
    margin-top: 15px;
  }
</style>