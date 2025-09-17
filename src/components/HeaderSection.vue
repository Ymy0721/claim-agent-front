<template>
  <header class="header-section">
    <div class="container">
      <div class="header-content">
        <div class="logo-section">
          <div class="product-icon">🧠</div>
          <h1 class="main-title">
            <span class="title-text">智识领航</span>
          </h1>
        </div>
        <div class="slogan">
          <div class="dynamic-effect">
            <span>智</span>
            <span>能</span>
            <span>匹</span>
            <span>配</span>
            <span>·</span>
            <span>精</span>
            <span>准</span>
            <span>认</span>
            <span>领</span>
          </div>
          <p class="slogan-text">基于多智能体协同的学术成果智能认领平台</p>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
// HeaderSection 组件
</script>

<style scoped>
.header-section {
  background: linear-gradient(90deg, #ff7e5f, #feb47b);
  color: #fff;
  padding: 60px 0;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  animation: fadeIn 2s ease-in-out;
  position: relative;
  overflow: hidden;
}

.header-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 100" fill="rgba(255,255,255,0.1)"><polygon points="0,100 1000,0 1000,100"/></svg>');
  background-size: cover;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;
  position: relative;
  z-index: 1;
}

.header-content {
  text-align: center;
}

.logo-section {
  margin-bottom: 30px;
}

.product-icon {
  font-size: 4rem;
  margin-bottom: 20px;
  display: inline-block;
  animation: pulse 2s infinite;
}

.main-title {
  margin: 0;
}

.title-text {
  display: block;
  font-size: 3.5rem;
  font-weight: bold;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
  margin-bottom: 10px;
  letter-spacing: 2px;
}

.subtitle {
  display: block;
  font-size: 1.5rem;
  font-weight: 300;
  opacity: 0.9;
  letter-spacing: 1px;
}

.slogan {
  margin-top: 40px;
}

.dynamic-effect {
  margin-bottom: 20px;
}

.dynamic-effect span {
  display: inline-block;
  font-size: 2rem;
  font-weight: bold;
  color: #fff;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
  animation: bounce 1.5s infinite;
  margin: 0 5px;
}

.dynamic-effect span:nth-child(1) { animation-delay: 0s; }
.dynamic-effect span:nth-child(2) { animation-delay: 0.1s; }
.dynamic-effect span:nth-child(3) { animation-delay: 0.2s; }
.dynamic-effect span:nth-child(4) { animation-delay: 0.3s; }
.dynamic-effect span:nth-child(5) { animation-delay: 0.4s; }
.dynamic-effect span:nth-child(6) { animation-delay: 0.5s; }
.dynamic-effect span:nth-child(7) { animation-delay: 0.6s; }
.dynamic-effect span:nth-child(8) { animation-delay: 0.7s; }
.dynamic-effect span:nth-child(9) { animation-delay: 0.8s; }

.slogan-text {
  font-size: 1.2rem;
  opacity: 0.9;
  letter-spacing: 1px;
  font-weight: 300;
}

@media (max-width: 768px) {
  .title-text {
    font-size: 2.5rem;
  }
  
  .subtitle {
    font-size: 1.2rem;
  }
  
  .dynamic-effect span {
    font-size: 1.5rem;
    margin: 0 2px;
  }
  
  .slogan-text {
    font-size: 1rem;
  }
}
</style>