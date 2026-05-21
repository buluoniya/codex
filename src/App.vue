<script setup>
const navLinks = [
  { href: '#menu', label: '菜单' },
  { href: '#story', label: '关于我们' },
  { href: '#visit', label: '到店信息' },
]

const dishes = [
  {
    name: '慢炖牛肋条',
    description: '红酒与番茄低温慢煮 6 小时，入口即化。',
    image: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=1200&q=80',
  },
  {
    name: '海盐蘑菇意面',
    description: '奶香轻盈，搭配烤蒜片和新鲜欧芹。',
    image: 'https://images.unsplash.com/photo-1565299585323-38174c4a6b0d?auto=format&fit=crop&w=1200&q=80',
  },
  {
    name: '香料烤时蔬拼盘',
    description: '本地农场直送，搭配橄榄油和柑橘酱汁。',
    image: 'https://images.unsplash.com/photo-1515003197210-e0cd71810b5f?auto=format&fit=crop&w=1200&q=80',
  },
]

const stories = [
  {
    title: '从街角小店开始',
    content: '2018 年，山禾食堂从一间 30 平米的小店起步。我们希望做出“每天都能吃”的餐食，足够扎实，也足够温柔。',
  },
  {
    title: '食材是核心',
    content: '我们与周边农场和供应商长期合作，坚持可追溯采购，让每一道菜都新鲜、稳定、有风味层次。',
  },
]

const visitInfo = [
  {
    title: '营业时间',
    lines: ['周一至周五：11:00 - 21:30', '周末：10:30 - 22:00'],
  },
  {
    title: '门店地址',
    lines: ['上海市静安区山禾路 88 号', '地铁 2 号线步行约 5 分钟'],
  },
  {
    title: '联系方式',
    lines: ['电话：021-8888-1234', '邮箱：hello@shanhe-kitchen.cn'],
  },
]
</script>

<template>
  <header class="site-header">
    <div class="container nav">
      <div class="brand">山禾<span>食堂</span></div>
      <nav class="nav-links">
        <a v-for="link in navLinks" :key="link.href" :href="link.href">
          {{ link.label }}
        </a>
      </nav>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <div>
        <h1>在城市中心，吃一口热气腾腾的家常风味</h1>
        <p class="lead">我们坚持当日采购、明火慢炖和季节菜单，把熟悉又新鲜的味道端上你的餐桌。午餐轻松，晚餐热闹，每一餐都值得期待。</p>
        <div class="cta-row">
          <a class="btn btn-primary" href="#visit">立即预订</a>
          <a class="btn btn-outline" href="#menu">查看招牌菜</a>
        </div>
      </div>
      <article class="hero-card">
        <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=1200&q=80" alt="餐馆环境" />
        <p>今日推荐：炭烤鸡腿配柠檬迷迭香汁</p>
      </article>
    </section>

    <section id="menu">
      <h2 class="section-title">招牌菜单</h2>
      <p class="section-note">每一季都会更新，以下是客人最常点的三道菜。</p>
      <div class="dish-grid">
        <article v-for="dish in dishes" :key="dish.name" class="dish">
          <img :src="dish.image" :alt="dish.name" />
          <div class="dish-body">
            <h3>{{ dish.name }}</h3>
            <p>{{ dish.description }}</p>
          </div>
        </article>
      </div>
    </section>

    <section id="story">
      <h2 class="section-title">我们的故事</h2>
      <div class="story">
        <div v-for="story in stories" :key="story.title" class="panel">
          <h4>{{ story.title }}</h4>
          <p>{{ story.content }}</p>
        </div>
      </div>
    </section>

    <section id="visit">
      <h2 class="section-title">到店信息</h2>
      <div class="info">
        <div v-for="item in visitInfo" :key="item.title" class="panel">
          <h4>{{ item.title }}</h4>
          <p v-for="line in item.lines" :key="line">{{ line }}</p>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">© 2026 山禾食堂 · 用热菜欢迎每一位客人</div>
  </footer>
</template>

