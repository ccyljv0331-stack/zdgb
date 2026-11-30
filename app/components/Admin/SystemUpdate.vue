<template>
  <div class="max-w-[1200px] mx-auto space-y-6 pb-20 px-2">
    <header class="flex flex-wrap items-start justify-between gap-4">
      <h2 class="text-2xl font-black text-text-primary tracking-tight">{{ locale.title }}</h2>
      <button type="button" :class="secondaryButton" :disabled="busy" @click="refresh">
        <RefreshCw :size="16" />
        {{ locale.refresh }}
      </button>
    </header>

    <p v-if="status && !status.enabled" class="rounded-2xl border border-border-secondary bg-bg-secondary-40 p-6 text-sm text-text-secondary">
      {{ locale.disabled }}
    </p>
    <template v-if="status?.enabled">
      <dl class="grid gap-4 sm:grid-cols-2">
        <div class="rounded-2xl border border-border-secondary bg-bg-secondary-40 p-5 sm:p-6">
          <dt class="text-xs font-medium text-text-tertiary">{{ locale.current }}</dt>
          <dd class="mt-2 break-all text-xl font-bold text-text-primary">{{ status.current }}</dd>
        </div>
        <div class="rounded-2xl border border-border-secondary bg-bg-secondary-40 p-5 sm:p-6">
          <dt class="text-xs font-medium text-text-tertiary">{{ locale.previous }}</dt>
          <dd class="mt-2 break-all text-xl font-bold text-text-primary">{{ status.previous || locale.none }}</dd>
        </div>
      </dl>

      <section class="space-y-4 rounded-2xl border border-border-secondary bg-bg-secondary-40 p-5 sm:p-6">
        <p class="text-sm text-text-tertiary">{{ locale.hint }}</p>
        <div class="flex flex-wrap items-center gap-3 rounded-xl border border-border-secondary bg-bg-tertiary p-3">
          <input
            ref="fileInput"
            hidden
            type="file"
            accept=".vhu,application/octet-stream"
            :disabled="busy"
            @change="file = $event.target.files?.[0] || null"
          />
          <button type="button" :class="secondaryButton" :disabled="busy" @click="fileInput?.click()">
            <FileText :size="16" />
            {{ locale.choose }}
          </button>
          <span v-if="file" class="min-w-0 break-all text-sm font-medium text-text-primary">{{ file.name }}</span>
        </div>
        <div class="flex flex-wrap gap-3">
          <button type="button" :class="[buttonBase, 'border-primary bg-primary text-white hover:bg-primary-hover']" :disabled="busy || !file" @click="action = 'install'">
            <Upload :size="16" />
            {{ locale.install }}
          </button>
          <button type="button" :class="secondaryButton" :disabled="busy || !status.previous" @click="action = 'rollback'">
            <RotateCcw :size="16" />
            {{ locale.rollback }}
          </button>
          <button v-if="status.status === 'succeeded'" type="button" :class="secondaryButton" :disabled="busy" @click="reload">
            {{ locale.reload }}
          </button>
        </div>
        <p v-if="status.backup" class="break-all text-xs text-text-tertiary">{{ locale.backup }} {{ status.backup }}</p>
      </section>
    </template>

    <p v-if="statusMessage" role="status" class="rounded-xl border px-4 py-3 text-sm font-medium"
      :class="error || status?.status === 'failed' ? 'border-error-20 bg-error-10 text-error' : 'border-border-secondary bg-bg-secondary-40 text-text-secondary'">
      {{ statusMessage }}
    </p>
    <ConfirmDialog
      :show="!!action"
      :title="action === 'rollback' ? locale.rollback : locale.install"
      :message="locale.confirm"
      type="warning"
      @cancel="action = null"
      @confirm="submit"
    />
  </div>
</template>

<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { FileText, RefreshCw, RotateCcw, Upload } from '@lucide/vue'
import ConfirmDialog from '~/components/UI/ConfirmDialog.vue'
import { useAuth } from '~/composables/useAuth'
import { useServerErrors } from '~/composables/useLocaleText'
import { useLocale } from '~/utils/locale'

const auth = useAuth()
const serverErrors = useServerErrors()
const { admin } = useLocale()
const locale = computed(() => admin.value.systemUpdate)
const status = ref(null)
const file = ref(null)
const fileInput = ref(null)
const action = ref(null)
const error = ref('')
const uploading = ref(false)
const pending = ref(null)
const busy = computed(() => uploading.value || pending.value || status.value?.status === 'applying')
const buttonBase = 'inline-flex items-center justify-center gap-2 rounded-xl border px-4 py-2.5 text-sm font-bold transition-colors disabled:cursor-not-allowed disabled:opacity-50'
const secondaryButton = `${buttonBase} border-border-secondary bg-bg-tertiary text-text-primary hover:bg-bg-quaternary`
const statusMessage = computed(() => {
  if (error.value) return error.value
  if (uploading.value) return locale.value.uploading
  if (busy.value) return locale.value.applying
  const update = status.value
  if (!update?.status || update.status === 'idle') return ''
  return update.status === 'failed' && update.failure === 'backup' ? locale.value.backupFailed : locale.value[update.status]
})
let timer
let refreshInFlight = false
let unavailablePolls = 0

async function refresh() {
  if (refreshInFlight) return
  refreshInFlight = true
  try {
    const result = await $fetch('/api/admin/system-update', { ...auth.getAuthConfig(), timeout: 3500, retry: 0 })
    status.value = result
    unavailablePolls = 0
    if (pending.value && result.requestId === pending.value && result.status !== 'applying') pending.value = null
    if (error.value === locale.value.unavailable) error.value = ''
  } catch {
    unavailablePolls++
    if (!busy.value || unavailablePolls >= 30) {
      error.value = locale.value.unavailable
      pending.value = null
    }
  } finally {
    refreshInFlight = false
  }
}

async function submit() {
  const operation = action.value
  action.value = null
  if (!operation || busy.value) return
  error.value = ''
  uploading.value = true
  try {
    const config = auth.getAuthConfig()
    const body = operation === 'install' ? file.value : undefined
    const headers = new Headers(config.headers)
    if (body) headers.set('Content-Type', 'application/octet-stream')
    const result = await $fetch('/api/admin/system-update', {
      ...config, headers, body, method: 'POST', query: { action: operation }, retry: 0
    })
    pending.value = result.requestId
    if (fileInput.value) fileInput.value.value = ''
    file.value = null
  } catch (cause) {
    error.value = serverErrors.localize(cause)
  } finally {
    uploading.value = false
  }
  if (pending.value) await refresh()
}

function reload() {
  window.location.reload()
}

onMounted(() => {
  void refresh()
  timer = setInterval(() => {
    if (pending.value || status.value?.status === 'applying') void refresh()
  }, 2000)
})
onUnmounted(() => clearInterval(timer))
</script>
