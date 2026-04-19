<!-- eslint-disable vue/html-self-closing -->
<template>
    <section v-if="block.status" :data-cms-bind="dataBinding" :style="backgroundComputed" class="w-100 py-section-title-service" >
        <div id="SectionServices" class="container animation_up">
            <div class="section-heading " v-if="block.title">
                <div class="fs-2 text-uppercase section-heading-title" v-html="block.title"></div>
                <div class="section-heading-description" v-html="block.description"></div>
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


const backgroundComputed = computed(() =>
    block.background.image
        ? {
            background: `url(${block.background.image}) no-repeat left / cover` || 'unset'
        }
        : { backgroundColor: block.background.color || 'unset' }
);

onMounted(() => {
    const observer = new IntersectionObserver(entries => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add('visible');
            }
        });
    }, { threshold: 0, rootMargin: '0px 0px 300px 0px' });

    const items = document.querySelectorAll('.animation_up');

    items.forEach(item => {
        observer.observe(item);
    });
});

</script>
<style lang="scss" scoped>

@media (min-width: 768px) {
  .py-section-title-service {
    padding-top: 60px !important;
  }
}
.py-section-title-service {
  padding-top: 40px ;
}


</style>