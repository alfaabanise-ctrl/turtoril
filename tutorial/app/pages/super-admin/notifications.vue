<script setup lang="ts">
import { ref, computed, watch, onMounted } from "vue";

definePageMeta({
  layout: "nav",
});

/* TYPES */

type NotificationType = "news" | "property";
type AudienceType = "all" | "user";

interface HistoryItem {
  _id: string;
  title: string;
  body: string;
  path?: string;
  image?: string;
  type: NotificationType;
  audience: AudienceType;
  targetUserId?: string;
  views?: number;
  clicks: number;
  createdAt: string;
}

/* API */

const API = "/api/device";

/* MODAL STATE */

const showNotificationModal = ref(false);

const showInteractions = ref(false);
const selectedNotification = ref<HistoryItem | null>(null);

function openInteractions(item: HistoryItem) {
  selectedNotification.value = item;
  showInteractions.value = true;
}

/* TABLE STATE */

const history = ref<HistoryItem[]>([]);
const historyLoading = ref(false);
const historyError = ref("");

const search = ref("");
const selectedType = ref("All Categories");
const selectedAudience = ref("All Audiences");

const currentPage = ref(1);
const pageLimit = ref(10);

/* DELETE STATE */

const pendingDelete = ref<HistoryItem | null>(null); // item waiting for confirmation
const deletingId = ref(""); // id currently being deleted
const deleteError = ref("");
const notice = ref(""); // success banner
let noticeTimer: ReturnType<typeof setTimeout> | undefined;

function showNotice(message: string) {
  notice.value = message;
  if (noticeTimer) clearTimeout(noticeTimer);
  noticeTimer = setTimeout(() => (notice.value = ""), 3000);
}

/* TABLE COLUMNS */

const columns = [
  { key: "title", label: "Notification" },
  { key: "type", label: "Category" },
  { key: "audience", label: "Audience" },
  { key: "clicks", label: "Engagement" },
  { key: "createdAt", label: "Date Sent" },
  { key: "path", label: "Destination" },
  { key: "actions", label: "Actions" },
];

/* RESPONSE HELPERS */

function extractList(body: any): HistoryItem[] {
  if (Array.isArray(body)) return body;

  const list =
    body?.data ??
    body?.history ??
    body?.items ??
    body?.notifications ??
    [];

  return Array.isArray(list) ? list : [];
}

/* LOAD NOTIFICATION HISTORY */

async function loadHistory() {
  historyLoading.value = true;
  historyError.value = "";

  try {
    const res = await useApiFetch<any>(`${API}/admin/push/history`, {
      method: "GET",
    });

    if (!res.success) {
      historyError.value =
        res.message || "Could not load notification history";
      return;
    }

    history.value = extractList(res.data);
  } catch (error: any) {
    historyError.value =
      error?.message || "Unable to load notification history";
  } finally {
    historyLoading.value = false;
  }
}

async function refreshHistory() {
  currentPage.value = 1;
  await loadHistory();
}

/* DELETE ONE NOTIFICATION */

// Step 1: the trash icon opens the confirmation dialog
function askDelete(item: HistoryItem) {
  deleteError.value = "";
  pendingDelete.value = item;
}

function cancelDelete() {
  if (deletingId.value) return; // don't close while deleting
  pendingDelete.value = null;
  deleteError.value = "";
}

// Step 2: the "Delete" button in the dialog calls the API
async function confirmDelete() {
  const item = pendingDelete.value;
  if (!item || deletingId.value) return;

  deletingId.value = item._id;
  deleteError.value = "";

  try {
    const res = await useApiFetch<any>(`${API}/admin/push/${item._id}`, {
      method: "DELETE",
    });

    if (!res?.success) {
      throw new Error(res?.message || "Delete failed.");
    }

    // Remove it from the table
    history.value = history.value.filter((n) => n._id !== item._id);

    // Close the activity popup if it was showing this notification
    if (selectedNotification.value?._id === item._id) {
      showInteractions.value = false;
      selectedNotification.value = null;
    }

    // Keep the current page valid
    if (currentPage.value > totalPages.value) {
      currentPage.value = totalPages.value;
    }

    pendingDelete.value = null;
    showNotice(`"${item.title}" was deleted.`);
  } catch (error: any) {
    deleteError.value =
      error?.data?.message ||
      error?.message ||
      "Could not delete notification.";
  } finally {
    deletingId.value = "";
  }
}

