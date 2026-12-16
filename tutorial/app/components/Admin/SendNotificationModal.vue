<script setup lang="ts">
interface Props {
  modelValue: boolean
}

interface PushResponse {
  success: boolean
  message?: string
}

const props = defineProps<Props>()

const emit = defineEmits<{
  'update:modelValue': [value: boolean]
  sent: []
}>()

const mode = ref<'all' | 'user'>('all')
const type = ref<'news' | 'property'>('news')

const userId = ref('')
const title = ref('')
const body = ref('')
const path = ref('')
const image = ref('')

const loading = ref(false)
const result = ref('')
const isError = ref(false)

const closeModal = () => {
  emit('update:modelValue', false)
}

const fail = (message: string) => {
  result.value = message
  isError.value = true
}

const resetForm = () => {
  title.value = ''
  body.value = ''
  path.value = ''
  image.value = ''
  userId.value = ''
  mode.value = 'all'
  type.value = 'news'
}

const sendNotification = async () => {
  result.value = ''
  isError.value = false

  if (!title.value.trim() || !body.value.trim()) {
    return fail('Title and message are required.')
  }

  if (mode.value === 'user' && !userId.value.trim()) {
    return fail('Please enter the user ID.')
  }

  if (image.value.trim() && !image.value.trim().startsWith('https://')) {
    return fail('Image must be a valid HTTPS URL.')
  }

  if (
    path.value.trim() &&
    !path.value.trim().startsWith('/') &&
    !/^https?:\/\//i.test(path.value.trim())
  ) {
    return fail('Path must start with / or be a valid URL.')
  }

  loading.value = true

  try {
    const payload: Record<string, string> = {
      title: title.value.trim(),
      body: body.value.trim(),
      type: type.value,
    }

    if (mode.value === 'user') {
      payload.userId = userId.value.trim()
    }

    if (path.value.trim()) {
      payload.path = path.value.trim()
    }

    if (image.value.trim()) {
      payload.image = image.value.trim()
    }

    const endpoint = mode.value === 'all'
      ? '/api/device/admin/push/broadcast'
      : '/api/device/admin/push/user'

    // useApiFetch never throws: it returns { success, data, message, ... }
    const res = await useApiFetch<PushResponse>(endpoint, {
      method: 'POST',
      body: payload,
    })

    // Request-level failure (network, 4xx/5xx, timeout)
    if (!res.success) {
      return fail(res.message || 'Unable to send notification.')
    }

    // Backend-level failure (HTTP 200 but { success: false })
    if (!res.data?.success) {
      return fail(res.data?.message || 'Failed to send notification.')
    }

    result.value = res.data.message || 'Notification sent successfully.'
    isError.value = false

    emit('sent')
    closeModal()
    resetForm()
  } catch (error: any) {
    fail(error?.message || 'Unable to send notification.')
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <Teleport to="body">
    <Transition name="modal">
      <div
        v-if="props.modelValue"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/50 backdrop-blur-sm p-4"
        @click.self="closeModal"
      >
        <div
          class="w-full max-w-2xl max-h-[90vh] overflow-y-auto rounded-2xl bg-white dark:bg-gray-900 shadow-2xl"
        >
          <!-- HEADER -->
          <div class="sticky top-0 z-10 flex items-center justify-between border-b border-gray-100 dark:border-gray-800 bg-white dark:bg-gray-900 p-5">
            <div>
              <h2 class="text-lg font-semibold text-gray-900 dark:text-white">
                Send Notification
              </h2>
              <p class="mt-1 text-xs text-gray-400">
                Compose and send a push notification.
              </p>
            </div>

            <button
              type="button"
              @click="closeModal"
              class="flex h-9 w-9 items-center justify-center rounded-lg text-gray-500 hover:bg-gray-100 dark:hover:bg-gray-800"
            >
              <Icon name="i-heroicons-x-mark" class="h-5 w-5" />
            </button>
          </div>

          <!-- FORM -->
          <div class="space-y-5 p-5">
            <!-- AUDIENCE -->
            <div>
              <label class="mb-2 block text-sm font-medium text-gray-700 dark:text-gray-300">
                Notification Audience
              </label>

              <div class="grid grid-cols-2 gap-3">
                <button
                  type="button"
                  @click="mode = 'all'"
                  class="rounded-xl border px-4 py-3 text-sm font-medium"
                  :class="mode === 'all'
                    ? 'border-indigo-500 bg-indigo-50 text-indigo-700 dark:bg-indigo-500/10 dark:text-indigo-400'
                    : 'border-gray-200 text-gray-500 dark:border-gray-700'"
                >
                  <Icon name="i-heroicons-user-group" class="mr-1 inline h-4 w-4" />
                  Everyone
                </button>

                <button
                  type="button"
                  @click="mode = 'user'"
                  class="rounded-xl border px-4 py-3 text-sm font-medium"
                  :class="mode === 'user'
                    ? 'border-indigo-500 bg-indigo-50 text-indigo-700 dark:bg-indigo-500/10 dark:text-indigo-400'
                    : 'border-gray-200 text-gray-500 dark:border-gray-700'"
                >
                  <Icon name="i-heroicons-user" class="mr-1 inline h-4 w-4" />
                  One User
                </button>
              </div>
            </div>

            <!-- CATEGORY -->
            <div>
              <label class="mb-2 block text-sm font-medium text-gray-700 dark:text-gray-300">
                Category
              </label>

              <div class="flex gap-2">
                <button
                  type="button"
                  @click="type = 'news'"
                  class="flex-1 rounded-lg border py-2 text-sm"
                  :class="type === 'news'
                    ? 'border-emerald-600 bg-emerald-600 text-white'
                    : 'border-gray-200 text-gray-500 dark:border-gray-700'"
                >
                  News
                </button>

                <button
                  type="button"
                  @click="type = 'property'"
                  class="flex-1 rounded-lg border py-2 text-sm"
                  :class="type === 'property'
                    ? 'border-emerald-600 bg-emerald-600 text-white'
                    : 'border-gray-200 text-gray-500 dark:border-gray-700'"
                >
                  Properties
                </button>
              </div>
            </div>

            <!-- USER ID -->
            <div v-if="mode === 'user'">
              <label class="mb-1.5 block text-sm font-medium text-gray-700 dark:text-gray-300">
                User ID
              </label>

              <input
                v-model="userId"
                placeholder="Enter user ID"
                class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm dark:border-gray-700 dark:bg-gray-900"
              />
            </div>

            <!-- TITLE -->
            <div>
              <label class="mb-1.5 block text-sm font-medium text-gray-700 dark:text-gray-300">
                Notification Title
              </label>

              <input
                v-model="title"
                placeholder="Enter notification title"
                class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm dark:border-gray-700 dark:bg-gray-900"
              />
            </div>

            <!-- MESSAGE -->
            <div>
              <label class="mb-1.5 block text-sm font-medium text-gray-700 dark:text-gray-300">
                Message
              </label>

              <textarea
                v-model="body"
                rows="3"
                placeholder="Write your message..."
                class="w-full resize-y rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm dark:border-gray-700 dark:bg-gray-900"
              />
            </div>

            <!-- PATH -->
            <div>
              <label class="mb-1.5 block text-sm font-medium text-gray-700 dark:text-gray-300">
                Page to Open (Optional)
              </label>

              <input
                v-model="path"
                placeholder="/news/my-slug or https://example.com"
                class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm dark:border-gray-700 dark:bg-gray-900"
              />
            </div>

            <!-- IMAGE -->
            <div>
              <label class="mb-1.5 block text-sm font-medium text-gray-700 dark:text-gray-300">
                Banner Image (Optional)
              </label>

              <input
                v-model="image"
                placeholder="https://example.com/banner.png"
                class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2.5 text-sm dark:border-gray-700 dark:bg-gray-900"
              />

              <img
                v-if="image.trim().startsWith('https://')"
                :src="image.trim()"
                alt="Notification preview"
                class="mt-3 aspect-[2/1] w-full rounded-xl border object-cover"
              />
            </div>

            <!-- RESULT -->
            <div
              v-if="result"
              class="rounded-xl px-4 py-3 text-sm"
              :class="isError
                ? 'bg-rose-50 text-rose-700 dark:bg-rose-500/10 dark:text-rose-400'
                : 'bg-emerald-50 text-emerald-700 dark:bg-emerald-500/10 dark:text-emerald-400'"
            >
              {{ result }}
            </div>

            <!-- FOOTER -->
            <div class="flex justify-end gap-3 border-t border-gray-100 pt-3 dark:border-gray-800">
              <button
                type="button"
                @click="closeModal"
                class="rounded-xl border border-gray-200 px-4 py-2.5 text-sm text-gray-600 dark:border-gray-700 dark:text-gray-300"
              >
                Cancel
              </button>

              <button
                type="button"
                @click="sendNotification"
                :disabled="loading"
                class="inline-flex items-center gap-2 rounded-xl bg-indigo-600 px-5 py-2.5 text-sm font-medium text-white hover:bg-indigo-700 disabled:opacity-50"
              >
                <Icon
                  :name="loading ? 'i-heroicons-arrow-path' : 'i-heroicons-paper-airplane'"
                  class="h-4 w-4"
                  :class="{ 'animate-spin': loading }"
                />

                {{ loading ? 'Sending...' : 'Send Notification' }}
              </button>
            </div>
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