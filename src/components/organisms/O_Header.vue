<template>
  <header class="o-header layout-header-std">
    
    <div class="o-header__main-row">
      
      <div class="o-header__left-group">
        
        <div class="o-header__menu-icon" @click="toggleSideMenu">
            <span class="icon-line"></span>
            <span class="icon-line"></span>
            <span class="icon-line"></span>
        </div>
        
        <div class="logo-wrapper">
             <A_Image :src="logoSrc" alt="Zara Logo" class="o-header__logo-img" />
        </div>


      </div>

      <div class="o-header__right-group">
          <div class="o-header__search-area">
              <A_InputText placeholder="ARA" class="o-header__search-input" />
          </div>
          
          <A_Link href="/login" class="o-header__nav-link">GİRİŞ YAP</A_Link>
          <A_Link href="/help" class="o-header__nav-link">YARDIM</A_Link>
          
          <div class="o-header__cart">
              <A_Link href="/cart" class="o-header__nav-link">SEPET [0]</A_Link>
          </div>
      </div>
    </div>
    
    <div class="o-header__center-row">
        </div>
  </header>
</template>

<script>
import LogoSource from '../../assets/images/Logo.png';
import A_Link from '../atoms/A_Link.vue';
import A_Text from '../atoms/A_Text.vue';
import A_Icon from '../atoms/A_Icon.vue'; 
import A_InputText from '../atoms/A_InputText.vue';
import A_Image from '../atoms/A_Image.vue'; 

export default {
  name: 'O_Header',
  components: {
    A_Link, A_Text, A_Icon, A_InputText, A_Image
  },
  data() {
      return { logoSrc: LogoSource };
  },
  methods: {
    toggleSideMenu() {
      console.log('Hamburger menü tıklandı!');
    }
  }
}
</script>

<style scoped>
:root {
  --spacing-md: 20px;
  --spacing-lg: 48px;
  --header-text-size: 11px; 
}

.layout-header-std {
    display: flex;
    flex-direction: column;
    position: sticky; 
    top: 0; 
    width: 100%; 
    z-index: 10;
    background-color: white; 
    border-bottom: none; 
    padding: 0; 
    color: black; 
}

/* ------------------------------------------------ */
/* 1. ÜST SATIR (SOL VE SAĞ GRUPLAR) */
/* ------------------------------------------------ */

.o-header__main-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 48px; 
}

.o-header__left-group {
    display: flex;
    align-items: center;
    gap: 24px; 
}

/* KRİTİK: HAMBURGER İKONU STİLİ */
.o-header__menu-icon {
    /* İkonun toplam alanını belirler */
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    
    /* Uzunluk ve Yükseklik Ayarı */
    height: 30px; /* Çizgiler arası dikey boşluk toplamı */
    width: 60px; /* Çubukların yatay uzunluğu (Uzunluk ayarı) */
    
    cursor: pointer;
    padding: 0;
}

.icon-line {
    /* KRİTİK: Çubuk Kalınlığı */
    display: block;
    width: 100%;
    height: 1.5px; /* Kalınlık ayarı (İnce) */
    background-color: black;
    border-radius: 1px;
}

/* Logo Ayarı */
.o-header__logo-img {
    height: 100px; 
    width: auto;
    display: block;
    margin: 0; 
}

/* KATEGORİ LİNKLERİ */
.header-categories {
    display: flex;
    gap: 16px; 
    margin-left: 24px; 
}

.category-link {
    font-size: 11px;
    font-weight: bold;
    color: black;
    text-decoration: none;
    text-transform: uppercase;
    cursor: pointer;
    font-family: "Helvetica Now Text", Arial, sans-serif;
}

.o-header__right-group {
    display: flex;
    align-items: center;
    gap: 24px; 
    font-size: var(--header-text-size);
    text-transform: uppercase;
}


/* ATOM STİLLERİ */
.o-header__search-input {
    border: none;
    border-bottom: 1px solid black; 
    text-transform: uppercase;
    font-size: var(--header-text-size);
    width: 120px; 
    text-align: left;
    padding: 0; 
}

.o-header__nav-link {
    text-decoration: none;
    color: black; 
    font-size: var(--header-text-size); 
    text-transform: uppercase;
    line-height: 1; 
    margin: 0; 
    padding: 0;
}


</style>