/* SEARCH AND FILTERS */

const filteredNotifications = computed(() => {
  const query = search.value.trim().toLowerCase();

  return history.value.filter((item) => {
    if (!item) return false;

    const matchesSearch =
      !query ||
      (item.title ?? "").toLowerCase().includes(query) ||
      (item.body ?? "").toLowerCase().includes(query) ||
      (item.targetUserId ?? "").toLowerCase().includes(query);

    const matchesType =
      selectedType.value === "All Categories" ||
      item.type === selectedType.value;

    const matchesAudience =
      selectedAudience.value === "All Audiences" ||
      item.audience === selectedAudience.value;

    return matchesSearch && matchesType && matchesAudience;
  });
});

watch([search, selectedType, selectedAudience], () => {
  currentPage.value = 1;
});

/* PAGINATION */

const totalPages = computed(() =>
  Math.max(
    1,
    Math.ceil(filteredNotifications.value.length / pageLimit.value)
  )
);

const paginatedNotifications = computed(() => {
  const start = (currentPage.value - 1) * pageLimit.value;
  return filteredNotifications.value.slice(start, start + pageLimit.value);
});

const visiblePages = computed(() => {
  const total = totalPages.value;
  const current = currentPage.value;

  if (total <= 7) {
    return Array.from({ length: total }, (_, i) => i + 1);
  }

  const pages: number[] = [1];

  if (current > 3) pages.push(-1);

  for (
    let page = Math.max(2, current - 1);
    page <= Math.min(total - 1, current + 1);
    page++
  ) {
    pages.push(page);
  }

  if (current < total - 2) pages.push(-2);

  pages.push(total);

  return pages;
});

function goToPage(page: number) {
  if (page < 1 || page > totalPages.value) return;
  currentPage.value = page;
}

function nextPage() {
  if (currentPage.value < totalPages.value) currentPage.value++;
}

function previousPage() {
  if (currentPage.value > 1) currentPage.value--;
}

/* STATISTICS */

const totalNotifications = computed(() => history.value.length);

const newsNotifications = computed(
  () => history.value.filter((item) => item?.type === "news").length
);

const propertyNotifications = computed(
  () => history.value.filter((item) => item?.type === "property").length
);

const totalClicks = computed(() =>
  history.value.reduce(
    (total, item) => total + (Number(item?.clicks) || 0),
    0
  )
);

const stats = computed(() => [
  {
    label: "Total Notifications",
    value: totalNotifications.value,
    icon: "i-heroicons-bell",
  },
  {
    label: "News Notifications",
    value: newsNotifications.value,
    icon: "i-heroicons-newspaper",
  },
  {
    label: "Property Notifications",
    value: propertyNotifications.value,
    icon: "i-heroicons-building-office-2",
  },
  {
    label: "Total Clicks",
    value: totalClicks.value,
    icon: "i-heroicons-cursor-arrow-rays",
  },
]);

/* FORMATTING */

function formatDate(date?: string | null) {
  if (!date) return "—";

  const parsed = new Date(date);

  if (Number.isNaN(parsed.getTime())) return "—";

  return parsed.toLocaleString("en-NG", {
    dateStyle: "medium",
    timeStyle: "short",
  });
}

/* INITIAL LOAD */

onMounted(() => {
  loadHistory();
});
</script>

