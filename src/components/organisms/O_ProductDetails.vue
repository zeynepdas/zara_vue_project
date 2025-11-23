
<template>
  <div class="product-detail-flex-flow">
    
    <div class="flow-item media-item">
      <A_Image :src="productImages[0].src" alt="Ana Görsel" class="product-image" />
    </div>

    <div class="flow-item info-item-sticky">
      <div class="product-detail-view__info-wrapper">
        
        <div class="product-detail-info__header">
          <div class="product-detail-info__title-group">
            <div class="product-detail-info__header-tag">
              <A_Text tag="span">NEW</A_Text>
            </div>
            <div class="product-detail-info__header-name">
              <A_Text tag="span">KISA ÇİFT YÜZLÜ CEKET</A_Text>
            </div>
          </div>
          <svg 
            @click="toggleWishlist" 
            class="wishlist-icon--productDetail" 
            width="24" height="24" viewBox="0 0 24 24" 
            xmlns="http://www.w3.org/2000/svg"
        >
        <path fill-rule="evenodd" clip-rule="evenodd" 
            d="M6.5 6h11v12L12 14.487 6.5 18V6zm.658.646V16.81L12 13.716l4.842 3.093V6.646H7.158z" 
            fill="black">
        </path>
            </svg>
          <A_Icon name="wishlist" class="wishlist-icon--productDetail" />
        </div>

        <div class="product-detail-info__price">
          <span class="money-amount__main">
            <A_Text tag="span">3.690,00 TL</A_Text>
          </span>
        </div>
        
        <div class="product-detail-color-selector">
          <p class="product-color-extended-name">
            <A_Text tag="span">KOYU KAHVERENGİ | 8372/321/716</A_Text>
          </p>
          <ul class="product-detail-color-selector__colors">
            <li class="color-sample color-sample--selected"></li>
            <li class="color-sample"></li>
          </ul>
        </div>

        <div class="product-detail-cart-buttons">
          <A_Button class="zds-button zds-button--secondary">
            EKLE
          </A_Button>
        </div>

        <p class="product-detail-description">
          <A_Text tag="p">
            Klapa yaka, tokalı uzun kollu ceket. Önde fermuarlı cepli, kemerli etek ucu. Suni yünlü kumaş detaylı. Önden fermuarlı kapama.
          </A_Text>
        </p>

        <ul class="product-detail-actions">
          <li><A_Link href="#">ÜRÜN BOYUTLARI</A_Link></li>
          <li><A_Link href="#">MALZEMELER VE BAKIM</A_Link></li>
          <li><A_Link href="#">MAĞAZADAKİ STOK DURUMU</A_Link></li>
          <li><A_Link href="#">KARGO, DEĞİŞİM VE İADELER</A_Link></li>
        </ul>

      </div>
    </div>

    <div 
      v-for="(img, index) in productImages.slice(1)" 
      :key="index" 
      class="flow-item media-item"
    >
      <A_Image :src="img.src" :alt="img.alt" class="product-image" />
    </div>

  </div>
</template>

<script>
import A_Text from '../atoms/A_Text.vue';
import A_Link from '../atoms/A_Link.vue';
import A_Button from '../atoms/A_Button.vue'; 
import A_Image from '../atoms/A_Image.vue';
import A_Icon from '../atoms/A_Icon.vue';

import ProductImage1 from '../../assets/images/urun_foto.jpg'; 
import ProductImage2 from '../../assets/images/urun_foto2.jpg'; 
import ProductImage3 from '../../assets/images/urun_foto3.jpg'; 
import ProductImage4 from '../../assets/images/urun_foto4.jpg'; 
import ProductImage5 from '../../assets/images/urun_foto5.jpg'; 
import ProductImage6 from '../../assets/images/urun_foto6.jpg'; 
import ProductImage7 from '../../assets/images/urun_foto7.jpg'; 

export default {
  name: 'O_ProductDetail',
  components: {
    A_Text, A_Link, A_Button, A_Image, A_Icon
  },
  data() {
      return { 
          productImages: [
              { src: ProductImage1, thumb: ProductImage1, alt: 'Görsel 1' },
              { src: ProductImage2, thumb: ProductImage2, alt: 'Görsel 2' },
              { src: ProductImage3, thumb: ProductImage3, alt: 'Görsel 3' },
              { src: ProductImage4, thumb: ProductImage4, alt: 'Görsel 4' },
              { src: ProductImage5, thumb: ProductImage5, alt: 'Görsel 5' },
              { src: ProductImage6, thumb: ProductImage6, alt: 'Görsel 6' },
              { src: ProductImage7, thumb: ProductImage7, alt: 'Görsel 7' },
          ],
          currentProductImage: ProductImage1, 
      };
  },
  methods: {
      selectImage(imageSrc) {
          this.currentProductImage = imageSrc;
      },
      toggleWishlist() {
          console.log("Wishlist ikonuna tıklandı!");
          // Burada favorilere ekleme/çıkarma işlemlerini yapabilirsiniz.
      }
  },
};
</script>

