<template>
  <header class="header">
    <img src="/NavBar/logo.svg" alt="logo" class="logo">
    <nav class="navigation">
        <ul class="navigation__list">
            <li class="nav-item"><a class="nav-link" href="#">About</a></li>
            <li class="nav-item"><a class="nav-link" href="#">Services</a></li>
            <li class="nav-item"><a class="nav-link" href="#">Client</a></li>
            <li class="nav-item"><a class="nav-link" href="#">Blog</a></li>
            <li class="nav-item"><a class="nav-link" href="#">Contact</a></li>
        </ul>
    </nav>
  </header>
</template>

<script>
  export default {
    
  }
</script>

<style scoped>
  .header {
    margin-top: 54px;
    margin-bottom: 50px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .navigation__list {
    display: flex;
    gap: 25px;
    font-size: 16px;
  }

  .nav-link {
    text-decoration: none;
    color: black;
    font-weight: 400;
  }
</style>