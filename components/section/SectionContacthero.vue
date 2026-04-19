<!-- eslint-disable vue/no-v-html -->
<template>
  <section
    v-if="block.status"
    :data-cms-bind="dataBinding"
    :style="[backgroundComputed, sectionPadding]"
    class="position-relative"
    style="z-index: 10"
  >
    <div
      class="w-100 d-flex flex-column flex-lg-row gap-5 justify-content-center position-relative px-3 px-lg-0"
      style="max-width: 1280px; margin: 0 auto"
    >
      <div
        class="p-4 p-sm-5 pb-5 bg-light position-relative w-100"
        :style="{ backgroundColor: block.background_color_container }"
      >
        <div
          class="fs-3 font-satisfy mb-4 d-inline-block ckeditor-custom"
          style="line-height: 33.6px"
          v-html="block.label"
        />
        <br />
        <div
          class="fs-4 font-phudu fw-normal d-inline-block ckeditor-custom"
          v-html="block.sub_label"
        />
        <div class="ps-0 ps-sm-5 mt-5">
          <div class="mt-2" style="max-width: 295px">
            <ul class="list-unstyled">
              <template
                v-for="(item, index) in block.information_contact"
                :key="index"
              >
                <li v-if="item?.icon" class="mt-4">
                  <h3 class="fs-5 font-phudu fw-medium">
                    {{ item?.label }}
                  </h3>
                  <div class="d-flex gap-3 align-items-start mt-3">
                    <img
                      :src="item?.icon"
                      :alt="item?.icon_alt"
                      class=""
                      style="width: 24px; height: 24px"
                    />
                    <div
                      class="fs-6 font-worksans ckeditor-custom contact-desc"
                      style="line-height: 22.4px; color: black !important"
                      :itemprop="item?.item_prop"
                      v-html="item?.desc"
                    />
                  </div>
                </li>
              </template>
            </ul>
          </div>
        </div>
      </div>
      <div class="position-relative z-3 custom-form-position w-100">
        <div class="py-5 px-5 bg-light custom-form-margin">
          <span class="fs-4 font-phudu fw-normal d-inline-block">{{
            block.title_form
          }}</span>
          <div class="mt-4" v-if="block.form">
            <div v-for="(item, key) in block.form" :key="key">
              <div v-if="item.fields === 'text'" class="my-3">
                <label
                  v-if="item.label"
                  :style="`color: ${block.color_text}`"
                  class="mb-2 d-inline-block"
                >
                  {{ item.label }}
                  <span
                    class="text-danger ms-1 fw-light small"
                    v-if="item.status_error"
                    >*</span
                  >
                </label>
                <div class="w-100">
                  <input
                    v-model="formState[key].value"
                    :placeholder="item.placehoder ? item.placehoder : ''"
                    style="box-shadow: 0 0 0 transparent"
                    :type="item.fields"
                    :style="{
                      borderRadius: block.border ? `${block.border}px` : '0px',
                      color: block.color_text,
                    }"
                    :class="{
                      'border-danger':
                        (item.status_error &&
                          fieldError[key] &&
                          !formState[key].value) === true,
                    }"
                    class="form-control w-100 font-worksans bg-white text-body small rounded leading-normal border border-secondary-subtle py-2 px-3"
                  />
                </div>
                <div
                  v-if="
                    item.status_error &&
                    fieldError[key] &&
                    !formState[key].value
                  "
                  class="mb-4"
                >
                  <span class="text-danger small fw-medium">{{
                    item.error
                  }}</span>
                </div>
              </div>

              <div v-if="item.fields === 'email'" class="my-3">
                <label
                  v-if="item.label"
                  :style="`color: ${block.color_text}`"
                  class="mb-2 d-inline-block"
                >
                  {{ item.label }}
                  <span
                    class="text-danger ms-1 fw-light small"
                    v-if="item.status_error"
                    >*</span
                  >
                </label>
                <div class="w-100">
                  <input
                    v-model="formState[key].value"
                    :placeholder="item.placehoder ? item.placehoder : ''"
                    style="box-shadow: 0 0 0 transparent"
                    :type="item.fields"
                    :style="{
                      borderRadius: block.border ? `${block.border}px` : '0px',
                      color: block.color_text,
                    }"
                    :class="{
                      'border-danger':
                        item.status_error === true &&
                        ((fieldError[key] === true && !formState[key].value) ||
                          errorEmail === true),
                    }"
                    class="form-control w-100 font-worksans bg-white text-body small rounded leading-normal border border-secondary-subtle py-2 px-3"
                  />
                </div>
                <div v-if="item.status_error" class="mb-4">
                  <div v-if="fieldError[key] && !formState[key].value">
                    <span class="text-danger small fw-medium">{{
                      item.error
                    }}</span>
                  </div>
                  <div v-else-if="errorEmail">
                    <span class="text-danger small fw-medium"
                      >Invalid email format.</span
                    >
                  </div>
                </div>
              </div>

              <div v-if="item.fields === 'tel'" class="my-3">
                <label
                  v-if="item.label"
                  :style="`color: ${block.color_text}`"
                  class="mb-2 d-inline-block"
                >
                  {{ item.label }}
                  <span
                    class="text-danger ms-1 fw-light small"
                    v-if="item.status_error"
                    >*</span
                  >
                </label>
                <div class="w-100">
                  <input
                    v-model="formState[key].value"
                    maxlength="12"
                    @input="onPhoneNumberInput($event)"
                    :placeholder="item.placehoder ? item.placehoder : ''"
                    style="box-shadow: 0 0 0 transparent"
                    :type="item.fields"
                    :style="{
                      borderRadius: block.border ? `${block.border}px` : '0px',
                      color: block.color_text,
                    }"
                    :class="{
                      'border-danger':
                        item.status_error === true &&
                        ((fieldError[key] === true && !formState[key].value) ||
                          errorPhone === true),
                    }"
                    class="form-control w-100 font-worksans bg-white text-body small rounded leading-normal border border-secondary-subtle py-2 px-3"
                  />
                </div>
                <div v-if="item.status_error" class="mb-4">
                  <div v-if="fieldError[key] && !formState[key].value">
                    <span class="text-danger small fw-medium">{{
                      item.error
                    }}</span>
                  </div>
                  <div v-else-if="errorPhone">
                    <span class="text-danger small fw-medium"
                      >Invalid phone number format.</span
                    >
                  </div>
                </div>
              </div>

              <div v-if="item.fields === 'textarea'" class="my-3">
                <label
                  v-if="item.label"
                  :style="`color: ${block.color_text}`"
                  class="mb-2 d-inline-block"
                >
                  {{ item.label }}
                  <span
                    class="text-danger ms-1 fw-light small"
                    v-if="item.status_error"
                    >*</span
                  >
                </label>
                <div class="w-100">
                  <textarea
                    rows="5"
                    v-model="formState[key].value"
                    :type="item.fields"
                    :class="{
                      'border-danger':
                        (item.status_error &&
                          fieldError[key] &&
                          !formState[key].value) === true,
                    }"
                    :style="{
                      borderRadius: block.border ? `${block.border}px` : '0px',
                      color: block.color_text,
                    }"
                    :placeholder="item.placehoder ? item.placehoder : ''"
                    style="box-shadow: 0 0 0 transparent"
                    class="form-control w-100 font-worksans bg-white text-body small rounded leading-normal border border-secondary-subtle py-2 px-3"
                  ></textarea>
                </div>
                <div
                  v-if="
                    item.status_error &&
                    fieldError[key] &&
                    !formState[key].value
                  "
                  class="mb-4"
                >
                  <span class="text-danger small fw-medium">{{
                    item.error
                  }}</span>
                </div>
              </div>

              <div
                class="d-flex flex-column justify-content-start align-items-start w-100 mt-3"
                v-else-if="item.fields === 'file'"
              >
                <label
                  v-if="item.label"
                  :style="`color: ${block.color_text}`"
                  class="custom_label"
                  >{{ item.label
                  }}<span
                    class="text-danger ms-1 fw-light small"
                    v-if="item.status_error"
                    >*</span
                  ></label
                >
                <div
                  @dragover.prevent
                  @drop.prevent="handleDropFiles($event, key)"
                  :class="{
                    'border-danger':
                      (item.status_error &&
                        fieldError[key] &&
                        !formState[key].value) === true,
                  }"
                  class="w-100 py-4 bg-light rounded-4 border border-secondary-subtle gap-3 d-grid"
                  style="border-style: dashed !important"
                >
                  <div class="d-grid gap-1 justify-items-center text-center">
                    <svg
                      class="mx-auto"
                      width="40"
                      height="40"
                      viewBox="0 0 40 40"
                      fill="none"
                      xmlns="http://www.w3.org/2000/svg"
                    >
                      <g id="File">
                        <path
                          id="icon"
                          d="M31.6497 10.6056L32.2476 10.0741L31.6497 10.6056ZM28.6559 7.23757L28.058 7.76907L28.058 7.76907L28.6559 7.23757ZM26.5356 5.29253L26.2079 6.02233L26.2079 6.02233L26.5356 5.29253ZM33.1161 12.5827L32.3683 12.867V12.867L33.1161 12.5827ZM31.8692 33.5355L32.4349 34.1012L31.8692 33.5355ZM24.231 11.4836L25.0157 11.3276L24.231 11.4836ZM26.85 14.1026L26.694 14.8872L26.85 14.1026ZM11.667 20.8667C11.2252 20.8667 10.867 21.2248 10.867 21.6667C10.867 22.1085 11.2252 22.4667 11.667 22.4667V20.8667ZM25.0003 22.4667C25.4422 22.4667 25.8003 22.1085 25.8003 21.6667C25.8003 21.2248 25.4422 20.8667 25.0003 20.8667V22.4667ZM11.667 25.8667C11.2252 25.8667 10.867 26.2248 10.867 26.6667C10.867 27.1085 11.2252 27.4667 11.667 27.4667V25.8667ZM20.0003 27.4667C20.4422 27.4667 20.8003 27.1085 20.8003 26.6667C20.8003 26.2248 20.4422 25.8667 20.0003 25.8667V27.4667ZM23.3337 34.2H16.667V35.8H23.3337V34.2ZM7.46699 25V15H5.86699V25H7.46699ZM32.5337 15.0347V25H34.1337V15.0347H32.5337ZM16.667 5.8H23.6732V4.2H16.667V5.8ZM23.6732 5.8C25.2185 5.8 25.7493 5.81639 26.2079 6.02233L26.8633 4.56274C26.0191 4.18361 25.0759 4.2 23.6732 4.2V5.8ZM29.2539 6.70608C28.322 5.65771 27.7076 4.94187 26.8633 4.56274L26.2079 6.02233C26.6665 6.22826 27.0314 6.6141 28.058 7.76907L29.2539 6.70608ZM34.1337 15.0347C34.1337 13.8411 34.1458 13.0399 33.8638 12.2984L32.3683 12.867C32.5216 13.2702 32.5337 13.7221 32.5337 15.0347H34.1337ZM31.0518 11.1371C31.9238 12.1181 32.215 12.4639 32.3683 12.867L33.8638 12.2984C33.5819 11.5569 33.0406 10.9662 32.2476 10.0741L31.0518 11.1371ZM16.667 34.2C14.2874 34.2 12.5831 34.1983 11.2872 34.0241C10.0144 33.8529 9.25596 33.5287 8.69714 32.9698L7.56577 34.1012C8.47142 35.0069 9.62375 35.4148 11.074 35.6098C12.5013 35.8017 14.3326 35.8 16.667 35.8V34.2ZM5.86699 25C5.86699 27.3344 5.86529 29.1657 6.05718 30.593C6.25217 32.0432 6.66012 33.1956 7.56577 34.1012L8.69714 32.9698C8.13833 32.411 7.81405 31.6526 7.64292 30.3798C7.46869 29.0839 7.46699 27.3796 7.46699 25H5.86699V25Z"
                          :fill="block.button.background"
                        />
                      </g>
                    </svg>
                    <span class="text-center text-secondary fs-5 leading-4">{{
                      item.placehoder
                    }}</span>
                  </div>
                  <div class="d-grid gap-2">
                    <span
                      class="text-center text-dark small fw-medium leading-snug"
                      >Drag and Drop your file here or
                    </span>
                    <div
                      class="d-flex align-items-center justify-content-center"
                    >
                      <label>
                        <input
                          id="fileInput"
                          accept="image/*,.pdf"
                          :type="item.fields"
                          multiple
                          @change="handleOnchaneTypeFile($event, key)"
                          hidden
                        />
                        <div
                          :style="{
                            borderRadius: block.button.border
                              ? `${block.button.border}px`
                              : '0px',
                            color: block.button.color,
                            backgroundColor:
                              block.button.variant === 'solid'
                                ? block.button.background
                                : 'transparent',
                            border: `2px solid ${block.button.background}`,
                          }"
                          class="d-flex flex-column bg-primary rounded-pill shadow text-white small fw-semibold align-items-center justify-content-center cursor-pointer focus-ring"
                          style="
                            width: 7rem;
                            height: 2.25rem;
                            line-height: 1rem;
                          "
                        >
                          Choose File
                        </div>
                      </label>
                    </div>
                  </div>
                </div>
                <div
                  v-if="
                    item.status_error &&
                    fieldError[key] &&
                    !formState[key].value
                  "
                >
                  <span class="text-danger small fw-medium">{{
                    item.error
                  }}</span>
                </div>
                <!-- list file complete-->
                <div v-if="listFilesComplete[key]" class="mt-1 w-100">
                  <div
                    v-for="(file, index) in listFilesComplete[key]?.value"
                    :key="index + file?.url"
                    class="w-100 d-grid gap-1 mb-4"
                  >
                    <div
                      class="d-flex align-items-center justify-content-between gap-2"
                    >
                      <div class="d-flex align-items-center gap-2">
                        <svg
                          class="mx-auto"
                          xmlns="http://www.w3.org/2000/svg"
                          width="40"
                          height="40"
                          viewBox="0 0 40 40"
                          fill="none"
                        >
                          <g id="File">
                            <path
                              id="icon"
                              d="M31.6497 10.6056L32.2476 10.0741L31.6497 10.6056ZM28.6559 7.23757L28.058 7.76907L28.058 7.76907L28.6559 7.23757ZM26.5356 5.29253L26.2079 6.02233L26.2079 6.02233L26.5356 5.29253ZM33.1161 12.5827L32.3683 12.867V12.867L33.1161 12.5827ZM31.8692 33.5355L32.4349 34.1012L31.8692 33.5355ZM24.231 11.4836L25.0157 11.3276L24.231 11.4836ZM26.85 14.1026L26.694 14.8872L26.85 14.1026ZM11.667 20.8667C11.2252 20.8667 10.867 21.2248 10.867 21.6667C10.867 22.1085 11.2252 22.4667 11.667 22.4667V20.8667ZM25.0003 22.4667C25.4422 22.4667 25.8003 22.1085 25.8003 21.6667C25.8003 21.2248 25.4422 20.8667 25.0003 20.8667V22.4667ZM11.667 25.8667C11.2252 25.8667 10.867 26.2248 10.867 26.6667C10.867 27.1085 11.2252 27.4667 11.667 27.4667V25.8667ZM20.0003 27.4667C20.4422 27.4667 20.8003 27.1085 20.8003 26.6667C20.8003 26.2248 20.4422 25.8667 20.0003 25.8667V27.4667ZM23.3337 34.2H16.667V35.8H23.3337V34.2ZM7.46699 25V15H5.86699V25H7.46699ZM32.5337 15.0347V25H34.1337V15.0347H32.5337ZM16.667 5.8H23.6732V4.2H16.667V5.8ZM23.6732 5.8C25.2185 5.8 25.7493 5.81639 26.2079 6.02233L26.8633 4.56274C26.0191 4.18361 25.0759 4.2 23.6732 4.2V5.8ZM29.2539 6.70608C28.322 5.65771 27.7076 4.94187 26.8633 4.56274L26.2079 6.02233C26.6665 6.22826 27.0314 6.6141 28.058 7.76907L29.2539 6.70608ZM34.1337 15.0347C34.1337 13.8411 34.1458 13.0399 33.8638 12.2984L32.3683 12.867C32.5216 13.2702 32.5337 13.7221 32.5337 15.0347H34.1337ZM31.0518 11.1371C31.9238 12.1181 32.215 12.4639 32.3683 12.867L33.8638 12.2984C33.5819 11.5569 33.0406 10.9662 32.2476 10.0741L31.0518 11.1371ZM16.667 34.2C14.2874 34.2 12.5831 34.1983 11.2872 34.0241C10.0144 33.8529 9.25596 33.5287 8.69714 32.9698L7.56577 34.1012C8.47142 35.0069 9.62375 35.4148 11.074 35.6098C12.5013 35.8017 14.3326 35.8 16.667 35.8V34.2ZM5.86699 25C5.86699 27.3344 5.86529 29.1657 6.05718 30.593C6.25217 32.0432 6.66012 33.1956 7.56577 34.1012L8.69714 32.9698C8.13833 32.411 7.81405 31.6526 7.64292 30.3798C7.46869 29.0839 7.46699 27.3796 7.46699 25H5.86699V25Z"
                              :fill="block.button.background"
                            />
                          </g>
                        </svg>
                        <div class="d-grid gap-1">
                          <NuxtLink :to="file.url" target="_blank">
                            <span
                              class="text-dark small fw-normal font-['Inter'] leading-snug"
                              >{{ file.name }}</span
                            >
                          </NuxtLink>
                          <span
                            class="text-secondary small fw-normal font-['Inter'] leading-[18px]"
                            style="font-size: 12px"
                            >Upload complete
                          </span>
                        </div>
                      </div>
                      <div class="d-flex align-items-center gap-2">
                        <div class="position-relative">
                          <svg
                            xmlns="http://www.w3.org/2000/svg"
                            width="24"
                            height="24"
                            viewBox="0 0 24 24"
                          >
                            <path
                              fill="none"
                              stroke="#1ba300"
                              stroke-linecap="round"
                              stroke-linejoin="round"
                              stroke-width="1.5"
                              d="M9 12.75L11.25 15L15 9.75M21 12a9 9 0 1 1-18 0a9 9 0 0 1 18 0"
                            />
                          </svg>
                        </div>
                        <div
                          @click="RemoveFile(index, key, file.url)"
                          class="icon-cancel cursor-pointer"
                        >
                          <svg
                            class=""
                            xmlns="http://www.w3.org/2000/svg"
                            width="24"
                            height="24"
                            viewBox="0 0 24 24"
                            fill="none"
                          >
                            <g id="Upload 3">
                              <path
                                class="stroke-2 stroke-danger"
                                id="icon"
                                d="M15 9L12 12M12 12L9 15M12 12L9 9M12 12L15 15M21 12C21 16.9706 16.9706 21 12 21C7.02944 21 3 16.9706 3 12C3 7.02944 7.02944 3 12 3C16.9706 3 21 7.02944 21 12Z"
                                stroke="#D1D5DB"
                                stroke-width="1.6"
                                stroke-linecap="round"
                              />
                            </g>
                          </svg>
                        </div>
                      </div>
                    </div>

                    <div
                      class="position-relative d-flex align-items-center gap-2 py-1 px-2"
                    >
                      <div
                        class="position-relative w-100 overflow-hidden rounded-pill bg-light"
                        style="height: 10px"
                      >
                        <div
                          role="progressbar"
                          aria-valuenow="100"
                          aria-valuemin="0"
                          aria-valuemax="100"
                          style="width: 100%"
                          class="d-flex h-100 align-items-center justify-content-center bg-primary text-white rounded-pill"
                        ></div>
                      </div>
                      <span
                        class="ms-2 bg-white rounded-pill text-dark small fw-medium d-flex justify-content-center align-items-center"
                        >100%</span
                      >
                    </div>
                  </div>
                </div>
                <!-- list file inprocess upload -->
                <div v-if="listFilesUpload[key]" class="mt-1 w-100">
                  <div
                    v-for="(file, index) in listFilesUpload[key].value"
                    :key="index + file?.size"
                    class="w-100 d-grid gap-1 mb-4"
                  >
                    <div
                      class="d-flex align-items-center justify-content-between gap-2"
                    >
                      <div class="d-flex align-items-center gap-2">
                        <svg
                          class="mx-auto"
                          xmlns="http://www.w3.org/2000/svg"
                          width="40"
                          height="40"
                          viewBox="0 0 40 40"
                          fill="none"
                        >
                          <g id="File">
                            <path
                              id="icon"
                              d="M31.6497 10.6056L32.2476 10.0741L31.6497 10.6056ZM28.6559 7.23757L28.058 7.76907L28.058 7.76907L28.6559 7.23757ZM26.5356 5.29253L26.2079 6.02233L26.2079 6.02233L26.5356 5.29253ZM33.1161 12.5827L32.3683 12.867V12.867L33.1161 12.5827ZM31.8692 33.5355L32.4349 34.1012L31.8692 33.5355ZM24.231 11.4836L25.0157 11.3276L24.231 11.4836ZM26.85 14.1026L26.694 14.8872L26.85 14.1026ZM11.667 20.8667C11.2252 20.8667 10.867 21.2248 10.867 21.6667C10.867 22.1085 11.2252 22.4667 11.667 22.4667V20.8667ZM25.0003 22.4667C25.4422 22.4667 25.8003 22.1085 25.8003 21.6667C25.8003 21.2248 25.4422 20.8667 25.0003 20.8667V22.4667ZM11.667 25.8667C11.2252 25.8667 10.867 26.2248 10.867 26.6667C10.867 27.1085 11.2252 27.4667 11.667 27.4667V25.8667ZM20.0003 27.4667C20.4422 27.4667 20.8003 27.1085 20.8003 26.6667C20.8003 26.2248 20.4422 25.8667 20.0003 25.8667V27.4667ZM23.3337 34.2H16.667V35.8H23.3337V34.2ZM7.46699 25V15H5.86699V25H7.46699ZM32.5337 15.0347V25H34.1337V15.0347H32.5337ZM16.667 5.8H23.6732V4.2H16.667V5.8ZM23.6732 5.8C25.2185 5.8 25.7493 5.81639 26.2079 6.02233L26.8633 4.56274C26.0191 4.18361 25.0759 4.2 23.6732 4.2V5.8ZM29.2539 6.70608C28.322 5.65771 27.7076 4.94187 26.8633 4.56274L26.2079 6.02233C26.6665 6.22826 27.0314 6.6141 28.058 7.76907L29.2539 6.70608ZM34.1337 15.0347C34.1337 13.8411 34.1458 13.0399 33.8638 12.2984L32.3683 12.867C32.5216 13.2702 32.5337 13.7221 32.5337 15.0347H34.1337ZM31.0518 11.1371C31.9238 12.1181 32.215 12.4639 32.3683 12.867L33.8638 12.2984C33.5819 11.5569 33.0406 10.9662 32.2476 10.0741L31.0518 11.1371ZM16.667 34.2C14.2874 34.2 12.5831 34.1983 11.2872 34.0241C10.0144 33.8529 9.25596 33.5287 8.69714 32.9698L7.56577 34.1012C8.47142 35.0069 9.62375 35.4148 11.074 35.6098C12.5013 35.8017 14.3326 35.8 16.667 35.8V34.2ZM5.86699 25C5.86699 27.3344 5.86529 29.1657 6.05718 30.593C6.25217 32.0432 6.66012 33.1956 7.56577 34.1012L8.69714 32.9698C8.13833 32.411 7.81405 31.6526 7.64292 30.3798C7.46869 29.0839 7.46699 27.3796 7.46699 25H5.86699V25Z"
                              :fill="block.button.background"
                            />
                          </g>
                        </svg>
                        <div class="d-grid gap-1">
                          <span
                            class="text-dark small fw-normal font-['Inter'] leading-snug"
                            >{{ file.name }}</span
                          >
                          <span
                            v-if="!statusUploadFile[key]?.value"
                            class="text-danger small fw-bold font-['Inter'] leading-[18px]"
                            style="font-size: 12px"
                            >Upload Fail
                          </span>
                          <span
                            v-else
                            class="text-secondary small fw-normal font-['Inter'] leading-[18px]"
                            style="font-size: 12px"
                            >Inprocess
                          </span>
                        </div>
                      </div>
                      <div class="d-flex align-items-center gap-2">
                        <svg
                          v-if="!statusUploadFile[key]?.value"
                          xmlns="http://www.w3.org/2000/svg"
                          width="24"
                          height="24"
                          viewBox="0 0 24 24"
                        >
                          <path
                            fill="#eb0000"
                            fill-rule="evenodd"
                            d="M9.401 3.003c1.155-2 4.043-2 5.197 0l7.355 12.748c1.154 2-.29 4.5-2.599 4.5H4.645c-2.309 0-3.752-2.5-2.598-4.5zM12 8.25a.75.75 0 0 1 .75.75v3.75a.75.75 0 0 1-1.5 0V9a.75.75 0 0 1 .75-.75m0 8.25a.75.75 0 1 0 0-1.5a.75.75 0 0 0 0 1.5"
                            clip-rule="evenodd"
                          />
                        </svg>
                        <div v-else class="icon-cancel cursor-pointer">
                          <div
                            class="position-relative"
                            style="width: 24px; height: 24px"
                          >
                            <svg
                              class="w-100 h-100"
                              style="transform: rotate(-90deg)"
                              viewBox="0 0 24 24"
                              xmlns="http://www.w3.org/2000/svg"
                              width="24"
                              height="24"
                            >
                              <!-- Background Circle -->
                              <circle
                                cx="12"
                                cy="12"
                                r="10"
                                fill="none"
                                class="stroke-current text-secondary"
                                stroke-width="2"
                              ></circle>
                              <!-- Progress Circle -->
                              <circle
                                cx="12"
                                cy="12"
                                r="10"
                                fill="none"
                                class="stroke-current text-primary"
                                stroke-width="2"
                                stroke-dasharray="62.83"
                                :stroke-dashoffset="
                                  62.83 *
                                  (1 -
                                    percentCompleteUploadFile[key].value / 100)
                                "
                                stroke-linecap="round"
                              ></circle>
                            </svg>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div
                      class="position-relative d-flex align-items-center justify-content-between gap-2 py-1"
                    >
                      <span
                        v-if="!statusUploadFile[key]?.value"
                        class="text-danger fs-5 fw-normal font-['Inter'] leading-[18px]"
                      >
                        'Only files with these MIME types are allowed: image/*,
                        application/pdf.'
                      </span>
                      <div
                        v-else
                        class="position-relative w-100 overflow-hidden rounded-pill bg-light"
                        style="height: 10px"
                      >
                        <div
                          role="progressbar"
                          aria-valuenow="100"
                          aria-valuemin="0"
                          aria-valuemax="100"
                          :style="{
                            width: percentCompleteUploadFile[key].value
                              ? `${percentCompleteUploadFile[key].value}%`
                              : '0%',
                          }"
                          class="d-flex h-100 align-items-center justify-content-center bg-primary text-white rounded-pill"
                        ></div>
                      </div>
                      <div
                        class="d-flex justify-content-center align-items-center"
                      >
                        <span
                          v-if="statusUploadFile[key]?.value"
                          class="ms-2 bg-white rounded-pill text-dark small fw-medium d-flex justify-content-center align-items-center"
                          >{{
                            percentCompleteUploadFile[key].value
                              ? `${percentCompleteUploadFile[key].value}%`
                              : "0%"
                          }}</span
                        >
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div
              class="w-100 d-flex mt-4 main-border-button"
              :class="{
                'justify-content-center':
                  block.button.align_button === 'center',
                'justify-content-start': block.button.align_button === 'left',
                'justify-content-end': block.button.align_button === 'right',
              }"
            >
              <button
                :disabled="isLoadingButton"
                @click="onSubmit"
                type="submit"
                :style="{
                  borderRadius: block.button.border
                    ? `${block.button.border}px`
                    : '0px',
                  color: block.button.color,
                  backgroundColor:
                    block.button.variant === 'solid'
                      ? block.button.background
                      : 'transparent',
                  border: `2px solid ${block.button.background}`,
                }"
                class="booking-now-border btn d-inline-flex justify-content-center align-items-center gap-2 px-5 py-2 text-center text-uppercase"
                :class="{
                  'w-auto': block.button.width_button === 'auto',
                  'w-100': block.button.width_button === 'full',
                  'w-50': block.button.width_button === '1/2',
                  'w-25': block.button.width_button === '1/4',
                }"
                style="height: 60px; font-size: 14px"
              >
                <!-- <span
                  v-if="isLoadingButton"
                  class="spinner-border spinner-border-sm"
                  aria-hidden="true"
                ></span>
                <span
                  class="d-inline"
                  style="width: 40px; height: 0.67px"
                  :style="{ backgroundColor: block.button.color }"
                ></span> -->
                <span> {{ block.button.text_button }}</span>
              </button>
            </div>
          </div>
          <div v-else>
            <div class="text-center w-100">
              <div class="fs-4" :style="`color: ${block.color_text}`">
                Please add new form fields to display contact.
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div
      class="popup-notification"
      v-if="showNotification"
      :class="{ active: showNotification === true }"
    >
      <div class="popup-content position-relative p-3">
        <div
          class="position-absolute top-0 end-0 mt-2 me-2 cursor-pointer"
          style="width: 20px; height: 20px"
          @click="closePopup()"
        >
          <span style="color: #000 !important; font-family: Arial, Helvetica, sans-serif; cursor: pointer;" >X</span>
        </div>
        <h2 :style="{ color: colorPopup }">{{ popupTitle }}</h2>
        <p :style="{ color: block.color_text }">{{ popupMessage }}</p>
      </div>
    </div>
  </section>
