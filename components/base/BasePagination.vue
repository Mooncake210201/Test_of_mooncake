<template>
  <div class="">
    <slot :items="paginatedItems" />
    <nav style="width: fit-content; margin: 0 auto">
      <ul class="pagination">
        <!-- Previous button - only show if not on first page -->
        <li
          v-if="currentPage > 1"
          class="page-item cursor-pointer"
          @click="setPage(1)"
        >
          <a
            style="color: var(--color-primary)"
            class="page-link"
            href="#"
            tabindex="-1"
            >«</a
          >
        </li>

        <!-- First page -->
        <li
          v-if="showFirstPage"
          class="page-item cursor-pointer"
          @click="setPage(1)"
        >
          <a
            :class="currentPage === 1 ? 'active' : 'button__pagination'"
            class="page-link"
            >1</a
          >
        </li>

        <!-- Left ellipsis -->
        <li v-if="showLeftEllipsis" class="page-item disabled">
          <a class="page-link button__pagination">...</a>
        </li>

        <!-- Middle pages -->
        <li
          class="page-item cursor-pointer"
          v-for="page in visiblePages"
          :key="page"
          @click="setPage(page)"
        >
          <a
            :class="currentPage === page ? 'active' : 'button__pagination'"
            class="page-link"
            >{{ page }}</a
          >
        </li>

        <!-- Right ellipsis -->
        <li v-if="showRightEllipsis" class="page-item disabled">
          <a class="page-link button__pagination">...</a>
        </li>

        <!-- Last page -->
        <li
          v-if="showLastPage"
          class="page-item cursor-pointer"
          @click="setPage(totalPages)"
        >
          <a
            :class="
              currentPage === totalPages ? 'active' : 'button__pagination'
            "
            class="page-link"
            >{{ totalPages }}</a
          >
        </li>

        <!-- Next button - only show if not on last page -->
        <li
          v-if="currentPage < totalPages"
          class="page-item cursor-pointer"
          @click="setPage(totalPages)"
        >
          <a style="color: var(--color-primary)" class="page-link" href="#"
            >»</a
          >
        </li>
      </ul>
    </nav>
  </div>
</template>

<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    items: any[];
    perPage?: number;
    modelValue: number;
    maxVisiblePages?: number;
  }>(),
  {
    perPage: 10,
    maxVisiblePages: 3,
  }
);

const emit = defineEmits(["update:modelValue"]);

const currentPage = ref(props.modelValue);

const perPage = computed(() => props.perPage ?? 10);
const maxVisiblePages = computed(() => props.maxVisiblePages ?? 3);

const totalPages = computed(() =>
  Math.ceil(props.items.length / perPage.value)
);

const paginatedItems = computed(() => {
  const start = (currentPage.value - 1) * perPage.value;
  const end = start + perPage.value;
  return props.items.slice(start, end);
});

// Tính toán các trang hiển thị
const visiblePages = computed(() => {
  const total = totalPages.value;
  const current = currentPage.value;
  const maxVisible = maxVisiblePages.value;

  // Nếu tổng số trang <= maxVisible + 2, hiển thị tất cả
  if (total <= maxVisible + 2) {
    return Array.from({ length: total }, (_, i) => i + 1);
  }

  const halfVisible = Math.floor(maxVisible / 2);
  let start = Math.max(2, current - halfVisible);
  let end = Math.min(total - 1, current + halfVisible);

  // Điều chỉnh nếu đang ở đầu hoặc cuối
  if (current <= halfVisible + 1) {
    end = maxVisible + 1;
  } else if (current >= total - halfVisible) {
    start = total - maxVisible;
  }

  const pages = [];
  for (let i = start; i <= end; i++) {
    pages.push(i);
  }

  return pages;
});

// Kiểm tra hiển thị first page
const showFirstPage = computed(() => {
  return totalPages.value > 1 && !visiblePages.value.includes(1);
});

// Kiểm tra hiển thị last page
const showLastPage = computed(() => {
  return totalPages.value > 1 && !visiblePages.value.includes(totalPages.value);
});

// Kiểm tra hiển thị left ellipsis
const showLeftEllipsis = computed(() => {
  return visiblePages.value.length > 0 && visiblePages.value[0] > 2;
});

// Kiểm tra hiển thị right ellipsis
const showRightEllipsis = computed(() => {
  return (
    visiblePages.value.length > 0 &&
    visiblePages.value[visiblePages.value.length - 1] < totalPages.value - 1
  );
});

function setPage(page: number) {
  if (page >= 1 && page <= totalPages.value) {
    currentPage.value = page;
    emit("update:modelValue", page);
  }
}

// Sync external modelValue
watch(
  () => props.modelValue,
  (val) => {
    currentPage.value = val;
  }
);
</script>

<style lang="scss" scoped>
.button__pagination {
  color: var(--color-primary);
}
.active {
  background-color: var(--color-primary);
  color: white;
}
.cursor-pointer {
  cursor: pointer;
}
.disabled {
  pointer-events: none;
  opacity: 0.6;
}
</style>
