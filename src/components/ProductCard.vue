<template>
  <div class="product-wrapper">
    
    <div v-if="isLoading" class="product-card skeleton-card">
        <div class="product-content">
            <div class="skeleton-image"></div>
            <div class="product-details">
                <div class="skeleton-line title"></div>
                <div class="skeleton-line category"></div>
                <div class="skeleton-line rating"></div>
                <div class="skeleton-line desc short"></div>
                <div class="skeleton-line desc long"></div>
                <div class="skeleton-line price"></div>
                <div class="button-group">
                    <div class="skeleton-line btn-buy"></div>
                    <div class="skeleton-line btn-next"></div>
                </div>
            </div>
        </div>
    </div>

    <div v-else-if="isUnavailable" class="unavailable-card">
      <div class="unavailable-content-center"> 
        
        <img :src="unavailableImageSrc" alt="Product Unavailable" class="unavailable-image-full">
        
        <div class="unavailable-overlay">
            <p class="unavailable-text">This product is unavailable to show</p>
            <div class="unavailable-button-group">
                <button class="btn next-btn" :class="[buttonStyle]" @click="loadNextProduct">Next product</button>
            </div>
        </div>
        
      </div>
    </div>
    
    <div v-else class="product-card">
      <div class="product-content">
        
        <div class="product-image-container">
          <img :src="product.image" :alt="product.title">
        </div>
        
        <div class="product-details">
          <h2 class="product-title">{{ product.title }}</h2>
          
          <div class="category-and-rating">
              <p class="product-category">{{ product.category }}</p>
              
              <div class="rating-section">
                  <span class="rating-score">{{ product.rating.rate.toFixed(1) }}/5</span>
                  <div class="rating-stars" :style="{ color: isMen ? menColor : womenColor }">
                      <span v-for="n in 5" :key="n" class="star">
                          {{ n <= Math.round(product.rating.rate) ? '●' : '○' }}
                      </span>
                  </div>
              </div>
          </div>
          
          <hr class="detail-separator" :style="{ borderColor: isMen ? menColor : womenColor }"> 
          
          <p class="product-description">{{ product.description }}</p>
          
          <hr class="detail-separator" :style="{ borderColor: isMen ? menColor : womenColor }"> 
          
          <h3 class="product-price">${{ product.price.toFixed(2) }}</h3>
          
          <div class="button-group">
            <button class="btn buy-btn" :class="[buttonStyle]">Buy now</button>
            <button class="btn next-btn" :class="[buttonStyle]" @click="loadNextProduct">Next product</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import unavailableImageSrc from '../assets/Unavailable product.png'; 

const props = defineProps({
  targetCategory: {
    type: String,
    required: true,
  }
});

const currentProductId = ref(1);
const product = ref(null);
const isLoading = ref(true); 
const isUnavailable = ref(false);
const MAX_PRODUCT_ID = 20; 

// --- PERUBAHAN WARNA (Menggunakan Palet Baru) ---
const menColor = '#002D62'; // Navy (Dekat dengan #002772)
const womenColor = '#720060'; // Ungu Tua (Sesuai Palet #720060)
const isMen = computed(() => props.targetCategory === "men's clothing");
// -----------------------------------------------

const buttonStyle = computed(() => isMen.value ? 'men-style' : 'women-style');

const fetchProduct = async (id) => {
    const response = await fetch(`https://fakestoreapi.com/products/${id}`);
    if (!response.ok) throw new Error('API request failed');
    return await response.json();
};

const displayProduct = (data) => { product.value = data; isUnavailable.value = false; };
const showUnavailable = () => { product.value = null; isUnavailable.value = true; };

const fetchAndDisplayProduct = async (id) => {
    isLoading.value = true;
    try {
        const data = await fetchProduct(id);
        
        if (data.category.toLowerCase() === props.targetCategory.toLowerCase()) {
            currentProductId.value = id; 
            displayProduct(data);
        } else {
            showUnavailable();
        }
        
    } catch (error) {
        console.error("Error fetching product:", error);
        showUnavailable();
    } finally {
        isLoading.value = false;
    }
};

const loadNextProduct = () => {
    if (currentProductId.value === MAX_PRODUCT_ID) {
        if (isMen.value) {
            window.location.href = window.location.origin + '/?page=women';
        } else {
            window.location.href = window.location.origin + '/'; 
        }
        return; 
    }
    currentProductId.value = (currentProductId.value % MAX_PRODUCT_ID) + 1;
    fetchAndDisplayProduct(currentProductId.value);
};


const findInitialProduct = async () => {
    isLoading.value = true;
    let found = false;
    
    const startId = isMen.value ? 1 : 15;
    
    for (let id = startId; id <= MAX_PRODUCT_ID && !found; id++) {
        try {
            const data = await fetchProduct(id);
            if (data.category.toLowerCase() === props.targetCategory.toLowerCase()) {
                currentProductId.value = id;
                displayProduct(data);
                found = true;
                break;
            }
        } catch (e) { /* Abaikan */ }
    }

    if (!found) {
        for (let id = 1; id <= MAX_PRODUCT_ID && !found; id++) {
            try {
                const data = await fetchProduct(id);
                if (data.category.toLowerCase() === props.targetCategory.toLowerCase()) {
                    currentProductId.value = id;
                    displayProduct(data);
                    found = true;
                    break;
                }
            } catch (e) { /* Abaikan */ }
        }
    }

    if (!found) showUnavailable();
    isLoading.value = false;
};

onMounted(async () => {
    await findInitialProduct();
});
</script>

<style scoped>
/* ===============================
   TATA LETAK UMUM & KARTU (Desktop/Default)
   =============================== */
