<template>
  <div class="slider-container">
    
    <div class="slider-page-logo">
        <transition name="fade" mode="out-in">
            <img 
                :key="currentIndex" 
                :src="currentSlideLogo" 
                alt="Collection Logo" 
                class="page-logo-img" 
                v-if="currentSlideLogo"
            />
        </transition>
    </div>

    <div class="slider-wrapper" :style="{ transform: `translateX(-${currentIndex * 100}%)` }">
      <div v-for="(slide, index) in slides" :key="index" class="slider-item">
        
        <div class="media-wrapper">
            <img v-if="slide.type === 'image'" :src="slide.src" :alt="slide.alt" class="media-content" />
            
            <div v-else class="video-container">
                <video 
                    class="media-content" 
                    autoplay 
                    muted 
                    loop 
                    playsinline
                >
                    <source :src="slide.src" type="video/mp4">
                    Tarayıcınız videoyu desteklemiyor.
                </video>
                
                <div class="media-video__controls">
                    <div class="media-video__controls-bottom">
                        <div class="media-video__controls-left">
                            <button class="media-video-audio-toggle">
                                <svg width="32" height="32" viewBox="0 0 32 32" xmlns="http://www.w3.org/2000/svg" fill="inherit" stroke="inherit"><path d="M3.646 4.354l24 24 .708-.708-24-24-.708.708zM3.5 11.5h4.747l1 1H4.5v7h5.288l5.712 4.998V20h1v6.702L9.412 20.5H3.5v-9zm20.636-6.036c4.84 4.84 5.654 12.18 2.443 17.862l-.736-.736c2.836-5.265 2.032-11.973-2.414-16.419l.707-.707zM19.724 9.99a8.5 8.5 0 0 1 2.095 8.576l-.812-.812a7.496 7.496 0 0 0-1.99-7.057l.707-.707zM16.5 5.332v7.915l-1-1v-4.78L12.893 9.64l-.71-.71L16.5 5.332z"></path></svg>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>

      </div>
    </div>

    <button class="slider-nav-btn slider-nav-btn--prev" @click="prevSlide">
        <svg class="slider-spot-universe-pagers-item__icon" width="24" height="24" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" fill="inherit" stroke="inherit">
            <path d="M12 4l-8 8 8 8 .677-.677-6.844-6.844H20v-.958H5.833l6.844-6.844L12 4z"></path>
        </svg>
    </button>

    <button class="slider-nav-btn slider-nav-btn--next" @click="nextSlide">
        <svg class="slider-spot-universe-pagers-item__icon" width="24" height="24" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" fill="inherit" stroke="inherit">
            <path d="M18.164 11.518H4v.958h14.17l-6.847 6.847L12 20l8-8-8-8-.677.677 6.841 6.841z"></path>
        </svg>
    </button>

    <div class="slider-caption">
        <span class="caption-text">{{ currentSlideText }}</span>
    </div>

  </div>
</template>

<script>
// Görseller
import Img2 from '../../assets/images/home_design.png'; 
import Img3 from '../../assets/images/zara-foto3.png'; // Placeholder görseli (gerekirse)

// KRİTİK: Videoyu Import Edin (Dosya adını ve yolunu kontrol edin!)
import Vid1 from '../../assets/videos/skivideo.mp4'; // Örnek video adı

// Logolar
import LogoMain from '../../assets/images/Logo.png'; 
import LogoOther from '../../assets/images/zarahome.svg';
import LogoOther2 from '../../assets/images/zara-logo1.png'; 

export default {
  name: 'O_CarouselSlider',
  data() {
    return {
      currentIndex: 0,
      slides: [
        { 
            // KRİTİK: Tip 'video' ve kaynak import edilen video değişkeni
            type: 'video', 
            src: Vid1, 
            alt: 'Video 1', 
            text: 'THE SKI COLLECTION',
            logo: LogoMain 
        },
        { 
            type: 'image', 
            src: Img2, 
            alt: 'Image 2', 
            text: 'HOME COLLECTION',
            logo: LogoOther 
        },
        { 
            type: 'image', 
            src: Img3, 
            alt: 'Image 3', 
            text: 'WOMAN NEW COLLECTION',
            logo: LogoOther2 
        }
      ]
    };
  },
  computed: {
    currentSlideText() {
        return this.slides[this.currentIndex].text;
    },
    currentSlideLogo() {
        return this.slides[this.currentIndex].logo;
    }
  },
  methods: {
    nextSlide() {
      if (this.currentIndex < this.slides.length - 1) {
        this.currentIndex++;
      } else {
        this.currentIndex = 0; 
      }
    },
    prevSlide() {
      if (this.currentIndex > 0) {
        this.currentIndex--;
      } else {
        this.currentIndex = this.slides.length - 1; 
      }
    }
  }
};
</script>

<style scoped>
/* ... (Stiller aynı kalır) ... */
:root {
    --font-family-main: "Helvetica Now Text", "Helvetica", "Arial", "sans-serif";
    --color-content-high: #000;
    --color-background-base: #fff;
}

.slider-container {
    position: relative;
    width: 100%;
    height: 100vh; 
    overflow: hidden;
    background-color: var(--color-background-base);
    font-family: var(--font-family-main);
}

.slider-wrapper {
    display: flex;
    width: 100%;
    height: 100%;
    transition: transform 0.6s cubic-bezier(0.25, 1, 0.5, 1); 
}

.slider-item {
    width: 100%;
    height: 100%;
    flex-shrink: 0;
    position: relative;
}

.media-wrapper, .video-container {
    width: 100%;
    height: 100%;
    position: relative;
}

.media-content {
    width: 100%;
    height: 100%;
    object-fit: cover; 
    display: block;
}

.slider-page-logo {
    position: absolute;
    top: 120px; 
    left: 48px; 
    z-index: 20; 
    width: 200px; 
    height: auto;
}

.page-logo-img {
    width: 100%;
    height: auto;
    display: block;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.media-video__controls {
    position: absolute;
    bottom: 100px; 
    left: 48px;    
    color: rgb(0, 0, 0); 
    fill: rgb(0, 0, 0);
    z-index: 5;
}

.media-video-audio-toggle {
    background: none;
    border: none;
    cursor: pointer;
    padding: 0;
    color: inherit;
}

.slider-nav-btn {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background: transparent;
    border: none;
    cursor: pointer;
    z-index: 10;
    padding: 20px; 
    color: black; 
    opacity: 0; 
    transition: opacity 0.3s;
}

.slider-container:hover .slider-nav-btn {
    opacity: 1;
}

.slider-nav-btn--prev { left: 24px; }
.slider-nav-btn--next { right: 24px; }

.slider-spot-universe-pagers-item__icon {
    display: block;
    width: 32px; 
    height: 32px;
}

.slider-caption {
    position: absolute;
    bottom: 48px;
    right: 48px; 
    text-align: right;
    z-index: 5;
}

.caption-text {
    font-size: 11px;
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: black;
}

@media (max-width: 768px) {
    .media-video__controls { left: 24px; bottom: 80px; }
    .slider-caption { right: 24px; bottom: 24px; }
    .slider-nav-btn { display: none; }
    .slider-page-logo { left: 24px; top: 100px; width: 150px; }
}
</style>