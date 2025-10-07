<template>
  <div class="min-h-screen bg-gradient-to-br from-purple-50 to-pink-100 p-8">
    <div class="max-w-7xl mx-auto">
      <div class="bg-white rounded-lg shadow-lg p-6">
        <!-- 标题 -->
        <h1 class="text-3xl font-bold text-gray-800 mb-6">商品列表</h1>

        <!-- 筛选区域 -->
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4 mb-6">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">搜索商品</label>
            <input
              v-model="filters.searchTerm"
              type="text"
              placeholder="输入商品名称..."
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500"
              @input="handleFilterChange"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">分类</label>
            <select
              v-model="filters.category"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500"
              @change="handleFilterChange"
            >
              <option value="">全部分类</option>
              <option value="电子产品">电子产品</option>
              <option value="服装">服装</option>
              <option value="食品">食品</option>
              <option value="图书">图书</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">价格范围</label>
            <select
              v-model="filters.priceRange"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500"
              @change="handleFilterChange"
            >
              <option value="">全部价格</option>
              <option value="0-100">¥0 - ¥100</option>
              <option value="100-500">¥100 - ¥500</option>
              <option value="500-1000">¥500 - ¥1000</option>
              <option value="1000+">¥1000+</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">排序方式</label>
            <select
              v-model="filters.sortBy"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500"
              @change="handleFilterChange"
            >
              <option value="default">默认排序</option>
              <option value="price-asc">价格从低到高</option>
              <option value="price-desc">价格从高到低</option>
              <option value="sales">销量最高</option>
            </select>
          </div>
        </div>

        <!-- 商品网格 -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6 mb-6">
          <div
            v-for="product in paginatedProducts"
            :key="product.id"
            class="bg-white border border-gray-200 rounded-lg overflow-hidden hover:shadow-xl transition-shadow duration-300"
          >
            <div class="h-48 bg-gradient-to-br from-purple-400 to-pink-400 flex items-center justify-center">
              <span class="text-white text-6xl">{{ product.emoji }}</span>
            </div>
            <div class="p-4">
              <h3 class="text-lg font-semibold text-gray-800 mb-2 truncate">{{ product.name }}</h3>
              <p class="text-sm text-gray-500 mb-2">{{ product.category }}</p>
              <div class="flex justify-between items-center mb-2">
                <span class="text-2xl font-bold text-purple-600">¥{{ product.price }}</span>
                <span class="text-sm text-gray-500">已售 {{ product.sales }}</span>
              </div>
              <div class="flex items-center mb-3">
                <span class="text-yellow-400">★</span>
                <span class="text-sm text-gray-600 ml-1">{{ product.rating }}</span>
              </div>
              <button class="w-full bg-purple-600 hover:bg-purple-700 text-white py-2 rounded-lg transition">
                加入购物车
              </button>
            </div>
          </div>
        </div>

        <!-- 分页 -->
        <div class="flex justify-between items-center">
          <div class="text-sm text-gray-600">
            共 {{ filteredProducts.length }} 个商品，显示第 {{ startIndex + 1 }} - {{ Math.min(endIndex, filteredProducts.length) }} 个
          </div>
          <div class="flex gap-2">
            <button
              @click="changePage(currentPage - 1)"
              :disabled="currentPage === 1"
              :class="[
                'px-4 py-2 rounded-lg transition',
                currentPage === 1
                  ? 'bg-gray-200 text-gray-400 cursor-not-allowed'
                  : 'bg-purple-600 text-white hover:bg-purple-700'
              ]"
            >
              上一页
            </button>
            
            <button
              v-for="page in visiblePages"
              :key="page"
              @click="changePage(page)"
              :class="[
                'px-4 py-2 rounded-lg transition',
                currentPage === page
                  ? 'bg-purple-600 text-white'
                  : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
              ]"
            >
              {{ page }}
            </button>

            <button
              @click="changePage(currentPage + 1)"
              :disabled="currentPage === totalPages"
              :class="[
                'px-4 py-2 rounded-lg transition',
                currentPage === totalPages
                  ? 'bg-gray-200 text-gray-400 cursor-not-allowed'
                  : 'bg-purple-600 text-white hover:bg-purple-700'
              ]"
            >
              下一页
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

interface Product {
  id: number;
  name: string;
  category: string;
  price: number;
  sales: number;
  rating: number;
  emoji: string;
}

interface Filters {
  searchTerm: string;
  category: string;
  priceRange: string;
  sortBy: string;
}

const currentPage = ref(1);
const itemsPerPage = ref(8);

