<script setup lang="ts">
import { ref, computed, watch, onMounted } from "vue";

definePageMeta({ layout: "nav" });

const API = "/api/device";

interface DeviceRow {
  deviceId: string;
  userId: string | null;
  name: string | null;
  email: string | null;
  phone: string | null;
  platform: string | null;
  deviceModel: string | null;
  appVersion: string | null;
  lastOpenedAt: string | null;
  lastSeenAt: string | null;
  openCount: number;
  pushEnabled: boolean;
}

const devices = ref<DeviceRow[]>([]);
const loading = ref(false);
const error = ref("");

const stats = ref({ totalDevices: 0, active24h: 0, active7d: 0, withPush: 0 });
const pagination = ref({ page: 1, limit: 20, total: 0, totalPages: 1 });

const search = ref("");
const platform = ref("");
const inactiveDays = ref(0);
const page = ref(1);

const columns = [
  { key: "device", label: "Device" },
  { key: "user", label: "Last user" },
  { key: "platform", label: "Platform" },
  { key: "lastOpenedAt", label: "Last opened" },
  { key: "openCount", label: "Opens" },
  { key: "push", label: "Push" },
];

async function loadDevices() {
  loading.value = true;
  error.value = "";

  const res = await useApiFetch<any>(`${API}/admin/devices`, {
    method: "GET",
    query: {
      page: page.value,
      limit: pagination.value.limit,
      search: search.value.trim() || undefined,
      platform: platform.value || undefined,
      inactiveDays: inactiveDays.value || undefined,
    },
  });

  loading.value = false;

  const body = res.data;

  if (!res.success || !body?.success) {
    error.value = res.friendly?.message || body?.message || "Could not load devices.";
    return;
  }

  devices.value = body.data ?? [];
  pagination.value = body.pagination ?? pagination.value;
  stats.value = body.stats ?? stats.value;
}

// Search waits for the admin to stop typing; filters reload at once
let searchTimer: ReturnType<typeof setTimeout> | undefined;

watch(search, () => {
  if (searchTimer) clearTimeout(searchTimer);
  searchTimer = setTimeout(() => {
    page.value = 1;
    loadDevices();
  }, 400);
});

watch([platform, inactiveDays], () => {
  page.value = 1;
  loadDevices();
});

function goTo(next: number) {
  if (next < 1 || next > pagination.value.totalPages) return;
  page.value = next;
  loadDevices();
}

/* FORMATTING */

function timeAgo(iso?: string | null) {
  if (!iso) return "Never recorded";

  const diff = Date.now() - new Date(iso).getTime();
  if (Number.isNaN(diff)) return "—";

  const minutes = Math.floor(diff / 60000);
  if (minutes < 1) return "Just now";
  if (minutes < 60) return `${minutes} min ago`;

  const hours = Math.floor(minutes / 60);
  if (hours < 24) return `${hours} hr ago`;

  const days = Math.floor(hours / 24);
  if (days < 30) return `${days} day${days === 1 ? "" : "s"} ago`;

  return new Date(iso).toLocaleDateString("en-NG", { dateStyle: "medium" });
}

function fullDate(iso?: string | null) {
  if (!iso) return "";
  return new Date(iso).toLocaleString("en-NG", { dateStyle: "medium", timeStyle: "short" });
}

// Green: opened in the last day. Amber: last 7 days. Grey: older or never.
function activity(iso?: string | null) {
  if (!iso) return "bg-gray-100 text-gray-500 dark:bg-gray-800 dark:text-gray-400";

  const age = Date.now() - new Date(iso).getTime();

  if (age < 86400000)
    return "bg-emerald-50 text-emerald-700 dark:bg-emerald-500/10 dark:text-emerald-400";
  if (age < 7 * 86400000)
    return "bg-amber-50 text-amber-700 dark:bg-amber-500/10 dark:text-amber-400";

  return "bg-gray-100 text-gray-500 dark:bg-gray-800 dark:text-gray-400";
}