</template>

<script lang="ts" setup>
import dataJson from "@/plugin/data.json";

interface Props {
  dataBinding: any;
  block: any;
}

const props = defineProps<Props>();

const backgroundComputed = computed(() =>
  props.block.background_image
    ? {
        background: `url(${props.block.background_image}) center / cover`,
      }
    : { backgroundColor: props.block.background_color }
);
const sectionPadding = computed(() => ({
  paddingTop: "60px",
  paddingBottom: "60px",
}));
const tenant_id = ref();
if (dataJson?.length > 0) {
  tenant_id.value = dataJson.find((item: any) => {
    console.log(item);
    return item.plugin_identity === "com.newzen.contact-plugin";
  })?.data.tenant_id;
}
const BASE_URL = "https://contact-form-api.nz-service01.dtsmart.dev";
const showNotification = ref(false);
const popupTitle = ref("");
const popupMessage = ref("");
const colorPopup = ref("");
const form_token = btoa(props.block.title);
const fieldError = reactive<any>({});
const formState = reactive<any>({});
const isLoadingButton = ref(false);
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
const telRegex = /^[0-9]{3}-[0-9]{3}-[0-9]{4}$/;
const errorEmail = ref(false);
const errorPhone = ref(false);
const statusUploadFile = reactive<any>({});
const listFilesUpload = reactive<any>({});
const listFilesComplete = reactive<any>({});
const percentCompleteUploadFile = reactive<any>({});
const convertFormstate = () => {
  if (Array.isArray(props.block.form)) {
    props.block.form.forEach((item: any, indexForm: number) => {
      formState[indexForm] = {
        value: null ? "" : "",
        type: item.fields,
        status_error: item.status_error,
        error: item.error,
      };
    });
  }
};

