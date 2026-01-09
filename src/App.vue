<script setup>
import { onMounted, ref } from 'vue';

const list = ref([
  {id: 1, name: "Buy Groceries", checked: true},
  {id: 2, name: "Travel to Switzerland", checked: false},
  {id: 3, name: "Laugh at the joke!", checked: false}
])
const newItem = ref('')
const joke = ref({})
const error = ref(null)
const isLoading = ref(true)

const fetchJoke = async () => {
  try {
    const response = await fetch('https://official-joke-api.appspot.com/random_joke')
    if (!response.ok) {
      throw new Error(`HTTPS Error: ${response.status}`)
    }

    const data = await response.json()
    joke.value = data
  } catch (err) {
    error.value = err.message;
    console.error(err)
  } finally {
    isLoading.value = false
  }
}

onMounted(() => {
  fetchJoke();
})

function addItem() {
  if (newItem.value.trim() === '') return;
  list.value.push({
    id: Date.now(),
    name: newItem.value,
    checked: false
  })
  newItem.value = ''
}

function deleteItem(index) {
  list.value.splice(index, 1)
}

function updateItem(index) {
  const currentText = list.value[index].name
  
  const newText = prompt("Edit the item:", currentText)

  if (newText != null) {
    list.value[index].name = newText
  }
}

</script>
<template>
    <header style="padding-bottom: 20px;">
      <span >Denn's First Vue App</span>
    </header>
    <main class="container">
      <input v-model="newItem" @keypress.enter="addItem" placeholder="Add Item" id="add-item-field"/><br>
      <span style="display: block; color: gray; padding-top: 20px;">Press 'Enter' to add item.</span>
      <ul>
        <li v-for="(item, index) in list" :key="index">
          <input type="checkbox" v-model="item.checked" />
          <span :style="{textDecoration: item.checked ? 'line-through' : 'None', 
                          color: item.checked ? 'gray' : 'black'}">
                          {{ item.name }}
                        </span>
          <div class="edit-and-delete">
            <button @click="updateItem(index)" >
              Edit
            </button>
            <button @click="deleteItem(index)" style="color: red;">
            Delete
          </button>
          </div>
          
        <hr>
        </li> 
      </ul>
    </main>
    <footer>
      <div class="joke">
      <span style="font-size: 36px;">Random Joke:</span>
      <p v-if="joke.setup">{{ joke.setup }} {{ joke.punchline }}</p>
      <p v-else>Hol-up, loading joke..</p>
    </div>
    </footer>
</template>
<style scoped>

:global(body) {
  background-color: aliceblue;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  margin: 0 auto;
  padding-top: 50px;
  font-family: sans-serif;
  max-width: 400px;
}

header span {
  font-size:36px;
  font-weight: bold;
  text-align: center;
}

input .container {
  width: 100%;
  height: 20px;
}

input ::placeholder {
  font-family: sans-serif
}

#add-item-field {
  width: 100%;
}

.edit-and-delete {
  display: flex;
  justify-content: right;
  align-items: center;
}

ul {
  list-style-type: none;
  width: 100%;
  background-color: white;
  padding: 20px 10px 20px 10px;
  align-items: center;
}

.joke {
  padding-top: 30px;
}
li {
  
}

hr {
  opacity: 60%;
}
</style>