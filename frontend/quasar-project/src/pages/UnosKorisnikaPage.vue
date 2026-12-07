<template>
  <q-page>
    <h4>Unos podataka</h4>

    <q-input v-model="ime" label="Ime" />
    <q-input v-model="prezime" label="Prezime" />

    <q-btn label="Spremi" @click="spremi" />
  </q-page>
</template>

<script>
import { ref } from 'vue'

export default {
  setup() {
    const ime = ref('')
    const prezime = ref('')

    function spremi() {
      console.log(ime.value)
      console.log(prezime.value)
    }

    return {
      ime,
      prezime,
      spremi
    }
  }
}
</script>
