<script setup lang="ts">
// Relative to config.public.apiUrl (assumed to end in /api)
const API = '/api/device'

const mode = ref<'all' | 'user'>('all')
const type = ref<'news' | 'property'>('news')
const title = ref('Test')
const body = ref('Push from my backend works')
const path = ref('/news/uniosun-admission')   // page to open on tap, leave empty to just open the app
const image = ref('')   // optional banner image, full https link
const userId = ref('')
const authToken = ref('')   // paste your admin login token here if the routes are protected
const loading = ref(false)
const result = ref('')
const isError = ref(false)

interface HistoryItem {
  _id: string
  title: string
  body: string
  path?: string
  type: 'news' | 'property'
  audience: 'all' | 'user'
  targetUserId?: string
  clicks: number
  createdAt: string
}

interface Clicker {
  userId: string
  clickedAt: string
}

const history = ref<HistoryItem[]>([])
const historyError = ref('')
const clickers = ref<{ id: string; users: Clicker[] } | null>(null)

const authHeaders = (): Record<string, string> => {
  const t = authToken.value.trim()
  return t ? { Authorization: `Bearer ${t}` } : {}
}

const showError = (message: string) => {
  isError.value = true
  result.value = message
}

async function loadHistory() {
  const res = await useApiFetch<HistoryItem[]>(`${API}/admin/push/history`, {
    headers: authHeaders()
  })

  if (!res.success) {
    historyError.value = res.message || 'Could not load history'
    return
  }

  history.value = res.data ?? []
  historyError.value = ''
}

async function send() {
  result.value = ''
  isError.value = false

  if (!title.value.trim() || !body.value.trim()) {
    return showError('Title and message are required.')
  }
  if (mode.value === 'user' && !userId.value.trim()) {
    return showError('Enter a user ID.')
  }

  const img = image.value.trim()
  if (img && !/^https:\/\//i.test(img)) {
    return showError('Image must be a full https:// link.')
  }

  const page = path.value.trim()
  if (page && !page.startsWith('/') && !/^https?:\/\//i.test(page)) {
    return showError('Use a path like /post/my-slug or a full https:// link.')
  }

  const endpoint = mode.value === 'all'
    ? `${API}/admin/push/broadcast`
    : `${API}/admin/push/user`

  const payload: Record<string, string> = {
    title: title.value,
    body: body.value,
    type: type.value
  }
  if (mode.value === 'user') payload.userId = userId.value.trim()
  if (page) payload.path = page
  if (img) payload.image = img

  loading.value = true
  const res = await useApiFetch(endpoint, {
    method: 'POST',
    body: payload,
    headers: authHeaders()
  })
  loading.value = false

  if (!res.success) {
    return showError(res.message || 'Request failed')
  }

  result.value = 'Sent: ' + JSON.stringify(res.data)
  await loadHistory()
}

async function remove(item: HistoryItem) {
  if (!confirm(`Delete "${item.title}"? Users will no longer see it in their list.`)) return

  const res = await useApiFetch(`${API}/admin/push/${item._id}`, {
    method: 'DELETE',
    headers: authHeaders()
  })

  if (!res.success) {
    return showError(res.message || 'Delete failed')
  }

  history.value = history.value.filter(h => h._id !== item._id)
  if (clickers.value?.id === item._id) clickers.value = null
}

async function showClickers(item: HistoryItem) {
  if (clickers.value?.id === item._id) {
    clickers.value = null
    return
  }

  const res = await useApiFetch<{ users: Clicker[] }>(
    `${API}/admin/push/${item._id}/clicks`,
    { headers: authHeaders() }
  )

  if (!res.success) {
    return showError(res.message || 'Could not load users')
  }

  clickers.value = { id: item._id, users: res.data?.users ?? [] }
}

const fmt = (iso: string) => new Date(iso).toLocaleString('en-NG', { dateStyle: 'medium', timeStyle: 'short' })

onMounted(loadHistory)
</script>