<style scoped>
/* TÜM DEĞERLER PİKSEL VE REM UYUMLU OLARAK DÜZENLENDİ */

:root {
    --spacing-xxs: 4px;
    --spacing-xs: 8px;
    --spacing-sm: 12px;
    --spacing-md: 16px;
    --spacing-lg: 24px;
    --spacing-xl: 48px;
    --font-size-small: 10px;
    --font-size-body: 11px;
    --font-size-large: 18px;
    --font-size-heading: 18px;
}

/* ------------------------------------ */
/* ANA LAYOUT */
/* ------------------------------------ */
.product-detail-flex-flow {
    display: flex;
    flex-wrap: wrap;
    width: 100%;
    margin-top: 48px; 
    padding: 0;
    box-sizing: border-box;
}

/* Akıştaki her bir öğenin temel stili */
.flow-item {
    width: 50%;
    box-sizing: border-box;
    
    /* KRİTİK DÜZELTME: Fotoğraflar arası dikey boşluğu 48px'e çıkardık */
    margin-bottom: 48px; 
}

/* TEK numaralı öğeler (1, 3, 5...) -> SOL Taraf */
.flow-item:nth-child(odd) {
   padding-left: var(--site-gutter); 
   padding-right: 48px; 
}

/* ÇİFT numaralı öğeler (2, 4, 6...) -> SAĞ Taraf */
.flow-item:nth-child(even) {
   padding-left: 48px;
   padding-right: var(--site-gutter); 
}

.product-detail-view__main-content {
    display: flex;
    align-items: flex-start;
    justify-content: flex-start;
    width: 100%;
    margin-top: 48px; 
    padding: 0; 
}

.product-detail-view__media-gallery {
    width: 50%; 
    margin-right: var(--spacing-lg); 
    display: flex;
    flex-direction: column; 
    padding-left: var(--spacing-xl); 
    padding-right: 24px
}

.product-detail-view__main-media {
    margin-bottom: var(--spacing-lg); 
}

.product-image {
    width: 100%; 
    height: auto;
    display: block;
}

/* İkincil Görseller (2 Sütun Grid) */
.product-detail-view__secondary-images-grid {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column; 
    padding-left: var(--spacing-xl); 
    padding-right: 24px
}

.secondary-image-item {
    margin-bottom: var(--spacing-xs); 
}


/* ------------------------------------ */
/* SAĞ SÜTUN: BİLGİ ALANI (SOLA HİZALI) */
/* ------------------------------------ */

.product-detail-view__info-wrapper {
    /* Sağdaki bilgi alanı */
    flex: 1; 
    
    /* KRİTİK DÜZELTME: Kısıtlamayı kaldırıyoruz */
    max-width: none; /* Kutucuğu serbest bırak */
    
    /* Sol padding'i azaltıyoruz (100px yerine 48px) */
    padding-left: 48px; 
    
    /* Sağ kenar boşluğu */
    padding-right: 200px;
    
    margin-top: 200px; 
    
    font-family: "Helvetica Now Text", Arial, sans-serif;
    color: #000;
}

/* 1. BAŞLIK VE İKON */
.product-detail-info__header {
    display: flex;
    /* KRİTİK: İkon ve metin arasını aç, metin solda kalsın */
    justify-content: space-between; 
    align-items: flex-start;
    width: 100%;
    margin-bottom: var(--spacing-sm); 
}

.product-detail-info__title-group {
    display: flex;
    flex-direction: column;
    align-items: flex-start; /* Sola hizala */
    flex-grow: 1; /* Gerekirse boş alanı doldurur ama ikonu itmez */
    padding-right: 20px; /* İkon ile başlık arasına minimum mesafe */
}

