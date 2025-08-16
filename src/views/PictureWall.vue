<template>
  <div class="picture-wall-container">
    <el-container>
      <el-header>照片墙</el-header>
      <el-main>
        <!-- 照片分类 -->
        <el-card shadow="hover" class="mb-4">
          <template #header>
            <div class="card-header">
              <span>照片分类</span>
              <el-button type="primary" size="small" @click="uploadPicture">上传照片</el-button>
            </div>
          </template>
          <div class="category-tabs">
            <el-tabs v-model="activeCategory" @tab-click="handleCategoryChange">
              <el-tab-pane label="全部" name="all"></el-tab-pane>
              <el-tab-pane
                v-for="category in categories"
                :key="category.id"
                :label="category.name"
                :name="category.id.toString()"
              ></el-tab-pane>
            </el-tabs>
          </div>
        </el-card>

        <!-- 照片网格 -->
        <el-card shadow="hover">
          <template #header>
            <span>{{ currentCategoryName }}照片</span>
          </template>
          <div class="pictures-grid">
            <div v-if="pictures.length === 0" class="no-data">暂无照片</div>
            <el-image
              v-for="picture in pictures"
              :key="picture.id"
              :src="picture.url"
              :preview-src-list="[picture.url]"
              class="picture-item"
              fit="cover"
              @click="viewPicture(picture.id)"
            >
              <template #error>
                <div class="image-error">
                  <i class="el-icon-picture-outline"></i>
                </div>
              </template>
            </el-image>
          </div>

          <!-- 分页 -->
          <div class="pagination-container">
            <el-pagination
              v-model:current-page="currentPage"
              :page-sizes="[12, 24, 48, 96]"
              layout="total, sizes, prev, pager, next, jumper"
              :total="totalPictures"
              @size-change="handleSizeChange"
              @current-change="handleCurrentChange"
            />
          </div>
        </el-card>
      </el-main>
    </el-container>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import request from '@/utils/request';

// 分类数据
const categories = ref([]);
// 活动分类
const activeCategory = ref('all');
// 当前分类名称
const currentCategoryName = computed(() => {
  if (activeCategory.value === 'all') return '全部';
  const category = categories.value.find(c => c.id.toString() === activeCategory.value);
  return category ? category.name : '全部';
});
// 照片数据
const pictures = ref([]);
// 当前页码
const currentPage = ref(1);
// 总照片数
const totalPictures = ref(0);
// 每页数量
const pageSize = ref(12);

// 加载分类数据
const loadCategories = async () => {
  try {
    const response = await request.get('/api/picture-categories');
    categories.value = response.data;
  } catch (error) {
    ElMessage.error('加载分类失败');
    console.error('Failed to load categories:', error);
  }
};

// 加载照片数据
const loadPictures = async (page = 1, size = 12, categoryId = null) => {
  try {
    const params = {
      page,
      size
    };

    if (categoryId && categoryId !== 'all') {
      params.categoryId = categoryId;
    }

    const response = await request.get('/api/pictures', { params });
    pictures.value = response.data.items;
    totalPictures.value = response.data.total;
  } catch (error) {
    ElMessage.error('加载照片失败');
    console.error('Failed to load pictures:', error);
  }
};

// 处理分类变更
const handleCategoryChange = () => {
  loadPictures(1, pageSize.value, activeCategory.value);
};

// 查看照片
const viewPicture = (pictureId) => {
  // 这里可以实现跳转到照片详情页的逻辑
  // 目前使用Element Plus的图片预览功能
};

// 上传照片
const uploadPicture = () => {
  ElMessageBox.prompt(
    `<el-upload
      class="avatar-uploader"
      action="/api/upload-picture"
      :show-file-list="false"
      :on-success="handleUploadSuccess"
      :before-upload="beforeUpload"
    >
      <el-button type="primary">点击上传</el-button>
    </el-upload>
    <div style="margin-top: 10px;">
      <el-select v-model="uploadCategoryId" placeholder="请选择分类">
        <el-option
          v-for="category in categories"
          :key="category.id"
          :label="category.name"
          :value="category.id"
        ></el-option>
      </el-select>
    </div>`,
    '上传照片',
    {
      confirmButtonText: '确认',
      cancelButtonText: '取消',
      dangerouslyUseHTMLString: true,
      customClass: 'upload-dialog'
    }
  ).catch(() => {
    // 取消操作
  });
};

// 上传分类ID
const uploadCategoryId = ref('');

// 上传前校验
const beforeUpload = (file) => {
  const isJPG = file.type === 'image/jpeg' || file.type === 'image/png' || file.type === 'image/gif';
  const isLt5M = file.size / 1024 / 1024 < 5;

  if (!isJPG) {
    ElMessage.error('上传图片只能是 JPG/PNG/GIF 格式!');
  }
  if (!isLt5M) {
    ElMessage.error('上传图片大小不能超过 5MB!');
  }
  return isJPG && isLt5M;
};

// 上传成功处理
const handleUploadSuccess = (response) => {
  if (uploadCategoryId.value) {
    // 关联分类
    request.post(`/api/pictures/${response.data.id}/category`, {
      categoryId: uploadCategoryId.value
    }).then(() => {
      ElMessage.success('上传并分类成功');
      loadPictures(currentPage.value, pageSize.value, activeCategory.value);
      uploadCategoryId.value = '';
    }).catch(error => {
      ElMessage.error('分类失败');
      console.error('Failed to categorize picture:', error);
    });
  } else {
    ElMessage.success('上传成功');
    loadPictures(currentPage.value, pageSize.value, activeCategory.value);
  }
};

// 分页处理
const handleSizeChange = (size) => {
  pageSize.value = size;
  loadPictures(currentPage.value, size, activeCategory.value);
};

const handleCurrentChange = (current) => {
  currentPage.value = current;
  loadPictures(current, pageSize.value, activeCategory.value);
};

// 初始加载
onMounted(() => {
  loadCategories();
  loadPictures();
});
</script>

<style scoped>
.picture-wall-container {
  height: 100%;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.category-tabs {
  padding: 8px 0;
}

.pictures-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
  padding: 16px 0;
}

.picture-item {
  width: 100%;
  height: 200px;
  border-radius: 4px;
  cursor: pointer;
}

.image-error {
  width: 100%;
  height: 200px;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #f5f7fa;
  color: #909399;
}

.no-data {
  text-align: center;
  color: #909399;
  padding: 40px 0;
}

.pagination-container {
  margin-top: 20px;
  display: flex;
  justify-content: center;
}

/* 自定义上传对话框样式 */
.upload-dialog .el-prompt__message {
  padding: 20px;
}
</style>