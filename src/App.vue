<script setup lang="ts">
import { defineAsyncComponent, nextTick, onMounted, shallowRef } from 'vue'
import Head from '~/components/Head.vue'
import Style from '~/components/Style.vue'
import Logo from '~/components/Logo.vue'

const ComingSoon = defineAsyncComponent(() => import('~/components/ComingSoon.vue'))

const styleLoaded = shallowRef(false)
const uiReady = shallowRef(false)
const eventToListen = ['click', 'keydown', 'mousemove', 'touchstart'] // , 'scroll', 'mouseover'

const initLazy = async () => {
  // console.log(event?.type)
  eventToListen.forEach(evt => window.removeEventListener(evt, initLazy))
  await nextTick()
  uiReady.value = true
}

const styleReady = async () => {
  // console.log('styleReady')
  await nextTick()
  styleLoaded.value = true
}

onMounted(() => {
  eventToListen.forEach(evt => window.addEventListener(evt, initLazy))
})
</script>

<template>
  <Head />

  <div id="svgLogo">
    <Logo />
  </div>
  <div id="comingSoon" title="Coming Soon">
    <a title="Get to know us" target="_blank" href="http://drive.google.com/file/d/11dwdYs0gdlLVrJB1aLGOxDFJ6Ayh6Pr_/view?usp=drive_link">
      <ComingSoon v-if="styleLoaded && uiReady" />
    </a>
  </div>

  <Style @ready="styleReady" />
</template>

<style lang="scss">
// vue transition
// .up-enter-active {
//   transition: .8s ease-out, opacity .6s ease-in;
// }

.right-enter-active {
  transition: .8s ease-out, opacity .6s ease-in;
}

.v-enter-active {
  transition: .4s ease-out, opacity .6s ease-in;
}

// .up-enter-from,
// .up-leave-to,
.right-enter-from,
.right-leave-to,
.v-enter-from,
.v-leave-to {
  opacity: 0;
}

.v-enter-from {
  transform: translate3d(9px, 0, 0);
}

// .up-enter-from {
//   transform: translate3d(0, 1rem, 0);
// }

.right-enter-from {
  transform: translate3d(-1rem, 0, 0);
}

// end vue transition
</style>