.product-wrapper {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 80vh; 
    padding: 20px;
}
.product-card, .unavailable-card { 
    background-color: white;
    padding: 30px; 
    border-radius: 10px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    max-width: 800px;
    width: 100%;
}
.product-content {
    display: flex;
    gap: 30px;
}

/* Gambar (Kolom Kiri - flex: 1) */
.product-image-container {
    flex: 1; 
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 10px;
}
.product-image-container img {
    width: 100%;
    max-height: 400px;
    object-fit: contain;
}

/* Detail (Kolom Kanan - flex: 2) */
.product-details { flex: 2; padding-top: 5px; }
.product-title { font-size: 1.5em; font-weight: bold; margin-top: 0; margin-bottom: 5px; }
.product-price { font-size: 2em; font-weight: 700; margin-bottom: 20px; }

/* Garis Pemisah (HR) */
.detail-separator {
    border: none; 
    border-top: 1px solid; 
    margin: 15px 0; 
}
/* Deskripsi hanya perlu margin bawah 0 agar langsung menyentuh garis pemisah kedua */
.product-description { 
    font-size: 0.9em; 
    color: #666; 
    line-height: 1.5; 
    margin-bottom: 0; 
}

/* Rating dan Kategori */
.category-and-rating {
    display: flex;
    justify-content: space-between; 
    align-items: center;
    margin-bottom: 15px; 
}
.product-category { 
    font-size: 0.9em; 
    color: #888; 
    margin-bottom: 0;
}
.rating-section { 
    display: flex; 
    align-items: center; 
    gap: 5px;
    margin-bottom: 0; 
}
.rating-stars { font-size: 1.2em; letter-spacing: 2px; }

/* Tombol Umum */
.button-group { display: flex; gap: 15px; margin-top: 20px; }
.btn {
    padding: 10px 20px;
    border: 2px solid;
    border-radius: 5px;
    cursor: pointer;
    font-weight: 600;
    transition: background-color 0.3s, color 0.3s, border-color 0.3s;
}

/* ===============================
   TEMA WARNA (Men vs Women) - UPDATED
   =============================== */
.buy-btn.men-style { background-color: #002D62; color: white; border-color: #002D62; }
.next-btn.men-style { background-color: white; color: #002D62; border-color: #002D62; }

/* WARNA WANITA DIUBAH KE #720060 */
.buy-btn.women-style { background-color: #720060; color: white; border-color: #720060; }
.next-btn.women-style { background-color: white; color: #720060; border-color: #720060; }

/* ===============================
   UNAVAILABLE PRODUCT
   =============================== */
.unavailable-card {
    padding: 0; 
    display: flex; 
    justify-content: center;
    align-items: center;
}
.unavailable-content-center {
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative; 
    width: 100%;
    min-height: 450px; 
}
.unavailable-image-full {
    width: 80%; 
    max-width: 500px;
    height: auto;
    object-fit: contain;
    opacity: 0.8; 
}

.unavailable-overlay {
    position: absolute;
    top: 40%; 
    left: 50%;
    transform: translate(-50%, -50%); 
    text-align: center;
}
.unavailable-text { 
    margin: 10px 0 20px 0; 
    font-size: 1.1em; 
    font-weight: 500;
    color: #333; 
}
.unavailable-button-group { 
    margin-top: 0; 
    display: block; 
}
.unavailable-button-group .next-btn {
    width: 180px; 
    padding: 10px 18px; 
    font-size: 1em;
    font-weight: 600;
    display: block; 
    margin-left: auto;
    margin-right: auto;
    background-color: white !important; 
}


/* ===============================
   SKELETON LOADER
   =============================== */
.skeleton-card { animation: pulse 1.5s infinite ease-in-out; }
.skeleton-image { width: 100%; min-height: 350px; background-color: #e0e0e0; border-radius: 5px; }
.skeleton-line { background-color: #e0e0e0; height: 15px; margin-bottom: 10px; border-radius: 4px; }
.skeleton-line.title { width: 80%; height: 25px; margin-top: 0; }
.skeleton-line.category { width: 40%; }
.skeleton-line.rating { width: 30%; }
.skeleton-line.desc.short { width: 95%; }
.skeleton-line.desc.long { width: 70%; }
.skeleton-line.price { width: 50%; height: 35px; margin-top: 20px; }
.skeleton-line.btn-buy, .skeleton-line.btn-next { width: 120px; height: 44px; display: inline-block; }

@keyframes pulse {
    0% { opacity: 0.8; }
    50% { opacity: 1.0; }
    100% { opacity: 0.8; }
}

/* ===============================
   RESPONSIVE (Screen < 768px)
   =============================== */
@media (max-width: 768px) {
    /* Layout kolom menjadi tumpukan */
    .product-content { 
        flex-direction: column; 
        text-align: center; 
    }
    
    /* Gambar */
    .product-image-container img { 
        max-height: 250px; 
        width: 60%; 
        margin: 0 auto 20px auto; 
    }

    /* Unavailable Card di mobile */
    .unavailable-content-center {
        min-height: 350px; 
    }
    .unavailable-image-full {
        width: 100%; 
    }
    .unavailable-overlay {
        top: 38%; 
    }
    .unavailable-button-group .next-btn {
        width: 60%; 
        max-width: 180px;
    }

    /* Detail */
    .product-details { 
        text-align: center; 
        padding-top: 10px;
    }
    
    /* Rating dan Kategori di mobile: dipaksa berada di tengah */
    .category-and-rating {
        justify-content: center;
        gap: 15px;
    }
    
    /* Tombol Produk Normal */
    .button-group { 
        justify-content: center; 
        flex-direction: column; 
        gap: 10px;
    }
    .btn {
        width: 100%; 
        max-width: 250px; 
        margin: 0 auto;
    }
    
    .product-card, .unavailable-card { 
        padding: 20px; 
    }
}
</style>