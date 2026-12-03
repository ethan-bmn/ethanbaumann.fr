<script setup lang="ts">
import logo from '~/assets/img/EB_LOGO_SOURCE.svg'

const host = useTemplateRef('host')
const ready = ref(false)
const loading = ref(true)
let destroyed = false
let dispose: (() => void) | undefined
let desktopQuery: MediaQueryList | undefined
let sceneVersion = 0

async function enableScene() {
  const query = desktopQuery
  if (dispose || !query?.matches) return
  const version = ++sceneVersion
  loading.value = true

  try {
    const { createLogoScene } = await import('~/utils/logo-scene')
    if (destroyed || version !== sceneVersion || !query.matches || !host.value) return
    const cleanup = await createLogoScene(host.value, value => {
      if (!destroyed && version === sceneVersion) {
        ready.value = value
        loading.value = false
      }
    })
    if (destroyed || version !== sceneVersion || !query.matches) cleanup()
    else dispose = cleanup
  } catch {
    // Keep the original artwork when WebGL or the model cannot load.
    if (version === sceneVersion) {
      ready.value = false
      loading.value = false
    }
  }
}

function updateScene() {
  if (desktopQuery?.matches) {
    void enableScene()
    return
  }

  sceneVersion++
  dispose?.()
  dispose = undefined
  ready.value = false
  loading.value = false
}

onMounted(() => {
  desktopQuery = matchMedia('(min-width: 701px)')
  desktopQuery.addEventListener('change', updateScene)
  updateScene()
})

onBeforeUnmount(() => {
  destroyed = true
  sceneVersion++
  desktopQuery?.removeEventListener('change', updateScene)
  dispose?.()
})
</script>

<template>
  <div ref="host" class="logo-model" :data-ready="ready ? '' : undefined" :data-loading="loading ? '' : undefined">
    <img :src="logo" alt="" width="4356" height="4789" class="logo" fetchpriority="high">
    <!-- Match the model's opening pose before its client bundle has loaded. -->
    <svg class="logo-opening" viewBox="0 0 4356 4789" aria-hidden="true" focusable="false">
      <path transform="translate(1648.10125 1785.65945) scale(308.87086)" d="M-1-1H4V0H0V1H4V2H0V3H4V4H-1Z" fill="white" />
    </svg>
  </div>
</template>

<style scoped>
.logo-model { position: relative; aspect-ratio: 4356 / 4789; }
.logo { width: 100%; height: 100%; }
.logo-opening { position: absolute; inset: 0; display: none; width: 100%; height: 100%; }
.logo-model :deep(canvas) { position: absolute; inset: 0; display: block; width: 100%; height: 100%; opacity: 0; pointer-events: none; }
.logo-model[data-ready] :deep(canvas) { opacity: 1; }
.logo-model[data-ready] .logo { visibility: hidden; }

@keyframes mobile-logo-reveal {
  0% { opacity: 0; clip-path: inset(0 100% 0 0); transform: translateX(-8%) scale(.94); }
  65% { opacity: 1; clip-path: inset(0); transform: translateX(0) scale(1.035); }
  100% { opacity: 1; clip-path: inset(0); transform: translateX(0) scale(1); }
}

@media (max-width: 700px) and (scripting: enabled) and (prefers-reduced-motion: no-preference) {
  .logo { animation: mobile-logo-reveal 1.35s cubic-bezier(.22, 1, .36, 1) both; }
}

@media (min-width: 701px) and (scripting: enabled) and (prefers-reduced-motion: no-preference) {
  .logo-model[data-loading] .logo { visibility: hidden; }
  .logo-model[data-loading] .logo-opening { display: block; }
}
</style>
