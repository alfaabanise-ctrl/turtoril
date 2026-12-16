<script setup lang="ts">
/*
| Place this file at:  components/Admin/NotificationInteractionsModal.vue
| Nuxt auto-imports it as:  <AdminNotificationInteractionsModal />
*/

import { ref, computed, watch } from "vue";

interface NotificationInfo {
  _id: string;
  title: string;
  body?: string;
  type?: string;
  audience?: string;
  path?: string | null;
  createdAt?: string;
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
  clicked: boolean;
}

const props = defineProps<{
  modelValue: boolean;
  notification: NotificationInfo | null;
}>();

const emit = defineEmits<{
  "update:modelValue": [value: boolean];
}>();

const loading = ref(false);
const error = ref("");

const views = ref(0);
const clicks = ref(0);
const rows = ref<Interaction[]>([]);

const filter = ref<"all" | "clicked" | "viewed">("all");
const search = ref("");

let requestId = 0;

function close() {
  emit("update:modelValue", false);
}

/*
|--------------------------------------------------------------------------
| LOAD INTERACTIONS
|--------------------------------------------------------------------------
*/

async function load() {
  if (!props.notification) return;

  const current = ++requestId;

  loading.value = true;
  error.value = "";
  rows.value = [];
  views.value = 0;
  clicks.value = 0;
  filter.value = "all";
  search.value = "";

  try {
    const res = await useApiFetch<any>(
      `/api/device/admin/push/${props.notification._id}/clicks`,
      { method: "GET" }
    );

    // Ignore stale responses if the admin opened another notification.
    if (current !== requestId) return;

    if (!res.success) {
      error.value = res.message || "Could not load interactions.";
      return;
    }

    if (!res.data?.success) {
      error.value = res.data?.message || "Could not load interactions.";
      return;
    }

    views.value = Number(res.data.views) || 0;
    clicks.value = Number(res.data.total) || 0;
    rows.value = Array.isArray(res.data.interactions)
      ? res.data.interactions
      : [];
  } catch (e: any) {
    if (current === requestId) {
      error.value = e?.message || "Could not load interactions.";
    }
  } finally {
    if (current === requestId) loading.value = false;
  }
}

watch(
  () => [props.modelValue, props.notification?._id],
  ([open]) => {
    if (open && props.notification) load();
  },
  { immediate: true }
);

/*
|--------------------------------------------------------------------------
| FILTERING
|--------------------------------------------------------------------------
*/

const filteredRows = computed(() => {
  const query = search.value.trim().toLowerCase();

  return rows.value.filter((row) => {
    if (filter.value === "clicked" && !row.clicked) return false;
    if (filter.value === "viewed" && row.clicked) return false;

    if (!query) return true;

    return [
      row.name,
      row.email,
      row.phone,
      row.userId,
      row.deviceId,
      row.platform,
      row.deviceModel,
    ]
      .filter(Boolean)
      .some((value) => String(value).toLowerCase().includes(query));
  });
});

const clickRate = computed(() =>
  views.value ? Math.round((clicks.value / views.value) * 100) : 0
);

/*
|--------------------------------------------------------------------------
| FORMATTING
|--------------------------------------------------------------------------
*/

function formatDate(date?: string | null) {
  if (!date) return "—";

  const parsed = new Date(date);
  if (Number.isNaN(parsed.getTime())) return "—";

  return parsed.toLocaleString("en-NG", {
    dateStyle: "medium",
    timeStyle: "short",
  });
}

function platformLabel(platform?: string | null) {
  const value = (platform || "").toLowerCase();

  if (value === "ios") return "iPhone (iOS)";
  if (value === "android") return "Android";
  if (value === "web") return "Web";

  return platform || "Unknown";
}

function platformIcon(platform?: string | null) {
  const value = (platform || "").toLowerCase();

  return value === "web"
    ? "i-heroicons-computer-desktop"
    : "i-heroicons-device-phone-mobile";
}

function shortId(value?: string | null) {
  if (!value) return "";
  return value.length > 12 ? `${value.slice(0, 6)}…${value.slice(-4)}` : value;
}

const tabs = [
  { key: "all", label: "Everyone" },
  { key: "clicked", label: "Clicked" },
  { key: "viewed", label: "Seen only" },
] as const;
</script>

