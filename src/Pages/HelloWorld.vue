<template>
  <div class="home">
    <Header />

    <main class="top-section">
        <div class="top-content">
            <div class="text-block">
                <div class="title"><h1>Вкусно и быстро</h1></div>
                <div class="subtitle"><h2>Готовим и доставляем быстро</h2></div>

                <div class="features">
                    <div class="feature-item" v-for="item in features" :key="item.text">
                        <img :src="item.icon" alt="иконки" class="feature-icon" />
                        <div class="feature-text">{{ item.text }}</div>
                    </div>
                </div>

                <button class="menu-btn">Посмотреть меню</button>
            </div>

            <div class="image-block">
                <img src="/public/assets/images/MainBurger.png" alt="Бургер" class="top-image" />
            </div>
        </div>
    </main>



    <section class="burgers">
      <h2>Популярные бургеры</h2>
      <div class="burgers-grid">
        <div class="burger-card" v-for="burger in burgers" :key="burger.id">
            <div class="burger-img">
                <img :src="burger.image" :alt="burger.name" />
            </div>
            <div class="burger-title">{{ burger.name }}</div>
            <div class="burger-desc">{{ burger.description }}</div>
            <button class="order-btn" @click="orderBurger(burger)">Заказать</button>
        </div>
      </div>
    </section>

    <section>
      <div class="contact-container">
        <h2>Связаться с нами</h2>
        <form>
          <input type="text" placeholder="Имя" />
          <input type="email" placeholder="Почта" />
          <input type="text" placeholder="Сообщение" class="message-input" />
          <button class="send-btn">Отправить</button>
        </form>
      </div>
    </section>


    <Footer />
  </div>
</template>

<script>
import Header from './Components/Header.vue'
import Footer from './Components/Footer.vue'

import Chedder from '../../public/assets/images/Chedder.png'
import Texas from '../../public/assets/images/Chedder.png'

export default {
  components: { Header, Footer },
    data() {
        return {
            burgers: [
                { id: 1, name: 'Чеддер КИНГ', description: 'Двойной сыр, сочная котлета, бекон, майонез', image: Chedder },
                { id: 2, name: 'Острый Техас', description: 'Пикантный бургер с перцем халапеньо, BBQ соус', image: Texas }
            ],
            features: [
                { icon: '/public/assets/icons/Burger.svg', text: 'Свежие ингредиенты' },
                { icon: '/public/assets/icons/Delivery.svg', text: 'Доставка за 30 мин' },
                { icon: '/public/assets/icons/Flame.svg', text: 'Вкусно' },
                { icon: '/public/assets/icons/Smile.svg', text: '1000+ довольных клиентов' }
            ]
        }
    }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Sansation&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Roboto&display=swap');

.home {
  background: #161616;
  color: white;
  min-height: 100vh;
}


.top-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 50px;
}

.text-block {
  flex: 1;
}

.image-block {
  flex: 1;
  display: flex;
  justify-content: flex-end;
}

.top-image {
  width: 700px;
  height: auto;
  object-fit: contain;
  margin-right: -100px;
}

.top-section {
  padding: 0px 10%;
  font-family: 'Sansation', 'sans-serif';
}

.title {
  font-size: 46px;
  margin-left: -3px;
}

.subtitle {
  font-size: 36px;
  margin-top: -40px;
  margin-right: -70px;
}

.menu-btn {
  background: #d7261e;
  border: none;
  padding: 20px 100px;
  border-radius: 15px;
  margin-top: 40px;
  font-size: 26px;
  cursor: pointer;
  color: white;
}

.burgers {
  padding: 50px 10%;
  font-family: 'Roboto', 'sans-serif';
}

.burgers h2 {
  font-size: 40px;
  font-family: 'Sansation', 'sans-serif';
  margin-bottom: 50px;
}

.burgers-grid {
  display: flex;
  gap: 50px;
  justify-content: center;
}

.burger-card:hover {
  transform: translateY(-10px);
}

.burger-card {
  background: #1a1a1a;
  border-radius: 25px;
  overflow: hidden;
  width: 100%;
  height: 550px; 
  display: flex;
  flex-direction: column;
  justify-content: space-between; 
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}


.burger-img {
  flex: 1; 
  display: flex;
  justify-content: center;
  align-items: center;
  background: #222;
}

.burger-img img {
  width: 100%;
  height: 100%;
  object-fit: cover; 
}

.burger-title {
  font-size: 40px;
  font-weight: bold;
  margin-bottom: 10px;
  margin-top: 10px;
  text-align: center;
}

.burger-desc {
  font-size: 24px;
  opacity: 0.8;
  margin-bottom: 20px;
  text-align: center;
}

.order-btn {
  background: #d7261e;
  border: none;
  padding: 10px 0; 
  width: 300px;      
  border-radius: 15px;
  cursor: pointer;
  color: white;
  font-size: 32px;
  margin: 0 auto;   
  display: block;
  margin-bottom: 20px;
}

.order-btn:hover {
  background: #b81f18;
}



.contact-container {
  background: url('/public/assets/images/background.png') center / cover no-repeat;
  max-width: 1200px;
  margin: 0 auto;
  padding: 30px;
  border-radius: 15px;
  margin-bottom: 50px;
}

.contact-container h2 {
  font-size: 40px;
  font-family: 'Sansation', sans-serif;
  margin-bottom: 30px;
  text-align: center;
}

.contact-container form input {
  width: 100%;
  background: rgba(255, 255, 255, 0.75);
  border: none;
  border-radius: 15px;
  padding: 14px;
  margin-bottom: 18px;
  font-size: 16px;
  box-sizing: border-box;
}

.message-input {
  height: 120px;
}

.send-btn {
  background: #d7261e;
  border: none;
  padding: 12px 40px;
  border-radius: 15px;
  cursor: pointer;
  color: white;
  font-size: 22px;
  display: block;
  margin: 10px auto 0;
  transition: 0.2s;
}

.send-btn:hover {
  background: #b81f18;
}


.features {
  display: flex;
  gap: 40px;
  margin-top: -10px;
  align-items: center;
}

.feature-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.feature-icon {
  width: 50px; 
  height: 50px;
  margin-bottom: 8px;
}

.feature-text {
  font-size: 14px;
}
</style>
