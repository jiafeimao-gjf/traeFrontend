<template>
  <div class="html-tools-container">
    <el-container>
      <el-header>HTML小玩具</el-header>
      <el-main>
        <el-row :gutter="20">
          <el-col :span="12">
            <el-card shadow="hover">
              <template #header>
                <div class="card-header">
                  <span>HTML编辑器</span>
                  <div class="header-buttons">
                    <el-button type="primary" size="small" @click="saveHtml">保存</el-button>
                    <el-button type="success" size="small" @click="previewHtml">预览</el-button>
                  </div>
                </div>
              </template>
              <el-input
                type="textarea"
                v-model="htmlCode"
                placeholder="在此输入HTML代码..."
                :rows="15"
              ></el-input>
            </el-card>

            <el-card shadow="hover" class="mt-4">
              <template #header>
                <span>HTML示例</span>
              </template>
              <div class="examples-container">
                <el-button
                  v-for="example in htmlExamples"
                  :key="example.id"
                  type="text"
                  @click="loadExample(example.code)"
                >
                  {{ example.name }}
                </el-button>
              </div>
            </el-card>
          </el-col>
          <el-col :span="12">
            <el-card shadow="hover">
              <template #header>
                <span>预览效果</span>
              </template>
              <div class="preview-container">
                <iframe
                  ref="previewFrame"
                  :srcdoc="previewContent"
                  frameborder="0"
                  width="100%"
                  height="400px"
                ></iframe>
              </div>
            </el-card>

            <el-card shadow="hover" class="mt-4">
              <template #header>
                <div class="card-header">
                  <span>我的作品</span>
                  <el-button type="text" size="small" @click="loadMyWorks">刷新</el-button>
                </div>
              </template>
              <div class="works-container">
                <div v-if="myWorks.length === 0" class="no-data">暂无保存的作品</div>
                <el-card
                  v-for="work in myWorks"
                  :key="work.id"
                  shadow="hover"
                  class="work-item"
                >
                  <div class="work-header">
                    <span>{{ work.name }}</span>
                    <div class="work-actions">
                      <el-button type="primary" size="small" @click="editWork(work.id)">编辑</el-button>
                      <el-button type="danger" size="small" @click="deleteWork(work.id)">删除</el-button>
                    </div>
                  </div>
                </el-card>
              </div>
            </el-card>
          </el-col>
        </el-row>
      </el-main>
    </el-container>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue';
import { ElMessage, ElPrompt } from 'element-plus';
import request from '@/utils/request';

// HTML代码
const htmlCode = ref('<div>Hello, HTML World!</div>');
// 预览内容
const previewContent = ref('<div>Hello, HTML World!</div>');
// 预览iframe引用
const previewFrame = ref(null);
// HTML示例
const htmlExamples = ref([
  { id: 1, name: '简单按钮', code: '<button style="background: #42b983; color: white; padding: 10px 20px; border: none; border-radius: 4px;">点击我</button>' },
  { id: 2, name: '图片展示', code: '<img src="https://picsum.photos/400/200" alt="示例图片" style="max-width: 100%; border-radius: 4px;">' },
  { id: 3, name: '表单示例', code: '<form><div><label>姓名:</label><input type="text" placeholder="请输入姓名"></div><div><label>邮箱:</label><input type="email" placeholder="请输入邮箱"></div><button type="submit">提交</button></form>' },
]);
// 我的作品
const myWorks = ref([]);

// 预览HTML
const previewHtml = () => {
  previewContent.value = htmlCode.value;
  nextTick(() => {
    if (previewFrame.value) {
      // 可以添加一些安全策略
      const frameDoc = previewFrame.value.contentDocument;
      if (frameDoc) {
        // 防止脚本攻击的简单措施
        const scripts = frameDoc.querySelectorAll('script');
        scripts.forEach(script => script.remove());
      }
    }
  });
};

// 保存HTML作品
const saveHtml = () => {
  ElPrompt.prompt('请输入作品名称', '保存作品', {
    confirmButtonText: '保存',
    cancelButtonText: '取消',
  })
    .then(async ({ value }) => {
      try {
        await request.post('/api/html-works', {
          name: value,
          code: htmlCode.value
        });
        ElMessage.success('保存成功');
        loadMyWorks();
      } catch (error) {
        ElMessage.error('保存失败');
        console.error('Failed to save work:', error);
      }
    })
    .catch(() => {
      // 取消操作
    });
};

// 加载示例
const loadExample = (code) => {
  htmlCode.value = code;
  previewHtml();
};

// 加载我的作品
const loadMyWorks = async () => {
  try {
    const response = await request.get('/api/html-works');
    myWorks.value = response.data;
  } catch (error) {
    ElMessage.error('加载作品失败');
    console.error('Failed to load works:', error);
  }
};

// 编辑作品
const editWork = async (workId) => {
  try {
    const response = await request.get(`/api/html-works/${workId}`);
    htmlCode.value = response.data.code;
    previewHtml();
    ElMessage.success('已加载到编辑器');
  } catch (error) {
    ElMessage.error('加载作品失败');
    console.error('Failed to load work:', error);
  }
};

// 删除作品
const deleteWork = async (workId) => {
  try {
    await request.delete(`/api/html-works/${workId}`);
    ElMessage.success('删除成功');
    loadMyWorks();
  } catch (error) {
    ElMessage.error('删除失败');
    console.error('Failed to delete work:', error);
  }
};

// 初始加载
onMounted(() => {
  previewHtml();
  loadMyWorks();
});
</script>

<style scoped>
.html-tools-container {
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

.examples-container {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  padding: 8px 0;
}

.preview-container {
  padding: 16px 0;
}

.works-container {
  padding: 8px 0;
}

.work-item {
  margin-bottom: 12px;
}

.work-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.work-actions {
  display: flex;
  gap: 8px;
}

.no-data {
  text-align: center;
  color: #909399;
  padding: 20px 0;
}
</style>