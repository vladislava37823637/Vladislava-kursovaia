<template>
  <footer class="footer">
    <div class="footer-content">
      <div class="footer-header">
        <div class="title">Контакты</div>
        <div class="socials">
          <img src="/public/assets/icons/VK.svg" alt="Вк">
          <img src="/public/assets/icons/WA.svg" alt="Ватсап">
          <img src="/public/assets/icons/TG.svg" alt="Телега">
        </div>
      </div>
      <div class="footer-info">
        <div>+7 (924) 301-62-54</div>
        <div>г. Владивосток, ул. Шепеткова 14</div>
      </div>
    </div>
  </footer>

</template>

<script>
export default {
    name: 'Footer',
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Roboto&display=swap');
.footer {
  background: #000;
  padding: 40px 10%;
  color: white;
  font-family: 'Roboto', sans-serif;
}

.footer-content {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.footer-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.title {
  font-size: 30px;
}

.socials {
  display: flex;
  gap: 15px;
}

.footer-info {
  font-size: 16px;
  opacity: 0.9;
}

</style>
