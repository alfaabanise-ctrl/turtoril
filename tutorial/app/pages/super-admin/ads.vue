<script setup lang="ts">
import { ref, computed, watch, onMounted } from "vue";

definePageMeta({ layout: "nav" });

/* TYPES */

interface AdItem {
  _id: string;
  title: string;
  description: string;
  tag: string;
  image: string;
  link: string;
  isActive: boolean;
  order: number;
  startsAt: string | null;
  endsAt: string | null;
  views: number;
  clicks: number;
  createdAt: string;
}

interface Interaction {
  deviceId: string;
  userId: string | null;
  name: string | null;
  email: string | null;
  phone: string | null;
  platform: string | null;
  deviceModel: string | null;
  appVersion: string | null;
  viewedAt: string | null;
  clickedAt: string | null;
  clickCount: number;
  clicked: boolean;
}

const API = "/api/device";

/* LIST STATE */

const ads = ref<AdItem[]>([]);
const loading = ref(false);
const listError = ref("");
const notice = ref("");
let noticeTimer: ReturnType<typeof setTimeout> | undefined;

function showNotice(msg: string) {
  notice.value = msg;
  if (noticeTimer) clearTimeout(noticeTimer);
  noticeTimer = setTimeout(() => (notice.value = ""), 3000);
}

const columns = [
  { key: "title", label: "Ad" },
  { key: "isActive", label: "Status" },
  { key: "order", label: "Order" },
  { key: "clicks", label: "Engagement" },
  { key: "schedule", label: "Schedule" },
  { key: "actions", label: "Actions" },
];

async function loadAds() {
  loading.value = true;
  listError.value = "";

  const res = await useApiFetch<any>(`${API}/admin/ads`, { method: "GET" });

  if (res.success && Array.isArray(res.data?.data)) {
    ads.value = res.data.data;
  } else {
    listError.value = res.message || "Could not load ads";
  }

  loading.value = false;
}

/* FORM STATE (create + edit) */

const showForm = ref(false);
const editing = ref<AdItem | null>(null);
const saving = ref(false);
const formError = ref("");
const previewFailed = ref(false);

const emptyForm = () => ({
  title: "",
  description: "",
  tag: "SPONSORED",
  image: "",
  link: "",
  order: 0,
  isActive: true,
  startsAt: "",
  endsAt: "",
});

const form = ref(emptyForm());

const toDateInput = (d: string | null) => (d ? d.slice(0, 10) : "");

const isValidUrl = (v: string) => {
  try {
    return ["http:", "https:"].includes(new URL(v).protocol);
  } catch {
    return false;
  }
};

function openCreate() {
  editing.value = null;
  form.value = emptyForm();
  previewFailed.value = false;
  formError.value = "";
  showForm.value = true;
}

function openEdit(ad: AdItem) {
  editing.value = ad;
  form.value = {
    title: ad.title,
    description: ad.description || "",
    tag: ad.tag || "SPONSORED",
    image: ad.image,
    link: ad.link || "",
    order: ad.order,
    isActive: ad.isActive,
    startsAt: toDateInput(ad.startsAt),
    endsAt: toDateInput(ad.endsAt),
  };
  previewFailed.value = false;
  formError.value = "";
  showForm.value = true;
}

function closeForm() {
  if (saving.value) return;
  showForm.value = false;
}

// clear the "failed to load" flag whenever the URL changes
watch(
  () => form.value.image,
  () => (previewFailed.value = false)
);

