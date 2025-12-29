<template>
  <h1>You did it!123</h1>
  <div>
    姓名：<input v-model="userName" /> {{ userName }} <br />
    数据双向绑定可以说是整个Vue的核⼼。例如，我们可以⽤数据双向绑定实现⼀些更为复杂的表单。
    薪⽔：<input type="number" v-model="salary" /> <button @click="addSalary">薪⽔加
      1000</button> {{ salary }}
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
const userName = ref('李泽城')
const salary = ref(100)
const addSalary = () => {
  salary.value += 1000
}

</script>

<style scoped></style>
