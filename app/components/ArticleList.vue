<script setup lang="ts">
defineProps<{
  article: any
}>()
</script>

<template>
  <div class="group bg-white rounded-3xl shadow-md hover:shadow-xl transition-all duration-500 overflow-hidden flex flex-col md:flex-row border border-gray-200 hover:-translate-y-1">
    
    <a :href="article.url" target="_blank" class="overflow-hidden relative md:w-2/5 h-56 md:h-auto shrink-0 block cursor-pointer">
      <img 
        :src="article.urlToImage || 'https://via.placeholder.com/600x400?text=News'" 
        :alt="article.title" 
        class="w-full h-full object-cover transform group-hover:scale-105 transition-transform duration-700 ease-out"
      />
    </a>

    <div class="p-6 md:p-8 flex flex-col justify-center flex-grow relative bg-white">
      <div class="mb-3">
        <span class="inline-block px-3 py-1 rounded-full bg-indigo-50 border border-indigo-100 text-indigo-700 text-[10px] font-bold uppercase tracking-wider">
          {{ article.author || 'Unknown Author' }}
        </span>
      </div>
      
      <h2 class="text-2xl font-extrabold mb-3 text-gray-900 group-hover:text-indigo-600 transition-colors duration-300 leading-snug">
        <a :href="article.url" target="_blank" class="focus:outline-none">
          <span class="absolute inset-0" aria-hidden="true"></span>
          {{ article.title }}
        </a>
      </h2>
      
      <p class="text-base text-gray-500 mb-6 line-clamp-2 leading-relaxed">
        {{ article.description || article.content || 'Tidak ada deskripsi tersedia.' }}
      </p>
      
      <div class="flex items-center justify-between mt-auto">
        <span class="text-sm font-semibold text-gray-400">
          {{ new Date(article.publishedAt).toLocaleDateString('id-ID', { year: 'numeric', month: 'long', day: 'numeric' }) }}
        </span>
        <span class="text-indigo-600 text-sm font-bold opacity-0 group-hover:opacity-100 transform translate-x-2 group-hover:translate-x-0 transition-all duration-300">
          <!-- Baca Selengkapnya &rarr; -->
        </span>
      </div>
    </div>
  </div>
</template>