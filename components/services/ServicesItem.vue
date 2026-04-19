<!-- eslint-disable vue/html-self-closing -->
<template>
  <section
    v-if="block.status"
    :data-cms-bind="dataBinding"
    :style="backgroundComputed"
    class="w-100 py-2 my-2"
  >
    <div
      id="SectionServices"
      class="container animation_up"
      itemscope
      itemtype="http://schema.org/Service"
    >
      <meta itemprop="serviceType" :content="businessType" />
      <!-- <div class="section-heading" v-if="block.title">
                <div class="fs-2 text-uppercase section-heading-title" v-html="block.title"></div>
                <div class="section-heading-description" v-html="block.description"></div>
            </div> -->
      <div class="d-flex flex-column w-100" style="gap: 80px">
        <div class="row">
          <div class="col-md-3 border-right-img px-lg-3" :class="!block.is_reverse ? 'order-md-2' : 'order-md-1'">
            <img
              itemprop="image"
              class="img-fluid"
              :src="block.image"
              :alt="block.image_alt"
            />
          </div>
          <div class="col-md-9 py-lg-0 py-4" :class="!block.is_reverse ? 'order-md-1' : 'order-md-2'">
            <h3 itemprop="name" class="mb-0 pb-2" style="letter-spacing: 4px">
              {{ block.label }}
            </h3>
            <div
              itemprop="description"
              class="pb-3 text-justify ckeditor-custom"
              v-html="block.description_simple"
            ></div>
            <div v-show="block.is_show_switch_price">
              <ul
                class="d-flex justify-content-end align-items-center gap-2 py-2 w-auto w-md-100 list-unstyled"
              >
                <li
                  v-for="item in typeService"
                  :key="item.type"
                  class="fs-6 fs-sm-5 fw-bold px-2 cursor-pointer li__switch"
                  :class="{
                    active: typePrice === item.type,
                    [item.id]: item.id,
                  }"
                  @click="handleSwitch(item.id, item.type, $event)"
                >
                  {{ item.text }}
                </li>
              </ul>
            </div>
            <div class="row w-100 mx-0 mt-lg-0 mt-4">
              <div class="px-0">
                <div
                  class="mb-3"
                  v-if="block.list_service.length > 0"
                  :class="block.width === 'Half' ? 'row' : ''"
                >
                  <div
                    v-for="item in block.list_service"
                    :key="item"
                    class="w"
                    :class="block.width === 'Half' ? 'col-lg-6 col-12' : ''"
                  >
                    <div
                      class="d-flex justify-content-between align-items-start w-100"
                    >
                      <div class="flex-grow-1 me-3">{{ item.label }}</div>
                      <div class="color-price fw-bold text-nowrap">
                        {{ getPrice(item.price) }}
                      </div>
                    </div>
                    <div
                      class="pt-1 pb-3"
                      style="text-align: justify"
                      v-if="item.description_simple"
                      v-html="item.description_simple"
                    ></div>
                  </div>
                </div>
                <div
                  class="w-100 px-0"
                  v-for="item_second in block.second_cat"
                  :key="item_second"
                >
                  <h5 class="mb-0" style="letter-spacing: 4px">
                    {{ item_second.label }}
                  </h5>
                  <div
                    class="pb-3"
                    v-if="item_second.description_simple"
                    v-html="item_second.description_simple"
                  ></div>

                  <div
                    class="w mt-2"
                    :class="block.width === 'Half' ? 'row' : ''"
                  >
                    <div
                      class="w"
                      :class="block.width === 'Half' ? 'col-lg-6 col-12' : ''"
                      v-for="list_second in item_second.list_service"
                      :key="list_second"
                    >
                      <div
                        class="d-flex justify-content-between align-items-start w-100"
                      >
                        <div class="flex-grow-1 me-3">
                          {{ list_second.label }}
                        </div>
                        <div class="color-price fw-bold text-nowrap">
                          {{ getPrice(list_second.price) }}
                        </div>
                      </div>
                      <div
                        class="mt-2"
                        style="text-align: justify"
                        v-if="list_second.description_simple"
                        v-html="list_second.description_simple"
                      ></div>
                    </div>
                  </div>
                  <div
                    class="w-100 p-2 mt-3"
                    v-for="item_third in item_second.third_cat"
                    :key="item_third"
                  >
                    <h5 class="mb-0 pb-2" style="letter-spacing: 4px">
                      {{ item_third.label }}
                    </h5>
                    <div
                      class="pb-3"
                      v-if="item_third.description_simple"
                      v-html="item_third.description_simple"
                    ></div>

                    <div class="w" :class="block.width === 'Half' ? 'row' : ''">
                      <div
                        class="w"
                        :class="block.width === 'Half' ? 'col-lg-6 col-12' : ''"
                        v-for="list_third in item_third.list_service"
                        :key="list_third"
                      >
                        <div
                          class="d-flex justify-content-between align-items-start w-100"
                        >
                          <div class="flex-grow-1 me-3">
                            {{ list_third.label }}
                          </div>
                          <div class="color-price fw-bold text-nowrap">
                            {{ getPrice(list_third.price) }}
                          </div>
                        </div>
                        <div
                          class="mt-2"
                          style="text-align: justify"
                          v-if="list_third.description_simple"
                          v-html="list_third.description_simple"
                        ></div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <br />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts" setup>
import SITE from "@/data/site.json";

interface Props {
  dataBinding: any;
  block: any;
}
const { dataBinding, block } = defineProps<Props>();
const { businessType, getPrice, handleSwitch, typeService, typePrice } =
  useService();

//   const dataSite: any = ref(SITE);
// const firstKey = Object.keys(SITE)[0];
// const lengthType = dataSite.value[firstKey].business_type.split("/").length;
// const businessType =
//   dataSite.value[firstKey].business_type.split("/")[lengthType - 1];

const backgroundComputed = computed(() =>
  block.background.image
    ? {
        background:
          `url(${block.background.image}) no-repeat left / cover` || "unset",
      }
    : { backgroundColor: block.background.color || "unset" }
);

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

  const items = document.querySelectorAll(".animation_up");

  items.forEach((item) => {
    observer.observe(item);
  });
});
</script>
<style lang="scss" scoped>
// @media (min-width: 768px) {
//   .py-section-service {
//     padding-top: 10px !important;
//     padding-bottom: 10px !important;
//   }
// }
// .py-section-service {
//   padding-top: 40px ;
//   padding-bottom: 40px ;
//   border-bottom: 1px solid #d5d5d5;
// }
.cursor-pointer {
  cursor: pointer;
}
.li__switch {
  border-bottom: 2px solid transparent;
  transition: all 0.3s ease-in-out;

  &:hover {
    color: var(--color-primary);
    border-color: var(--color-primary);
  }
}

.li__switch.active {
  color: var(--color-primary);
  border-color: var(--color-primary);
}

.img-fluid {
  border-radius: 50%;
  aspect-ratio: 1/1;
}
</style>
