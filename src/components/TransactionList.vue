<template>
    <h3>History</h3>
    <ul id="list" class="list">
        <li v-for="transaction in transactions" :key="transaction.id">
            {{ transaction.text }} <span>${{ transaction.amount }}</span>
            <button @click="deleteExpence(transaction.id)" class="delete-btn">x</button>
        </li>
    </ul>
</template>

<script setup>
import { defineProps } from 'vue';
const props = defineProps({
    transactions: {
        type: Array,
        required: true,
    }
});
const emit = defineEmits(['transactionDeleted']);
const deleteExpence = (id) => {
    emit('transactionDeleted', id);
}
</script>