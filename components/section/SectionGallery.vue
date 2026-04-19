<!-- eslint-disable vue/html-self-closing -->
<template>
  <section
    v-if="block.status"
    :data-cms-bind="dataBinding"
    :style="backgroundComputed"
    class="w-100 position-relative py-section"
    style="border-bottom: 1px solid #d5d5d5; border-top: 1px solid #d5d5d5"
  >
    <div id="SectionGallery" class="container animation_up">
      <BaseLightBox
        :value-button="valueButton"
        :data-image="dataImage"
        :index-current="indexCurrent"
        @close="handleClose"
      />
      <div class="">
        <div
          class="fs-2 text-uppercase section-title"
          v-html="block.title"
        ></div>
        <div
          class="section-heading-description"
          v-html="block.description_simple"
        ></div>
      </div>
      <div class="animation_in position-relative w-100 mt-5 layout_grid">
        <div class="gallery-grid">
          <div
            v-for="(slide, index) in allPostsGallery"
            :key="index"
            class="gallery-item"
            @click="onShow(index)"
          >
            <div class="gallery-image-wrapper">
              <img
                v-if="slide.image"
                :src="slide.image"
                :alt="slide.alt_image"
                :title="slide.image_alt"
                class="gallery-image"
              />
            </div>
          </div>
        </div>
      </div>
      <div class="animation_in position-relative w-100 mt-5 layout_slider">
        <swiper
          @swiper="onSwiper"
          class="mySwiper w-100 h-100"
          :pagination="false"
          :loop="true"
          :autoplay="{
            delay: 2000,
            disableOnInteraction: false,
          }"
          :speed="2000"
          :spaceBetween="30"
          :modules="modules"
          :breakpoints="{
            '390': {
              slidesPerView: 1,
              slidesPerGroup: 1,
            },
            '768': {
              slidesPerView: 3,
              slidesPerGroup: 1,
            },
            '1024': {
              slidesPerView: 3,
              slidesPerGroup: 1,
            },
          }"
        >
          <swiper-slide
            v-for="(slide, index) in allPostsGallery"
            :key="index"
            itemscope
            itemtype="http://schema.org/Service"
            class="cursor-pointer gallery-item"
          >
            <div class="gallery-item" @click="onShow(index)">
              <div class="gallery-image-wrapper">
                <img
                  v-if="slide.image"
                  :src="slide.image"
                  :alt="slide.alt_image"
                  :title="slide.image_alt"
                  class="gallery-image"
                />
              </div>
            </div>
          </swiper-slide>
        </swiper>
        <div
          v-if="allPostsGallery?.length > 1"
          class="d-flex justify-content-between w-100 arrow__decor"
        >
          <div
            class="cursor-pointer change_slide_prev_section_gallery d-flex align-items-center justify-content-center"
            style="width: 50px; height: 50px"
            @click="() => swiperInstance.slidePrev()"
          >
            <i class="bi bi-arrow-left text-white"></i>
          </div>
          <div
            class="cursor-pointer change_slide_next_section_gallery d-flex align-items-center justify-content-center"
            style="width: 50px; height: 50px"
            @click="() => swiperInstance.slideNext()"
          >
            <i class="bi bi-arrow-right text-white"></i>
          </div>
        </div>
      </div>
      <div v-if="block.button.is_show" class="main-border-button mt-4">
        <NuxtLink
          class="booking-now-border"
          :target="block.button.open_new_tab ? '_blank' : ''"
          :to="block.button.link"
          data-booking=""
          >{{ block.button.label }}</NuxtLink
        >
      </div>
    </div>
  </section>
</template>

<script lang="ts" setup>
import { Pagination, Autoplay } from "swiper/modules";
import { useGalleryHelpers } from "@/composables/useGallery";
import LANGUAGES from "@/data/lang-setting.json";

const { sortFn } = useGalleryHelpers();
interface Props {
  dataBinding: any;
  block: any;
}
const props = defineProps<Props>();
const PER_PAGE = 12;
const modules = [Pagination, Autoplay];
const onSwiper = (e: any) => {
  swiperInstance.value = e;
};
const swiperInstance = ref<any | null>(null);

const countries = LANGUAGES.map((lang: any) => {
  return {
    name: lang.label,
    value: lang.value,
    enable: lang.isDefault,
  };
});
const backgroundComputed = computed(() =>
  props.block.background.image
    ? {
        background:
          `url(${props.block.background.image}) no-repeat left / cover` ||
          "unset",
      }
    : { backgroundColor: props.block.background.color || "unset" },
);
const route = useRoute();
const pathQuery = ref<string>("/");

const { data: dataGallery } = useAsyncData("dataGallery", async () => {
  if (
    route?.params?.slug &&
    countries &&
    countries.some((item: any) => item.value === route?.params?.slug[0])
  ) {
    pathQuery.value = `/${route?.params?.slug[0]}/`;
  }
  return await queryContent(`${pathQuery.value}gallery`)
    .where({ _path: `${pathQuery.value}gallery` })
    .sort({ createdAt: -1 })
    .findOne();
});

const allPostsGallery = computed(() => {
  const galleryItems =
    dataGallery.value?.content_blocks
      .find((block: any) => block._block_name === "gallery/hero")
      ?.gallery_items.filter((gallery: any) => gallery.is_hot)
      .flatMap((gallery: any) => gallery.item.filter((img: any) => img.is_hot))
      .slice(0, 12) || [];
  return [...galleryItems].sort(sortFn(props.block.sort));
});

