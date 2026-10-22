<script setup>
/* All js lives here */

import {ref} from "vue";

const name = ref('Justin')
const numORows = ref(10)
const numOfCols = ref(10)
</script>


<template>
  <section class="container">

  <h1>My multiplication table playground</h1>

  <h2 v-if="name">Welcome {{ name }}!</h2>
  <h2 v-else>Please tell us your name</h2>

  <div class="input">
  Name: <input type="text" v-model="name"/>


  How many rows do you want?
  <input type="number" v-model.number="numORows"/>



  How many columns do you want?
  <input type="number" v-model.number="numOfCols"/>
    </div>


  <table>

    <tr v-for="row in numORows">

      <td v-for="col in numOfCols">


        {{ row * col }}



      </td>
</section>
    </tr>

  </table>

</template>


<style scoped>
section.container {
  border: 10px solid black;
}

div.inputs {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

table {
  border: 4px solid black;
  tr {
    td {
      border: 1px dotted red;
    }
  }
}
</style>