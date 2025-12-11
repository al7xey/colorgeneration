
<template>
    <div id="app">
        <header class="header">
            <div class="header-content">
                <div class="site-title">
                    <h1>Палитра цветов</h1>
                    <p>Создание и управление цветовыми схемами</p>
                </div>
                
                <nav class="navigation">
                    <router-link to="/" class="nav-link">
                        Создание
                    </router-link>
                    <router-link to="/advanced" class="nav-link">
                        Анализ
                    </router-link>
                </nav>
            </div>
        </header>

        <main class="main">
            <router-view />
        </main>

        <footer class="footer">
            <div class="footer-content">
                <!-- Футер оставлен пустым, как просили -->
            </div>
        </footer>
    </div>
</template>

<script setup></script>

<style scoped>
.header {
  background: #ffffff;
  border-bottom: 1px solid #e0e0e0;
  padding: 0 20px;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.site-title h1 {
  font-size: 24px;
  font-weight: 600;
  color: #000000;
  margin-bottom: 4px;
}

.site-title p {
  font-size: 14px;
  color: #666666;
}

.navigation {
  display: flex;
  gap: 20px;
}

.nav-link {
  color: #333333;
  text-decoration: none;
  padding: 8px 16px;
  border-radius: 4px;
  font-size: 15px;
  font-weight: 500;
  transition: background 0.2s;
}

.nav-link:hover {
  background: #f5f5f5;
}

.nav-link.router-link-active {
  background: #f0f0f0;
  color: #000000;
}

.main {
  flex: 1;
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.footer {
  background: #f9f9f9;
  border-top: 1px solid #e0e0e0;
  padding: 20px;
  margin-top: 40px;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  /* Футер пустой, как просили */
}

@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    text-align: center;
    gap: 16px;
  }
  
  .navigation {
    width: 100%;
    justify-content: center;
  }
}
</style>