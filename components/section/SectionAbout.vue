<!-- eslint-disable vue/html-self-closing -->
<template>
    <section v-if="block.status" :data-cms-bind="dataBinding" :style="backgroundComputed"
        class="w-100 position-relative py-section" style="border-bottom: 1px solid #d5d5d5;">
        <div id="SectionAbout" class="container animation_up" itemscope itemtype="http://schema.org/AboutPage">
            <div class="row">
                <div class="col-lg-6 px-3">
                    <div class="row mr-0" id="aboutGallery">
                        <div v-if="block.image" class="leather">
                            <img itemprop="image" class="img-fluid" :src="block.image" :alt="block.image_alt">
                        </div>
                    </div>
                </div>
                <div class="col-lg-6 mb-lg-0 mb-4">
                    <div itemprop="name" class="mb-4 title" style="letter-spacing: 4px;" v-html="block.title"></div>
                    <div itemprop="description" class="text-justify ckeditor-custom" v-html="block.description_simple">
                    </div>
                    <div v-if="block.button.is_show" class="main-border-button mt-4">
                        <NuxtLink class="booking-now-border" :target="block.button.open_new_tab ? '_blank' : ''"
                            :to="block.button.link" data-booking="">{{ block.button.label }}</NuxtLink>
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
const { block, dataBinding } = defineProps<Props>();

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
.main-border-button a {
    font-size: 18px;
    color: #fff;
    border: 1px solid #fff;
    padding: 12px 24px;
    display: inline-block;
    font-weight: 400;
    transition: all .3s;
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

@media (min-width: 1024px) {
    .leather {
        margin-bottom: 0;
    }
}

.leather {
    min-height: 255px;
    text-align: center;
    width: 100%;
    margin-bottom: 30px;
}

.title {
    letter-spacing: 4px;
    font-size: 36px !important;
    font-weight: 300 !important;
    margin-bottom: 0;
    text-transform: uppercase;
}
</style>