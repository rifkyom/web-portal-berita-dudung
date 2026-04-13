<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

// Ambil data dari API
const { data, pending, error } = await useFetch<any>('https://api.npoint.io/749e4cc46af7d03db38a')  

// State untuk filter, pencarian, dan tampilan
const searchQuery = ref('')
const selectedAuthor = ref('')
const sortOrder = ref('newest') // 'newest' | 'oldest'
const viewMode = ref('card') // 'card' | 'list'

// Ekstrak daftar author unik yang valid (bukan null/kosong)
const availableAuthors = computed(() => {
  if (!data.value?.articles) return []
  const authors = data.value.articles
    .map((a: any) => a.author)
    .filter((a: any) => a && a.trim() !== '')
  return [...new Set(authors)]
})

// Logika Filter, Search, dan Sort
const filteredArticles = computed(() => {
  if (!data.value?.articles) return []
  
  let result = [...data.value.articles]

  // 1. Search (Berdasarkan Judul atau Konten)
  if (searchQuery.value) {
    const q = searchQuery.value.toLowerCase()
    result = result.filter((a: any) => 
      (a.title && a.title.toLowerCase().includes(q)) || 
      (a.content && a.content.toLowerCase().includes(q))
    )
  }

  // 2. Filter Author
  if (selectedAuthor.value) {
    result = result.filter((a: any) => a.author === selectedAuthor.value)
  }

  // 3. Sorting berdasarkan Tanggal (publishedAt)
  result.sort((a: any, b: any) => {
    const dateA = new Date(a.publishedAt).getTime()
    const dateB = new Date(b.publishedAt).getTime()
    return sortOrder.value === 'newest' ? dateB - dateA : dateA - dateB
  })

  return result
})

 // Fungsi untuk me-refresh halaman
const reloadPage = () => {
  window.location.reload()


  // 2. Reset semua state pencarian dan filter ke kondisi awal
  searchQuery.value = ''
  selectedAuthor.value = ''
  sortOrder.value = 'newest'
  
  // tampilan selalu kembali ke mode 'card' saat di-refresh:
  viewMode.value = 'card' 
}

// --- LOGIKA DETEKSI SCROLL ---
const isScrolled = ref(false)

