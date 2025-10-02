<template>
  <div style="padding: 20px; font-family: sans-serif;">
    <div style="display: flex; gap: 10px; margin-bottom: 10px;">
      <input type="number" placeholder="Цена" v-model.number="state.price" @input="onInputChange('price')" />
      <input type="number" placeholder="Кол-во" v-model.number="state.qty" @input="onInputChange('qty')" />
      <input type="number" placeholder="Сумма" v-model.number="state.amount" @input="onInputChange('amount')" />
      <button @click="onSubmit" :disabled="loading">{{ loading ? 'Отправка...' : 'Отправить' }}</button>
    </div>

    <div style="margin-bottom: 10px;">
      <span>Цена: {{ state.price }}</span> |
      <span>Кол-во: {{ state.qty }}</span> |
      <span>Сумма: {{ state.amount }}</span> |
      <span>LocalStorage: {{ localStorageData }}</span>
    </div>

    <div style="border: 1px solid #ccc; padding: 10px; height: 300px; overflow-y: auto;">
      <div v-for="(event, index) in events" :key="index" style="margin-bottom: 5px;">
        {{ event }}
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref, onMounted } from 'vue';
import { debounce } from 'lodash';

interface StorageData {
  counter: number;
  price: number;
  qty: number;
  amount: number;
}

const state = reactive({
  price: 0,
  qty: 0,
  amount: 0
});

const events = ref<string[]>([]);
const loading = ref(false);
const localStorageData = ref<string>('{}');
const counter = ref<number>(0);
const lastChangedField = ref<'price' | 'qty' | 'amount'>('price');

onMounted(() => {
  const data = localStorage.getItem('vue-test-task');
  if (data) {
    const parsed: StorageData = JSON.parse(data);
    state.price = parsed.price;
    state.qty = parsed.qty;
    state.amount = parsed.amount;
    counter.value = parsed.counter;
    localStorageData.value = JSON.stringify(parsed);
  }
});

const recalc = () => {
  if (lastChangedField.value === 'price') {
    state.amount = state.price * state.qty;
  } else if (lastChangedField.value === 'qty') {
    state.amount = state.price * state.qty;
  } else if (lastChangedField.value === 'amount') {
    if (state.qty !== 0) state.price = state.amount / state.qty;
  }
};

const debouncedRecalc = debounce(recalc, 300);

const onInputChange = (field: 'price' | 'qty' | 'amount') => {
  lastChangedField.value = field;
  events.value.unshift(
    `Изменено поле ${field}: ${
      field === 'price' ? state.price : field === 'qty' ? state.qty : state.amount
    }`
  );
  debouncedRecalc();
};

const saveToLocalStorage = (success: boolean) => {
  const data: StorageData = {
    counter: counter.value,
    price: state.price,
    qty: state.qty,
    amount: state.amount
  };
  if (success) {
    localStorage.setItem('vue-test-task', JSON.stringify(data));
    localStorageData.value = JSON.stringify(data);
  }
};

const onSubmit = () => {
  debouncedRecalc.flush();
  loading.value = true;
  counter.value += 1;

  const snapshot: StorageData = {
    counter: counter.value,
    price: state.price,
    qty: state.qty,
    amount: state.amount
  };

  events.value.unshift(`Нажата кнопка отправки: ${JSON.stringify(snapshot)}`);

  setTimeout(() => {
    const success = state.amount % 2 === 0;
    saveToLocalStorage(success);
    events.value.unshift(
      `Ответ от backend: ${JSON.stringify({
        success,
        sent: snapshot,
        localStorage: JSON.parse(localStorage.getItem('vue-test-task') || '{}')
      })}`
    );
    loading.value = false;
  }, 1000);
};
</script>
