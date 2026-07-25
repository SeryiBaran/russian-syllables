<script setup lang="ts">
import { useFetch } from '@vueuse/core'
import { computed, ref, useId } from 'vue'

const isFilterDoubles = ref(false)
const isSort = ref(false)

const syllablesDataset = useFetch<string>('./syllables.txt')

const syllables = computed(() =>
  syllablesDataset.data.value?.split('\r\n').filter((e) => e.length > 0),
)
const syllablesFiltered = computed(() => {
  let res = syllables.value?.slice() || []

  if (isFilterDoubles.value) {
    res = [...new Set(res)]
  }

  if (isSort.value) {
    res.sort()
  }

  return res
})

const cols = 3

function chunkArray<T>(array: T[], chunkSize: number) {
  if (!Array.isArray(array) || chunkSize <= 0) return []

  return Array.from({ length: Math.ceil(array.length / chunkSize) }, (_, index) =>
    array.slice(index * chunkSize, index * chunkSize + chunkSize),
  )
}

const chunks = computed(() => chunkArray([...syllablesFiltered.value], cols))
</script>

<template>
  <div class="info">
    <h1>Русские слоги для печати на A4</h1>
    <p>
      Печать производить через стандартную функцию печати в браузере. Вся лишняя дрянь печататься не
      будет - только таблица.
    </p>
    <p>База находится в файле <a href="./syllables.txt">syllables.txt</a>.</p>
    <ul>
      <li>
        <label><input type="checkbox" v-model="isFilterDoubles" />Фильтровать дубликаты</label>
      </li>
      <li>
        <label><input type="checkbox" v-model="isSort" />Сортировать по алфавиту</label>
      </li>
    </ul>
    <p>В файле: {{ syllables?.length }}</p>
    <p>Отфильтрованные: {{ syllablesFiltered.length }}</p>
    <p>{{ syllablesFiltered }}</p>
  </div>
  <table>
    <tbody>
      <tr v-for="row in chunks" :key="useId()">
        <td v-for="col in row" :key="useId()">{{ col.toUpperCase() }}</td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
table {
  border-collapse: collapse;
  width: 100%;
  table-layout: fixed;
  width: 190mm; /* 210mm */
}
td {
  border: 1px solid black;
  width: 100%;
  text-align: center;
  font-size: 25mm;
  font-family: 'Arial';
}
</style>
