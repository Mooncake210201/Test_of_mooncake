<!-- eslint-disable vue/html-self-closing -->
<template>
  <header
    class="header-area header-sticky"
    :class="{ 'background-header': isSticky }"
    :style="{ backgroundColor: headerData.background_color }"
  >
    <div class="container">
      <div class="row">
        <div class="col-12">
          <nav class="main-nav">
            <!-- Logo -->
            <NuxtLink to="/" class="logo" itemprop="url">
              <img
                v-if="headerData.logo"
                itemprop="logo"
                :src="headerData.logo"
                :alt="headerData.logo_alt"
                style="height: 70px; width: 220px; object-fit: contain;"
              />
            </NuxtLink>

            <!-- MENU + BUTTON -->
            <div class="nav-wrapper">
              <ul ref="heightMenu" class="nav">
                <li
                  v-for="item in headerData.items"
                  :key="item"
                  class="scroll-to-section"
                  itemprop="name"
                >
                  <NuxtLink
                    itemprop="url"
                    :to="item.link"
                    :target="item.open_new_tab ? '_blank' : ''"
                    :class="{ active: isActivePage(item.link) }"
                    @click="handleClickMenuItem"
                  >
                    {{ item.text }}
                  </NuxtLink>
                </li>
              </ul>

              <!-- BUTTON NẰM CUỐI -->
              <div
                v-if="headerData.button.is_show"
                class="main-border-button color-gold header-button"
              >
                <NuxtLink
                  :target="headerData.button.open_new_tab ? '_blank' : ''"
                  :to="headerData.button.link"
                >
                  {{ headerData.button.label }}
                </NuxtLink>
              </div>
            </div>

            <!-- MENU MOBILE -->
            <NuxtLink
              class="menu-trigger"
              :class="{ active: isMenuActive }"
              @click="openMenu"
            >
              <span>Menu</span>
            </NuxtLink>
          </nav>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import header from "@/data/header.json";
import LANGUAGES from "@/data/lang-setting.json";

const route = useRoute();
const router = useRouter();
const blogStore = useCounterStore();

// i18n
const countries = LANGUAGES.map((lang: any) => {
  return {
    name: lang.label,
    value: lang.value,
    enable: lang.isDefault,
  };
});
const langDefault: any = countries.find((lang: any) => lang.enable);

const updateCountry = (newValue: string) => {
  country.value = newValue;
};
const langCurrent = ref(langDefault.value);

const homeUrl = ref("/");
const headerData: any = ref(header.en);

function renderHeader() {
  for (const key of Object.keys(header)) {
    if (country.value.includes(key)) {
      langCurrent.value = key;
      headerData.value = (header as any)[key];
      break;
    } else {
      headerData.value = (header as any)[langDefault.value];
    }
  }
}

for (const key of Object.keys(header)) {
  if (route.path.includes(key) || route.path.includes(`${key}/`)) {
    langCurrent.value = key;
    headerData.value = (header as any)[key];
    break;
  } else {
    headerData.value = (header as any)[langDefault.value];
  }
}

const country = ref(langCurrent.value);

const isActivePage = (link: string) => {
  console.log("route.path :", route);
  console.log("link :", link);
  return route.fullPath === link || route.path.startsWith(link + "/");
};

watch(
  () => [country, langCurrent],
  () => {
    renderHeader();
    const params = route.query;

    if (country.value) {
      if (country.value === langDefault.value) {
        router.push({ path: "/", query: params });
        homeUrl.value = "/";
      } else {
        router.push({ path: `/${country.value}`, query: params });
        homeUrl.value = `/${country.value}`;
      }
    } else {
      homeUrl.value = "/";
      router.push({ path: "/" });
    }
  },
  { deep: true },
);

watch(
  () => [country, langCurrent],
  () => {
    renderHeader();
    if (country.value) {
      if (country.value === langDefault.value) {
        blogStore.setLang(`/`);
      } else {
        blogStore.setLang(`/${country.value}/`);
      }
    }
  },
  { deep: true, immediate: true },
);

// Menu state
const isMenuActive = ref(false);
const menuSpan = ref();
const heightMenu = ref();
const activeDropdowns = ref([]);
const isSticky = ref(false);

// Sticky header on scroll - immediate response
const handleScroll = () => {
  isSticky.value = window.scrollY > 0;
};

onMounted(() => {
  // Check initial scroll position
  isSticky.value = window.scrollY > 0;
  window.addEventListener("scroll", handleScroll, { passive: true });
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});

// Toggle menu function
const toggleMenu = () => {
  isMenuActive.value = !isMenuActive.value;
  // openMenu()
};

