<script setup lang="ts">
import { ref } from "vue";
import { onMounted } from "vue";

onMounted(() => getNote());

interface Note {
  title: string;
  content: string;
}

const notes = ref<Note[]>([]);
const title = ref("");
const content = ref("");

async function addNote() {
  console.log("addNote triggered", title.value, content.value);
  const response = await fetch("http://localhost:3000/notes", {
    method: "POST",
    headers: {
      "content-type": "application/json",
    },
    body: JSON.stringify({ content: content.value, title: title.value }),
  });
  title.value = "";
  content.value = "";
  await getNote();
}
async function getNote() {
  const response = await fetch("http://localhost:3000/notes", {
    method: "GET",
  });
  notes.value = await response.json();
}

async function deleteNote(id: number) {
  const response = await fetch("http://localhost:3000/notes/${id}", {
    method: "DELETE",
  });
  await getNote();
}
</script>

<template>
  <header>
    <h1>Notes 4U</h1>
  </header>
  <div>
    <div>
      <button @click="addNote" class="addnew">Add New Note</button>

      <input
        type="text"
        name="title"
        id=""
        v-model="title"
        placeholder="title"
      />
      <textarea
        type="text"
        name="content"
        id=""
        v-model="content"
        placeholder="text"
      />
    </div>

    <div class="container">
      <div v-for="(value, index) in notes" class="note">
        <p>{{ value.title }}</p>
        <p>{{ value.content }}</p>
        <button @click="deleteNote(index)" class="deleteB">Delete</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
template {
  margin: 0;
  padding: 0;
}

header {
  background-color: gold;
  margin: 0;
  padding: 0;
  display: flex;
  justify-content: center;
  margin-bottom: 3%;
}
div {
  margin: 3% 0%;
}

h1 {
  padding: 0;
  margin: 0;
}
.container {
  display: flex;
  justify-content: space-around;
  margin-top: 2%;
}

.note {
  padding: 5%;
  border: 1px;
  border-color: black;
  border-style: solid;
  border-radius: 10px;
}

.addnew {
  display: block;
  text-align: center;
  padding: 1% 45%;
  margin: 0 auto;
  padding: auto;
  border-radius: 15px;
  background-color: aquamarine;
  cursor: pointer;
  transition-duration: 1s;
}
.addnew:hover {
  background-color: rgb(96, 199, 164);
}

.deleteB {
  display: block;
  text-align: center;
  padding: 1% 20%;
  margin: 0 auto;
  padding: auto;
  border-radius: 5px;
  background-color: rgba(220, 20, 60, 0.175);
  cursor: pointer;
  transition-duration: 1s;
}
.deleteB:hover {
  background-color: crimson;
}

input {
  display: block;
  margin: 1% auto;
  padding: 0.5% 2%;
  background-color: rgba(128, 128, 128, 0.071);
  border: 1px;
  border-style: solid;
}
textarea {
  display: block;
  margin: 1% auto;
  padding: 0.5% 2.5%;
  background-color: rgba(128, 128, 128, 0.071);
}
</style>
