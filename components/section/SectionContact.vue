<!-- eslint-disable vue/html-self-closing -->
<template>
  <section
    v-if="block.status"
    :data-cms-bind="dataBinding"
    :style="backgroundComputed"
    class="w-100 position-relative py-section"
  >
    <div id="SectionContact" class="container animation_up">
      <div class="row">
        <div v-if="block.map" class="col-lg-6">
          <div id="map" v-html="block.map"></div>
        </div>
        <div class="col-lg-6 mt-3 mx-auto">
          <div class="row">
            <div class="col-md-6">
              <ul class="p-0" style="list-style: none">
                <li class="mb-4">
                  <div
                    class="text-uppercase"
                    style="letter-spacing: 2px"
                    v-html="settingData.address.label"
                  ></div>
                  <div
                    itemprop="address"
                    itemscope
                    itemtype="http://schema.org/PostalAddress"
                    v-if="settingData.address && settingData.address.text"
                  >
                    <NuxtLink
                     
                      class="text-reset"
                      :to="settingData.address.link"
                      :target="settingData.address.open_new_tab ? '_blank' : ''"
                      ><span itemprop="streetAddress">{{
                        settingData.address.text
                      }}</span>
                    </NuxtLink>
                  </div>
                </li>
                <li class="mb-4">
                  <div
                    class="text-uppercase"
                    style="letter-spacing: 2px"
                    v-html="settingData.phone.label"
                  ></div>
                  <div v-if="settingData.phone && settingData.phone.text">
                    <NuxtLink
                      
                      class="text-reset"
                      :to="`tel:${settingData.phone.text}`"
                      ><span itemprop="telephone">{{
                        settingData.phone.text
                      }}</span></NuxtLink
                    >
                  </div>
                </li>
                <li>
                  <div
                    class="text-uppercase"
                    style="letter-spacing: 2px"
                    v-html="settingData.email.label"
                  ></div>
                  <div v-if="settingData.email && settingData.email.text">
                    <NuxtLink
                      
                      class="text-reset"
                      :to="`mailto:${settingData.email.text}`"
                      ><span itemprop="email">{{
                        settingData.email.text
                      }}</span></NuxtLink
                    >
                  </div>
                </li>
              </ul>
            </div>
            <div class="col-md-6">
              <ul class="p-0" style="list-style: none">
                <li class="mb-4">
                  <div
                    class="text-uppercase"
                    style="letter-spacing: 2px"
                    v-html="settingData.business.label"
                  ></div>
                  <table class="business-hours-table">
                    <tbody
                      v-for="(item, index) in settingData.business.hours"
                      :key="item.text || index"
                      itemprop="openingHours"
                      :content="item?.text + ' ' + item?.hours"
                    >
                      <tr>
                        <th class="pe-3 fw-medium text-start align-top">
                          {{ item.text }}
                        </th>
                        <td class="text-start align-top">{{ item.hours }}</td>
                      </tr>
                    </tbody>
                  </table>
                </li>
                <li class="mb-4">
                  <div
                    class="text-uppercase"
                    style="letter-spacing: 2px"
                    v-html="block.social.title"
                  ></div>
                  <div class="d-flex flex-wrap align-items-center gap-2">
                    <div v-for="item in block.social.list_social" :key="item">
                      <NuxtLink
                        itemprop="url"
                        class="text-reset"
                        :to="item.link"
                        :target="item.open_new_tab ? '_blank' : ''"
                        >
                          <img :src="item.image" alt="alt image" style="width: 30px;"/>
                        </NuxtLink>
                    </div>
                  </div>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts" setup>
import setting from "@/data/setting.json";
import langSetting from "@/data/lang-setting.json";
interface Props {
  dataBinding: any;
  block: any;
}
const props = defineProps<Props>();

const route = useRoute();
let langDefault: any = langSetting.find((lang: any) => lang.isDefault === true);
let settingData: any = ref(setting.en);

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
    settingData.value = (setting as any)[matchedLang ?? fallback];
  },
  { immediate: true }
);

const backgroundComputed = computed(() =>
  props.block.background?.image
    ? {
        background:
          `url(${props.block.background.image}) no-repeat left / cover` || "unset",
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
<style lang="scss" scoped>
#map {
  width: 100%;
  height: 450px;

  :deep(iframe) {
    width: 100%;
    height: 450px;
    border: 0;
  }
}

@media (max-width: 767px) {
  #map {
    height: 350px;

    :deep(iframe) {
      height: 350px;
    }
  }
}

.business-hours-table {
  width: 100%;

  tbody {
    display: table-row-group;
  }

  tr {
    display: table-row;
  }

  th,
  td {
    display: table-cell;
    padding: 2px 0;
    vertical-align: top;
  }

  th {
    white-space: nowrap;
    padding-right: 1rem;
  }
}
</style>
