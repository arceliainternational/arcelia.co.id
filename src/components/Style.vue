<script setup lang="ts">
import { nextTick, onMounted, shallowRef } from 'vue'

const emit = defineEmits(['ready'])
const data = shallowRef('')

onMounted(async () => {
    data.value = 'style'
    await nextTick()
    emit('ready')
})
</script>

<template>
    <meta :data-element="data" />
</template>

<style lang="scss">
@import "./../style";
</style>
