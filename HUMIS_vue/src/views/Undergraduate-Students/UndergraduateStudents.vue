<script setup>

import InnerLayout from "@/views/layouts/inner-layout.vue";
import TwoColumnLayout from "@/views/layouts/TwoColumnLayout.vue";
</script>

<template>

  <inner-layout>

    <h1>Undergraduate Students</h1>

    <two-column-layout>
      <template #left-top>
        UG
      </template>

      <template #right-side>
        History lies at the center of a liberal arts education. History
        courses convey our collective knowledge of the human past
        and emphasize written and oral skills, analysis and critical
        thinking, and the ability to assess conflicting interpretations.
        These skills prepare students for the responsibilities of
        citizenship and cultivate an awareness of the complexities
        of life. History provides valuable preparation for careers
        in university and college teaching and research, primary
        and secondary education, law, government, public service,
        journalism, libraries and museums, international business,
        and medicine.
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