<template>
  <div class="index-container">
    <!-- 顶部导航栏 -->
    <el-header class="header">
      <div class="logo">个人博客</div>
      <el-menu
        :default-active="activeTab"
        mode="horizontal"
        @select="handleMenuSelect"
      >
        <el-menu-item index="article">文章分类</el-menu-item>
        <el-menu-item index="html">HTML小玩具</el-menu-item>
        <el-menu-item index="markdown">Markdown编辑器</el-menu-item>
        <el-menu-item index="picture">照片墙</el-menu-item>
      </el-menu>
    </el-header>

    <!-- 主要内容区域 -->
    <el-main class="main-content">
      <el-card shadow="hover">
        <component :is="currentComponent"></component>
      </el-card>
    </el-main>

    <!-- 页脚 -->
    <el-footer class="footer">
      <p>© 2023 个人博客 - 技术与生活的记录</p>
    </el-footer>
  </div>
</template>

<script setup>
import { ref, defineAsyncComponent } from 'vue';

// 异步导入组件
const ArticleView = defineAsyncComponent(() => import('./ArticleView.vue'));
const HtmlTools = defineAsyncComponent(() => import('./HtmlTools.vue'));
const MDWriter = defineAsyncComponent(() => import('./MDWriter.vue'));
const PictureWall = defineAsyncComponent(() => import('./PictureWall.vue'));

// 当前激活的标签
const activeTab = ref('article');

// 当前显示的组件
const currentComponent = ref(ArticleView);

// 处理菜单选择
const handleMenuSelect = (index) => {
  activeTab.value = index;
  switch (index) {
    case 'article':
      currentComponent.value = ArticleView;
      break;
    case 'html':
      currentComponent.value = HtmlTools;
      break;
    case 'markdown':
      currentComponent.value = MDWriter;
      break;
    case 'picture':
      currentComponent.value = PictureWall;
      break;
    default:
      currentComponent.value = ArticleView;
  }
};
</script>

<style scoped>
.index-container {
  height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  background-color: #fff;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  padding: 0 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 24px;
  font-weight: bold;
  color: #42b983;
}

.main-content {
  flex: 1;
  padding: 20px;
  overflow: auto;
}

.footer {
  text-align: center;
  padding: 10px;
  color: #909399;
  background-color: #f5f7fa;
}
</style>