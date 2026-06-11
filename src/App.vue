<template>
<Header />
<div class="container">
<Balance :total="+total" />
<IncomeExpances :income="+income" :expances="+expances" />
<TransactionList :transactions="transactions" @transactionDeleted="handleTransactionDeleted"/>
<AddTransaction @transactionSubmitted="handleTransactionSubmitted"  />
</div>
</template>

<script setup>
import Header from './components/Header.vue';
import Balance from './components/Balance.vue';
import IncomeExpances from './components/IncomeExpances.vue';
import TransactionList from './components/TransactionList.vue';
import AddTransaction from './components/AddTransaction.vue';
import { ref, computed, onMounted } from 'vue';
import { useToast } from 'vue-toastification';

const toast = useToast();

const transactions = ref([]);

onMounted(()=>{
  const savedTransactions = JSON.parse(localStorage.getItem('transactions'));
  if (savedTransactions) {
    transactions.value = savedTransactions;
  }
})

const total = computed(() =>{
  return transactions.value.reduce((acc, transaction)=>{
    return acc + transaction.amount;
  }, 0);
});

const income = computed(() =>{
  return transactions.value.filter((transaction)=>
    transaction.amount > 0).
  reduce((acc, transaction)=>{
    return acc + transaction.amount;
  }, 0).toFixed(2);
});

const expances = computed(() => {
  return Math.abs(
    transactions.value
      .filter(transaction => transaction.amount < 0)
      .reduce((acc, transaction) => acc + transaction.amount, 0)
  ).toFixed(2);
});

const handleTransactionSubmitted = (transactionData) => {
  transactions.value.push({
    id: generateUniqueId(),
    text: transactionData.text,
    amount: Number(transactionData.amount)
  });

  saveToLocalStorage();
  toast.success('Transaction added');
};

const generateUniqueId = () => {
  return Math.floor(Math.random()*10000)
}

const handleTransactionDeleted = (id) => {
  transactions.value = transactions.value.filter((transaction)=>
transaction.id !== id);
toast.success('Transaction Deleted')
saveToLocalStorage();
}

const saveToLocalStorage = () => {
  localStorage.setItem('transactions', JSON.stringify(transactions.value))
}
</script>