function calculateMBtoBytes(mb: number) {
  const bytesPerMB = 1024 * 1024; // 1 MB = 1024 * 1024 bytes
  return mb * bytesPerMB;
}

const maxBytes = calculateMBtoBytes(15);

function ShowPopup(
  title: "Success" | "Error" | "Warning",
  message: string,
  color: "success" | "error" | "warning",
  active: boolean
) {
  popupTitle.value = title;
  popupMessage.value = message;
  if (color === "success") {
    colorPopup.value = "#4BB543"; // Màu xanh lá cho success
  } else if (color === "error") {
    colorPopup.value = "#FF0000"; // Màu đỏ cho error
  } else if (color === "warning") {
    colorPopup.value = "#FFC107"; // Màu vàng cho warning
  }
  showNotification.value = active;
}

const handleOnchaneTypeFile = (event: any, key: any) => {
  const inputFile = event.target.files;
  const files = Array.from(inputFile);
  const sizeFiles = files.map((item: any) => item.size);
  const totalSizeFiles = sizeFiles.reduce(
    (accumulator, currentValue) => accumulator + currentValue
  );
  statusUploadFile[key] = {
    value: true,
  };
  percentCompleteUploadFile[key] = {
    value: 0,
  };
  if (totalSizeFiles > maxBytes) {
    ShowPopup(
      "Error",
      "PNG, JPG or PDF, smaller than 15MB dasds",
      "error",
      true
    );
    return;
  }
  const file: any = {};
  if (inputFile) {
    for (const key in inputFile) {
      if (inputFile[key] instanceof File) {
        file[key] = inputFile[key];
      }
    }
    UpdateListFiles(files, key);
  }
};