async function saveAd() {
  if (saving.value) return;

  if (!form.value.title.trim()) {
    formError.value = "Title is required";
    return;
  }
  if (!isValidUrl(form.value.image.trim())) {
    formError.value = "Enter a valid image URL starting with https://";
    return;
  }
  if (form.value.link.trim() && !isValidUrl(form.value.link.trim())) {
    formError.value = "Link must start with http:// or https://";
    return;
  }
  if (previewFailed.value) {
    formError.value = "That image URL could not be loaded. Check the link.";
    return;
  }

  saving.value = true;
  formError.value = "";

  const res = await useApiFetch<any>(
    editing.value ? `${API}/admin/ads/${editing.value._id}` : `${API}/admin/ads`,
    {
      method: editing.value ? "PATCH" : "POST",
      body: {
        title: form.value.title.trim(),
        description: form.value.description.trim(),
        tag: form.value.tag.trim(),
        image: form.value.image.trim(),
        link: form.value.link.trim(),
        order: Number(form.value.order) || 0,
        isActive: form.value.isActive,
        startsAt: form.value.startsAt || null,
        endsAt: form.value.endsAt || null,
      },
    }
  );

  saving.value = false;

  if (!res.success) {
    formError.value = res.error?.data?.message || res.message || "Could not save ad";
    return;
  }

  showForm.value = false;
  showNotice(editing.value ? "Ad updated." : "Ad created.");
  await loadAds();
}

/* QUICK TOGGLE */

async function toggleActive(ad: AdItem) {
  const res = await useApiFetch<any>(`${API}/admin/ads/${ad._id}`, {
    method: "PATCH",
    body: { isActive: !ad.isActive },
  });

  if (res.success) ad.isActive = !ad.isActive;
  else showNotice(res.message || "Could not update status");
}

/* DELETE */

const pendingDelete = ref<AdItem | null>(null);
const deletingId = ref("");
const deleteError = ref("");

function askDelete(ad: AdItem) {
  deleteError.value = "";
  pendingDelete.value = ad;
}

function cancelDelete() {
  if (deletingId.value) return;
  pendingDelete.value = null;
  deleteError.value = "";
}

async function confirmDelete() {
  const ad = pendingDelete.value;
  if (!ad || deletingId.value) return;

  deletingId.value = ad._id;
  deleteError.value = "";

  const res = await useApiFetch<any>(`${API}/admin/ads/${ad._id}`, {
    method: "DELETE",
  });

  deletingId.value = "";

  if (!res.success) {
    deleteError.value = res.message || "Could not delete ad";
    return;
  }

  ads.value = ads.value.filter((a) => a._id !== ad._id);

  if (activityAd.value?._id === ad._id) showActivity.value = false;

  pendingDelete.value = null;
  showNotice(`"${ad.title}" was deleted.`);
}

/* ACTIVITY (who viewed / clicked) */

const showActivity = ref(false);
const activityAd = ref<AdItem | null>(null);
const activityLoading = ref(false);
const activityError = ref("");
const interactions = ref<Interaction[]>([]);
const activityViews = ref(0);
const activityClicks = ref(0);
const activityFilter = ref<"all" | "clicked">("all");

const visibleInteractions = computed(() =>
  activityFilter.value === "clicked"
    ? interactions.value.filter((i) => i.clicked)
    : interactions.value
);

async function openActivity(ad: AdItem) {
  activityAd.value = ad;
  activityFilter.value = "all";
  interactions.value = [];
  activityViews.value = 0;
  activityClicks.value = 0;
  activityError.value = "";
  activityLoading.value = true;
  showActivity.value = true;

  const res = await useApiFetch<any>(`${API}/admin/ads/${ad._id}/interactions`, {
    method: "GET",
  });

  if (res.success && res.data?.success) {
    interactions.value = res.data.interactions || [];
    activityViews.value = res.data.views || 0;
    activityClicks.value = res.data.clicks || 0;
  } else {
    activityError.value = res.message || "Could not load activity";
  }

  activityLoading.value = false;
}

/* STATS */

const stats = computed(() => [
  { label: "Total Ads", value: ads.value.length, icon: "i-heroicons-photo" },
  {
    label: "Active",
    value: ads.value.filter((a) => a.isActive).length,
    icon: "i-heroicons-check-circle",
  },
  {
    label: "Total Views",
    value: ads.value.reduce((t, a) => t + (a.views || 0), 0),
    icon: "i-heroicons-eye",
  },
  {
    label: "Total Clicks",
    value: ads.value.reduce((t, a) => t + (a.clicks || 0), 0),
    icon: "i-heroicons-cursor-arrow-rays",
  },
]);

