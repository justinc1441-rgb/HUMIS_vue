<script setup>
const props = defineProps({
  theirInfo: {
    type: Object,
    required: true
  }
})
</script>

<template>

  <p class="faculty-contact-card">
    <span class="name">{{ props.theirInfo.fName }} {{ props.theirInfo.lName }}</span>
    <span class="title"> {{ props.theirInfo.title }}</span>
    <span class="address">{{ props.theirInfo.address }}</span>
    <span class="phone">{{ props.theirInfo.phoneNumber }}</span>
    <span class="email">{{ props.theirInfo.email }}</span>
  </p>

</template>

<style scoped>
p.faculty-contact-card {
  span {
    display: block;

    &.name {
      font-size: 105%;
      font-weight: bold;
    }
  }
}
</style>