<script setup>
defineProps({
  id: String,
  modelValue: [String, Number],
})

const model = defineModel();
</script>

<script>
export default {
  inheritAttrs: false
}
</script>

<template>
  <div class="relative">
    <input
        :id="id"
        type="number"
        step="0.01"
        v-model="model"
        placeholder="0"
        class="bg-grey-50 placeholder:text-grey-300 px-4 w-full py-2 rounded text-custom-green-900 font-bold text-2xl text-right focus:outline-none focus:ring-2 focus:ring-custom-green-400"
        v-bind="$attrs"
    >
    <slot/>
  </div>
</template>
