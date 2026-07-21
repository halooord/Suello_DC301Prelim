<script setup>
import {ref, comupted} from 'vue'

const patientName = ref("Harold Suello")
const patientID = ref('3245')
const room = ref('304')
const doctor = ref('DR. Kwakkwak')

const medicines = ref([
    "Biogesic",
    "Cetirizine",
    "Neozep",
    "Amoxicillin",
    "Loratadine"
])
</script>

<template>
    <div>
        <h2>Name of Patient: {{ patientName }}</h2>
        <h2>Patient ID: {{ patientID }}</h2>
        <h2>Room: {{ room }}</h2>
        <h2>Doctor: {{ doctor }}</h2>
    </div>

    <li v-for="medicine in medicines" :key="medicine">
        {{ medicine }}
    </li>
</template>