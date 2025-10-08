<template>
  <v-app>
    <v-main>
      <h1>Уровень Vue</h1>
      <h2>ID: {{ profile.ID }}</h2>
      <h2>ADMIN: {{ profile.ADMIN }}</h2>
      <h2>NAME: {{ profile.NAME }}</h2>
      <h2>LAST_NAME: {{ profile.LAST_NAME }}</h2>
      <img :src="profile.PERSONAL_PHOTO" width="100" height="100">
      <h3>FULL INFO: {{ profile }}</h3>
      <br>
      <br>
      <p v-for="task in tasks">
        {{ task.title }}
      </p>
    </v-main>
  </v-app>
</template>

<script setup>
import {bxCall} from "./bitrix.js";
import {onMounted, ref} from "vue";

const profile = ref({});
const tasks = ref([]);

onMounted(async () => {
    let result;
    result = await bxCall('profile');
    profile.value = result;

    let curUserId = result['ID'];
    result = await bxCall('tasks.task.list', {
        "filter": {"RESPONSIBLE_ID": curUserId, "!STATUS": ["4", "5"]},
        "order": {"DEADLINE": "ASC"},
        "limit": 5
    });
    window.debvar = result;
    tasks.value = result['tasks'];
});
</script>