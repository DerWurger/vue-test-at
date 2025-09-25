<script setup lang="ts">
const props = defineProps<{
  biography: string
  catchphrases: string[]
}>()
</script>

<template>
  <div id="wrapper">
    <section class="left-side side">
      <h2>Biography</h2>
      <div style="padding: 1rem">{{ props.biography }}</div>
    </section>
    <section class="right-side side">
      <h2>Catchphrases</h2>
      <ul style="padding: 1rem">
        <li v-for="phrase in props.catchphrases">{{ phrase }}</li>
      </ul>
    </section>
  </div>
</template>

<style scoped>
#wrapper {
  display: flex;

  width: 100%;
}

.left-side {
  width: 70%;
}

.right-side {
  width: 30%;
}

.side {
  border: 2px solid black;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: center;
}

.side h2 {
  font-style: italic;
  background-color: rgb(254 235 204);
  border-bottom: 2px solid black;
  width: 100%;
  text-align: center;
  margin: 0;
}

.side ul {
  list-style-type: none;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.side ul li {
  background-color: rgb(254 235 204);
  border-radius: 1rem;
  box-shadow: 2px 2px 4px 4px black;
  text-align: center;
  padding: 0.25rem;
}
</style>