const dataImage = computed(() => {
  return allPostsGallery.value?.map((item: any) => item.image);
});

const indexCurrent = ref<number>(-1);
const valueButton = ref<any>();
const onShow = (idx: number) => {
  indexCurrent.value = idx;
  nextTick(() => {
    const eleIconClose = document.querySelector(".btn-close") as HTMLElement;
    eleIconClose.style.display = "none";
  });
  setTimeout(() => {
    nextTick(() => {
      const wrapper = document.querySelector(".vel-img-wrapper");
      const btnClose = document.querySelector(".btn-close") as HTMLElement;
      if (btnClose) {
        btnClose?.classList.add("btn-close");
        btnClose.style.display = "block";
      }
      wrapper?.appendChild(btnClose);
      valueButton.value = btnClose;
    });
  }, 400);
};

const handleClose = (id: number) => {
  indexCurrent.value = id;
};

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("visible");
        }
      });
    },
    { threshold: 0, rootMargin: "0px 0px 300px 0px" },
  );

  const items = document.querySelectorAll(".animation_up");

  items.forEach((item) => {
    observer.observe(item);
  });
});
</script>
<style lang="scss" scoped>
@use "@/assets/style/_breakpoints.scss" as breakpoints;

.gallery-image-wrapper {
  width: 100%;
  aspect-ratio: 1 / 1;
  position: relative;
  overflow: hidden;
  border-radius: 4px;
}

.gallery-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transition: transform 0.3s ease;
}

.hover_transform_item:hover .gallery-image {
  transform: scale(1.05);
}

.hover_item {
  transition: all 0.5s;

  &:hover {
    transform: scale(1.05);
  }
}

.gallery-grid {
  display: grid;
  margin-bottom: 40px;
  gap: 1rem;
  margin-top: 2rem;
  transition: opacity 0.5s ease;

  // Large Desktop (> 1200px)
  @include breakpoints.large-desktop {
    grid-template-columns: repeat(4, 1fr);
  }

  // Desktop (768px - 1200px)
  @include breakpoints.desktop {
    grid-template-columns: repeat(3, 1fr);
  }

  // Tablet (576px - 768px)
  @include breakpoints.tablet {
    grid-template-columns: repeat(2, 1fr);
    gap: 0.75rem;
  }

  // Mobile (< 576px)
  @include breakpoints.mobile {
    grid-template-columns: repeat(1, 1fr);
    gap: 0.5rem;
  }
}

.gallery-item {
  position: relative;
  overflow: hidden;
  border-radius: 8px;
  cursor: pointer;
  animation: scaleUp 0.5s ease forwards;
  animation-play-state: paused;

  @for $i from 1 through 24 {
    &:nth-child(#{$i}) {
      animation-delay: #{$i * 0.1}s;
    }
  }

  .gallery-grid.is-visible & {
    animation-play-state: running;
  }

  &::before {
    content: "";
    position: absolute;
    background: rgba(0, 0, 0, 0.2);
    transition: opacity 0.3s ease;
    z-index: 1;
  }

  &:hover {
    &::before {
      opacity: 1;
    }

    .gallery-image {
      transform: scale(1.1);
    }
  }
}

.main-border-button {
  margin: 0 auto;
  width: fit-content;
}

.main-border-button a {
  font-size: 18px;
  color: #fff;
  border: 1px solid #fff;
  padding: 12px 24px;
  display: inline-block;
  font-weight: 400;
  transition: all 0.3s;
  background: #1f1a06;
}

.booking-now-border {
  border: 2px solid #000 !important;
  color: #000 !important;
  background: transparent !important;
  border-radius: 3px;
  text-transform: uppercase;
  font-size: 15px;
  padding: 12px 24px;
  display: inline-block;
}

.main-border-button a:hover {
  background-color: #2a2a2a;
  color: #fff;
}

.main-border-button a {
  color: #2a2a2a;
  border-color: #2a2a2a;
}

.main-border-button a:hover {
  background-color: #3a3e3a;
  color: #fff;
}

.booking-now-border:hover {
  background-color: transparent !important;
  color: #000 !important;
  font-weight: 600;
}


.change_slide_prev_section_gallery {
  left: 20px;
  width: 40px;
  height: 40px;
  position: absolute;
  border-radius: 3px;
  top: 50%;
  transform: translateY(-50%);
  z-index: 2;
  transition: opacity 0.5s;
  cursor: pointer;
  opacity: 0.5;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: rgba(0, 0, 0, 0.6);

  &:hover {
    opacity: 0.9;
  }
}

.change_slide_next_section_gallery {
  right: 20px;
  width: 40px;
  height: 40px;
  position: absolute;
  border-radius: 3px;
  top: 50%;
  transform: translateY(-50%);
  z-index: 2;
  transition: opacity 0.5s;
  cursor: pointer;
  opacity: 0.5;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: rgba(0, 0, 0, 0.6);

  &:hover {
    opacity: 0.9;
  }
}


.layout_grid{
  display: block;
}

.layout_slider{
  display: none;
}

@include breakpoints.tablet-down {
  .layout_grid{
    display: none;
  }
  .layout_slider{
    display: block;
  }
}
</style>
