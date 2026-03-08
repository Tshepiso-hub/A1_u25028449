<!--Tshepiso Sekoto u25028449-->
<script setup>
  const { data, pending, error } = await useFetch('https://randomfox.ca/floof/')
</script>

<template>
    <div>
        <h1>My Projects</h1>

        <div class="project">
        <div class="card">
            <h2>Project 1</h2>
            <p>COS110 Assignment 1</p>
        </div>

        <div class="card">
            <h2>Project 2</h2>
            <p>COS110 Assignment 2</p>
        </div>

        <div class="card">
            <h2>Project 3</h2>
            <p>COS110 Assignment 3</p>
        </div>
        </div>

        <div class="animal">
            <h2>Random Fox Image</h2>

            <p v-if="pending">Loading activity</p>
            <p v-if="error">Could not load activity</p>

            <img v-if="data" :src="data.image" width="300">
        </div>
        <NuxtLink to="/">Back Home</NuxtLink>
    </div>
</template>

<style scoped>
  .project {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
  }

  .card {
    background: white;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 8px;
    box-shadow: 0px 2px 6px rgba(0,0,0,0.1);
  }

  .animal {
    margin-top: 40px;
    text-align: center;
  }
</style>