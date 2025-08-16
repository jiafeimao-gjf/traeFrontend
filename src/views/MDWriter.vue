<template>
  <div class="md-writer-container">
    <el-container>
      <el-header>Markdown编辑器</el-header>
      <el-main>
        <el-row :gutter="20">
          <el-col :span="12">
            <el-card shadow="hover">
              <template #header>
                <div class="card-header">
                  <span>编辑区</span>
                  <div class="header-buttons">
                    <el-button type="primary" size="small" @click="saveArticle">保存</el-button>
                    <el-button type="success" size="small" @click="previewMarkdown">预览</el-button>
                  </div>
                </div>
              </template>
              <div class="editor-container">
                <el-input
                  type="textarea"
                  v-model="markdownContent"
                  placeholder="在此输入Markdown内容..."
                  :rows="20"
                ></el-input>
              </div>
            </el-card>

            <el-card shadow="hover" class="mt-4">
              <template #header>
                <span>文章信息</span>
              </template>
              <el-form ref="articleForm" :model="articleInfo" label-width="80px">
                <el-form-item label="标题" prop="title">
                  <el-input v-model="articleInfo.title" placeholder="请输入文章标题"></el-input>
                </el-form-item>
                <el-form-item label="分类" prop="categoryId">
                  <el-select v-model="articleInfo.categoryId" placeholder="请选择分类">
                    <el-option
                      v-for="category in categories"
                      :key="category.id"
                      :label="category.name"
                      :value="category.id"
                    ></el-option>
                  </el-select>
                </el-form-item>
                <el-form-item label="标签" prop="tags">
                  <el-select v-model="articleInfo.tags" multiple placeholder="请选择标签">
                    <el-option
                      v-for="tag in tags"
                      :key="tag.id"
                      :label="tag.name"
                      :value="tag.name"
                    ></el-option>
                  </el-select>
                </el-form-item>
                <el-form-item label="封面图">
                  <el-upload
                    class="avatar-uploader"
                    action="/api/upload"
                    :show-file-list="false"
                    :on-success="handleImageUploadSuccess"
                    :before-upload="beforeImageUpload"
                  >
                    <img v-if="articleInfo.coverImage" :src="articleInfo.coverImage" class="avatar">
                    <i v-else class="el-icon-plus avatar-uploader-icon"></i>
                  </el-upload>
                </el-form-item>
              </el-form>
            </el-card>
          </el-col>
          <el-col :span="12">
            <el-card shadow="hover">
              <template #header>
                <span>预览效果</span>
              </template>
              <div class="preview-container" v-html="previewContent"></div>
            </el-card>

            <el-card shadow="hover" class="mt-4">
              <template #header>
                <div class="card-header">
                  <span>Markdown语法参考</span>
                </div>
              </template>
              <div class="md-reference">
                <ul>
                  <li><strong># 标题</strong> - 一级标题</li>
                  <li><strong>## 标题</strong> - 二级标题</li>
                  <li><strong>### 标题</strong> - 三级标题</li>
                  <li><strong>**粗体**</strong> - <strong>粗体文本</strong></li>
                  <li><strong>*斜体*</strong> - <em>斜体文本</em></li>
                  <li><strong>[]()</strong> - [链接文本](链接地址)</li>
                  <li><strong>![]()</strong> - ![图片描述](图片地址)</li>
                  <li><strong>- 列表项</strong> - 无序列表</li>
                  <li><strong>1. 列表项</strong> - 有序列表</li>
                  <li><strong>```代码块```</strong> - 代码块</li>
                  <li><strong>> 引用</strong> - 引用文本</li>
                  <li><strong>---</strong> - 分割线</li>
                </ul>
              </div>
            </el-card>
          </el-col>
        </el-row>
      </el-main>
    </el-container>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import request from '@/utils/request';
import { marked } from 'marked';
import hljs from 'highlight.js';
import 'highlight.js/styles/github.css';

// 配置marked
marked.setOptions({
  breaks: true,
  gfm: true,
  highlight: function(code, lang) {
    const language = hljs.getLanguage(lang) ? lang : 'plaintext';
    return hljs.highlight(code, { language }).value;
  }
});

