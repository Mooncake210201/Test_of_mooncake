<template>
  <section
    v-if="block.status"
    :style="{ background: block.background_color || 'transparent' }"
    :data-cms-bind="dataBinding"
    class="section"
  >
    <div class="container p-0">
      <GalleryHome
        :dataImage="block.gallery"
        :dataBinding="dataBinding"
        :block="block"
        :layout="{
          largeDesktop: 4,
          desktop: 3,
          tablet: 2,
          mobile: 2,
        }"
      />
    </div>
  </section>
</template>

<script lang="ts" setup>
import GalleryHome from '@/common/GalleryHome.vue';

interface Props {
  dataBinding: any;
  block: {
    status: boolean;
    background_color: string;
    gallery: Array<{
      image: string;
      image_alt: string;
    }>;
  };
}

const props = defineProps<Props>();

</script>

<style lang="scss" scoped>
@use '@/assets/style/_breakpoints.scss' as breakpoints;

.section {
  background-color: #ffffff;
  position: relative;
  overflow: hidden;
}

// Lightbox styles
.btn-nav {
  background: rgba(255, 255, 255, 0.3);
  border: none;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: 0.3s ease;
  position: absolute;

  &:hover {
    background: rgba(255, 255, 255, 0.5);
  }

  @include breakpoints.tablet-down {
    width: 35px;
    height: 35px;
  }

  @include breakpoints.mobile-down {
    width: 30px;
    height: 30px;
  }

  &.prev {
    left: 20px;
    top: 50%;
    transform: translateY(-50%);

    @include breakpoints.tablet-down {
      left: 10px;
    }
  }

  &.next {
    right: 20px;
    top: 50%;
    transform: translateY(-50%);

    @include breakpoints.tablet-down {
      right: 10px;
    }
  }

  &.close {
    top: 20px;
    right: 20px;

    @include breakpoints.tablet-down {
      top: 10px;
      right: 10px;
    }
  }

  .bi {
    color: white;
    font-size: 20px;

    @include breakpoints.tablet-down {
      font-size: 18px;
    }

    @include breakpoints.mobile-down {
      font-size: 16px;
    }
  }
}

::-webkit-scrollbar {
  width: 8px;

  &-track {
    background: #f1f1f1;
  }

  &-thumb {
    background: #d4b48c;
    border-radius: 4px;

    &:hover {
      background: #c4a47c;
    }
  }
}
</style>