<style>
:root {
  --bg: #f4efe7;
  --ink: #1f1a16;
  --card: #fffaf2;
  --accent: #d2693c;
  --accent-dark: #9f4420;
  --muted: #6a5b4f;
  --line: #e2d5c4;
  --olive: #5f6d3a;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: "Segoe UI", "PingFang SC", "Noto Sans SC", sans-serif;
  color: var(--ink);
  background:
    radial-gradient(circle at 10% 10%, #f9f4ec 0%, transparent 45%),
    radial-gradient(circle at 90% 90%, #ead8c6 0%, transparent 45%),
    var(--bg);
  line-height: 1.6;
}

.container {
  width: min(1120px, 92vw);
  margin: 0 auto;
}

.site-header {
  padding: 1rem 0;
  position: sticky;
  top: 0;
  backdrop-filter: blur(8px);
  background: color-mix(in srgb, var(--bg), transparent 15%);
  z-index: 30;
  border-bottom: 1px solid var(--line);
}

.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}

.brand {
  font-size: 1.25rem;
  font-weight: 700;
  letter-spacing: 0.04em;
}

.brand span {
  color: var(--accent);
}

.nav-links {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.nav-links a {
  color: var(--ink);
  text-decoration: none;
  font-weight: 600;
}

.hero {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 2rem;
  padding: 4rem 0 3rem;
  align-items: center;
}

h1 {
  margin: 0;
  font-size: clamp(2rem, 5vw, 4rem);
  line-height: 1.1;
}

.lead {
  color: var(--muted);
  margin: 1rem 0 2rem;
  font-size: 1.05rem;
}

.cta-row {
  display: flex;
  gap: 0.8rem;
  flex-wrap: wrap;
}

.btn {
  display: inline-block;
  text-decoration: none;
  padding: 0.75rem 1.2rem;
  border-radius: 999px;
  font-weight: 700;
  border: 1px solid transparent;
  transition: 0.25s ease;
}

.btn-primary {
  background: var(--accent);
  color: #fff;
}

.btn-primary:hover {
  background: var(--accent-dark);
  transform: translateY(-2px);
}

.btn-outline {
  color: var(--ink);
  border-color: var(--line);
  background: #fff7ec;
}

.hero-card {
  background: linear-gradient(155deg, #fffaf2 10%, #f1e1ce 100%);
  border: 1px solid var(--line);
  border-radius: 1.2rem;
  padding: 1.3rem;
  box-shadow: 0 16px 36px rgba(58, 35, 17, 0.13);
  animation: float 6s ease-in-out infinite;
}

.hero-card img {
  width: 100%;
  border-radius: 0.9rem;
  display: block;
  height: 240px;
  object-fit: cover;
}

.hero-card p {
  margin: 0.9rem 0 0;
  font-weight: 600;
  color: var(--olive);
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

section {
  padding: 2.5rem 0;
}

.section-title {
  font-size: 1.7rem;
  margin: 0 0 0.3rem;
}

.section-note {
  margin: 0 0 1.4rem;
  color: var(--muted);
}

.dish-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.dish {
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 1rem;
  overflow: hidden;
}

.dish img {
  width: 100%;
  height: 170px;
  object-fit: cover;
  display: block;
}

.dish-body {
  padding: 1rem;
}

.dish h3 {
  margin: 0 0 0.35rem;
  font-size: 1.1rem;
}

.dish p {
  margin: 0;
  color: var(--muted);
  font-size: 0.95rem;
}

.story {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.2rem;
}

.panel {
  background: #fffaf2;
  border: 1px solid var(--line);
  border-radius: 1rem;
  padding: 1.1rem;
}

.panel h4 {
  margin: 0 0 0.45rem;
  color: var(--accent-dark);
}

.info {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.info .panel p {
  margin: 0.3rem 0;
}

.site-footer {
  padding: 1.6rem 0 2.2rem;
  border-top: 1px solid var(--line);
  color: var(--muted);
  text-align: center;
}

@media (max-width: 900px) {
  .hero,
  .story {
    grid-template-columns: 1fr;
  }
  .dish-grid,
  .info {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 620px) {
  .dish-grid,
  .info {
    grid-template-columns: 1fr;
  }
}
</style>