const handleDropFiles = (event: DragEvent, key: any) => {
  const files = event.dataTransfer?.files;
  const listFiles = Array.from(files as any);

  const sizeFiles = listFiles.map((item: any) => item.size);
  const totalSizeFiles = sizeFiles.reduce(
    (accumulator, currentValue) => accumulator + currentValue
  );
  if (totalSizeFiles > maxBytes) {
    ShowPopup(
      "Error",
      "PNG, JPG or PDF, smaller than 15MB dasds",
      "error",
      true
    );
    return;
  }
  statusUploadFile[key] = {
    value: true,
  };
  percentCompleteUploadFile[key] = {
    value: 0,
  };
  if (files) {
    UpdateListFiles(listFiles, key);
  }
};

function GetListUrlFormResponseFile(listFile: any) {
  const listUrl = listFile.map((item: any) => item.url);
  return listUrl;
}

function UpdateFilesComplete(listFile: any, key: number) {
  listFilesComplete[key] = {
    value: listFilesComplete[key]?.value
      ? [...listFilesComplete[key]?.value, listFile].flat()
      : listFile,
  };
}

function UpdateFormstateForFile(listUrl: any, key: number) {
  const values = [listUrl, ...formState[key].value].flat();

  const fileValue = {
    ...formState[key],
    value: listUrl.length > 0 ? values : "",
  };

  formState[key] = fileValue;
}