<template>
  <div class="mx-auto max-w-7xl p-4 sm:p-6 lg:p-8">

    <!-- HEADER -->

    <div
      class="mb-6 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between"
    >
      <div>
        <span
          class="mb-2 inline-flex items-center gap-1.5 rounded-full bg-indigo-50 px-2.5 py-1 text-xs font-medium text-indigo-600 dark:bg-indigo-500/10 dark:text-indigo-400"
        >
          <Icon name="i-heroicons-bell" class="h-3.5 w-3.5" />
          Communication Management
        </span>

        <h1 class="text-2xl font-semibold text-gray-900 dark:text-white sm:text-3xl">
          Notifications
        </h1>

        <p class="mt-1 text-sm text-gray-400">
          Send push notifications and manage notification history.
        </p>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button
          type="button"
          @click="refreshHistory"
          :disabled="historyLoading"
          class="inline-flex items-center justify-center gap-2 rounded-xl border border-gray-200 px-4 py-2.5 text-sm text-gray-600 transition hover:bg-gray-50 disabled:opacity-50 dark:border-gray-700 dark:text-gray-300 dark:hover:bg-gray-800"
        >
          <Icon
            name="i-heroicons-arrow-path"
            class="h-4 w-4"
            :class="{ 'animate-spin': historyLoading }"
          />
          Refresh
        </button>

        <button
          type="button"
          @click="showNotificationModal = true"
          class="inline-flex items-center justify-center gap-2 rounded-xl bg-indigo-600 px-4 py-2.5 text-sm font-medium text-white transition hover:bg-indigo-700"
        >
          <Icon name="i-heroicons-plus" class="h-4 w-4" />
          Send Notification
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

    <!-- STATISTICS -->

    <div class="mb-6 grid grid-cols-2 gap-3 sm:gap-4 lg:grid-cols-4">
      <div
        v-for="stat in stats"
        :key="stat.label"
        class="rounded-2xl border border-gray-200 bg-white p-4 dark:border-gray-800 dark:bg-gray-900"
      >
        <div class="flex items-start justify-between gap-3">
          <div>
            <p class="text-xs font-medium text-gray-400">
              {{ stat.label }}
            </p>

            <p class="mt-1 text-2xl font-semibold text-gray-900 dark:text-white">
              {{ historyLoading ? "..." : stat.value }}
            </p>
          </div>

          <div
            class="flex h-9 w-9 items-center justify-center rounded-xl bg-indigo-50 dark:bg-indigo-500/10"
          >
            <Icon :name="stat.icon" class="h-5 w-5 text-indigo-500" />
          </div>
        </div>
      </div>
    </div>

    <!-- TABLE ERROR -->

    <div
      v-if="historyError"
      class="mb-4 rounded-xl border border-rose-200 bg-rose-50 px-4 py-3 text-sm text-rose-700 dark:border-rose-900 dark:bg-rose-500/10 dark:text-rose-400"
    >
      <div class="flex items-center justify-between gap-3">
        <span>{{ historyError }}</span>

        <button
          type="button"
          @click="refreshHistory"
          class="shrink-0 font-medium hover:underline"
        >
          Retry
        </button>
      </div>
    </div>

    <!-- NOTIFICATION TABLE -->

    <UiDataList
      :items="paginatedNotifications"
      :columns="columns"
      row-key="_id"
      :empty-text="
        historyLoading
          ? 'Loading notifications...'
          : 'No notifications found'
      "
    >

      <!-- FILTERS -->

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
              placeholder="Search notifications..."
              class="w-full rounded-xl border border-gray-200 bg-white py-2.5 pl-9 pr-3 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-indigo-500/60 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
            />
          </div>

          <select
            v-model="selectedType"
            class="rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
          >
            <option>All Categories</option>
            <option value="news">News</option>
            <option value="property">Properties</option>
          </select>

          <select
            v-model="selectedAudience"
            class="rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm text-gray-700 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200"
          >
            <option>All Audiences</option>
            <option value="all">Everyone</option>
            <option value="user">One User</option>
          </select>

          <button
            type="button"
            @click="refreshHistory"
            :disabled="historyLoading"
            class="inline-flex items-center justify-center gap-2 rounded-xl border border-gray-200 px-3 py-2.5 text-sm text-gray-600 hover:bg-gray-50 disabled:opacity-50 dark:border-gray-700 dark:text-gray-300 dark:hover:bg-gray-800"
          >
            <Icon
              name="i-heroicons-arrow-path"
              class="h-4 w-4"
              :class="{ 'animate-spin': historyLoading }"
            />
            Refresh
          </button>
        </div>
      </template>

      <!-- NOTIFICATION TITLE -->

      <template #cell-title="{ item }">
        <div
          class="flex min-w-[240px] cursor-pointer items-start gap-3 rounded-lg transition hover:opacity-80"
          role="button"
          tabindex="0"
          title="View who interacted with this notification"
          @click="openInteractions(item)"
          @keydown.enter="openInteractions(item)"
        >
          <div
            class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-indigo-50 dark:bg-indigo-500/10"
          >
            <Icon name="i-heroicons-bell" class="h-5 w-5 text-indigo-500" />
          </div>

          <div class="min-w-0">
            <p class="break-words font-semibold text-gray-900 dark:text-white">
              {{ item.title }}
            </p>

            <p class="mt-1 line-clamp-2 text-xs text-gray-400">
              {{ item.body }}
            </p>
          </div>
        </div>
      </template>

      <!-- CATEGORY -->

      <template #cell-type="{ item }">
        <span
          class="inline-flex items-center gap-1.5 whitespace-nowrap rounded-full px-2.5 py-1 text-xs font-medium"
          :class="
            item.type === 'news'
              ? 'bg-emerald-50 text-emerald-700 dark:bg-emerald-500/10 dark:text-emerald-400'
              : 'bg-blue-50 text-blue-700 dark:bg-blue-500/10 dark:text-blue-400'
          "
        >
          <Icon
            :name="
              item.type === 'news'
                ? 'i-heroicons-newspaper'
                : 'i-heroicons-building-office-2'
            "
            class="h-3.5 w-3.5"
          />

          {{ item.type === "news" ? "News" : "Properties" }}
        </span>
      </template>

      <!-- AUDIENCE -->

      <template #cell-audience="{ item }">
        <div class="flex min-w-[130px] items-center gap-2">
          <div
            class="flex h-8 w-8 items-center justify-center rounded-full bg-indigo-50 dark:bg-indigo-500/10"
          >
            <Icon
              :name="
                item.audience === 'all'
                  ? 'i-heroicons-user-group'
                  : 'i-heroicons-user'
              "
              class="h-4 w-4 text-indigo-500"
            />
          </div>

          <div>
            <p class="text-sm font-medium text-gray-700 dark:text-gray-200">
              {{ item.audience === "all" ? "Everyone" : "One User" }}
            </p>

            <p v-if="item.targetUserId" class="text-[11px] text-gray-400">
              {{ item.targetUserId }}
            </p>
          </div>
        </div>
      </template>

      <!-- VIEWS / CLICKS -->

      <template #cell-clicks="{ item }">
        <button
          type="button"
          @click="openInteractions(item)"
          class="min-w-[120px] text-left"
          title="View who interacted"
        >
          <span
            class="inline-flex items-center gap-1.5 text-sm font-semibold text-indigo-600 hover:underline dark:text-indigo-400"
          >
            <Icon name="i-heroicons-cursor-arrow-rays" class="h-4 w-4" />

            {{ item.clicks || 0 }}
            {{ item.clicks === 1 ? "Click" : "Clicks" }}
          </span>

          <span class="mt-0.5 block text-xs text-gray-400">
            {{ item.views || 0 }}
            {{ item.views === 1 ? "view" : "views" }}
          </span>
        </button>
      </template>

      <!-- DATE SENT -->

      <template #cell-createdAt="{ item }">
        <div class="min-w-[145px]">
          <p class="text-sm text-gray-700 dark:text-gray-200">
            {{ formatDate(item.createdAt) }}
          </p>
        </div>
      </template>

      <!-- DESTINATION -->

      <template #cell-path="{ item }">
        <div class="max-w-[180px]">
          <p
            class="truncate text-xs text-gray-500 dark:text-gray-400"
            :title="item.path || 'No destination'"
          >
            {{ item.path || "Open app" }}
          </p>
        </div>
      </template>

      <!-- ACTIONS: view + delete one by one -->

      <template #cell-actions="{ item }">
        <div class="flex items-center gap-1">
          <button
            type="button"
            @click="openInteractions(item)"
            title="View activity"
            class="rounded-lg p-1.5 text-gray-400 transition hover:bg-indigo-50 hover:text-indigo-600 dark:hover:bg-indigo-500/10"
          >
            <Icon name="i-heroicons-eye" class="h-4 w-4" />
          </button>

          <button
            type="button"
            @click="askDelete(item)"
            :disabled="deletingId === item._id"
            title="Delete notification"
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

    <!-- PAGINATION -->

    <div
      v-if="totalPages > 1"
      class="mt-5 flex flex-col items-center justify-between gap-3 sm:flex-row"
    >
      <p class="text-sm text-gray-400">
        Showing
        {{ (currentPage - 1) * pageLimit + 1 }}
        -
        {{ Math.min(currentPage * pageLimit, filteredNotifications.length) }}
        of
        {{ filteredNotifications.length }}
        notifications
      </p>

      <div class="flex items-center gap-1">
        <button
          type="button"
          @click="previousPage"
          :disabled="currentPage <= 1"
          class="rounded-lg border border-gray-200 px-3 py-2 text-sm text-gray-600 disabled:opacity-40 dark:border-gray-700 dark:text-gray-300"
        >
          Previous
        </button>

        <template v-for="page in visiblePages" :key="page">
          <span v-if="page < 0" class="px-2 text-gray-400">...</span>

          <button
            v-else
            type="button"
            @click="goToPage(page)"
            class="min-w-9 rounded-lg border px-2 py-2 text-sm"
            :class="
              page === currentPage
                ? 'border-indigo-600 bg-indigo-600 text-white'
                : 'border-gray-200 text-gray-600 dark:border-gray-700 dark:text-gray-300'
            "
          >
            {{ page }}
          </button>
        </template>

        <button
          type="button"
          @click="nextPage"
          :disabled="currentPage >= totalPages"
          class="rounded-lg border border-gray-200 px-3 py-2 text-sm text-gray-600 disabled:opacity-40 dark:border-gray-700 dark:text-gray-300"
        >
          Next
        </button>
      </div>
    </div>

    <!-- SEND NOTIFICATION MODAL -->

    <AdminSendNotificationModal
      v-model="showNotificationModal"
      @sent="refreshHistory"
    />

    <!-- NOTIFICATION ACTIVITY POPUP -->

    <AdminNotificationInteractionsModal
      v-model="showInteractions"
      :notification="selectedNotification"
    />

    <!-- DELETE CONFIRMATION DIALOG -->

    <Teleport to="body">
      <div
        v-if="pendingDelete"
        class="fixed inset-0 flex items-center justify-center bg-black/50 px-4 backdrop-blur-sm"
        style="z-index: 9999"
        @click.self="cancelDelete"
      >
        <div
          class="w-full max-w-sm rounded-2xl bg-white p-6 shadow-2xl dark:bg-gray-900"
        >
          <div
            class="mx-auto mb-4 flex h-12 w-12 items-center justify-center rounded-full bg-rose-50 dark:bg-rose-500/10"
          >
            <Icon name="i-heroicons-trash" class="h-6 w-6 text-rose-600" />
          </div>

          <h3
            class="text-center text-lg font-semibold text-gray-900 dark:text-white"
          >
            Delete notification?
          </h3>

          <p class="mt-2 break-words text-center text-sm text-gray-500 dark:text-gray-400">
            "{{ pendingDelete.title }}" will be removed from the history and
            from users' notification lists. This cannot be undone.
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