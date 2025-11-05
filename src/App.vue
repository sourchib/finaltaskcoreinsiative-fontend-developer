<template>
  <ProductCard :targetCategory="currentCategory" />
</template>

<script setup>
import { computed, watch } from 'vue';
import ProductCard from './components/ProductCard.vue';

// --- LOGIKA KATEGORI DARI URL ---

const currentCategory = computed(() => {
    // Membaca URL Query Parameter (misalnya: ?page=women)
    const params = new URLSearchParams(window.location.search);
    const page = params.get('page');

    // Jika 'page=women' ditemukan, set ke women's clothing
    if (page && page.toLowerCase() === 'women') {
        return 'women\'s clothing';
    }
    // Default: men's clothing
    return 'men\'s clothing';
});

// Watcher untuk mengubah judul dokumen dan warna background global
watch(currentCategory, (newCategory) => {
    document.title = newCategory.toUpperCase();
    const isMen = newCategory === "men's clothing";

    // Mengubah background body sesuai tema Figma
    document.body.style.backgroundColor = isMen ? '#e3f2fd' : '#fce4ec';
}, { immediate: true });
</script>

<style>
/* Reset dasar untuk body dan transisi background */
body {
    min-height: 100vh;
    margin: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: Arial, sans-serif;
    transition: background-color 0.5s;
}
</style>