// function UpdateFormstateForFile(value: [], key: number) {
//   const listUrl = value.map((item) => item.url)

//   const values = [listUrl, ...formState[key].value].flat()

//   const fileValue = { ...formState[key], value: value.length > 0 ? values : '' }

//   listFilesComplete.value = [...listFilesComplete.value, value].flat()

//   formState[key] = fileValue;
// }

function UpdateListFiles(value: any[], key: any) {
  listFilesUpload[key] = {
    value: value.length > 0 ? value : [],
  };
  const formTest = {
    form_name: props.block.title,
    tenant_id: tenant_id.value,
    form_token: form_token,
  };

  const formData = new FormData();
  Object.entries(formTest).forEach(([key, value]) =>
    formData.append(`${key}`, value as string)
  );

  value.map((file, index) => {
    formData.append("file[]", file);
  });

  UploadFile(formData, key);
}

function ResetFileInput() {
  const inputFile = document.getElementById("fileInput") as any;
  inputFile.value = "";
}

async function RemoveFile(index: number, key: any, url: string) {
  try {
    const body = {
      form_name: props.block.title,
      tenant_id: tenant_id.value,
      url: url,
      form_token: form_token,
    };

    ResetFileInput();

    formState[key].value.splice(index, 1);

    listFilesComplete[key]?.value.splice(index, 1);

    ShowPopup(
      "Success",
      "File has been successfully deleted!",
      "success",
      true
    );

    await $fetch(`${BASE_URL}/api/v1/end-user/storage/delete`, {
      method: "POST",
      body: {
        ...body,
      },
    });
  } catch (error) {
    console.log("Error :", error);
  }
}

