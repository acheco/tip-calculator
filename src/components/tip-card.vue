<script setup>
defineProps(['tipPerPerson', 'totalPerPerson'])
</script>

<template>
  <div class="bg-custom-green-900 rounded-2xl p-6 lg:px-8 lg:grid lg:content-between lg:py-8">
    <div class="grid grid-rows-2 gap-4 pb-8 lg:gap-8">
      <div class="grid grid-cols-2 gap-4">
        <div>
          <p class="leading-6 font-bold text-white">Tip Amount</p>
          <p class="text-[13px] leading-3 text-grey-400 font-bold">/ person</p>
        </div>

        <div class="flex items-center justify-end">
          <span class="text-custom-green-400 text-[32px] lg:text-5xl font-bold">${{ tipPerPerson.toFixed(2) }}</span>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-4">
        <div>
          <p class="leading-6 font-bold text-white">Total</p>
          <p class="text-[13px] leading-3 text-grey-400 font-bold">/ person</p>
        </div>

        <div class="flex items-center justify-end">
          <span class="text-custom-green-400 text-[32px] lg:text-5xl font-bold">${{ totalPerPerson.toFixed(2) }}</span>
        </div>
      </div>
    </div>

    <button
        @click="$emit('reset')"
        class="w-full bg-custom-green-400 px-8 py-3 rounded text-xl font-bold leading-6 text-custom-green-900"
    >
      RESET
    </button>
  </div>
</template>

<style scoped>

</style>