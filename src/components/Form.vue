<script setup>

import InputIcon from "@/components/input-icon.vue";
import DollarIcon from "@/components/icons/dollar-icon.vue";
import TipButton from "@/components/tip-button.vue";
import PersonIcon from "@/components/icons/person-icon.vue";

const props = defineProps({
  bill: [String, Number],
  tip: Number,
  customTip: [String, Number],
  people: [String, Number],
  selectedTipId: [Number, null]
});

const emit = defineEmits(['update:bill', 'update:people', 'update:customTip', 'selectTip', 'customTipChange']);

const tipsByPercent = [
  {
    id: 1,
    percent: 5
  },
  {
    id: 2,
    percent: 10
  },
  {
    id: 3,
    percent: 15
  },
  {
    id: 4,
    percent: 25
  },
  {
    id: 5,
    percent: 50
  }
];

const onBillInput = (value) => {
  emit('update:bill', value);
};

const onPeopleInput = (value) => {
  emit('update:people', value);
};

const onCustomTipInput = (event) => {
  emit('update:customTip', event.target.value);
  emit('customTipChange');
};

</script>

<template>

  <form action="" class="px-4 space-y-8" @submit.prevent>
    <div class="space-y-2 grid">
      <label for="bill" class="text-grey-500 font-bold leading-6 tracking-normal">Bill</label>
      <InputIcon id="bill" :model-value="bill" @update:model-value="onBillInput">
        <DollarIcon class="absolute left-4 top-1/2 -translate-1/2 transform pointer-events-none  "/>
      </InputIcon>
    </div>

    <div class="space-y-2">
      <p class="font-bold text-grey-500 leading-6 tracking-normal">Select Tip %</p>

      <div class="grid grid-cols-2 gap-4 lg:grid-cols-3">
        <TipButton
            v-for="tipObj in tipsByPercent"
            :tipObj="tipObj"
            :key="tipObj.id"
            :isSelected="selectedTipId === tipObj.id"
            @selectTip="emit('selectTip', tipObj)"
        />
        <input
            type="number"
            placeholder="Custom"
            :value="customTip"
            @input="onCustomTipInput"
            class="bg-grey-50 px-4 w-full py-2 rounded text-custom-green-900 font-bold placeholder:text-center placeholder:text-grey-550 text-2xl focus:outline-none focus:ring-2 focus:ring-custom-green-400 lg:text-lg"
        >
      </div>
    </div>

    <div class="space-y-2 grid">
      <div class="flex justify-between items-center">
        <label for="people" class="text-grey-500 font-bold leading-6 tracking-normal">Number of People</label>
        <span v-if="people === '0'" class="text-orange-600 font-bold text-sm">Can't be zero</span>
      </div>
      <InputIcon
          id="people"
          :model-value="people"
          @update:model-value="onPeopleInput"
          :class="{'ring-2 ring-orange-600': people === '0'}"
      >
        <PersonIcon class="absolute left-4 top-1/2 -translate-1/2 transform pointer-events-none"/>
      </InputIcon>
    </div>

  </form>

</template>
