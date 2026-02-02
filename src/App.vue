<script setup>
import Logo from "@/components/Logo.vue";
import Form from "@/components/Form.vue";
import TipCard from "@/components/tip-card.vue";
import {ref, computed} from "vue";

const bill = ref('');
const tip = ref(0);
const customTip = ref('');
const people = ref('');
const selectedTipId = ref(null);

function selectedTip(tipPercent) {
  tip.value = tipPercent.percent;
  selectedTipId.value = tipPercent.id;
  customTip.value = '';
}

function onCustomTipChange() {
  selectedTipId.value = null;
  tip.value = parseFloat(customTip.value) || 0;
}

const tipPerPerson = computed(() => {
  const billVal = parseFloat(bill.value) || 0;
  const peopleVal = parseInt(people.value) || 0;
  const tipVal = tip.value;

  if (peopleVal <= 0) return 0;

  const totalTip = (billVal * tipVal) / 100;
  return totalTip / peopleVal;
});

const totalPerPerson = computed(() => {
  const billVal = parseFloat(bill.value) || 0;
  const peopleVal = parseInt(people.value) || 0;
  const tipAmountPerPerson = tipPerPerson.value;

  if (peopleVal <= 0) return 0;

  const billPerPerson = billVal / peopleVal;
  return billPerPerson + tipAmountPerPerson;
});

function reset() {
  bill.value = '';
  tip.value = 0;
  customTip.value = '';
  people.value = '';
  selectedTipId.value = null;
}

</script>

<template>
  <div class="grid">
    <header class="grid place-items-center py-14 md:py-6 lg:py-20">
      <Logo/>
    </header>
    <main
        class=" grid space-y-8 bg-white rounded-t-3xl px-6 py-8 md:max-w-152 md:mx-auto md:max-h-800 md:rounded-3xl md:px-20 md:py-12 lg:grid-cols-2 lg:grid-rows-1 lg:max-h-120.25 lg:min-w-230 lg:p-8 lg:gap-12"
    >
      <Form
          v-model:bill="bill"
          v-model:people="people"
          v-model:customTip="customTip"
          :tip="tip"
          :selectedTipId="selectedTipId"
          @selectTip="selectedTip"
          @customTipChange="onCustomTipChange"
      />
      <TipCard
          :tip-per-person="tipPerPerson"
          :total-per-person="totalPerPerson"
          @reset="reset"
      />
    </main>
  </div>
</template>