// Markdown内容
const markdownContent = ref('# 文章标题\n\n这是一篇使用Markdown编写的文章。\n\n## 二级标题\n\n**粗体文本** 和 *斜体文本*\n\n[链接示例](https://www.example.com)\n\n![图片示例](https://picsum.photos/400/200)\n\n```javascript\n// 代码示例\nfunction hello() {\n  console.log("Hello World");\n}\n```\n\n- 无序列表项1\n- 无序列表项2\n\n1. 有序列表项1\n2. 有序列表项2');
// 预览内容
const previewContent = ref('');
// 文章信息
const articleInfo = ref({
  title: '',
  categoryId: '',
  tags: [],
  coverImage: ''
});
// 分类数据
const categories = ref([]);
// 标签数据
const tags = ref([]);
// 表单引用
const articleForm = ref(null);

// 预览Markdown
const previewMarkdown = () => {
  previewContent.value = marked.parse(markdownContent.value);
};

// 保存文章
const saveArticle = async () => {
  // 验证表单
  try {
    await articleForm.value.validate();

    const articleData = {
      ...articleInfo.value,
      content: markdownContent.value
    };

    try {
      await request.post('/api/articles', articleData);
      ElMessageBox.success('保存成功');
      // 重置表单
      articleForm.value.resetFields();
      markdownContent.value = '';
      articleInfo.value.coverImage = '';
    } catch (error) {
      ElMessage.error('保存失败');
      console.error('Failed to save article:', error);
    }
  } catch (error) {
    // 表单验证失败
    ElMessage.error('请完善文章信息');
  }
};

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
    tags.value = response.data;
  } catch (error) {
    ElMessage.error('加载标签失败');
    console.error('Failed to load tags:', error);
  }
};

// 图片上传前校验
const beforeImageUpload = (file) => {
  const isJPG = file.type === 'image/jpeg' || file.type === 'image/png';
  const isLt2M = file.size / 1024 / 1024 < 2;

  if (!isJPG) {
    ElMessage.error('上传图片只能是 JPG/PNG 格式!');
  }
  if (!isLt2M) {
    ElMessage.error('上传图片大小不能超过 2MB!');
  }
  return isJPG && isLt2M;
};

// 图片上传成功处理
const handleImageUploadSuccess = (response) => {
  articleInfo.value.coverImage = response.data.url;
  ElMessage.success('上传成功');
};

// 初始加载
onMounted(() => {
  previewMarkdown();
  loadCategories();
  loadTags();
});
</script>

<style scoped>
.md-writer-container {
  height: 100%;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-buttons {
  display: flex;
  gap: 8px;
}

.editor-container {
  padding: 8px 0;
}

.preview-container {
  padding: 16px;
  border: 1px solid #ebeef5;
  border-radius: 4px;
  min-height: 400px;
  overflow: auto;
}

/* Markdown预览样式 */
.preview-container h1,
.preview-container h2,
.preview-container h3 {
  color: #303133;
  margin: 16px 0;
}

.preview-container p {
  margin: 16px 0;
  line-height: 1.6;
}

.preview-container a {
  color: #4096ff;
  text-decoration: none;
}

.preview-container img {
  max-width: 100%;
  border-radius: 4px;
}

.preview-container pre {
  background-color: #f5f7fa;
  padding: 16px;
  border-radius: 4px;
  overflow: auto;
}

.preview-container code {
  font-family: monospace;
  background-color: #f5f7fa;
  padding: 2px 4px;
  border-radius: 4px;
}

.preview-container blockquote {
  border-left: 4px solid #4096ff;
  padding-left: 16px;
  color: #606266;
}

.preview-container ul,
.preview-container ol {
  padding-left: 24px;
  margin: 16px 0;
}

.md-reference {
  padding: 8px 0;
}

.md-reference ul {
  padding-left: 24px;
}

.md-reference li {
  margin-bottom: 8px;
}

.avatar-uploader .el-upload {
  border: 1px dashed #d9d9d9;
  border-radius: 6px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
}

.avatar-uploader .el-upload:hover {
  border-color: #4096ff;
}

.avatar-uploader-icon {
  font-size: 28px;
  color: #8c939d;
  width: 178px;
  height: 178px;
  line-height: 178px;
  text-align: center;
}

.avatar {
  width: 178px;
  height: 178px;
  display: block;
}
</style>