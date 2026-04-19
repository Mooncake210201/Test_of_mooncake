<!-- eslint-disable vue/html-self-closing -->
<template>
  <section v-if="block.status" :data-cms-bind="dataBinding">
    <div id="SectionHero" class="">
      <div class="row animation_in overflow-hidden hero-row">
        <div class="col-lg-6 p-0">
          <div class="thumb h-100">
            <img
              v-if="block.left.image"
              class="w-100 h-100"
              :src="block.left.image"
              :alt="block.left.image_alt"
            />
            <div class="overlay"></div>
            <div class="left-content">
              <div class="text-big">
                <h4
                  class="text-white text-uppercase"
                  style="letter-spacing: 4px"
                >
                  {{ block.left.label }}
                </h4>
                <div
                  class="text-white"
                  style="letter-spacing: 4px; padding: 0 20px"
                  v-html="block.left.sub_title"
                ></div>
              </div>
            </div>
          </div>
        </div>
        <div class="col-lg-6">
          <div class="row">
            <!-- CỘT TRÁI: 2 HÀNG -->
            <div class="col-md-6 p-0">
              <div class="row">
                <!-- FIRST -->
                <div class="col-12 p-0">
                  <div class="thumb">
                    <img
                      v-if="block.first.image"
                      class="w-100 object-fit-cover"
                      :src="block.first.image"
                      :alt="block.first.image_alt"
                    />
                    <div class="overlay"></div>
                    <div class="inner-content w-100 text-center">
                      <h4
                        class="text-white text-uppercase mb-3"
                        style="letter-spacing: 4px"
                      >
                        {{ block.first.label }}
                      </h4>
                      <div
                        class="text-white fst-italic"
                        v-html="block.first.description_simple"
                      ></div>
                    </div>
                    <div class="hover-content">
                      <div class="inner">
                        <h4 class="text-main mb-3">{{ block.first.label }}</h4>
                        <div
                          class="mb-4"
                          v-html="block.first.description_simple"
                        ></div>
                        <div class="main-border-button">
                          <NuxtLink
                            v-if="block.first.button.is_show"
                            :target="
                              block.first.button.open_new_tab ? '_blank' : ''
                            "
                            :to="block.first.button.link"
                            >{{ block.first.button.label }}</NuxtLink
                          >
                        </div>
                      </div>
                    </div>
                  </div>
                </div>

                <!-- SECOND -->
                <div class="col-12 p-0">
                  <div class="thumb">
                    <img
                      v-if="block.second.image"
                      class="w-100 object-fit-cover"
                      :src="block.second.image"
                      :alt="block.second.image_alt"
                    />
                    <div class="overlay"></div>
                    <div class="inner-content w-100 text-center">
                      <h4
                        class="text-white text-uppercase mb-3"
                        style="letter-spacing: 4px"
                      >
                        {{ block.second.label }}
                      </h4>
                      <div
                        class="text-white fst-italic"
                        v-html="block.second.description_simple"
                      ></div>
                    </div>
                    <div class="hover-content">
                      <div class="inner">
                        <h4 class="text-main mb-3">{{ block.second.label }}</h4>
                        <div
                          class="mb-4"
                          v-html="block.second.description_simple"
                        ></div>
                        <div class="main-border-button">
                          <NuxtLink
                            v-if="block.second.button.is_show"
                            :target="
                              block.second.button.open_new_tab ? '_blank' : ''
                            "
                            :to="block.second.button.link"
                            >{{ block.second.button.label }}</NuxtLink
                          >
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- CỘT PHẢI: THIRD NỐI 2 HÀNG -->
            <div class="col-md-6 p-0">
              <div class="thumb h-100">
                <img
                  v-if="block.third.image"
                  class="w-100 h-100 object-fit-cover"
                  :src="block.third.image"
                  :alt="block.third.image_alt"
                />
                <div class="overlay"></div>
                <div class="inner-content w-100 text-center">
                  <h4
                    class="text-white text-uppercase mb-3"
                    style="letter-spacing: 4px"
                  >
                    {{ block.third.label }}
                  </h4>
                  <div
                    class="text-white fst-italic"
                    v-html="block.third.description_simple"
                  ></div>
                </div>
                <div class="hover-content">
                  <div class="inner">
                    <h4 class="text-main mb-3">{{ block.third.label }}</h4>
                    <div
                      class="mb-4"
                      v-html="block.third.description_simple"
                    ></div>
                    <div class="main-border-button">
                      <NuxtLink
                        v-if="block.third.button.is_show"
                        :target="
                          block.third.button.open_new_tab ? '_blank' : ''
                        "
                        :to="block.third.button.link"
                        >{{ block.third.button.label }}</NuxtLink
                      >
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts" setup>
interface Props {
  dataBinding: any;
  block: any;
}
const { dataBinding, block } = defineProps<Props>();

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("visible");
        }
      });
    },
    { threshold: 0, rootMargin: "0px 0px 300px 0px" }
  );

  const items = document.querySelectorAll(".animation_left, .animation_in");

  items.forEach((item) => {
    observer.observe(item);
  });
});
</script>

