<script setup>

import {ref, computed} from 'vue'

const patientName = ref("Harold Suello")
const patientID = ref('3245')
const room = ref('304')
const doctor = ref('DR. Kwakkwak')

const checkUps = ref(0)

function add(){
    checkUps.value++
}

function remove(){
    checkUps.value--
}

const medicines = ref([
    "Biogesic",
    "Cetirizine",
    "Neozep",
    "Amoxicillin",
    "Loratadine"
])

const isAdmitted = ref(false)

const listCount = computed(()=>{
    medicine.value.length
})

</script>
<template>

    <div>
        <h2>Name of Patient: {{ patientName }}</h2>
        <h2>Patient ID: {{ patientID }}</h2>
        <h2>Room: {{ room }}</h2>
        <h2>Doctor: {{ doctor }}</h2>
    </div>

    <p v-if=" checkUps >= 0">Check-Ups:{{ checkUps }}</p>
    <button @click="add">Add Checkup</button> <button @click="remove">Remove Checkup</button>
    

    <img src="https://images.philips.com/is/image/PhilipsConsumer/bc42a7c430b643229c1db1160017a71b?extend=-855,0,-120,0&wid=768&hei=614&fit=stretch,1&$jpglarge$">

    <h2>Medicines:</h2>
    <ul>
    <li v-for="medicine in medicines" :key="medicine">
        {{ medicine }}
    </li>
    </ul>

    <p>Patient Status:</p>
    <p v-if="isAdmitted" class="green"> Admitted</p>
    <p v-else class="red"> Discharged</p>

    <p v-if="listCount = 5">Classification: Stable</p>
    <p v-else>Classification: Critical</p>



</template>

<style>
.green{
    color:green;
}

.red{
    color:red;
}
</style>

