<script setup lang="ts"></script>

<template>
  <header>
    <h1>Notes 4U</h1>
  </header>
  <body>
    <div>
      <button class="addnew">Add New Note</button>
      <form action="">
        <input type="text" name="title" id="" placeholder="title" />
        <input type="text" name="content" id="" placeholder="text" />
      </form>
    </div>

    <div class="container">
      <div class="note">
        <p>note 1</p>
        <button class="deleteB">Delete</button>
      </div>
      <div class="note">
        <p>note 2</p>
        <button class="deleteB">Delete</button>
      </div>
      <div class="note">
        <p>note 3</p>
        <button class="deleteB">Delete</button>
      </div>
      <div class="note">
        <p>note 4</p>
        <button class="deleteB">Delete</button>
      </div>
    </div>
  </body>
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
}
</style>
