<script setup lang="ts">
import type { CharacterGeneralInfo } from '@/types/CharacterGeneralInfo.i.ts'

const props = defineProps<CharacterGeneralInfo>()
</script>

<template>
  <div id="wrapper">
    <img :src="props.image" alt="spongebob" />
    <table>
      <caption>
        Personal data
      </caption>
      <thead>
        <tr>
          <th>Data type</th>
          <th>Data value</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="row in props.infoItems">
          <td>{{ row.type }}</td>
          <td>{{ row.value }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
#wrapper {
  display: flex;
  gap: 1rem;
  justify-content: center;
  align-items: center;
}

img {
  height: 250px;
}

table {
  border: 2px solid black;
  border-collapse: collapse;
}

table th,
table td {
  border: 2px solid black;
  padding: 0.5rem;
}

table th {
  background-color: rgb(254 201 128);
}

table td {
  background-color: rgb(81 108 127);
}

table td:nth-child(1) {
  color: white;
  text-align: left;
}

table td:nth-child(2) {
  color: rgb(226 203 136);
  text-align: center;
}
</style>