const filters = ref<Filters>({
  searchTerm: '',
  category: '',
  priceRange: '',
  sortBy: 'default'
});

const products = ref<Product[]>([
  { id: 1, name: 'iPhone 15 Pro', category: '电子产品', price: 7999, sales: 1250, rating: 4.8, emoji: '📱' },
  { id: 2, name: 'MacBook Air M3', category: '电子产品', price: 8999, sales: 890, rating: 4.9, emoji: '💻' },
  { id: 3, name: 'AirPods Pro', category: '电子产品', price: 1999, sales: 2100, rating: 4.7, emoji: '🎧' },
  { id: 4, name: '运动T恤', category: '服装', price: 89, sales: 3200, rating: 4.5, emoji: '👕' },
  { id: 5, name: '牛仔裤', category: '服装', price: 299, sales: 1800, rating: 4.6, emoji: '👖' },
  { id: 6, name: '运动鞋', category: '服装', price: 599, sales: 1500, rating: 4.7, emoji: '👟' },
  { id: 7, name: '有机咖啡豆', category: '食品', price: 68, sales: 980, rating: 4.4, emoji: '☕' },
  { id: 8, name: '进口巧克力', category: '食品', price: 45, sales: 1200, rating: 4.6, emoji: '🍫' },
  { id: 9, name: '红酒礼盒', category: '食品', price: 388, sales: 560, rating: 4.8, emoji: '🍷' },
  { id: 10, name: 'JavaScript 高级编程', category: '图书', price: 99, sales: 1400, rating: 4.9, emoji: '📚' },
  { id: 11, name: 'TypeScript 实战', category: '图书', price: 89, sales: 1100, rating: 4.7, emoji: '📖' },
  { id: 12, name: 'Vue.js 设计与实现', category: '图书', price: 108, sales: 950, rating: 4.8, emoji: '📕' },
  { id: 13, name: 'iPad Pro', category: '电子产品', price: 6999, sales: 720, rating: 4.8, emoji: '📱' },
  { id: 14, name: 'Apple Watch', category: '电子产品', price: 2999, sales: 1350, rating: 4.7, emoji: '⌚' },
  { id: 15, name: '羽绒服', category: '服装', price: 899, sales: 680, rating: 4.6, emoji: '🧥' },
  { id: 16, name: '坚果礼盒', category: '食品', price: 128, sales: 890, rating: 4.5, emoji: '🥜' },
]);

const filteredProducts = computed(() => {
  let result = [...products.value];

  // 搜索过滤
  if (filters.value.searchTerm) {
    const term = filters.value.searchTerm.toLowerCase();
    result = result.filter(p => p.name.toLowerCase().includes(term));
  }

  // 分类过滤
  if (filters.value.category) {
    result = result.filter(p => p.category === filters.value.category);
  }

  // 价格范围过滤
  if (filters.value.priceRange) {
    const [min, max] = filters.value.priceRange.split('-');
    if (max === '+') {
      result = result.filter(p => p.price >= parseInt(min));
    } else {
      result = result.filter(p => p.price >= parseInt(min) && p.price <= parseInt(max));
    }
  }

  // 排序
  switch (filters.value.sortBy) {
    case 'price-asc':
      result.sort((a, b) => a.price - b.price);
      break;
    case 'price-desc':
      result.sort((a, b) => b.price - a.price);
      break;
    case 'sales':
      result.sort((a, b) => b.sales - a.sales);
      break;
  }

  return result;
});

const totalPages = computed(() => {
  return Math.ceil(filteredProducts.value.length / itemsPerPage.value);
});

const startIndex = computed(() => {
  return (currentPage.value - 1) * itemsPerPage.value;
});

const endIndex = computed(() => {
  return startIndex.value + itemsPerPage.value;
});

const paginatedProducts = computed(() => {
  return filteredProducts.value.slice(startIndex.value, endIndex.value);
});

const visiblePages = computed(() => {
  const pages = [];
  const maxVisible = 5;
  let start = Math.max(1, currentPage.value - Math.floor(maxVisible / 2));
  let end = Math.min(totalPages.value, start + maxVisible - 1);
  
  if (end - start + 1 < maxVisible) {
    start = Math.max(1, end - maxVisible + 1);
  }
  
  for (let i = start; i <= end; i++) {
    pages.push(i);
  }
  return pages;
});

const changePage = (page: number) => {
  if (page >= 1 && page <= totalPages.value) {
    currentPage.value = page;
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }
};

const handleFilterChange = () => {
  currentPage.value = 1;
};
</script>

<style scoped>
/* Tailwind 样式已内联，无需额外 CSS */
</style>