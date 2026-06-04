<template>
  <div class="p-6">
    <h1 class="text-xl font-bold mb-4">Students Score</h1>

    <table class="w-full border border-gray-300">
      <thead class="bg-gray-100">
        <tr>
          <th class="border px-4 py-2">Student</th>
          <th class="border px-4 py-2">Python</th>
          <th class="border px-4 py-2">English</th>
          <th class="border px-4 py-2">PL</th>
          <th class="border px-4 py-2">Logic</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="recode in scoreRecords" :key="recode.student" class = "hover:bg-gray-50">

          <td class="border px-4 py-2 font-medium">{{ recode.student }}</td>
          <td v-for="item in recode.score" :key = "item.score"  class="border px-4 py-2 text-center">{{ item.score}}</td>
        </tr>

      </tbody>

    </table>
  </div>
</template>

<script setup>
import { ref } from 'vue';
const scoreRecords =[
  {
    student: "him", score: [
      { subject: "Python", score: 95 },
      { subject: "English", score: 55 },
      { subject: "PL", score: 90 },
      { subject: "Logic", score: 80 }
    ]
  },
  {
    student: "yon", score: [
      { subject: "Python", score: 95 },
      { subject: "English", score: 55 },
      { subject: "PL", score: 90 },
      { subject: "Logic", score: 80 }
    ]
  },
  {
    student: "rady", score: [
      { subject: "Python", score: 95 },
      { subject: "English", score: 55 },
      { subject: "PL", score: 90 },
      { subject: "Logic", score: 80 }
    ]
  },

]

</script>