const openMenu = () => {
  isMenuActive.value = !isMenuActive.value;
  if (isMenuActive.value) {
    heightMenu.value.style.height = heightMenu.value.scrollHeight + "px";
    console.log("heightMenu.value :", heightMenu.value);
  } else {
    heightMenu.value.style.height = 0 + "px";
  }
};

const handleClickMenuItem = () => {
  if (window.innerWidth <= 1200) {
    isMenuActive.value = false;
  if (heightMenu.value) {
      heightMenu.value.style.height = "0px";
    }
  }
};
</script>

<style lang="scss" scoped>
@media (max-width: 1200px) {
  .header-button {
    display: none !important;
  }
}

.nav-wrapper {
  display: flex;
  align-items: center;
  justify-content: flex-end;
}

@media (max-width: 1200px) {
  .nav-wrapper {
    flex-direction: column;
    align-items: stretch;
    position: fixed;
    top: 70px;
    left: 0;
    right: 0;
    z-index: 98;
    width: 100vw;
    overflow: hidden;
  }
}
.main-border-button {
  margin-top: 30px;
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
.main-border-button.color-gold a:hover {
  background: linear-gradient(0deg, #876833, #fff4d3, #8d6c35) !important;
  color: #000;
}

.main-border-button a:hover {
  // background-color: #3a3e3a;
  color: #fff;
}

.color-gold a {
  font-size: 16px;
  color: #fff;
  padding: 8px 25px;
  display: inline-block;
  font-weight: 600;
  transition: all 0.3s;
  border-color: #000 !important;
  background: #000;
  border-radius: 30px;
}

.background-header {
  border-bottom: 1px solid transparent;
  background-color: #fff;
  height: 100px !important;
  position: fixed !important;
  top: 0px;
  left: 0px;
  right: 0px;
  box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.15) !important;
  -webkit-backdrop-filter: blur(10px);
  backdrop-filter: blur(10px);
  transform: translateZ(0);
  -webkit-transform: translateZ(0);
  /*padding: 15px 0;*/
}

.background-header .logo,
.background-header .main-nav .nav li a {
  border-bottom: 1px solid transparent;
  color: var(--color-second) !important;
}

.background-header .main-nav .nav li:hover a {
  color: #2a2a2a !important;
}

.background-header .nav li a.active {
  color: #2a2a2a !important;
}

.header-area {
  // background-image: linear-gradient(to right, #f7f7f7, #f7f7f7);
  /* background: linear-gradient(90deg, #A37E46 0%, #C9A267 44.4%, var(--color-second) 83.21%, #CEA25E 100%); */
  box-shadow: none;
  position: relative;
  top: 0px;
  left: 0px;
  right: 0px;
  z-index: 100;
  height: 100px;
  -webkit-transition: all 0.2s ease-in-out;
  -moz-transition: all 0.2s ease-in-out;
  -o-transition: all 0.2s ease-in-out;
  transition: all 0.2s ease-in-out;
  border-bottom: 1px solid var(--color-second);
  transform: translateZ(0);
  -webkit-transform: translateZ(0);
}

.header-area .main-nav {
  min-height: 100px;
  background: transparent;
  position: relative;
}

.header-area .main-nav .logo {
  line-height: 90px;
  color: #fff;
  font-size: 28px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 2px;
  float: left;
  -webkit-transition: all 0.2s ease-in-out;
  -moz-transition: all 0.2s ease-in-out;
  -o-transition: all 0.2s ease-in-out;
  transition: all 0.2s ease-in-out;
  transform: translateZ(0);
  -webkit-transform: translateZ(0);
}

.background-header .main-nav .logo {
  line-height: 90px;
}

.header-area .main-nav .nav {
  float: right;
  margin-top: 30px;
  margin-right: 50px;
  background-color: transparent;
  -webkit-transition: all 0.2s ease-in-out;
  -moz-transition: all 0.2s ease-in-out;
  -o-transition: all 0.2s ease-in-out;
  transition: all 0.2s ease-in-out;
  position: relative;
  z-index: 999;
  transform: translateZ(0);
  -webkit-transform: translateZ(0);
}

.header-area .main-nav .nav li {
  padding-left: 15px;
  padding-right: 15px;
}

.header-area .main-nav .nav li:last-child {
  padding-right: 0px;
}

.header-area .main-nav .nav li a {
  display: block;
  font-weight: 500;
  font-size: 18px;
  color: #2a2a2a;
  text-transform: uppercase;
  -webkit-transition: all 0.2s ease-in-out;
  -moz-transition: all 0.2s ease-in-out;
  -o-transition: all 0.2s ease-in-out;
  transition: all 0.2s ease-in-out;
  height: 40px;
  line-height: 40px;
  border: transparent;
  letter-spacing: 1px;
}

.header-area .main-nav .nav li a {
  color: var(--color-second);
  font-weight: 600;
}

.header-area .main-nav .nav li:hover a,
.header-area .main-nav .nav li a.active {
  color: var(--color-second) !important;
  opacity: 1;
  border-bottom: 1px solid var(--color-second);
}

.background-header .main-nav .nav li:hover a,
.background-header .main-nav .nav li a.active {
  color: var(--color-second) !important;
  opacity: 1;
  border-bottom: 1px solid var(--color-second);
}

.header-area .main-nav .nav li.submenu {
  position: relative;
  padding-right: 30px;
}

.header-area .main-nav .nav li.submenu:after {
  font-family: FontAwesome;
  content: "\f107";
  font-size: 12px;
  color: #2a2a2a;
  position: absolute;
  right: 18px;
  top: 12px;
}

.background-header .main-nav .nav li.submenu:after {
  color: #2a2a2a;
}

.header-area .main-nav .nav li.submenu ul {
  position: absolute;
  width: 200px;
  box-shadow: 0 2px 28px 0 rgba(0, 0, 0, 0.06);
  overflow: hidden;
  top: 50px;
  opacity: 0;
  transform: translateY(+2em);
  visibility: hidden;
  z-index: -1;
  transition:
    all 0.3s ease-in-out 0s,
    visibility 0s linear 0.3s,
    z-index 0s linear 0.01s;
}

.header-area .main-nav .nav li.submenu ul li {
  margin-left: 0px;
  padding-left: 0px;
  padding-right: 0px;
}

.header-area .main-nav .nav li.submenu ul li a {
  opacity: 1;
  display: block;
  background: #f7f7f7;
  color: #2a2a2a !important;
  padding-left: 20px;
  height: 40px;
  line-height: 40px;
  -webkit-transition: all 0.3s ease 0s;
  -moz-transition: all 0.3s ease 0s;
  -o-transition: all 0.3s ease 0s;
  transition: all 0.3s ease 0s;
  position: relative;
  font-size: 13px;
  font-weight: 400;
  border-bottom: 1px solid #eee;
}

.header-area .main-nav .nav li.submenu ul li a:hover {
  background: #fff;
  color: #beaf90 !important;
  padding-left: 25px;
}

.header-area .main-nav .nav li.submenu ul li a:hover:before {
  width: 3px;
}

.header-area .main-nav .nav li.submenu:hover ul {
  visibility: visible;
  opacity: 1;
  z-index: 1;
  transform: translateY(0%);
  transition-delay: 0s, 0s, 0.3s;
}

.header-area.header-sticky {
  min-height: 100px;
}

.header-area .nav {
  margin-top: 30px;
  border-bottom: 1px;
}

.header-area.header-sticky .nav li a.active {
  color: #606060;
}

@media (max-width: 1200px) {
  .header-area .main-nav .nav li {
    padding-left: 12px;
    padding-right: 12px;
  }

  .header-area .main-nav:before {
    display: none;
  }
}

@media (max-width: 1200px) {
  .header-area .main-nav .logo {
    color: #1e1e1e;
  }

  .header-area.header-sticky .nav li a:hover,
  .header-area.header-sticky .nav li a.active {
    color: #606060 !important;
    opacity: 1;
  }

  .header-area.header-sticky .nav li.search-icon a {
    width: 100%;
  }

  .header-area {
    background-color: #a00e0e;
    padding: 0px 15px;
    height: 100px;
    box-shadow: none;
    text-align: center;
    overflow: visible;
  }

  .header-area .container {
    padding: 0px;
  }

  .header-area .menu-trigger {
    display: block !important;
  }

  .header-area .main-nav {
    overflow: visible;
  }

  .header-area .main-nav .nav {
    float: none;
    width: 100%;
    height: 0;
    // display: none;
    transition: height 400ms ease-in-out;
    margin-left: 0px;
  }

  .header-area .main-nav .nav li:first-child {
    border-top: 1px solid #eee;
  }

  // .header-area.header-sticky .nav {
  //   margin-top: 100px !important;
  // }

  .header-area .main-nav .nav li {
    width: 100%;
    background: #fff;
    border-bottom: 1px solid #eee;
    padding-left: 0px !important;
    padding-right: 0px !important;
  }

  .header-area .main-nav .nav li a {
    height: 50px !important;
    line-height: 50px !important;
    padding: 0px !important;
    border-bottom: 1px solid transparent !important;
    background: #f7f7f7 !important;
    color: #191a20 !important;
  }

  .header-area .main-nav .nav li a:hover {
    background: #eee !important;
    color: #606060 !important;
  }

  .header-area .main-nav .nav li.submenu ul {
    position: relative;
    visibility: inherit;
    opacity: 1;
    z-index: 1;
    transform: translateY(0%);
    transition-delay: 0s, 0s, 0.3s;
    top: 0px;
    width: 100%;
    box-shadow: none;
    height: 0px;
  }

  .header-area .main-nav .nav li.submenu ul li a {
    font-size: 12px;
    font-weight: 400;
  }

  .header-area .main-nav .nav li.submenu ul li a:hover:before {
    width: 0px;
  }

  .header-area .main-nav .nav li.submenu ul.active {
    height: auto !important;
  }

  .header-area .main-nav .nav li.submenu:after {
    color: #3b566e;
    right: 25px;
    font-size: 14px;
    top: 15px;
  }

  .header-area .main-nav .nav li.submenu:hover ul,
  .header-area .main-nav .nav li.submenu:focus ul {
    height: 0px;
  }
}

@media (min-width: 767px) {
  .header-area .main-nav .nav {
    display: flex !important;
  }

  .background-header .nav {
    margin-top: 30px !important;
  }
}

.header-area .main-nav .menu-trigger {
  cursor: pointer;
  display: block;
  position: absolute;
  top: 33px;
  width: 32px;
  height: 40px;
  text-indent: -9999em;
  z-index: 99;
  right: 40px;
  display: none;
}

.background-header .main-nav .menu-trigger {
  top: 30px;
}

.header-area .main-nav .menu-trigger span,
.header-area .main-nav .menu-trigger span:before,
.header-area .main-nav .menu-trigger span:after {
  -moz-transition: all 0.4s;
  -o-transition: all 0.4s;
  -webkit-transition: all 0.4s;
  transition: all 0.4s;
  background-color: #383838;
  display: block;
  position: absolute;
  width: 30px;
  height: 2px;
  left: 0;
}

.background-header .main-nav .menu-trigger span,
.background-header .main-nav .menu-trigger span:before,
.background-header .main-nav .menu-trigger span:after {
  background-color: #1e1e1e;
}

.header-area .main-nav .menu-trigger span:before,
.header-area .main-nav .menu-trigger span:after {
  -moz-transition: all 0.4s;
  -o-transition: all 0.4s;
  -webkit-transition: all 0.4s;
  transition: all 0.4s;
  background-color: #1e1e1e;
  display: block;
  position: absolute;
  width: 30px;
  height: 2px;
  left: 0;
  width: 75%;
}

.background-header .main-nav .menu-trigger span:before,
.background-header .main-nav .menu-trigger span:after {
  background-color: #1e1e1e;
}

.header-area .main-nav .menu-trigger span:before,
.header-area .main-nav .menu-trigger span:after {
  content: "";
}

.header-area .main-nav .menu-trigger span {
  top: 16px;
}

.header-area .main-nav .menu-trigger span:before {
  -moz-transform-origin: 33% 100%;
  -ms-transform-origin: 33% 100%;
  -webkit-transform-origin: 33% 100%;
  transform-origin: 33% 100%;
  top: -10px;
  z-index: 10;
}

.header-area .main-nav .menu-trigger span:after {
  -moz-transform-origin: 33% 0;
  -ms-transform-origin: 33% 0;
  -webkit-transform-origin: 33% 0;
  transform-origin: 33% 0;
  top: 10px;
}

.header-area .main-nav .menu-trigger.active span,
.header-area .main-nav .menu-trigger.active span:before,
.header-area .main-nav .menu-trigger.active span:after {
  background-color: transparent;
  width: 100%;
}

.header-area .main-nav .menu-trigger.active span:before {
  -moz-transform: translateY(6px) translateX(1px) rotate(45deg);
  -ms-transform: translateY(6px) translateX(1px) rotate(45deg);
  -webkit-transform: translateY(6px) translateX(1px) rotate(45deg);
  transform: translateY(6px) translateX(1px) rotate(45deg);
  background-color: #1e1e1e;
}

.background-header .main-nav .menu-trigger.active span:before {
  background-color: #1e1e1e;
}

.header-area .main-nav .menu-trigger.active span:after {
  -moz-transform: translateY(-6px) translateX(1px) rotate(-45deg);
  -ms-transform: translateY(-6px) translateX(1px) rotate(-45deg);
  -webkit-transform: translateY(-6px) translateX(1px) rotate(-45deg);
  transform: translateY(-6px) translateX(1px) rotate(-45deg);
  background-color: #1e1e1e;
}

.background-header .main-nav .menu-trigger.active span:after {
  background-color: #1e1e1e;
}
</style>
