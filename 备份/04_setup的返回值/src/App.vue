<template>
  <!-- html -->
  <Person/>
  <Person/>
  <Person/>
</template>

<script lang="ts">
  import Person from './components/Person.vue'
// Js或者TS代码
  export default {
    name:'App', //组件名
    components:{Person} //注册组件
  }
</script>