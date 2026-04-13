<script setup lang="ts">
defineProps<{
  article: any
}>()
</script>

<template>
  <div class="group bg-white rounded-3xl shadow-md hover:shadow-[0_20px_40px_-15px_rgba(0,0,0,0.15)] transition-all duration-500 overflow-hidden flex flex-col h-full border border-gray-200 hover:-translate-y-1.5">
    
    <a :href="article.url" target="_blank" class="overflow-hidden relative h-56 block cursor-pointer">
      <img 
        :src="article.urlToImage || 'https://via.placeholder.com/600x400?text=News'" 
        :alt="article.title" 
        class="w-full h-full object-cover transform group-hover:scale-105 transition-transform duration-700 ease-out"
      />
      <div class="absolute inset-0 bg-gradient-to-t from-black/40 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
    </a>

    <div class="p-6 flex flex-col flex-grow relative bg-white">
      <div class="mb-4">
        <span class="inline-block px-3 py-1 rounded-full bg-indigo-50 border border-indigo-100 text-indigo-700 text-[10px] font-bold uppercase tracking-wider">
          {{ article.author || 'Unknown Author' }}
        </span>
      </div>
      
      <h2 class="text-xl font-extrabold mb-3 line-clamp-2 text-gray-900 group-hover:text-indigo-600 transition-colors duration-300 leading-snug">
        <a :href="article.url" target="_blank" class="focus:outline-none">
          <span class="absolute inset-0" aria-hidden="true"></span>
          {{ article.title }}
        </a>
      </h2>
      
      <p class="text-sm text-gray-500 mb-6 line-clamp-3 flex-grow leading-relaxed">
        {{ article.description || article.content || 'Tidak ada deskripsi tersedia.' }}
      </p>
      
      <div class="flex items-center justify-between mt-auto pt-4 border-t border-gray-50">
        <span class="text-xs font-semibold text-gray-400">
          {{ new Date(article.publishedAt).toLocaleDateString('id-ID', { year: 'numeric', month: 'short', day: 'numeric' }) }}
        </span>
        <span class="text-indigo-600 text-sm font-bold opacity-0 group-hover:opacity-100 transform translate-x-2 group-hover:translate-x-0 transition-all duration-300">
          <!-- Baca &rarr; -->
        </span>
      </div>
    </div>
  </div>
</template>