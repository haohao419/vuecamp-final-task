<template>
  <div id="todoListPage" class="bg-half">
    <nav>
      <h1><a href="#">ONLINE TODO LIST</a></h1>
      <ul>
        <li class="todo_sm">
          <a href="#"><span>王小明的代辦</span></a>
        </li>
        <li><a href="#loginPage">登出</a></li>
      </ul>
    </nav>
    <div class="conatiner todoListPage vhContainer">
      <div class="todoList_Content">
        <div class="inputBox">
          <input type="text" placeholder="請輸入待辦事項" v-model="toDoItemText" />
          <a href="#" @click.prevent="addItem">
            <i class="fa fa-plus"></i>
          </a>
        </div>
        <div v-if="!data.length" class="center">
          <p>目前尚無待辦事項</p>
        </div>
        <div v-else class="todoList_list">
          <ul class="todoList_tab">
            <li>
              <a href="#" :class="{ active: status === 'all' }" @click.prevent="status = 'all'">
                全部
              </a>
            </li>
            <li>
              <a
                href="#"
                :class="{ active: status === 'incomplete' }"
                @click.prevent="status = 'incomplete'"
              >
                待完成
              </a>
            </li>
            <li>
              <a
                href="#"
                :class="{ active: status === 'completed' }"
                @click.prevent="status = 'completed'"
              >
                已完成
              </a>
            </li>
          </ul>
          <div class="todoList_items">
            <ul class="todoList_item">
              <li v-for="item in filteredData" :key="item.id">
                <label class="todoList_label">
                  <input
                    class="todoList_input"
                    type="checkbox"
                    value="true"
                    v-model="item.completed"
                  />
                  <span>{{ item.name }}</span>
                </label>
                <a href="#" @click.prevent="deleteItem(item.id)">
                  <i class="fa fa-times"></i>
                </a>
              </li>
            </ul>
            <div class="todoList_statistics">
              <p>{{ incompleteDataCount }} 個待完成項目</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
const data = ref([
  {
    id: 1,
    name: '把冰箱發霉的檸檬拿去丟',
    completed: false,
  },
  {
    id: 2,
    name: '打電話叫媽媽匯款給我',
    completed: false,
  },
  {
    id: 3,
    name: '整理電腦資料夾',
    completed: false,
  },
  {
    id: 4,
    name: '繳電費水費瓦斯費',
    completed: false,
  },
  {
    id: 5,
    name: '約vicky禮拜三泡溫泉',
    completed: false,
  },
  {
    id: 6,
    name: '約ada禮拜四吃晚餐',
    completed: false,
  },
])

const toDoItemText = ref('')
const addItem = () => {
  if (toDoItemText.value === '') return
  data.value.push({
    id: new Date().getTime(),
    name: toDoItemText.value,
    completed: false,
  })
  toDoItemText.value = ''
}

const deleteItem = (id) => {
  const deleteIndex = data.value.findIndex((i) => i.id === id)
  if (deleteIndex === -1) return
  data.value.splice(deleteIndex, 1)
}

const status = ref('all')

const filteredData = computed(() => {
  const incompleteData = data.value.filter((i) => i.completed === false)
  const completedData = data.value.filter((i) => i.completed === true)
  if (status.value === 'all') return data.value
  if (status.value === 'incomplete') return incompleteData
  if (status.value === 'completed') return completedData
  return data.value
})

const incompleteDataCount = computed(() => {
  return data.value.filter((i) => i.completed === false).length
})
</script>
