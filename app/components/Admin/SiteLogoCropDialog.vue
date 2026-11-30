<template>
  <Teleport to="body">
    <div class="fixed inset-0 z-[2000] flex items-center justify-center bg-bg-primary-80 p-4 backdrop-blur-sm" @click.self="$emit('close')">
      <section class="max-h-[90vh] w-full max-w-3xl overflow-y-auto rounded-3xl border border-border-secondary bg-bg-secondary p-5 shadow-2xl sm:p-6"
        role="dialog" aria-modal="true" aria-labelledby="site-logo-crop-title" @keydown.esc.prevent="$emit('close')">
        <h2 id="site-logo-crop-title" class="text-xl font-black text-text-primary">{{ locale.logoCropTitle }}</h2>
        <p class="mt-2 text-sm text-text-tertiary">{{ locale.logoCropHelp }}</p>
        <p v-if="error" class="mt-4 text-sm text-error" role="alert">{{ locale.siteLogoUploadInvalid }}</p>
        <div v-else class="mt-5 grid gap-4" :class="formats.length > 1 ? 'sm:grid-cols-2' : ''">
          <div v-for="format in formats" :key="format.key" class="min-w-0 space-y-3 rounded-xl border border-border-secondary bg-bg-tertiary p-4">
            <h3 class="text-sm font-bold text-text-primary">{{ locale[format.key] }}</h3>
            <div class="flex justify-center rounded-lg border border-border-secondary p-2" :class="format.key === 'logoDark' ? 'bg-[#203e9f]' : 'bg-[#f8fafc]'">
              <canvas :ref="element => setCanvas(format.key, element)" :width="format.width" :height="format.height"
                :aria-label="locale[format.key]" class="block h-auto max-w-full cursor-move touch-none"
                :style="{ width: format.key === 'logoSquare' ? '144px' : '100%' }"
                @pointerdown="beginDrag($event, format)" @pointermove="moveDrag($event, format)"
                @pointerup="endDrag" @pointercancel="endDrag" @lostpointercapture="endDrag" />
            </div>
            <label class="grid gap-1 text-xs font-medium text-text-secondary">
              {{ locale.logoCropZoom }}
              <input v-model.number="positions[format.key].zoom" class="w-full accent-primary" type="range" min="1" max="5" step="0.05" />
            </label>
            <label class="grid gap-1 text-xs font-medium text-text-secondary">
              {{ locale.logoCropX }}
              <input v-model.number="positions[format.key].x" class="w-full accent-primary" type="range" min="0" max="100" step="1" />
            </label>
            <label class="grid gap-1 text-xs font-medium text-text-secondary">
              {{ locale.logoCropY }}
              <input v-model.number="positions[format.key].y" class="w-full accent-primary" type="range" min="0" max="100" step="1" />
            </label>
          </div>
        </div>
        <div class="mt-5 flex flex-wrap justify-end gap-3">
          <button ref="cancelButton" type="button" class="rounded-xl bg-bg-tertiary px-4 py-2 text-sm font-bold text-text-primary hover:bg-bg-quaternary" @click="$emit('close')">
            {{ common.cancel }}
          </button>
          <button type="button" class="rounded-xl bg-primary px-4 py-2 text-sm font-bold text-white disabled:opacity-50" :disabled="!image || error" @click="apply">
            {{ locale.logoCropApply }}
          </button>
        </div>
      </section>
    </div>
  </Teleport>
</template>

<script setup>
import { computed, onMounted, reactive, ref, shallowReactive, shallowRef, watchEffect } from 'vue'
import { useLocale } from '~/utils/locale'

const props = defineProps({ source: { type: String, required: true }, mode: { type: String, required: true } })
const emit = defineEmits(['close', 'apply'])
const { siteConfig: locale, common } = useLocale()
const options = [
  { key: 'logoWide', width: 640, height: 160 },
  { key: 'logoSquare', width: 256, height: 256 },
  { key: 'logoDark', width: 640, height: 160 }
]
const formats = computed(() => options.filter(({ key }) => props.mode === 'both' ? key !== 'logoDark' : key === props.mode))
const positions = reactive({
  logoWide: { zoom: 1, x: 50, y: 50 },
  logoSquare: { zoom: 1, x: 0, y: 50 },
  logoDark: { zoom: 1, x: 50, y: 50 }
})
const image = shallowRef(null)
const canvases = shallowReactive({})
const cancelButton = ref(null)
const error = ref(false)
let drag = null

onMounted(async () => {
  cancelButton.value?.focus()
  try {
    const decoded = new Image()
    decoded.src = props.source
    await decoded.decode()
    if (!decoded.naturalWidth || !decoded.naturalHeight || decoded.naturalWidth * decoded.naturalHeight > 16_000_000) {
      error.value = true
      return
    }
    image.value = decoded
    if (decoded.naturalWidth <= decoded.naturalHeight) positions.logoSquare.x = 50
  } catch {
    error.value = true
  }
})

function setCanvas(key, element) {
  if (canvases[key] !== element) canvases[key] = element
}

function getPlacement(format) {
  const { naturalWidth, naturalHeight } = image.value
  const { zoom, x, y } = positions[format.key]
  const fit = format.key === 'logoSquare' ? Math.max : Math.min
  const scale = fit(format.width / naturalWidth, format.height / naturalHeight) * zoom
  const width = naturalWidth * scale
  const height = naturalHeight * scale
  const spaceX = format.width - width
  const spaceY = format.height - height
  return { width, height, spaceX, spaceY, left: spaceX * x / 100, top: spaceY * y / 100 }
}

function render(format, canvas) {
  const { width, height, left, top } = getPlacement(format)
  const context = canvas.getContext('2d')
  context.clearRect(0, 0, format.width, format.height)
  context.drawImage(image.value, left, top, width, height)
}

watchEffect(() => {
  if (!image.value) return
  for (const format of formats.value) {
    const canvas = canvases[format.key]
    if (canvas) render(format, canvas)
  }
})

function beginDrag(event, format) {
  if (!image.value || !event.isPrimary || event.button !== 0) return
  const canvas = event.currentTarget
  canvas.setPointerCapture(event.pointerId)
  const { x, y } = positions[format.key]
  drag = { id: event.pointerId, startX: event.clientX, startY: event.clientY, x, y }
}

function moveDrag(event, format) {
  if (drag?.id !== event.pointerId) return
  const { spaceX, spaceY } = getPlacement(format)
  const bounds = event.currentTarget.getBoundingClientRect()
  const position = positions[format.key]
  if (spaceX) position.x = Math.min(100, Math.max(0, drag.x + (event.clientX - drag.startX) / bounds.width * format.width / spaceX * 100))
  if (spaceY) position.y = Math.min(100, Math.max(0, drag.y + (event.clientY - drag.startY) / bounds.height * format.height / spaceY * 100))
}

function endDrag(event) {
  if (drag?.id === event.pointerId) drag = null
}

function apply() {
  const results = {}
  for (const format of formats.value) {
    const canvas = canvases[format.key]
    render(format, canvas)
    let data = canvas.toDataURL('image/png')
    if (data.length > 349_550) data = canvas.toDataURL('image/webp', 0.9)
    if (data.length > 349_550 || !data.startsWith('data:image/')) {
      error.value = true
      return
    }
    results[format.key] = data
  }
  emit('apply', results)
}
</script>