<template>
  <Teleport to="body">
    <Transition name="modal">
      <div
        v-if="props.modelValue && props.notification"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/50 p-4 backdrop-blur-sm"
        @click.self="close"
      >
        <div
          class="flex max-h-[90vh] w-full max-w-5xl flex-col overflow-hidden rounded-2xl bg-white shadow-2xl dark:bg-gray-900"
        >
          <!-- HEADER -->

          <div
            class="flex items-start justify-between gap-4 border-b border-gray-100 p-5 dark:border-gray-800"
          >
            <div class="min-w-0">
              <p class="text-xs font-medium text-gray-400">
                Notification activity
              </p>

              <h2
                class="mt-1 break-words text-lg font-semibold text-gray-900 dark:text-white"
              >
                {{ props.notification.title }}
              </h2>

              <p
                v-if="props.notification.body"
                class="mt-1 line-clamp-2 text-sm text-gray-500 dark:text-gray-400"
              >
                {{ props.notification.body }}
              </p>

              <p class="mt-2 text-xs text-gray-400">
                Sent {{ formatDate(props.notification.createdAt) }}
              </p>
            </div>

            <button
              type="button"
              @click="close"
              class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg text-gray-500 hover:bg-gray-100 dark:hover:bg-gray-800"
            >
              <Icon name="i-heroicons-x-mark" class="h-5 w-5" />
            </button>
          </div>

          <!-- SUMMARY -->

          <div class="grid grid-cols-3 gap-3 border-b border-gray-100 p-5 dark:border-gray-800">
            <div class="rounded-xl bg-gray-50 p-3 dark:bg-gray-800">
              <p class="text-xs text-gray-400">Seen by</p>
              <p class="mt-1 text-xl font-semibold text-gray-900 dark:text-white">
                {{ loading ? "..." : views }}
              </p>
            </div>

            <div class="rounded-xl bg-gray-50 p-3 dark:bg-gray-800">
              <p class="text-xs text-gray-400">Clicked</p>
              <p class="mt-1 text-xl font-semibold text-gray-900 dark:text-white">
                {{ loading ? "..." : clicks }}
              </p>
            </div>

            <div class="rounded-xl bg-gray-50 p-3 dark:bg-gray-800">
              <p class="text-xs text-gray-400">Click rate</p>
              <p class="mt-1 text-xl font-semibold text-gray-900 dark:text-white">
                {{ loading ? "..." : clickRate + "%" }}
              </p>
            </div>
          </div>

          <!-- TOOLBAR -->

          <div
            class="flex flex-col gap-3 border-b border-gray-100 p-5 dark:border-gray-800 sm:flex-row sm:items-center sm:justify-between"
          >
            <div class="flex gap-1 rounded-xl bg-gray-100 p-1 dark:bg-gray-800">
              <button
                v-for="tab in tabs"
                :key="tab.key"
                type="button"
                @click="filter = tab.key"
                class="rounded-lg px-3 py-1.5 text-sm font-medium transition"
                :class="
                  filter === tab.key
                    ? 'bg-white text-indigo-600 shadow-sm dark:bg-gray-900 dark:text-indigo-400'
                    : 'text-gray-500 dark:text-gray-400'
                "
              >
                {{ tab.label }}
              </button>
            </div>

            <div class="relative w-full sm:w-64">
              <Icon
                name="i-heroicons-magnifying-glass"
                class="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-gray-400"
              />

              <input
                v-model="search"
                type="text"
                placeholder="Search name, email, phone..."
                class="w-full rounded-xl border border-gray-200 bg-white py-2 pl-9 pr-3 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-indigo-500/60 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
              />
            </div>
          </div>

          <!-- BODY -->

          <div class="min-h-0 flex-1 overflow-auto">
            <div
              v-if="error"
              class="m-5 flex items-center justify-between gap-3 rounded-xl border border-rose-200 bg-rose-50 px-4 py-3 text-sm text-rose-700 dark:border-rose-900 dark:bg-rose-500/10 dark:text-rose-400"
            >
              <span>{{ error }}</span>

              <button
                type="button"
                @click="load"
                class="shrink-0 font-medium hover:underline"
              >
                Retry
              </button>
            </div>

            <div
              v-else-if="loading"
              class="flex items-center justify-center gap-2 p-12 text-sm text-gray-400"
            >
              <Icon name="i-heroicons-arrow-path" class="h-4 w-4 animate-spin" />
              Loading activity...
            </div>

            <div
              v-else-if="filteredRows.length === 0"
              class="p-12 text-center text-sm text-gray-400"
            >
              {{
                rows.length === 0
                  ? "Nobody has seen this notification yet."
                  : "No one matches this filter."
              }}
            </div>

            <table v-else class="w-full min-w-[820px] text-left text-sm">
              <thead
                class="sticky top-0 bg-gray-50 text-xs text-gray-500 dark:bg-gray-800 dark:text-gray-400"
              >
                <tr>
                  <th class="px-5 py-3 font-medium">User</th>
                  <th class="px-3 py-3 font-medium">Device</th>
                  <th class="px-3 py-3 font-medium">App version</th>
                  <th class="px-3 py-3 font-medium">Seen at</th>
                  <th class="px-3 py-3 font-medium">Clicked at</th>
                  <th class="px-5 py-3 font-medium">Status</th>
                </tr>
              </thead>

              <tbody class="divide-y divide-gray-100 dark:divide-gray-800">
                <tr
                  v-for="row in filteredRows"
                  :key="row.deviceId"
                  class="align-top"
                >
                  <!-- USER -->

                  <td class="px-5 py-3">
                    <p class="font-medium text-gray-900 dark:text-white">
                      {{ row.name || row.email || "Unknown user" }}
                    </p>

                    <p
                      v-if="row.name && row.email"
                      class="break-all text-xs text-gray-500 dark:text-gray-400"
                    >
                      {{ row.email }}
                    </p>

                    <p v-if="row.phone" class="text-xs text-gray-400">
                      {{ row.phone }}
                    </p>

                    <p
                      v-if="!row.name && !row.email && row.userId"
                      class="text-xs text-gray-400"
                      :title="row.userId"
                    >
                      ID {{ shortId(row.userId) }}
                    </p>
                  </td>

                  <!-- DEVICE -->

                  <td class="px-3 py-3">
                    <div class="flex items-start gap-2">
                      <Icon
                        :name="platformIcon(row.platform)"
                        class="mt-0.5 h-4 w-4 shrink-0 text-gray-400"
                      />

                      <div>
                        <p class="text-gray-700 dark:text-gray-200">
                          {{ row.deviceModel || platformLabel(row.platform) }}
                        </p>

                        <p
                          v-if="row.deviceModel"
                          class="text-xs text-gray-400"
                        >
                          {{ platformLabel(row.platform) }}
                        </p>

                        <p
                          class="text-[11px] text-gray-400"
                          :title="row.deviceId"
                        >
                          {{ shortId(row.deviceId) }}
                        </p>
                      </div>
                    </div>
                  </td>

                  <!-- VERSION -->

                  <td class="px-3 py-3 text-gray-700 dark:text-gray-200">
                    {{ row.appVersion || "—" }}
                  </td>

                  <!-- SEEN -->

                  <td class="whitespace-nowrap px-3 py-3 text-gray-700 dark:text-gray-200">
                    {{ formatDate(row.viewedAt) }}
                  </td>

                  <!-- CLICKED -->

                  <td class="whitespace-nowrap px-3 py-3 text-gray-700 dark:text-gray-200">
                    {{ formatDate(row.clickedAt) }}
                  </td>

                  <!-- STATUS -->

                  <td class="px-5 py-3">
                    <span
                      class="inline-flex items-center gap-1 whitespace-nowrap rounded-full px-2.5 py-1 text-xs font-medium"
                      :class="
                        row.clicked
                          ? 'bg-emerald-50 text-emerald-700 dark:bg-emerald-500/10 dark:text-emerald-400'
                          : 'bg-gray-100 text-gray-500 dark:bg-gray-800 dark:text-gray-400'
                      "
                    >
                      <Icon
                        :name="
                          row.clicked
                            ? 'i-heroicons-cursor-arrow-rays'
                            : 'i-heroicons-eye'
                        "
                        class="h-3.5 w-3.5"
                      />
                      {{ row.clicked ? "Clicked" : "Seen only" }}
                    </span>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>

          <!-- FOOTER -->

          <div
            class="flex items-center justify-between gap-3 border-t border-gray-100 px-5 py-3 text-xs text-gray-400 dark:border-gray-800"
          >
            <span>
              Showing {{ filteredRows.length }} of {{ rows.length }}
              {{ rows.length === 1 ? "device" : "devices" }}
              <template v-if="views > rows.length">
                (latest {{ rows.length }} of {{ views }})
              </template>
            </span>

            <button
              type="button"
              @click="close"
              class="rounded-xl border border-gray-200 px-4 py-2 text-sm text-gray-600 dark:border-gray-700 dark:text-gray-300"
            >
              Close
            </button>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style>
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.2s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}
</style>