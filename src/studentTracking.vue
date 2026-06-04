<template>
    <div>
        <h1>Students Score Management</h1>
        <p>The total of average: {{ average }}</p>
        <p>The highest score in the array: {{ highest }}</p>
        <p>The lowest score in the array: {{ lowest }}</p>
        <p>The Students's grade: {{ grade }}</p>
        <p>Exam Status: {{ status }}</p>
        <p> Summary : {{ summary }} </p>
    </div>
</template>

<script setup>

import {ref, computed} from 'vue';
const studentName = ref('Sreypov');
const scores = ref([68, 56, 68, 89, 80]);
const passMark = ref(50);

const average = computed(() => {
    let total = 0
    for (let score of scores.value) {
        total += score
    }
    return total / scores.value.length
})

const highest = computed(() => {
  let max = scores.value[0]
  for (let score of scores.value) {
    if (score > max) {
      max = score
    }
  }
  return max;
})

const lowest = computed(() => {
  let min = scores.value[0]
  for (let score of scores.value) {
    if (score < min) {
      min = score
    }
  }
  return min
})

const grade = computed(() => {
  if (average.value >= 90) {
    return 'A'
  }
    else if (average.value >= 80) {
    return 'B'
  } 
    else if (average.value >= 70) {
    return 'C'
  } 
    else if (average.value >= 60) {
    return 'D'
  }
   else {
    return 'F'
  }
})

const status = computed(() => {
  if (average.value >= passMark.value) {
    return 'PASSING'
  } else {
    return 'FAILING'
  }
})
const summary = computed(() => {
    return `${studentName.value} | Avg: ${average.value.toFixed(2)} | Grade: ${grade.value} | ${status.value}`
})

   

</script>