watch(
  () => props.block.form,
  () => {
    convertFormstate();
  },
  { deep: true, immediate: true }
);

const onPhoneNumberInput = (event: any) => {
  for (const key in formState) {
    if (formState.hasOwnProperty(key)) {
      const item = formState[key];
      if (item.type === "tel") {
        let input = event.target.value.replace(/\D/g, "");
        // if (input.length > 0 && (input[0] === '0' || input[0] === '1')) {
        //   input = input.slice(1);
        // }
        const filteredInput = input
          .split("")
          .filter((char: any) => char >= "0" && char <= "9")
          .join("");
        let formattedInput;
        if (filteredInput.length > 6) {
          formattedInput = filteredInput.replace(
            /(\d{3})(\d{3})(\d{1,4})/,
            "$1-$2-$3"
          );
        } else if (filteredInput.length > 3) {
          formattedInput = filteredInput.replace(/(\d{3})(\d{1,3})/, "$1-$2");
        } else {
          formattedInput = filteredInput;
        }
        event.target.value = formattedInput;
        formState[key].value = formattedInput;
      }
    }
  }
};

const validateForm = () => {
  errorEmail.value = false;
  errorPhone.value = false;
  for (const key in formState) {
    if (formState.hasOwnProperty(key)) {
      const item = formState[key];
      if (item.status_error) {
        if (typeof item.value !== "object" && !item.value.trim()) {
          fieldError[key] = true;
        } else {
          if (item.type === "tel" && !telRegex.test(item.value.trim())) {
            fieldError[key] = true;
            errorPhone.value = true;
          } else if (
            item.type === "email" &&
            !emailRegex.test(item.value.trim())
          ) {
            fieldError[key] = true;
            errorEmail.value = true;
          } else {
            fieldError[key] = false;
          }
        }
      }
    }
  }
  return !Object.values(fieldError).some((error) => error);
};

