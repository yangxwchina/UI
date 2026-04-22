<script setup>
import { ref } from 'vue';

const props = defineProps({
  title: {
    type: String,
    default: ''
  },
  videoUrl: {
    type: String,
    default: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4'
  },
  thumbnailUrl: {
    type: String,
    default: ''
  },
  duration: {
    type: String,
    default: ''
  }
});

const isPlaying = ref(false);
const videoRef = ref(null);

const togglePlay = () => {
  if (videoRef.value) {
    if (isPlaying.value) {
      videoRef.value.pause();
    } else {
      videoRef.value.play();
    }
    isPlaying.value = !isPlaying.value;
  }
};
</script>

<template>
  <div class="video-player-container">
    <div class="video-player-wrapper">
      <video
        ref="videoRef"
        class="video-player"
        :src="videoUrl"
        poster="https://picsum.photos/1280/720"
        controls
        @play="isPlaying = true"
        @pause="isPlaying = false"
      ></video>
      <div 
        v-if="!isPlaying" 
        class="video-play-overlay"
        @click="togglePlay"
      >
        <div class="video-play-button">
          <span class="play-icon">▶</span>
        </div>
        <div class="video-info">
          <h3 class="video-title">{{ title }}</h3>
          <p class="video-duration">{{ duration }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.video-player-container {
  width: 100%;
  border-radius: 0.5rem;
  overflow: hidden;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  background-color: #f3f4f6;
}

.video-player-wrapper {
  position: relative;
  aspect-ratio: 16 / 9;
}

.video-player {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.video-play-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.3);
  cursor: pointer;
  transition: background 0.2s ease-in-out;
}

.video-play-overlay:hover {
  background: rgba(0, 0, 0, 0.4);
}

.video-play-button {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 64px;
  height: 64px;
  background-color: var(--ibm-blue);
  border-radius: 50%;
  color: white;
  margin-bottom: 1rem;
  transition: background-color 0.2s ease-in-out, transform 0.2s ease-in-out;
}

.video-play-button:hover {
  background-color: var(--ibm-dark-blue);
  transform: scale(1.05);
}

.play-icon {
  font-size: 24px;
  margin-left: 4px;
}

.video-info {
  text-align: center;
  color: white;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
  padding: 0 1rem;
}

.video-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 0.5rem;
  line-height: 1.3;
}

.video-duration {
  font-size: 14px;
  opacity: 0.9;
}

@media (max-width: 768px) {
  .video-play-button {
    width: 48px;
    height: 48px;
  }
  
  .play-icon {
    font-size: 18px;
  }
  
  .video-title {
    font-size: 16px;
  }
  
  .video-duration {
    font-size: 12px;
  }
}
</style>