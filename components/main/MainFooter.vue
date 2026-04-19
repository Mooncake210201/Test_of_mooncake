<!-- eslint-disable vue/html-self-closing -->
<template>
  <footer class="">
    <div class="container">
      <div class="row">
        <div class="col-md-12 col-lg-6 mb-lg-0 mb-3">
          <div class="first-item">
            <div class="logo mb-3 text-lg-start text-center">
              <NuxtLink itemprop="url" to="/">
                <img v-if="footerData.logo" itemprop="logo" class="" style="max-height: 80px" :src="footerData.logo"
                  :alt="footerData.logo_alt">
              </NuxtLink>
            </div>
          </div>
        </div>
        <div class="col-md-6 col-lg-3 text-lg-start text-center mb-lg-0 mb-3">
          <h4 class="fs-5 text-main mb-3">{{ footerData.services.label }}</h4>
          <ul class="mb-lg-0 mb-3">
            <li v-for="(item, index) in footerData.services.list_nav" :key="item.label || index" >
              <NuxtLink  class="text-reset" :to="item.link" :target="item.open_new_tab ? '_blank' : ''">{{
                item.label }}
              </NuxtLink>
            </li>
          </ul>
        </div>
        <div class="col-md-6 col-lg-3 text-lg-start text-center mb-lg-0 mb-3">
          <h4 class="fs-5 text-main mb-3">{{ footerData.nav.label }}</h4>
          <ul class="text-lg-start text-center">
            <li class="mb-3" v-if="settingData.title">
              <NuxtLink  class="text-reset" to="/">{{ settingData.title }}</NuxtLink>
            </li>
            <li class="mb-3">
              <div v-if="settingData.phone && settingData.phone.text">
                <NuxtLink itemprop="url" class="text-reset" :to="`tel:${settingData.phone.text}`">
                  <span itemprop="telephone">{{ settingData.phone.text }}</span>
                </NuxtLink>
              </div>
            </li>
            <li class="mb-3">
              <div v-if="settingData.email && settingData.email.text">
                <NuxtLink itemprop="url" class="text-reset" :to="`mailto:${settingData.email.text}`">
                  <span itemprop="email">{{ settingData.email.text }}</span>
                </NuxtLink>
              </div>
            </li>
          </ul>
        </div>
        <div class="col-lg-12 mt-4 p-3">
          <div class="under-footer">
            <div class="text-center  mb-3" v-html="footerData.text_bottom_footer"></div>
            <!-- <ul class="d-flex justify-content-center align-items-center gap-3">
              <li v-for="item in footerData.social" :key="item">
                <NuxtLink itemprop="url" v-if="item.is_show" class="text-reset"
                  :target="item.open_new_tab ? '_blank' : ''" :to="item.link">
                  <img style="max-height: 24px;" :src="item.image" :alt="item.image_alt">
                </NuxtLink>
              </li>
            </ul> -->
          </div>
        </div>
      </div>

    </div>
    <div id="book-now">
      <NuxtLink v-if="footerData.button_book.is_show" class="btn btn-primary btn-shadow btn-lg-banner"
        :to="footerData.button_book.link" :target="footerData.button_book.open_new_tab ? '_blank' : ''">
        <i class="bi-calendar-week me-2"></i>{{ footerData.button_book.label }}
      </NuxtLink>
    </div>
    <div id="call-now" v-if="footerData.button_phone.is_show">
      <NuxtLink  class="btn btn-primary btn-shadow btn-lg-banner"
        :to="`tel:${settingData.phone.text}`"><i class="bi bi-telephone-fill me-2">
        </i><span class="">{{ footerData.button_phone.label }}</span>
      </NuxtLink>
    </div>
  </footer>
</template>

<script setup lang="ts">
import footer from "@/data/footer.json";
import setting from "@/data/setting.json";
import langSetting from "@/data/lang-setting.json";

const route = useRoute();
let langDefault: any = langSetting.find((lang: any) => lang.isDefault === true);
let footerData: any = ref(footer.en);
let settingData: any = ref(setting.en);

const handleRenderAttribute = computed(() => {
  return {
    itemprop: 'address',
    itemscope: true,
    itemtype: 'http://schema.org/PostalAddress'
  };
});

watch(
  () => route.path,
  () => {
    let matchedLang: string | null = null;
    for (const key of Object.keys(setting)) {
      if (route.path.includes(key)) {
        matchedLang = key;
        break;
      }
    }
    const fallback = langDefault.value;
    footerData.value = (footer as any)[matchedLang ?? fallback];
    settingData.value = (setting as any)[matchedLang ?? fallback];
  },
  { immediate: true }
);

const isShowButtonToTop = ref(false);

const scrollToTop = () => {
  window.scrollTo({
    top: 0,
    behavior: "smooth",
  });
};

onMounted(() => {
  window.addEventListener("scroll", () => {
    if (window.scrollY > 500) {
      isShowButtonToTop.value = true;
    } else {
      isShowButtonToTop.value = false;
    }
  });
});

onMounted(() => {
  const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0, rootMargin: '0px 0px 300px 0px' });

  const items = document.querySelectorAll('.animation_up, .animation_in');

  items.forEach(item => {
    observer.observe(item);
  });
});

</script>

<style lang="scss" scoped>
footer {
  padding: 60px 0px 30px 0px;
  background-color: #f3f3f3;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

ul,
li {
  list-style: none;
  padding: 0;
}

#book-now {
  width: 140px;
  height: 40px;
  position: fixed;
  z-index: 99;
  right: 10px;
  border-top-left-radius: 4px;
  border-bottom-left-radius: 4px;
  cursor: pointer;
  opacity: 1.0;
  bottom: 5.5%;
  border-radius: 5px;
}

#call-now {
  width: 140px;
  height: 40px;
  position: fixed;
  z-index: 99;
  border-top-left-radius: 4px;
  border-bottom-left-radius: 4px;
  cursor: pointer;
  opacity: 1.0;
  right: 10px;
  bottom: 1%;
  border-radius: 5px;
}

.btn {
  font-size: 12px;
  letter-spacing: 1px;
  border-radius: 5px 5px 0 0;
  padding: 5px 15px;
  text-shadow: 0 1px 0px #000 !important;
  color: #000 !important;
  text-transform: uppercase;
  background-image: linear-gradient(90deg, #FFFFFF, #FFF4D3, #CCCCCC);
  border-color: #000 !important;

  span {
    text-shadow: 0 1px 0px #780d33 !important;
    color: #000 !important;
    text-transform: uppercase;
  }
}

.btn:hover {
  color: white !important;

  span {
    color: white !important;

  }
}
</style>