const handleScroll = () => {
  // Jika layar di-scroll lebih dari 50px ke bawah, isScrolled menjadi true
  isScrolled.value = window.scrollY > 50
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <div class="py-4 md:py-8"> 
    
    <header class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mb-8 md:mb-12 text-center mt-4 md:mt-8">
      <h1 
        @click="reloadPage"
        class="inline-block text-3xl sm:text-4xl md:text-6xl font-extrabold text-indigo-900 tracking-tight mb-3 md:mb-4 pb-2 cursor-pointer">
        Portal Berita Dudung
      </h1>
      <p class="text-gray-500 text-base md:text-lg max-w-2xl mx-auto font-medium px-2">
        Menyajikan informasi terkini dan terpercaya dari seluruh penjuru dunia dengan gaya eksklusif.
      </p>
    </header>

    <div 
      :class="[
        'sticky top-0 z-50 w-full flex justify-center transition-all duration-300',
        isScrolled ? 'px-0' : 'px-4 sm:px-6 lg:px-8'
      ]"
    >
      <div 
        :class="[
          'w-full transition-all duration-300 ease-in-out',
          isScrolled 
            ? 'bg-white shadow-md border-b border-gray-200 py-3 md:py-4 px-4 sm:px-6 lg:px-8 rounded-none' 
            : 'max-w-7xl bg-white shadow-md border border-gray-200 p-4 md:p-5 rounded-2xl md:rounded-3xl mb-8 md:mb-12 mt-2'
        ]"
      >
        <div class="flex flex-col md:flex-row gap-3 md:gap-5 items-center justify-between max-w-7xl mx-auto w-full">
          
          <div class="w-full md:w-1/3 relative flex items-center">
            <input 
              v-model="searchQuery" 
              type="text" 
              placeholder="Tuliskan topik..." 
              class="w-full pl-4 pr-12 py-2.5 md:py-3 bg-white border border-gray-200 rounded-xl md:rounded-2xl focus:border-indigo-500 focus:ring-4 focus:ring-indigo-500/20 transition-all outline-none font-medium shadow-inner text-sm md:text-base"
            />
            <button class="absolute right-1.5 bg-indigo-600 hover:bg-indigo-700 text-white p-1.5 md:p-2 rounded-lg md:rounded-xl shadow-sm flex items-center justify-center transition-colors cursor-pointer">
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2.5" stroke="currentColor" class="w-4 h-4 md:w-5 md:h-5">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-5.197-5.197m0 0A7.5 7.5 0 105.196 5.196a7.5 7.5 0 0010.607 10.607z" />
              </svg>
            </button>
          </div>

          <div class="grid grid-cols-2 sm:flex sm:flex-row gap-3 md:gap-4 w-full md:w-auto">
            <select v-model="selectedAuthor" class="w-full px-3 md:px-5 py-2.5 md:py-3 border border-gray-200 rounded-xl md:rounded-2xl focus:ring-4 focus:ring-indigo-500/20 focus:border-indigo-500 bg-white font-medium cursor-pointer transition-all outline-none text-xs md:text-base">
              <option value="">Semua Penulis</option>
              <option v-for="(author, index) in availableAuthors" :key="index" :value="author">
                {{ author }}
              </option>
            </select>

            <select v-model="sortOrder" class="w-full px-3 md:px-5 py-2.5 md:py-3 border border-gray-200 rounded-xl md:rounded-2xl focus:ring-4 focus:ring-indigo-500/20 focus:border-indigo-500 bg-white font-medium cursor-pointer transition-all outline-none text-xs md:text-base">
              <option value="newest">Terbaru</option>
              <option value="oldest">Terlama</option>
            </select>
          </div>

          <div class="hidden sm:flex bg-gray-100 rounded-xl md:rounded-2xl p-1.5 w-full sm:w-auto justify-center border border-gray-200">
            <button 
              @click="viewMode = 'card'" 
              :class="['px-5 md:px-6 py-1.5 md:py-2 rounded-lg md:rounded-xl text-xs md:text-sm font-bold transition-all duration-300', viewMode === 'card' ? 'bg-white shadow-md text-indigo-700' : 'text-gray-500 hover:text-gray-800']"
            >
              Grid
            </button>
            <button 
              @click="viewMode = 'list'" 
              :class="['px-5 md:px-6 py-1.5 md:py-2 rounded-lg md:rounded-xl text-xs md:text-sm font-bold transition-all duration-300', viewMode === 'list' ? 'bg-white shadow-md text-indigo-700' : 'text-gray-500 hover:text-gray-800']"
            >
              List
            </button>
          </div>

        </div>
      </div>
    </div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-2 md:mt-4">
      <div v-if="pending" class="flex justify-center items-center py-20">
        <div class="animate-spin rounded-full h-10 w-10 md:h-12 md:w-12 border-b-2 border-indigo-700"></div>
      </div>
      <div v-else-if="error" class="text-center py-10 md:py-16 bg-red-50 rounded-2xl md:rounded-3xl border border-red-100 text-red-600 font-medium text-sm md:text-base mx-4">
        Gagal memuat berita. Silakan muat ulang halaman.
      </div>
      <div v-else-if="filteredArticles.length === 0" class="text-center py-10 md:py-16 bg-white rounded-2xl md:rounded-3xl border border-gray-200 text-gray-500 font-medium text-sm md:text-base mx-4">
        Tidak ada artikel yang sesuai dengan pencarianmu.
      </div>

      <div v-else>
        <div v-if="viewMode === 'card'" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 md:gap-8">
          <ArticleCard v-for="(article, index) in filteredArticles" :key="index" :article="article" />
        </div>
        <div v-else class="flex flex-col gap-5 md:gap-6 max-w-4xl mx-auto">
          <ArticleList v-for="(article, index) in filteredArticles" :key="index" :article="article" />
        </div>
      </div>
    </div>

  </div>
</template>