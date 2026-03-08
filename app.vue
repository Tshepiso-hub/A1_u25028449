<!--Tshepiso Sekoto u25028449-->
<template>
    <div>
        <header class="navbar">

            <nav>
                <NuxtLink to="/">Home</NuxtLink>
                <NuxtLink to="/projects">Projects</NuxtLink>
                <NuxtLink to="/contact">Contact</NuxtLink>
            </nav>
        </header>

        <main class="content">
            <NuxtPage />
        </main>
    </div>
</template>

<style scoped>
  body {
    margin: 0;
    font-family: Ariel, Helvetica, sans-serif;
    background-color: #f5f5f5;
  }

  .navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #1f2937;
    padding: 15px 40px;
  }

  .logo {
    color: white;
  }

  nav a {
    color: white;
    margin-left: 20px;
    text-decoration: none;
    font-weight: bold;
  }

  nav a:hover {
    color: #38bdf8;
  }

  .content {
    max-width: 900px;
    margin: auto;
    padding: 40px;
  }
</style>