<style lang="scss" scoped>
.hero-row {
  max-height: 100vh;
}

.text-big {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
}

.overlay {
  position: absolute;
  bottom: 0;
  background: rgba(0, 0, 0, 0.2);
  color: #f1f1f1;
  width: 100%;
  height: 100%;
  transition: 0.5sease;
  opacity: 1;
  color: white;
  font-size: 20px;
  padding: 20px;
  text-align: center;
}

.inner-content {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
}

.left-content .inner-content {
  left: 100px;
}

@media (max-width: 991px) {
  .hero-row {
    max-height: none !important;
  }

  .thumb {
    min-height: 300px;
  }

  .col-lg-6 .thumb img {
    min-height: 300px;
    object-fit: cover;
  }
}

@media (max-width: 767px) {
  .hero-row {
    max-height: none !important;
  }

  .thumb {
    min-height: 250px;
  }

  .col-lg-6 .thumb img {
    min-height: 250px;
    object-fit: cover;
  }

  .left-content .inner-content {
    left: 50%;
    top: 47.5%;
    width: 100%;
    transform: translate(-50%, -50%);
    text-align: center;
    padding: 0 20px;
  }

  .text-big h4 {
    font-size: 24px !important;
    letter-spacing: 2px !important;
  }

  .text-big div {
    font-size: 14px;
    padding: 0 10px !important;
  }

  .inner-content h4 {
    font-size: 20px !important;
    margin-bottom: 15px !important;
  }

  .inner-content div {
    font-size: 14px;
  }

  .hover-content .inner h4 {
    font-size: 22px !important;
  }

  .hover-content .inner div {
    font-size: 14px;
    margin-bottom: 20px !important;
  }

  .main-border-button a {
    font-size: 14px !important;
    padding: 10px 20px !important;
  }
}

@media (max-width: 576px) {
  .thumb {
    min-height: 200px;
  }

  .col-lg-6 .thumb img {
    min-height: 200px;
  }

  .text-big h4 {
    font-size: 20px !important;
    letter-spacing: 1px !important;
  }

  .inner-content h4 {
    font-size: 18px !important;
  }

  .inner-content div {
    font-size: 18px;
  }
}

.hover-content {
  position: absolute;
  top: 0;
  right: 0;
  left: 0;
  bottom: 0;
  text-align: center;
  /* background: linear-gradient(360deg, rgba(242, 213, 153, 0.95) 46.71%, rgba(201, 162, 103, 0.95) 100%); */
  background-image: url(/images/background-03.jpg);
  opacity: 0;
  visibility: hidden;
  transition: all 0.5s;
}

.inner {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 100%;
}

.thumb {
  position: relative;
  text-align: center;
}

.thumb:hover .hover-content {
  opacity: 1;
  visibility: visible;
}

.thumb:hover .hover-content .inner-content {
  display: none !important;
}

.main-border-button a {
  font-size: 18px;
  color: #fff;
  /* border: 1px solid #fff; */
  padding: 12px 25px;
  display: inline-block;
  font-weight: 500;
  transition: all 0.3s;
  background: #1f1a06;
}

.left-content .inner-content h4 {
  color: #fff;
  margin-top: 225px;
  font-size: 40px;
  font-weight: 300;
  margin-bottom: 20px;
  letter-spacing: 4px;
  text-transform: uppercase;
}

.color-gold a {
  font-size: 16px;
  color: #000;
  /* border: 1px solid #fff; */
  padding: 8px 25px;
  display: inline-block;
  font-weight: 600;
  transition: all 0.3s;
  background: linear-gradient(90deg, #876833, #fff4d3, #8d6c35);
  border-radius: 30px;
}

.main-border-button.color-gold a:hover {
  background: linear-gradient(0deg, #876833, #fff4d3, #8d6c35) !important;
  color: #000;
}

.main-border-button a:hover {
  background-color: #3a3e3a;
  color: #fff;
}

.color-gold a:hover {
  background: #fff !important;
}

a:hover {
  color: #000;
}
</style>
