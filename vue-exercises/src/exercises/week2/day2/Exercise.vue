<!--
  Неделя 2 · День 2 · Список покупок

  Теория: конспект theory.md рядом с этим файлом (или ru.vuejs.org — «Обработка событий», модификаторы событий).
  JS-разминка (10 мин): события DOM, preventDefault, всплытие.

  Условие:
  1. Поле ввода и кнопка «Добавить» — добавляет покупку в список.
     Пустую строку не добавлять.
  2. Добавление по Enter: оберни поле и кнопку в <form> и обработай submit.
     Страница НЕ должна перезагружаться — используй модификатор события.
  3. У каждой покупки:
     - чекбокс или клик — отметить «куплено» (зачеркнуть);
     - кнопка «Удалить».
  4. Внизу счётчик: «Осталось купить: N» (computed).
  5. Бонус: добавление по Enter без формы — модификатор клавиши @keyup.enter.

  Пока значение поля можно читать через v-model (подробнее — завтра).

  Подсказки — в файле hints.md рядом.
-->
<script setup>
import { ref, computed } from 'vue';

const goods = ref(
  [
    {id: 1, text: 'Хлеб', bought: false},
    {id: 2, text: 'Молоко', bought: false},
  ]
);
const newText = ref('');

const goodsCount = computed(() => {
  return goods.value.filter((item) => !item.bought).length;
})

function addGood() {
  const text = newText.value.trim();
  if(!text) return;

  goods.value.push({id: Date.now(), text, bought: false});
  newText.value = '';
}

function deleteGood(id) {
  goods.value = goods.value.filter((item) => item.id !== id);
}



// TODO: список покупок, текст нового товара, функции добавить/удалить/отметить
</script>

<template>
  <div>
    <h1>Список покупок</h1>
    <form @submit.prevent="addGood">
      <input v-model="newText" placeholder="Добавить товар">
      <button>Добавить</button>
    </form>

    <input v-model="newText" @keyup.enter="addGood" placeholder="Бонусная кнопка">

    <ul>
      <li v-for="good in goods" :key="good.id" :class="{bought: good.bought}">
        <input type="checkbox" v-model="good.bought">{{ good.text }}
        <button @click="deleteGood(good.id)">Х</button>
      </li>
    </ul>
    <p>
      Осталось купить: {{ goodsCount }}
    </p>
    <!-- TODO: форма добавления -->
    <!-- TODO: список покупок -->
    <!-- TODO: счётчик оставшихся -->
  </div>
</template>

<style scoped>
/* TODO: стиль для купленного товара */
  .bought {
    text-decoration: line-through;
  }
</style>
