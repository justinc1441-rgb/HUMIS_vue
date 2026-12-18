<script setup>

</script>

<template>
  <section class="undergraduateAd-nav">
    <h4>Undergraduate Students</h4>

    <div class="links">
      <a href="#">Advising</a>
      <a href="#">Requirements</a>
      <a href="#">Scholarships</a>
      <a href="#">Graduation</a>
      <a href="#">Handbook</a>
      <a href="#">Student Organizations</a>
      <a href="#">FAQ</a>
      <a href="#">Forms</a>
    </div>
  </section>
</template>

<style scoped>
section.undergraduateAd-nav {

  div.links {
    display: flex;
    flex-direction: column;
    font-size: 0.75rem;
    gap: 4px;

    a {
      color: var(--black);
      text-decoration: none;

      &:hover {
        text-decoration: underline;
      }
    }
  }
}
</style>