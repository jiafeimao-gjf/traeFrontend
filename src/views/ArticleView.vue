<template>
  <div class="article-view-container">
    <el-container>
      <el-header>文章分类</el-header>
      <el-main>
        <el-row :gutter="20">
          <el-col :span="6">
            <!-- 侧边栏：分类和标签 -->
            <div class="category-sidebar">
              <h3>文章分类</h3>
              <el-tree
                :data="categories"
                :props="categoryProps"
                @node-click="handleCategoryClick"
              ></el-tree>

              <h3 class="mt-4">热门标签</h3>
              <div class="tag-cloud">
                <el-tag
                  v-for="tag in tags"
                  :key="tag.id"
                  @click="handleTagClick(tag.name)"
                  :size="'medium'"
                  :type="tag.type"
                  :closable="false"
                >
                  {{ tag.name }}
                </el-tag>
              </div>
            </div>
          </el-col>
          <el-col :span="18">
            <!-- 文章列表 -->
            <div class="article-list">
              <el-card v-for="article in articles" :key="article.id" shadow="hover">
                <template #header>
                  <div class="card-header">
                    <span>{{ article.title }}</span>
                    <el-button
                      type="text"
                      size="small"
                      @click="viewArticle(article.id)"
                    >
                      查看详情
                    </el-button>
                  </div>
                </template>
                <div class="card-body">
                  <p class="article-summary">{{ article.summary }}</p>
                  <div class="article-meta">
                    <span>{{ article.category }}</span>
                    <span>{{ article.publishDate }}</span>
                    <span>{{ article.readCount }} 阅读</span>
                  </div>
                </div>
              </el-card>

              <!-- 分页 -->
              <div class="pagination-container">
                <el-pagination
                  v-model:current-page="currentPage"
                  :page-sizes="[10, 20, 50, 100]"
                  layout="total, sizes, prev, pager, next, jumper"
                  :total="totalArticles"
                  @size-change="handleSizeChange"
                  @current-change="handleCurrentChange"
                />
              </div>
            </div>
          </el-col>
        </el-row>
      </el-main>
    </el-container>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { ElMessage } from 'element-plus';
import request from '@/utils/request';

// 分类数据
const categories = ref([]);
const categoryProps = {
  label: 'name',
  children: 'children'
};

// 标签数据
const tags = ref([]);

// 文章数据
const articles = ref([]);
const currentPage = ref(1);
const totalArticles = ref(0);
const pageSize = ref(10);

// 加载分类数据
const loadCategories = async () => {
  try {
    const response = await request.get('/api/categories');
    categories.value = response.data;
  } catch (error) {
    ElMessage.error('加载分类失败');
    console.error('Failed to load categories:', error);
  }
};

// 加载标签数据
const loadTags = async () => {
  try {
    const response = await request.get('/api/tags');
    // 为标签随机生成类型
    tags.value = response.data.map(tag => ({
      ...tag,
      type: ['primary', 'success', 'warning', 'danger', 'info'][Math.floor(Math.random() * 5)]
    }));
  } catch (error) {
    ElMessage.error('加载标签失败');
    console.error('Failed to load tags:', error);
  }
};

// 加载文章数据
const loadArticles = async (page = 1, size = 10, categoryId = null, tagName = null) => {
  try {
    const params = {
      page,
      size
    };

    if (categoryId) params.categoryId = categoryId;
    if (tagName) params.tagName = tagName;

    const response = await request.get('/api/articles', { params });
    articles.value = response.data.items;
    totalArticles.value = response.data.total;
  } catch (error) {
    ElMessage.error('加载文章失败');
    console.error('Failed to load articles:', error);
  }
};

// 处理分类点击
const handleCategoryClick = (data) => {
  loadArticles(1, pageSize.value, data.id);
};

// 处理标签点击
const handleTagClick = (tagName) => {
  loadArticles(1, pageSize.value, null, tagName);
};

// 查看文章详情
const viewArticle = (articleId) => {
  // 这里可以实现跳转到文章详情页的逻辑
  ElMessage(`查看文章ID: ${articleId}`);
};

// 分页处理
const handleSizeChange = (size) => {
  pageSize.value = size;
  loadArticles(currentPage.value, size);
};

const handleCurrentChange = (current) => {
  currentPage.value = current;
  loadArticles(current, pageSize.value);
};

// 初始加载数据
onMounted(() => {
  loadCategories();
  loadTags();
  loadArticles();
});
</script>

<style scoped>
.article-view-container {
  height: 100%;
}

.category-sidebar {
  padding: 16px;
  background-color: #f5f7fa;
  border-radius: 8px;
}

.tag-cloud {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.article-summary {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  margin-bottom: 16px;
}

.article-meta {
  display: flex;
  justify-content: space-between;
  color: #606266;
  font-size: 12px;
}

.pagination-container {
  margin-top: 20px;
  display: flex;
  justify-content: center;
}
</style>