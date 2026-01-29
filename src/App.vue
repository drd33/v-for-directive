<script setup>
import {ref} from 'vue';

const tasks = ref([
    {id: 1, name: 'Boodschappen doen', completed: false},
    {id: 2, name: 'Afwassen', completed: true},
    {id: 3, name: 'Hond uitlaten', completed: false},
]);

const changeValue = index => {
    tasks.value[index].completed = !tasks.value[index].completed;
};
</script>

<template>
    <ul>
        <li v-for="(task, index) in tasks" :key="index">
            {{ task.name }}{{ task.completed ? '(voltooid)' : '(niet voltooid)' }}
            <button @click="changeValue(index)">toggle</button>
        </li>
    </ul>
</template>

<style scoped></style>
