<template>
  <section
    v-if="block?.status"
    :data-cms-bind="dataBinding"
    :style="backgroundComputed"
    class="w-100 py-section"
  >
    <div class="container animation_up">
      <div class="row justify-content-center">
        <div class="col-lg-8">
          <!-- Header -->
          <div class="text-center mb-5">
            <div class="section-heading">
              <div class="section-heading-title" v-html="block?.title"></div>
            </div>
          </div>

          <!-- FAQ Items -->
          <div class="accordion" id="faqAccordion">
            <div
              v-for="(faq, index) in block?.list_item"
              :key="index"
              class="accordion-item mb-3 border rounded-3 overflow-hidden bg-white"
              style="border-color: #dee2e6 !important"
            >
              <!-- Question Header -->
              <h2 class="accordion-header">
                <button
                  @click="toggleFaq(index)"
                  class="accordion-button collapsed d-flex align-items-center justify-content-between p-4 border-0 text-start bg-white text-dark"
                  type="button"
                >
                  <div class="d-flex align-items-center">
                    <span class="fw-medium small me-3 text-dark"
                      >{{ Number(index) + 1 }}.</span
                    >
                    <span class="fw-bold small text-dark">{{ faq.title }}</span>
                  </div>

                  <!-- Chevron Icon -->
                  <i
                    class="bi bi-chevron-down transition-all text-dark"
                    :class="[openIndex === index ? 'rotate-180' : '']"
                    style="font-size: 1.2rem; transition: transform 0.2s ease"
                  ></i>
                </button>
              </h2>

              <!-- Answer Content -->
              <div
                v-show="openIndex === index"
                class="accordion-collapse collapse"
                :class="{ show: openIndex === index }"
              >
                <div
                  class="accordion-body pb-3 text-dark small ckeditor-custom bg-white text-justify"
                  v-html="faq.description"
                ></div>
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
const props = defineProps<Props>();
const openIndex = ref(null);

const toggleFaq = (index: any) => {
  openIndex.value = openIndex.value === index ? -1 : index;
};

const backgroundComputed = computed(() =>
  props.block.background?.image
    ? {
        background:
          `url(${props.block.background.image}) no-repeat left / cover` ||
          "unset",
      }
    : { backgroundColor: props.block.background?.color || "unset" }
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
  if(items?.length > 0) {
    items.forEach((item) => {
      observer.observe(item);
    });
  }
});
</script>

<style scoped>
.rotate-180 {
  transform: rotate(180deg);
}

.transition-all {
  transition: all 0.2s ease;
}

.accordion-button:not(.collapsed) {
  background-color: var(--color-primary) !important;
}

.accordion-button:focus {
  box-shadow: none;
  border-color: transparent;
}

.accordion-button::after {
  display: none;
}
</style>
