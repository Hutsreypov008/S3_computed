<template>
  <div class="min-h-screen bg-gray-100 p-6">
    <div class="max-w-5xl mx-auto">

      <!-- Header -->
      <h1 class="text-3xl font-bold text-gray-800 mb-6">
        Personal Finance Tracker
      </h1>

      <!-- Form -->
      <div class="bg-white p-4 rounded-lg shadow mb-6">
        <div class="grid md:grid-cols-5 gap-3">

          <input
            v-model="form.desc"
            type="text"
            placeholder="Description"
            class="w-full px-3 py-2 border rounded-lg bg-gray-50"
          />

          <input
            v-model.number="form.amount"
            type="number"
            placeholder="Amount"
            class="w-full px-3 py-2 border rounded-lg bg-gray-50"
          />

          <select
            v-model="form.type"
            class="w-full px-3 py-2 border rounded-lg bg-gray-50"
          >
            <option value="income">Income</option>
            <option value="expense">Expense</option>
          </select>

          <input
            v-model="form.date"
            type="date"
            class="w-full px-3 py-2 border rounded-lg bg-gray-50"
          />

          <button
            @click="addTransaction"
            class="bg-blue-600 text-white rounded-lg px-4 py-2 hover:bg-blue-700"
          >
            Add
          </button>

        </div>
      </div>

      <!-- Summary Cards -->
      <div class="grid md:grid-cols-3 gap-4 mb-6">

        <div class="bg-white p-4 rounded-lg shadow">
          <p class="text-gray-500">Total Income</p>
          <h2 class="text-green-600 font-bold text-xl">
            ${{ totalIncome }}
          </h2>
        </div>

        <div class="bg-white p-4 rounded-lg shadow">
          <p class="text-gray-500">Total Expenses</p>
          <h2 class="text-red-600 font-bold text-xl">
            ${{ totalExpenses }}
          </h2>
        </div>

        <div class="bg-white p-4 rounded-lg shadow">
          <p class="text-gray-500">Balance</p>
          <h2
            class="font-bold text-xl"
            :class="balance >= 0 ? 'text-blue-600' : 'text-red-600'"
          >
            ${{ balance }}
          </h2>
        </div>

      </div>

      <!-- Filter -->
      <div class="flex justify-between mb-4">

        <select
          v-model="filterType"
          class="px-3 py-2 border rounded-lg bg-white"
        >
          <option value="all">All</option>
          <option value="income">Income</option>
          <option value="expense">Expense</option>
        </select>

        <button
          @click="clearAll"
          class="bg-red-500 text-white px-4 py-2 rounded-lg hover:bg-red-600"
        >
          Clear All
        </button>

      </div>

      <!-- Table -->
      <div class="bg-white rounded-lg shadow overflow-hidden">

        <table class="w-full text-left">

          <thead class="bg-gray-200">
            <tr>
              <th class="p-3">Desc</th>
              <th class="p-3">Amount</th>
              <th class="p-3">Type</th>
              <th class="p-3">Date</th>
              <th class="p-3">Action</th>
            </tr>
          </thead>

          <tbody>
            <tr
              v-for="item in filteredTransactions"
              :key="item.id"
              class="border-t"
            >
              <td class="p-3">{{ item.desc }}</td>
              <td class="p-3">${{ item.amount }}</td>

              <td class="p-3">
                <span
                  :class="item.type === 'income'
                    ? 'text-green-600'
                    : 'text-red-600'"
                >
                  {{ item.type }}
                </span>
              </td>

              <td class="p-3">{{ item.date }}</td>

              <td class="p-3">
                <button
                  @click="deleteTransaction(item.id)"
                  class="text-red-600 hover:underline"
                >
                  Delete
                </button>
              </td>
            </tr>
          </tbody>

        </table>

      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from "vue";

/* ---------------- STATE ---------------- */
const transactions = ref([]);

const form = ref({
  desc: "",
  amount: 0,
  type: "income",
  date: "",
});

const filterType = ref("all");

/* ---------------- LOAD ---------------- */
onMounted(() => {
  const saved = localStorage.getItem("transactions");
  if (saved) transactions.value = JSON.parse(saved);
});

/* ---------------- FILTER ---------------- */
const filteredTransactions = computed(() => {
  if (filterType.value === "all") return transactions.value;
  return transactions.value.filter(t => t.type === filterType.value);
});

/* ---------------- CALCULATIONS ---------------- */
const totalIncome = computed(() =>
  transactions.value
    .filter(t => t.type === "income")
    .reduce((sum, t) => sum + t.amount, 0)
);

const totalExpenses = computed(() =>
  transactions.value
    .filter(t => t.type === "expense")
    .reduce((sum, t) => sum + t.amount, 0)
);

const balance = computed(() => totalIncome.value - totalExpenses.value);

/* ---------------- ACTIONS ---------------- */
const addTransaction = () => {
  if (!form.value.desc || !form.value.amount || !form.value.date) return;

  transactions.value.push({
    id: Date.now(),
    ...form.value,
  });

  form.value = {
    desc: "",
    amount: 0,
    type: "income",
    date: "",
  };
};

const deleteTransaction = (id) => {
  transactions.value = transactions.value.filter(t => t.id !== id);
};

const clearAll = () => {
  transactions.value = [];
};

/* ---------------- SAVE ---------------- */
watch(transactions, (val) => {
  localStorage.setItem("transactions", JSON.stringify(val));
}, { deep: true });

</script>