/* FORMATTING */

const fmt = (d: string | null) =>
  d ? new Date(d).toLocaleDateString("en-NG", { dateStyle: "medium" }) : "—";

const fmtDateTime = (d: string | null) =>
  d
    ? new Date(d).toLocaleString("en-NG", { dateStyle: "medium", timeStyle: "short" })
    : "—";

onMounted(loadAds);
</script>

<template>
  <div class="mx-auto max-w-7xl p-4 sm:p-6 lg:p-8">
    <!-- HEADER -->
    <div class="mb-6 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
      <div>
        <span
          class="mb-2 inline-flex items-center gap-1.5 rounded-full bg-indigo-50 px-2.5 py-1 text-xs font-medium text-indigo-600 dark:bg-indigo-500/10 dark:text-indigo-400"
        >
          <Icon name="i-heroicons-photo" class="h-3.5 w-3.5" />
          Advertising
        </span>

        <h1 class="text-2xl font-semibold text-gray-900 dark:text-white sm:text-3xl">
          Image Ads
        </h1>

        <p class="mt-1 text-sm text-gray-400">
          Ads shown in the app's home carousel.
        </p>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button
          type="button"
          @click="loadAds"
          :disabled="loading"
          class="inline-flex items-center justify-center gap-2 rounded-xl border border-gray-200 px-4 py-2.5 text-sm text-gray-600 transition hover:bg-gray-50 disabled:opacity-50 dark:border-gray-700 dark:text-gray-300 dark:hover:bg-gray-800"
        >
          <Icon
            name="i-heroicons-arrow-path"
            class="h-4 w-4"
            :class="{ 'animate-spin': loading }"
          />
          Refresh
        </button>

        <button
          type="button"
          @click="openCreate"
          class="inline-flex items-center justify-center gap-2 rounded-xl bg-indigo-600 px-4 py-2.5 text-sm font-medium text-white transition hover:bg-indigo-700"
        >
          <Icon name="i-heroicons-plus" class="h-4 w-4" />
          New Ad
        </button>
      </div>
    </div>

    <!-- SUCCESS BANNER -->
    <div
      v-if="notice"
      class="mb-4 flex items-center gap-2 rounded-xl border border-emerald-200 bg-emerald-50 px-4 py-3 text-sm text-emerald-700 dark:border-emerald-900 dark:bg-emerald-500/10 dark:text-emerald-400"
    >
      <Icon name="i-heroicons-check-circle" class="h-4 w-4 shrink-0" />
      <span class="break-words">{{ notice }}</span>
    </div>

    <!-- STATS -->
    <div class="mb-6 grid grid-cols-2 gap-3 sm:gap-4 lg:grid-cols-4">
      <div
        v-for="s in stats"
        :key="s.label"
        class="rounded-2xl border border-gray-200 bg-white p-4 dark:border-gray-800 dark:bg-gray-900"
      >
        <div class="flex items-start justify-between gap-3">
          <div>
            <p class="text-xs font-medium text-gray-400">{{ s.label }}</p>
            <p class="mt-1 text-2xl font-semibold text-gray-900 dark:text-white">
              {{ loading ? "..." : s.value }}
            </p>
          </div>

          <div
            class="flex h-9 w-9 items-center justify-center rounded-xl bg-indigo-50 dark:bg-indigo-500/10"
          >
            <Icon :name="s.icon" class="h-5 w-5 text-indigo-500" />
          </div>
        </div>
      </div>
    </div>

    <!-- LIST ERROR -->
    <div
      v-if="listError"
      class="mb-4 flex items-center justify-between gap-3 rounded-xl border border-rose-200 bg-rose-50 px-4 py-3 text-sm text-rose-700 dark:border-rose-900 dark:bg-rose-500/10 dark:text-rose-400"
    >
      <span>{{ listError }}</span>
      <button type="button" class="shrink-0 font-medium hover:underline" @click="loadAds">
        Retry
      </button>
    </div>

    <!-- TABLE -->
    <UiDataList
      :items="ads"
      :columns="columns"
      row-key="_id"
      :empty-text="loading ? 'Loading ads...' : 'No ads yet'"
    >
      <!-- AD -->
      <template #cell-title="{ item }">
        <div
          class="flex min-w-[260px] cursor-pointer items-center gap-3 transition hover:opacity-80"
          role="button"
          tabindex="0"
          title="View who interacted with this ad"
          @click="openActivity(item)"
          @keydown.enter="openActivity(item)"
        >
          <img
            :src="item.image"
            :alt="item.title"
            class="h-14 w-24 shrink-0 rounded-lg bg-gray-100 object-cover dark:bg-gray-800"
          />

          <div class="min-w-0">
            <p class="break-words font-semibold text-gray-900 dark:text-white">
              {{ item.title }}
            </p>
            <p class="mt-0.5 line-clamp-1 text-xs text-gray-400">
              {{ item.description }}
            </p>
            <p v-if="item.link" class="mt-0.5 max-w-[220px] truncate text-[11px] text-indigo-500">
              {{ item.link }}
            </p>
          </div>
        </div>
      </template>

      <!-- STATUS -->
      <template #cell-isActive="{ item }">
        <button
          type="button"
          @click="toggleActive(item)"
          class="inline-flex items-center gap-1.5 whitespace-nowrap rounded-full px-2.5 py-1 text-xs font-medium"
          :class="
            item.isActive
              ? 'bg-emerald-50 text-emerald-700 dark:bg-emerald-500/10 dark:text-emerald-400'
              : 'bg-gray-100 text-gray-500 dark:bg-gray-800 dark:text-gray-400'
          "
          title="Click to toggle"
        >
          <span
            class="h-1.5 w-1.5 rounded-full"
            :class="item.isActive ? 'bg-emerald-500' : 'bg-gray-400'"
          ></span>
          {{ item.isActive ? "Active" : "Hidden" }}
        </button>
      </template>

      <!-- ORDER -->
      <template #cell-order="{ item }">
        <span class="text-sm text-gray-700 dark:text-gray-200">{{ item.order }}</span>
      </template>

      <!-- ENGAGEMENT -->
      <template #cell-clicks="{ item }">
        <button
          type="button"
          class="min-w-[100px] text-left"
          title="View who interacted"
          @click="openActivity(item)"
        >
          <span
            class="inline-flex items-center gap-1.5 text-sm font-semibold text-indigo-600 hover:underline dark:text-indigo-400"
          >
            <Icon name="i-heroicons-cursor-arrow-rays" class="h-4 w-4" />
            {{ item.clicks || 0 }} {{ item.clicks === 1 ? "Click" : "Clicks" }}
          </span>

          <span class="mt-0.5 block text-xs text-gray-400">
            {{ item.views || 0 }} {{ item.views === 1 ? "view" : "views" }}
          </span>
        </button>
      </template>

      <!-- SCHEDULE -->
      <template #cell-schedule="{ item }">
        <div class="min-w-[130px] text-xs text-gray-500 dark:text-gray-400">
          <p>From: {{ fmt(item.startsAt) }}</p>
          <p>To: {{ fmt(item.endsAt) }}</p>
        </div>
      </template>

      <!-- ACTIONS -->
      <template #cell-actions="{ item }">
        <div class="flex items-center gap-1">
          <button
            type="button"
            title="View activity"
            @click="openActivity(item)"
            class="rounded-lg p-1.5 text-gray-400 transition hover:bg-indigo-50 hover:text-indigo-600 dark:hover:bg-indigo-500/10"
          >
            <Icon name="i-heroicons-eye" class="h-4 w-4" />
          </button>

          <button
            type="button"
            title="Edit"
            @click="openEdit(item)"
            class="rounded-lg p-1.5 text-gray-400 transition hover:bg-indigo-50 hover:text-indigo-600 dark:hover:bg-indigo-500/10"
          >
            <Icon name="i-heroicons-pencil-square" class="h-4 w-4" />
          </button>

          <button
            type="button"
            title="Delete"
            @click="askDelete(item)"
            :disabled="deletingId === item._id"
            class="rounded-lg p-1.5 text-gray-400 transition hover:bg-rose-50 hover:text-rose-600 disabled:opacity-50 dark:hover:bg-rose-500/10"
          >
            <Icon
              v-if="deletingId === item._id"
              name="i-heroicons-arrow-path"
              class="h-4 w-4 animate-spin"
            />
            <Icon v-else name="i-heroicons-trash" class="h-4 w-4" />
          </button>
        </div>
      </template>
    </UiDataList>

    <!-- CREATE / EDIT MODAL -->
    <Teleport to="body">
      <div
        v-if="showForm"
        class="fixed inset-0 flex items-center justify-center overflow-y-auto bg-black/50 px-4 py-6 backdrop-blur-sm"
        style="z-index: 9999"
        @click.self="closeForm"
      >
        <div class="w-full max-w-lg rounded-2xl bg-white p-6 shadow-2xl dark:bg-gray-900">
          <h3 class="text-lg font-semibold text-gray-900 dark:text-white">
            {{ editing ? "Edit Ad" : "New Ad" }}
          </h3>

          <div class="mt-4 space-y-4">
            <!-- IMAGE URL -->
            <div>
              <label class="mb-1 block text-xs font-medium text-gray-500">
                Image URL * (direct https link ending in .jpg, .png or .webp · wide, e.g. 1200×400)
              </label>

              <input
                v-model="form.image"
                type="url"
                placeholder="https://example.com/ad-banner.webp"
                class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-indigo-500/60 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
              />

              <div
                class="mt-2 flex h-36 items-center justify-center overflow-hidden rounded-xl border border-dashed border-gray-300 bg-gray-50 text-xs text-gray-400 dark:border-gray-700 dark:bg-gray-800"
              >
                <img
                  v-if="form.image && !previewFailed"
                  :src="form.image"
                  alt="Preview"
                  class="h-full w-full object-cover"
                  @error="previewFailed = true"
                />
                <span v-else-if="previewFailed" class="px-3 text-center text-rose-500">
                  Could not load this image. Check that it is a direct image link.
                </span>
                <span v-else>Preview appears here</span>
              </div>
            </div>

            <div>
              <label class="mb-1 block text-xs font-medium text-gray-500">Title *</label>
              <input
                v-model="form.title"
                maxlength="120"
                class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-indigo-500/60 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
              />
            </div>

            <div>
              <label class="mb-1 block text-xs font-medium text-gray-500">Description</label>
              <textarea
                v-model="form.description"
                rows="2"
                maxlength="300"
                class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-indigo-500/60 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
              ></textarea>
            </div>

            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="mb-1 block text-xs font-medium text-gray-500">Tag</label>
                <input
                  v-model="form.tag"
                  maxlength="40"
                  class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
                />
              </div>

              <div>
                <label class="mb-1 block text-xs font-medium text-gray-500">Order (0 = first)</label>
                <input
                  v-model.number="form.order"
                  type="number"
                  class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
                />
              </div>
            </div>

            <div>
              <label class="mb-1 block text-xs font-medium text-gray-500">Link (optional)</label>
              <input
                v-model="form.link"
                type="url"
                placeholder="https://..."
                class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
              />
            </div>

            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="mb-1 block text-xs font-medium text-gray-500">Start date</label>
                <input
                  v-model="form.startsAt"
                  type="date"
                  class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
                />
              </div>

              <div>
                <label class="mb-1 block text-xs font-medium text-gray-500">End date</label>
                <input
                  v-model="form.endsAt"
                  type="date"
                  class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
                />
              </div>
            </div>

            <label class="flex items-center gap-2 text-sm text-gray-600 dark:text-gray-300">
              <input v-model="form.isActive" type="checkbox" class="h-4 w-4 rounded" />
              Show this ad in the app
            </label>

            <p
              v-if="formError"
              class="rounded-lg bg-rose-50 px-3 py-2 text-xs text-rose-700 dark:bg-rose-500/10 dark:text-rose-400"
            >
              {{ formError }}
            </p>
          </div>

          <div class="mt-6 flex gap-2">
            <button
              type="button"
              @click="closeForm"
              :disabled="saving"
              class="flex-1 rounded-xl border border-gray-200 px-4 py-2.5 text-sm font-medium text-gray-600 transition hover:bg-gray-50 disabled:opacity-50 dark:border-gray-700 dark:text-gray-300 dark:hover:bg-gray-800"
            >
              Cancel
            </button>

            <button
              type="button"
              @click="saveAd"
              :disabled="saving"
              class="inline-flex flex-1 items-center justify-center gap-2 rounded-xl bg-indigo-600 px-4 py-2.5 text-sm font-medium text-white transition hover:bg-indigo-700 disabled:opacity-60"
            >
              <Icon v-if="saving" name="i-heroicons-arrow-path" class="h-4 w-4 animate-spin" />
              {{ saving ? "Saving..." : "Save" }}
            </button>
          </div>
        </div>
      </div>
    </Teleport>

    <!-- AD ACTIVITY MODAL -->
    <Teleport to="body">
      <div
        v-if="showActivity"
        class="fixed inset-0 flex items-center justify-center bg-black/50 px-4 py-6 backdrop-blur-sm"
        style="z-index: 9999"
        @click.self="showActivity = false"
      >
        <div
          class="flex max-h-[90vh] w-full max-w-4xl flex-col rounded-2xl bg-white shadow-2xl dark:bg-gray-900"
        >
          <!-- header -->
          <div
            class="flex items-start justify-between gap-3 border-b border-gray-100 p-5 dark:border-gray-800"
          >
            <div class="flex min-w-0 items-center gap-3">
              <img
                v-if="activityAd"
                :src="activityAd.image"
                class="h-12 w-20 shrink-0 rounded-lg object-cover"
                alt=""
              />
              <div class="min-w-0">
                <h3 class="truncate text-lg font-semibold text-gray-900 dark:text-white">
                  {{ activityAd?.title }}
                </h3>
                <p class="text-xs text-gray-400">Who viewed and clicked this ad</p>
              </div>
            </div>

            <button
              type="button"
              class="rounded-lg p-1.5 text-gray-400 hover:bg-gray-100 dark:hover:bg-gray-800"
              @click="showActivity = false"
            >
              <Icon name="i-heroicons-x-mark" class="h-5 w-5" />
            </button>
          </div>

          <!-- summary + filter -->
          <div class="flex flex-wrap items-center gap-3 px-5 pt-4">
            <span
              class="rounded-full bg-gray-100 px-3 py-1 text-xs font-medium text-gray-600 dark:bg-gray-800 dark:text-gray-300"
            >
              {{ activityViews }} {{ activityViews === 1 ? "view" : "views" }}
            </span>

            <span
              class="rounded-full bg-indigo-50 px-3 py-1 text-xs font-medium text-indigo-600 dark:bg-indigo-500/10 dark:text-indigo-400"
            >
              {{ activityClicks }} clicked
            </span>

            <select
              v-model="activityFilter"
              class="ml-auto rounded-xl border border-gray-200 bg-white px-3 py-1.5 text-xs text-gray-700 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
            >
              <option value="all">Everyone who viewed</option>
              <option value="clicked">Only who clicked</option>
            </select>
          </div>

          <!-- body -->
          <div class="overflow-auto p-5">
            <p v-if="activityLoading" class="py-10 text-center text-sm text-gray-400">
              Loading activity...
            </p>

            <p
              v-else-if="activityError"
              class="rounded-lg bg-rose-50 px-3 py-2 text-sm text-rose-700 dark:bg-rose-500/10 dark:text-rose-400"
            >
              {{ activityError }}
            </p>

            <p
              v-else-if="!visibleInteractions.length"
              class="py-10 text-center text-sm text-gray-400"
            >
              No activity yet
            </p>

            <table v-else class="w-full min-w-[640px] text-left text-sm">
              <thead class="text-xs uppercase text-gray-400">
                <tr>
                  <th class="pb-2 pr-3 font-medium">User</th>
                  <th class="pb-2 pr-3 font-medium">Device</th>
                  <th class="pb-2 pr-3 font-medium">Viewed</th>
                  <th class="pb-2 font-medium">Clicked</th>
                </tr>
              </thead>

              <tbody class="divide-y divide-gray-100 dark:divide-gray-800">
                <tr v-for="row in visibleInteractions" :key="row.deviceId">
                  <td class="py-3 pr-3">
                    <p class="font-medium text-gray-900 dark:text-white">
                      {{ row.name || "Unknown user" }}
                    </p>
                    <p class="text-xs text-gray-400">{{ row.email || row.phone || "—" }}</p>
                  </td>

                  <td class="py-3 pr-3">
                    <p class="text-gray-700 dark:text-gray-200">
                      {{ row.deviceModel || "Unknown device" }}
                    </p>
                    <p class="text-xs text-gray-400">
                      {{ row.platform || "—" }}<span v-if="row.appVersion"> · v{{ row.appVersion }}</span>
                    </p>
                  </td>

                  <td class="py-3 pr-3 text-xs text-gray-500 dark:text-gray-400">
                    {{ fmtDateTime(row.viewedAt) }}
                  </td>

                  <td class="py-3">
                    <span
                      v-if="row.clicked"
                      class="inline-flex items-center gap-1 rounded-full bg-emerald-50 px-2 py-0.5 text-xs font-medium text-emerald-700 dark:bg-emerald-500/10 dark:text-emerald-400"
                    >
                      {{ fmtDateTime(row.clickedAt) }}
                      <span v-if="row.clickCount > 1">· {{ row.clickCount }}×</span>
                    </span>
                    <span v-else class="text-xs text-gray-400">Not clicked</span>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </Teleport>

    <!-- DELETE CONFIRMATION -->
    <Teleport to="body">
      <div
        v-if="pendingDelete"
        class="fixed inset-0 flex items-center justify-center bg-black/50 px-4 backdrop-blur-sm"
        style="z-index: 9999"
        @click.self="cancelDelete"
      >
        <div class="w-full max-w-sm rounded-2xl bg-white p-6 shadow-2xl dark:bg-gray-900">
          <div
            class="mx-auto mb-4 flex h-12 w-12 items-center justify-center rounded-full bg-rose-50 dark:bg-rose-500/10"
          >
            <Icon name="i-heroicons-trash" class="h-6 w-6 text-rose-600" />
          </div>

          <h3 class="text-center text-lg font-semibold text-gray-900 dark:text-white">
            Delete ad?
          </h3>

          <p class="mt-2 break-words text-center text-sm text-gray-500 dark:text-gray-400">
            "{{ pendingDelete.title }}" and its view/click history will be removed. This cannot
            be undone.
          </p>

          <p
            v-if="deleteError"
            class="mt-3 rounded-lg bg-rose-50 px-3 py-2 text-center text-xs text-rose-700 dark:bg-rose-500/10 dark:text-rose-400"
          >
            {{ deleteError }}
          </p>

          <div class="mt-6 flex gap-2">
            <button
              type="button"
              @click="cancelDelete"
              :disabled="!!deletingId"
              class="flex-1 rounded-xl border border-gray-200 px-4 py-2.5 text-sm font-medium text-gray-600 transition hover:bg-gray-50 disabled:opacity-50 dark:border-gray-700 dark:text-gray-300 dark:hover:bg-gray-800"
            >
              Cancel
            </button>

            <button
              type="button"
              @click="confirmDelete"
              :disabled="!!deletingId"
              class="inline-flex flex-1 items-center justify-center gap-2 rounded-xl bg-rose-600 px-4 py-2.5 text-sm font-medium text-white transition hover:bg-rose-700 disabled:opacity-60"
            >
              <Icon
                v-if="deletingId"
                name="i-heroicons-arrow-path"
                class="h-4 w-4 animate-spin"
              />
              {{ deletingId ? "Deleting..." : deleteError ? "Try again" : "Delete" }}
            </button>
          </div>
        </div>
      </div>
    </Teleport>
  </div>
</template>