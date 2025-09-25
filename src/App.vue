<script setup lang="ts">
import GeneralInfo from '@/components/GeneralInfo.vue'
import GlobalInfo from '@/components/GlobalInfo.vue'
import type { CharacterGeneralInfo } from '@/types/CharacterGeneralInfo.i.ts'

const generalData: CharacterGeneralInfo = {
  image:
    'https://external-preview.redd.it/4mF9zvZ6Yqn8-pO3CJGKMMUcQNUYo7iQ0QM7Jr97_Wg.jpg?width=640&crop=smart&auto=webp&s=7750ff3512b55e50872a47110029c3324a1f881b',
  infoItems: [
    {
      type: 'Name',
      value: 'SpongeBob SquarePants',
    },
    {
      type: 'Age',
      value: '26',
    },
    {
      type: 'Sex',
      value: 'Male',
    },
    {
      type: 'Skin color',
      value: 'Yellow 🟨',
    },
    {
      type: 'Eyes color',
      value: 'Blue 🔵',
    },
    {
      type: 'Driver License Class',
      value: 'S',
    },
  ],
}

const globalData = {
  biography:
    'SpongeBob SquarePants (born July 14, 1986[13]) is the titular main protagonist of the animated series of the same name. He was designed by show creator and former marine biologist, the late Stephen Hillenburg. Stephen Hillenburg based SpongeBob on Bob the Sponge, a character he had created for his educational book The Intertidal Zone in 1984.\n' +
    "Bikini Bottom. He works as a fry cook at the Krusty Krab, a job in which he is exceptionally skilled at and enjoys thoroughly. He attends Mrs. Puff's Boating School, and his greatest dream in life is to receive his boating license. Unfortunately, he tenses up whenever he has to drive a boatmobile, and he drives recklessly by speeding, crashing into buildings, etc. which causes him to fail every time. SpongeBob is very good-natured and loves to hang out with his best friend, Patrick. His teacher is Mrs.\n" +
    'Puff and his boss is Mr. Krabs.\n' +
    'Like real sea sponges, SpongeBob has the ability to filter-feed (as shown in "I Had an Accident") and reproduce by budding (in "Naughty Nautical Neighbors"). In The SpongeBob Musical, SpongeBob\'s exact species of sea sponge is identified: Aplysina fistularis, a yellow sea sponge that is commonly found in open waters. [14]\n' +
    'SpongeBob appears in most episodes of the series, beginning with the series\' debut episode, "Help Wanted." He is voiced by Tom Kenny, who is married to Karen\n' +
    "Plankton's voice actress, Jill Talley.",
  catchphrases: ["I'm ready!", 'Order up', 'Aye-aye, captain!', 'Barnacles', 'Tartar sauce'],
}
</script>

<template>
  <div id="app-wrapper">
    <h1>Character information</h1>
    <GeneralInfo :image="generalData.image" :info-items="generalData.infoItems"></GeneralInfo>
    <GlobalInfo
      :biography="globalData.biography"
      :catchphrases="globalData.catchphrases"
    ></GlobalInfo>
  </div>
</template>

<style scoped>
h1 {
  margin: 0;
  padding: 0.5rem;
  text-align: center;
  border-bottom: 2px solid black;
  width: 100%;
  background-color: rgb(254 235 204);
}

#app-wrapper {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  gap: 1rem;
  align-items: center;
  height: 100%;
  background: rgb(250 218 180);
}
</style>
