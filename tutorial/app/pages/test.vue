<script setup lang="ts">
const API = 'http://localhost:5000'   // your backend URL

const mode = ref<'all' | 'user'>('all')
const title = ref('Test')
const body = ref('Push from my backend works')
const userId = ref('')
const authToken = ref('')   // paste your admin login token here if the route is protected
const loading = ref(false)
const result = ref('')
const isError = ref(false)

async function send() {
  result.value = ''
  isError.value = false

  if (!title.value.trim() || !body.value.trim()) {
    isError.value = true
    result.value = 'Title and message are required.'
    return
  }
  if (mode.value === 'user' && !userId.value.trim()) {
    isError.value = true
    result.value = 'Enter a user ID.'
    return
  }

  loading.value = true
  try {
    const url = mode.value === 'all'
      ? `${API}/admin/push/broadcast`
      : `${API}/admin/push/user`

    const payload: Record<string, string> = {
      title: title.value,
      body: body.value
    }
    if (mode.value === 'user') payload.userId = userId.value.trim()

    const headers: Record<string, string> = {}
    if (authToken.value.trim()) headers.Authorization = `Bearer ${authToken.value.trim()}`

    const res = await $fetch(url, { method: 'POST', body: payload, headers })
    result.value = 'Sent: ' + JSON.stringify(res)
  } catch (e: any) {
    isError.value = true
    result.value = e?.data?.message || e?.message || 'Request failed'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="min-h-screen bg-gray-50 flex items-start justify-center p-4">
    <div class="w-full max-w-md bg-white rounded-xl shadow p-5 space-y-4">
      <h1 class="text-xl font-bold">Send test notification</h1>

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
        <label class="block text-sm mb-1">Admin token (optional)</label>
        <input v-model="authToken" type="password" class="w-full border rounded-lg p-2" placeholder="Bearer token if the route is protected" />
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
  </div>
</template> 