<!--
  Неделя 2 · День 1 · Список задач

  Теория: конспект theory.md рядом с этим файлом (или ru.vuejs.org — «Условная отрисовка» (v-if / v-else / v-show),
  «Отрисовка списков» (v-for и атрибут key)).
  JS-разминка (10 мин): условия, truthy/falsy; массивы объектов и уникальные id.

  Условие:
  1. В ref лежит массив задач вида { id, text, done } — придумай 3–4 задачи.
  2. Выведи их списком через v-for с key.
  3. Выполненные задачи (done: true) — зачёркнуты (вспомни :class).
  4. Если массив пустой — вместо списка сообщение «Список пуст» (v-if / v-else).
     Проверь: временно сделай массив пустым.
  5. Кнопка «Показать подсказку» показывает/скрывает блок с текстом-подсказкой.
     Сделай через v-show, а потом попробуй v-if и посмотри разницу
     в инструментах разработчика браузера (вкладка Elements).

  Подсказки — в файле hints.md рядом.
-->
<script setup>
import { ref } from 'vue'

const tasks = ref([
  { id: 1, text: 'Уборка', done: false},
  { id: 2, text: 'Стирка', done: false},
  { id: 3, text: 'Готовка', done: true},
]);

// const tasks = ref([]);

const showHint = ref(false);
// TODO: массив задач в ref и флаг для показа подсказки
</script>

<template>
  <div>
    <h1>Список задач</h1>

    <ul v-if="tasks.length">
      <li @click="task.done = !task.done" :class="{done: task.done}" v-for="task in tasks" :key="task.id">
        {{ task.text }}
      </li>
    </ul>
    <p v-else>Список пуст</p>

    <button @click="showHint = !showHint">
      {{!showHint ? 'Показать подсказку' : 'Скрыть подсказку'}}
    </button>
    <div v-show="showHint">
      Подсказка
    </div>

    <!-- TODO: список задач или сообщение «Список пуст» -->
    <!-- TODO: кнопка «Показать подсказку» и сама подсказка -->
  </div>
</template>

<style scoped>
/* TODO: стиль для выполненной задачи */
.done {
  text-decoration: line-through;
}
</style>
