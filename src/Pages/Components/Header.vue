<template>
  <header class="header">
    <div class="logo"><img src="/public/assets/icons/Logo.svg" alt=""></div>
    <nav class="nav">
      <a href="/">Главная</a>
      <a href="#">Меню</a>
      <a href="#">Акции</a>
      <a href="#">Контакты</a>
    </nav>
  </header>
</template>

<script>
export default {
    name: 'Header',
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Roboto&display=swap');
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 10%;
  background: #000;
  font-family: 'Roboto', 'sans-serif';
}

.nav a {
  margin-left: 25px;
  text-decoration: none;
  color: white;
  font-size: 20px;
}

.nav a:hover {
  color: #d7261e;
}
</style>