const statCards = computed(() => [
  { label: "Total devices", value: stats.value.totalDevices, icon: "i-heroicons-device-phone-mobile" },
  { label: "Opened in 24 hours", value: stats.value.active24h, icon: "i-heroicons-clock" },
  { label: "Opened in 7 days", value: stats.value.active7d, icon: "i-heroicons-calendar-days" },
  { label: "Push enabled", value: stats.value.withPush, icon: "i-heroicons-bell" },
]);

onMounted(loadDevices);
</script>

<template>
  <div class="mx-auto max-w-7xl p-4 sm:p-6 lg:p-8">
    <!-- HEADER -->
    <div class="mb-6 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
      <div>
        <h1 class="text-2xl font-semibold text-gray-900 dark:text-white sm:text-3xl">
          Devices
        </h1>
        <p class="mt-1 text-sm text-gray-400">
          Every phone that has used the app, who last logged in on it, and when it was last opened.
        </p>
      </div>

      <button
        type="button"
        @click="loadDevices"
        :disabled="loading"
        class="inline-flex items-center justify-center gap-2 rounded-xl border border-gray-200 px-4 py-2.5 text-sm text-gray-600 transition hover:bg-gray-50 disabled:opacity-50 dark:border-gray-700 dark:text-gray-300 dark:hover:bg-gray-800"
      >
        <Icon name="i-heroicons-arrow-path" class="h-4 w-4" :class="{ 'animate-spin': loading }" />
        Refresh
      </button>
    </div>

    <!-- STATS -->
    <div class="mb-6 grid grid-cols-2 gap-3 sm:gap-4 lg:grid-cols-4">
      <div
        v-for="stat in statCards"
        :key="stat.label"
        class="rounded-2xl border border-gray-200 bg-white p-4 dark:border-gray-800 dark:bg-gray-900"
      >
        <div class="flex items-start justify-between gap-3">
          <div>
            <p class="text-xs font-medium text-gray-400">{{ stat.label }}</p>
            <p class="mt-1 text-2xl font-semibold text-gray-900 dark:text-white">
              {{ loading ? "..." : stat.value }}
            </p>
          </div>
          <div class="flex h-9 w-9 items-center justify-center rounded-xl bg-indigo-50 dark:bg-indigo-500/10">
            <Icon :name="stat.icon" class="h-5 w-5 text-indigo-500" />
          </div>
        </div>
      </div>
    </div>

    <!-- ERROR -->
    <div
      v-if="error"
      class="mb-4 flex items-center justify-between gap-3 rounded-xl border border-rose-200 bg-rose-50 px-4 py-3 text-sm text-rose-700 dark:border-rose-900 dark:bg-rose-500/10 dark:text-rose-400"
    >
      <span>{{ error }}</span>
      <button type="button" class="shrink-0 font-medium hover:underline" @click="loadDevices">
        Retry
      </button>
    </div>

    <!-- TABLE -->
    <UiDataList
      :items="devices"
      :columns="columns"
      row-key="deviceId"
      :empty-text="loading ? 'Loading devices...' : 'No devices found'"
    >
      <template #filters>
        <div class="flex w-full flex-col gap-2 sm:flex-row">
          <div class="relative min-w-[200px] flex-1">
            <Icon
              name="i-heroicons-magnifying-glass"
              class="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-gray-400"
            />
            <input
              v-model="search"
              type="text"
              placeholder="Search name, email, phone, device id or model..."
              class="w-full rounded-xl border border-gray-200 bg-white py-2.5 pl-9 pr-3 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-indigo-500/60 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
            />
          </div>

          <select
            v-model="platform"
            class="rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
          >
            <option value="">All platforms</option>
            <option value="android">Android</option>
            <option value="ios">iOS</option>
            <option value="web">Web</option>
          </select>

          <select
            v-model.number="inactiveDays"
            class="rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
          >
            <option :value="0">Any activity</option>
            <option :value="7">Not opened in 7 days</option>
            <option :value="30">Not opened in 30 days</option>
            <option :value="90">Not opened in 90 days</option>
          </select>
        </div>
      </template>

      <!-- DEVICE -->
      <template #cell-device="{ item }">
        <div class="flex min-w-[220px] items-start gap-3">
          <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-indigo-50 dark:bg-indigo-500/10">
            <Icon name="i-heroicons-device-phone-mobile" class="h-5 w-5 text-indigo-500" />
          </div>
          <div class="min-w-0">
            <p class="break-words font-semibold text-gray-900 dark:text-white">
              {{ item.deviceModel || "Unknown model" }}
            </p>
            <p class="mt-0.5 break-all font-mono text-[11px] text-gray-400">
              {{ item.deviceId }}
            </p>
          </div>
        </div>
      </template>

      <!-- LAST USER -->
      <template #cell-user="{ item }">
        <div class="min-w-[170px]">
          <template v-if="item.userId">
            <p class="text-sm font-medium text-gray-700 dark:text-gray-200">
              {{ item.name || "Unnamed user" }}
            </p>
            <p v-if="item.email" class="text-xs text-gray-400">{{ item.email }}</p>
            <p v-if="item.phone" class="text-xs text-gray-400">{{ item.phone }}</p>
          </template>
          <p v-else class="text-sm text-gray-400">Guest</p>
        </div>
      </template>

      <!-- PLATFORM -->
      <template #cell-platform="{ item }">
        <div class="min-w-[90px]">
          <p class="text-sm capitalize text-gray-700 dark:text-gray-200">
            {{ item.platform || "—" }}
          </p>
          <p v-if="item.appVersion" class="text-xs text-gray-400">v{{ item.appVersion }}</p>
        </div>
      </template>

      <!-- LAST OPENED -->
      <template #cell-lastOpenedAt="{ item }">
        <span
          class="inline-flex whitespace-nowrap rounded-full px-2.5 py-1 text-xs font-medium"
          :class="activity(item.lastOpenedAt)"
          :title="fullDate(item.lastOpenedAt)"
        >
          {{ timeAgo(item.lastOpenedAt) }}
        </span>
      </template>

      <!-- OPENS -->
      <template #cell-openCount="{ item }">
        <span class="text-sm font-semibold text-gray-700 dark:text-gray-200">
          {{ item.openCount }}
        </span>
      </template>

      <!-- PUSH -->
      <template #cell-push="{ item }">
        <Icon
          :name="item.pushEnabled ? 'i-heroicons-bell' : 'i-heroicons-bell-slash'"
          class="h-4 w-4"
          :class="item.pushEnabled ? 'text-emerald-500' : 'text-gray-300'"
        />
      </template>
    </UiDataList>

    <!-- PAGINATION -->
    <div
      v-if="pagination.totalPages > 1"
      class="mt-5 flex flex-col items-center justify-between gap-3 sm:flex-row"
    >
      <p class="text-sm text-gray-400">
        Page {{ pagination.page }} of {{ pagination.totalPages }}
        · {{ pagination.total }} devices
      </p>

      <div class="flex items-center gap-1">
        <button
          type="button"
          @click="goTo(page - 1)"
          :disabled="page <= 1 || loading"
          class="rounded-lg border border-gray-200 px-3 py-2 text-sm text-gray-600 disabled:opacity-40 dark:border-gray-700 dark:text-gray-300"
        >
          Previous
        </button>
        <button
          type="button"
          @click="goTo(page + 1)"
          :disabled="page >= pagination.totalPages || loading"
          class="rounded-lg border border-gray-200 px-3 py-2 text-sm text-gray-600 disabled:opacity-40 dark:border-gray-700 dark:text-gray-300"
        >
          Next
        </button>
      </div>
    </div>
  </div>
</template>