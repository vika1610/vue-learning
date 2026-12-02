<!--
  Неделя 2 · День 1 · Список задач — БОНУС: версия Options API

  Та же задача, что в Exercise.vue, но в стиле Options API.
  Теория: theory.md, занятие 3.

  Условие:
  1. Массив задач { id, text, done } и флаг видимости подсказки — в data().
  2. Список через v-for с :key, выполненные — зачёркнуты через :class.
  3. «Список пуст» через v-if / v-else.
  4. Кнопка «Показать подсказку» — метод в methods, меняющий флаг через this.
  5. Бонус: computed «осталось сделать» — сколько задач с done: false.
-->
<script>
export default {
  data() {
    return {
      tasks: [
        { id: 1, text: 'Уборка', done: false },
        { id: 2, text: 'Стирка', done: false },
        { id: 3, text: 'Готовка', done: true },
      ],
      showHint: false,
    }
  },
  computed: {
    showList() { return this.tasks.length},
    activeTasks() { return this.tasks.filter((task) => !task.done)}
  },
  methods: {
    isShowHint() {
      return this.showHint = !this.showHint
    }
  }
}
</script>

<template>
  <div>
    <h1>Список задач (Options API)</h1>
    <ul v-if="showList">
      <li @click="task.done = !task.done" :class="{done: task.done}" v-for="task in tasks" :key="task.id">
        {{ task.text }}
      </li>
    </ul>
    <p v-else>Список пуст</p>

    <button @click="isShowHint">
      {{!showHint ? 'Показать подсказку' : 'Скрыть подсказку'}}
    </button>
    <div v-show="showHint">
      Подсказка
      {{ activeTasks.length }}
    </div>
    <!-- TODO: список задач или сообщение «Список пуст» -->
    <!-- TODO: кнопка «Показать подсказку» и сама подсказка -->
  </div>
</template>

<style scoped>
.done {
  text-decoration: line-through;
}/* TODO: стиль для выполненной задачи */
</style>