<template>
  <div class="min-h-screen bg-gray-50 flex items-start justify-center p-4">
    <div class="w-full max-w-md space-y-4">
      <!-- Send form -->
      <div class="bg-white rounded-xl shadow p-5 space-y-4">
        <h1 class="text-xl font-bold">Send notification</h1>

        <div class="flex gap-2">
          <button
            class="flex-1 py-2 rounded-lg border text-sm"
            :class="mode === 'all' ? 'bg-blue-600 text-white border-blue-600' : 'bg-white'"
            @click="mode = 'all'"
          >Everyone</button>
          <button
            class="flex-1 py-2 rounded-lg border text-sm"
            :class="mode === 'user' ? 'bg-blue-600 text-white border-blue-600' : 'bg-white'"
            @click="mode = 'user'"
          >One user</button>
        </div>

        <div>
          <label class="block text-sm mb-1">Category</label>
          <div class="flex gap-2">
            <button
              class="flex-1 py-2 rounded-lg border text-sm"
              :class="type === 'news' ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-white'"
              @click="type = 'news'"
            >News</button>
            <button
              class="flex-1 py-2 rounded-lg border text-sm"
              :class="type === 'property' ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-white'"
              @click="type = 'property'"
            >Properties</button>
          </div>
        </div>

        <div v-if="mode === 'user'">
          <label class="block text-sm mb-1">User ID</label>
          <input v-model="userId" class="w-full border rounded-lg p-2" placeholder="e.g. 665f1c..." />
        </div>

        <div>
          <label class="block text-sm mb-1">Title</label>
          <input v-model="title" class="w-full border rounded-lg p-2" />
        </div>

        <div>
          <label class="block text-sm mb-1">Message</label>
          <textarea v-model="body" rows="3" class="w-full border rounded-lg p-2" />
        </div>

        <div>
          <label class="block text-sm mb-1">Page to open (optional)</label>
          <input v-model="path" class="w-full border rounded-lg p-2" placeholder="/news/my-slug or https://www.news.abanise.com/..." />
          <p class="text-xs text-gray-500 mt-1">
            An in-app path like /news/my-slug, or any full https link such as https://www.news.abanise.com/jamb-cbt-registration-centres (opens in the browser). Leave empty to just open the app.
          </p>
        </div>

        <div>
          <label class="block text-sm mb-1">Banner image link (optional)</label>
          <input v-model="image" class="w-full border rounded-lg p-2" placeholder="https://.../banner.png" />
          <p class="text-xs text-gray-500 mt-1">Full https link. Best size 1000 x 500 (2:1).</p>
          <img
            v-if="image.trim().startsWith('https://')"
            :src="image.trim()"
            alt="Preview"
            class="mt-2 w-full rounded-lg border object-cover aspect-[2/1] bg-gray-100"
          />
        </div>

        <div>
          <label class="block text-sm mb-1">Admin token (optional)</label>
          <input
            v-model="authToken"
            type="password"
            class="w-full border rounded-lg p-2"
            placeholder="Bearer token if the routes are protected"
            @change="loadHistory"
          />
        </div>

        <button
          class="w-full py-2 rounded-lg bg-blue-600 text-white font-medium disabled:opacity-50"
          :disabled="loading"
          @click="send"
        >
          {{ loading ? 'Sending...' : 'Send notification' }}
        </button>

        <p v-if="result" class="text-sm break-words" :class="isError ? 'text-red-600' : 'text-green-700'">
          {{ result }}
        </p>
      </div>

      <!-- Saved history -->
      <div class="bg-white rounded-xl shadow p-5 space-y-3">
        <div class="flex items-center justify-between">
          <h2 class="text-lg font-bold">Sent notifications</h2>
          <button class="text-sm text-blue-600" @click="loadHistory">Refresh</button>
        </div>

        <p v-if="historyError" class="text-sm text-red-600">{{ historyError }}</p>
        <p v-else-if="history.length === 0" class="text-sm text-gray-500">Nothing sent yet.</p>

        <div v-for="item in history" :key="item._id" class="border rounded-lg p-3 space-y-1">
          <div class="flex items-start justify-between gap-2">
            <p class="font-medium text-sm break-words">{{ item.title }}</p>
            <span
              class="shrink-0 text-xs px-2 py-0.5 rounded-full"
              :class="item.type === 'news' ? 'bg-emerald-50 text-emerald-700' : 'bg-blue-50 text-blue-700'"
            >{{ item.type === 'news' ? 'News' : 'Properties' }}</span>
          </div>

          <p class="text-xs text-gray-600 break-words">{{ item.body }}</p>

          <p class="text-xs text-gray-400">
            {{ fmt(item.createdAt) }} ·
            {{ item.audience === 'all' ? 'Everyone' : `User ${item.targetUserId}` }}
            <template v-if="item.path"> · {{ item.path }}</template>
          </p>

          <div class="flex items-center justify-between pt-1">
            <button class="text-xs text-blue-600" @click="showClickers(item)">
              {{ item.clicks }} {{ item.clicks === 1 ? 'user' : 'users' }} opened
            </button>
            <button class="text-xs text-red-600" @click="remove(item)">Delete</button>
          </div>

          <ul
            v-if="clickers?.id === item._id"
            class="mt-1 max-h-40 overflow-y-auto rounded bg-gray-50 p-2 text-xs text-gray-600 space-y-0.5"
          >
            <li v-if="clickers.users.length === 0">No one has opened this yet.</li>
            <li v-for="u in clickers.users" :key="u.userId">{{ u.userId }} · {{ fmt(u.clickedAt) }}</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>