.wishlist-icon--productDetail {
    /* Boyutları sabitliyoruz */
    width: 24px !important;
    height: 24px !important;
    min-width: 24px; /* Sıkışmasını engeller */
    
    flex-shrink: 0;
    cursor: pointer;
    
    /* Rengi siyah yapıyoruz */
    fill: black;
    color: black;
    
    /* Konumlandırma */
    display: block;
    margin-left: 10px; /* Başlıktan biraz ayır */
}
.product-detail-info__header-name {
    font-size: 18px; 
    line-height: 28px;
    font-weight: 300 !important;
    text-transform: uppercase;
    margin: 0;
}

.product-detail-info__header-tag span {
    font-size: var(--font-size-small); 
    text-transform: uppercase;
    font-weight: 300 !important;
}

.wishlist-icon--productDetail {
    width: 24px;
    height: 24px;
    flex-shrink: 0;
    cursor: pointer;
}

/* 2. FİYAT */
.product-detail-info__price {
    margin-bottom: 20px; 
    /* Çizgi ayarları */
    border-bottom: 1px solid #000; 
    padding-bottom: 28px; 
    width: 100%;
}

.money-amount__main span {
    font-size: 13px; 
    font-weight: normal;
}

/* 3. RENK VE AÇIKLAMA */
.product-color-extended-name span {
    font-size: 11px; 
    margin-bottom: 20px; 
    display: block;
    text-transform: uppercase;
}
.product-detail-color-selector__colors {
    list-style: none;
    padding: 0;
    margin-top: 0;
    margin-bottom: 20px;
    display: flex; 
    /* KRİTİK: Renkleri sola hizala */
    justify-content: flex-start; 
    gap: 8px; 
}

.color-sample {
    width: 14px; 
    height: 14px;
    border: none;
    cursor: pointer;
    transition: all 0.2s ease-in-out;
}
.color-sample--selected {
    border-color: #000; 
    outline: 1px solid #000;
    outline-offset: 2px;
    box-shadow: 0 0 0 2px #fff, 0 0 0 3px #000;
}
.product-detail-color-selector__colors li:nth-child(1) { background-color: #443128; } 
.product-detail-color-selector__colors li:nth-child(2) { background-color: #B0A496; } 

.product-detail-description p {
    font-size: 13px;
    line-height: 1.5;
    margin-bottom: 30px; 
}

/* 4. BUTONLAR */
.product-detail-cart-buttons {
    margin-bottom: 48px; 
}

.zds-button {
    width: 100%;
    padding: 12px 16px; 
    font-size: 11px; 
    text-transform: uppercase;
    font-weight: normal;
    border: 1px solid black;
    background-color: white;
    cursor: pointer;
    /* Buton içi metni ortala (Standart) */
    text-align: center; 
}


/* 5. DETAY LİNKLERİ */
.product-detail-actions {
    list-style: none;
    padding: 0;
    /* Listeyi sola hizala */
    text-align: left; 
}

.product-detail-actions li {
    margin-bottom: 0; 
}

.product-detail-actions li a {
    font-size: 12px; 
    text-decoration: none;
    color: #000;
    display: flex;
    padding: 12px 0;
    border-bottom: 1px solid #eee; 
    text-transform: uppercase;
}
.product-detail-actions li a:hover {
    color: #000 !important; /* Rengi siyah tutar */
    text-decoration: none;  /* Ekstra alt çizgi eklemez */
    opacity: 0.7; /* İsteğe bağlı: Hafif bir siliklik efekti verebilirsiniz */
}

/* 6. MALZEMELER VE BAKIM */
.product-detail-composition {
    border-bottom: 1px solid #eee; 
}

.product-detail-composition__summary {
    font-size: 11px; 
    text-transform: uppercase;
    cursor: pointer;
    padding: 12px 0; 
    display: flex; 
    /* KRİTİK: Metin solda, ikon sağda */
    justify-content: space-between; 
    align-items: center;
}

.product-detail-composition__summary::after {
    content: '+'; 
    font-size: 14px;
    margin-left: 8px;
    /* order: -1 KALDIRILDI (İkon sağda kalır) */
}

.product-detail-composition[open] .product-detail-composition__summary::after {
    content: '-';
}

.product-detail-composition__list {
    list-style: none;
    padding: 12px 0; 
    margin: 0;
}

.product-detail-composition__part-name {
    font-size: 10px; 
    text-transform: uppercase;
    font-weight: 300 !important;
    display: block;
    margin-bottom: 4px; 
}

.product-detail-composition__item ul li span {
    font-size: 11px; 
    display: block;
    line-height: 1.4;
}
</style>