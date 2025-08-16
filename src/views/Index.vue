<template>
  <div class="blog-container">
    <!-- 导航栏 -->
    <header class="blog-header">
      <div class="logo">个人博客</div>
      <nav class="nav-menu">
        <ul>
          <li><a href="#">首页</a></li>
          <li><a href="#">文章</a></li>
          <li><a href="#">相册</a></li>
          <li><a href="#">日记</a></li>
          <li><a href="#">关于</a></li>
        </ul>
      </nav>
    </header>

    <!-- 主体内容 -->
    <main class="blog-main">
      <!-- 侧边栏 -->
      <aside class="blog-sidebar">
        <div class="sidebar-section">
          <h3>文章分类</h3>
          <ul class="category-list">
            <li><a href="#">技术</a></li>
            <li><a href="#">生活</a></li>
            <li><a href="#">旅行</a></li>
            <li><a href="#">美食</a></li>
          </ul>
        </div>

        <div class="sidebar-section">
          <h3>热门标签</h3>
          <div class="tag-cloud">
            <a href="#">Vue3</a>
            <a href="#">JavaScript</a>
            <a href="#">HTML5</a>
            <a href="#">CSS3</a>
            <a href="#">摄影</a>
          </div>
        </div>

        <div class="sidebar-section">
          <h3>最新文章</h3>
          <ul class="recent-articles">
            <li><a href="#">Vue3 组件通信方式总结</a></li>
            <li><a href="#">Element Plus 使用指南</a></li>
            <li><a href="#">Markdown 语法详解</a></li>
          </ul>
        </div>
      </aside>

      <!-- 文章列表 -->
      <section class="article-list">
        <div class="article-item">
          <h2 class="article-title"><a href="#">Vue3 组件通信方式总结</a></h2>
          <div class="article-meta">
            <span>发布时间: 2023-10-15</span>
            <span>分类: 技术</span>
            <span>阅读: 234</span>
          </div>
          <div class="article-excerpt">
            本文总结了 Vue3 中常用的组件通信方式，包括 props、emit、provide/inject、pinia 等...
          </div>
          <a href="#" class="read-more">阅读更多</a>
        </div>

        <div class="article-item">
          <h2 class="article-title"><a href="#">Element Plus 使用指南</a></h2>
          <div class="article-meta">
            <span>发布时间: 2023-10-10</span>
            <span>分类: 技术</span>
            <span>阅读: 189</span>
          </div>
          <div class="article-excerpt">
            Element Plus 是一套基于 Vue3 的桌面端组件库，本文介绍了如何快速上手使用 Element Plus...
          </div>
          <a href="#" class="read-more">阅读更多</a>
        </div>

        <div class="article-item">
          <h2 class="article-title"><a href="#">Markdown 语法详解</a></h2>
          <div class="article-meta">
            <span>发布时间: 2023-10-05</span>
            <span>分类: 技术</span>
            <span>阅读: 156</span>
          </div>
          <div class="article-excerpt">
            Markdown 是一种轻量级标记语言，本文详细介绍了 Markdown 的各种语法，帮助你快速掌握...
          </div>
          <a href="#" class="read-more">阅读更多</a>
        </div>
      </section>
    </main>

    <!-- 页脚 -->
    <footer class="blog-footer">
      <p>© 2023 个人博客. 保留所有权利.</p>
    </footer>
  </div>
</template>

<script setup>
// 这里可以导入需要的组件和数据
</script>

<style scoped>
/* 基础样式 */
.blog-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* 头部样式 */
.blog-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background-color: #fff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.logo {
  font-size: 1.5rem;
  font-weight: bold;
  color: #333;
}

.nav-menu ul {
  display: flex;
  list-style: none;
}

.nav-menu li {
  margin-left: 1.5rem;
}

.nav-menu a {
  text-decoration: none;
  color: #333;
  font-weight: 500;
  transition: color 0.3s;
}

.nav-menu a:hover {
  color: #42b983;
}

/* 主体内容样式 */
.blog-main {
  display: flex;
  flex: 1;
  padding: 2rem;
}

/* 侧边栏样式 */
.blog-sidebar {
  width: 250px;
  padding-right: 2rem;
}

.sidebar-section {
  margin-bottom: 2rem;
  background-color: #fff;
  padding: 1rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.sidebar-section h3 {
  margin-top: 0;
  padding-bottom: 0.5rem;
  border-bottom: 1px solid #eee;
}

.category-list,
.recent-articles {
  list-style: none;
  padding: 0;
}

.category-list li,
.recent-articles li {
  margin-bottom: 0.5rem;
}

.category-list a,
.recent-articles a {
  text-decoration: none;
  color: #666;
  transition: color 0.3s;
}

.category-list a:hover,
.recent-articles a:hover {
  color: #42b983;
}

.tag-cloud {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag-cloud a {
  text-decoration: none;
  color: #666;
  background-color: #f5f5f5;
  padding: 0.25rem 0.75rem;
  border-radius: 1rem;
  font-size: 0.875rem;
  transition: all 0.3s;
}

.tag-cloud a:hover {
  background-color: #42b983;
  color: #fff;
}

/* 文章列表样式 */
.article-list {
  flex: 1;
}

.article-item {
  background-color: #fff;
  padding: 1.5rem;
  margin-bottom: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.article-title {
  margin-top: 0;
}

.article-title a {
  text-decoration: none;
  color: #333;
  transition: color 0.3s;
}

.article-title a:hover {
  color: #42b983;
}

.article-meta {
  display: flex;
  color: #888;
  font-size: 0.875rem;
  margin-bottom: 1rem;
}

.article-meta span {
  margin-right: 1rem;
}

.article-excerpt {
  color: #666;
  margin-bottom: 1rem;
}

.read-more {
  display: inline-block;
  color: #42b983;
  text-decoration: none;
  font-weight: 500;
}

/* 页脚样式 */
.blog-footer {
  text-align: center;
  padding: 1.5rem;
  background-color: #f5f5f5;
  color: #888;
}
</style>