const clearFormData = () => {
  for (const key in formState) {
    if (formState.hasOwnProperty(key)) {
      formState[key].value = "";
      for (const keyListFiles in listFilesComplete) {
        delete listFilesComplete[keyListFiles];
      }
      errorEmail.value = false;
      errorPhone.value = false;
    }
  }
};

function UploadFile(formData: any, key: any) {
  return new Promise<void>((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.responseType = "json";
    xhr.upload.onprogress = (event) => {
      if (event.lengthComputable) {
        percentCompleteUploadFile[key] = {
          value: Math.round((event.loaded / event.total) * 100),
        };
      }
    };
    xhr.onload = function () {
      const response = xhr.response;
      if (xhr.status === 200) {
        statusUploadFile[key] = {
          value: response.status,
        };
        const listUrl = GetListUrlFormResponseFile(xhr.response.data.result);
        UpdateFilesComplete(xhr.response.data.result, key);
        UpdateFormstateForFile(listUrl, key);
        delete listFilesUpload[key];
        resolve();
      } else {
        statusUploadFile[key] = {
          value: response.status,
        };
        // UpdateFormstateForFile([], key)
        ShowPopup(
          "Error",
          "Only files with these MIME types are allowed: image`/*`, application/pdf.",
          "error",
          true
        );
        reject(new Error("Upload failed"));
      }
    };

    xhr.onerror = function () {
      statusUploadFile[key] = {
        value: false,
      };
      // UpdateFormstateForFile([], key)
      ShowPopup(
        "Error",
        "An error occurred during file upload. Please check the file format or size and try again. If the issue persists, contact support for assistance.",
        "error",
        true
      );
    };

    xhr.open("POST", `${BASE_URL}/api/v1/end-user/storage/upload`); // Thay URL với endpoint của bạn

    xhr.send(formData);

    console.log("xhr :", xhr);
  });
}

