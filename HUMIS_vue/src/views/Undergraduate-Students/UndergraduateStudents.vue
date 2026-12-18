<script setup>

import InnerLayout from "@/views/layouts/inner-layout.vue";
import TwoColumnLayout from "@/views/layouts/TwoColumnLayout.vue";
import UndergraduateNav from "@/views/Undergraduate-Students/UndergraduateNav.vue";
</script>

<template>

  <inner-layout>

    <h1>Undergraduate Students</h1>

    <two-column-layout>
      <template #left-top>
        <undergraduate-nav/>
      </template>

      <template #right-side>
        <p></p>
        <router-view/>
      </template>

    </two-column-layout>

  </inner-layout>

</template>

<style scoped>
h1 {
  text-align: center;
  font-size: 24px;
}
</style>