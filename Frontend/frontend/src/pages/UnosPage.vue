<template>
    <div class="q-pa-md">
        <div class="q-gutter-md" style="max-width: 300px">
            <q-input v-model="ime" label="Ime" />
            <q-input v-model="prezime" label="Prezime" />
        </div>
    </div>
    <div class="q-pa-md q-gutter-sm">
        <q-btn color="white" text-color="black" label="Spremi" @click="spremiIme()"/>
    </div>
    <p></p>
</template>
<script setup>
import { ref } from 'vue';
const ime = ref("")
const prezime = ref("")
function spremiIme(){
    console.log(ime.value+" "+prezime.value)
}
</script>