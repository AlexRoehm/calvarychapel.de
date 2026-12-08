<template>
  <div class="z-20 bg-accent text-light flex justify-between px-4 sm:px-30 py-8 text-xs sm:text-sm">
    <div class="text-nowrap">
      &copy; Calvary Chapel Deutschland e.V., {{ year }}
  </div>
  <div class="w-full"></div>
    <NuxtLink class="pl-12 text-nowrap" :to="localePath('/impressum')">
        {{ $t('imprint') }}
    </NuxtLink>
    <NuxtLink class="pl-12 text-nowrap" :to="localePath('/datenschutz')">
        {{ $t('privacy') }}
    </NuxtLink>
  
  </div>
</template>

<script lang="ts" setup>
const year = ref(2025)
const localePath = useLocalePath()

onMounted(() => {
  var now = new Date()
  year.value = now.getFullYear()
})
</script>SWqqV324qYKjKMxf#JaE