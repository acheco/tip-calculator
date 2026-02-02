<script setup>

defineProps(['tipObj', 'isSelected'])

</script>

<template>
  <div
      @click="$emit('selectTip')"
      :class="[
          'text-center px-4 py-2 font-bold  rounded-md text-2xl leading-7.5',
          isSelected
          ? 'bg-custom-green-400 text-custom-green-900'
          : 'bg-custom-green-900 text-white'
      ]">
    {{ tipObj.percent }}%
  </div>
</template>