const onSubmit = async () => {
  try {
    isLoadingButton.value = true;
    if (!validateForm()) {
      ShowPopup("Error", "Field entered is incorrect!", "error", true);
      return;
    }
    const data_submission: any = [];
    for (const key in formState) {
      if (formState.hasOwnProperty(key)) {
        const item = formState[key];
        if (!Array.isArray(item.value)) {
          if (item.value.trim() || item.value.trim() === "") {
            data_submission.push({
              name: props.block.form[Number(key)].label,
              type: item.type,
              value: item.value ? item.value : "",
            });
          }
        } else {
          data_submission.push({
            name: props.block.form[Number(key)].label,
            type: item.type,
            value: item.value ? item.value : "",
          });
        }
      }
    }
    const body = {
      form_name: props.block.title_form,
      tenant_id: tenant_id.value,
      form_token: form_token,
      data_submission: data_submission,
    };
    await $fetch(
      "https://contact-form-api.nz-service01.dtsmart.dev/api/v1/form-submission",
      {
        method: "POST",
        body: {
          ...body,
        },
      }
    );
    // clear data
    isLoadingButton.value = true;
    clearFormData();
    ShowPopup("Success", "Submit Form Successfully!", "success", true);
  } catch (error: any) {
    console.log(error);
    ShowPopup("Error", "Submit Form Error!", "error", true);
  } finally {
    isLoadingButton.value = false;
  }
};
const closePopup = () => {
  showNotification.value = false;
};
</script>
<style lang="scss" scoped>
.custom_label {
  font-size: 14px;
  margin-bottom: 5px;
}

h1 {
  font-size: 32px;
}

h2 {
  font-size: 28px;
}

h3 {
  font-size: 24px;
}

h4 {
  font-size: 20px;
}

h5 {
  font-size: 18px;
}

h6 {
  font-size: 16px;
}

.contact-desc {
  :deep(a) {
    color: black !important;
  }
  :deep(*) {
    color: black !important;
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

.popup-notification {
  display: none;
  z-index: 9999 !important;
  visibility: visible;
  text-align: center;
  position: fixed;
  top: 110px;
  right: 10px;
  box-shadow: 1px 2px 3px #ccc;
  border-radius: 3px;
  background-color: #ffffff;
  transition: all 300ms linear 0ms;
}

.popup-notification.active {
  display: block;
  width: 300px;
  text-align: left;
}

.popup-content {
  h2 {
    font-size: 18px !important;
    text-align: left !important;
  }

  p {
    font-size: 14px !important;
    text-align: left !important;
  }
}

::v-deep .i-heroicons-arrow-path-20-solid {
  background-color: #ffffff !important;
  color: #ffffff !important;
}
</style>
