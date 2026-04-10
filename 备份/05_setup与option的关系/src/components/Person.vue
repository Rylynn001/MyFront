<template>
  <div class="person">
    <h2>姓名:{{ name }}</h2>
    <h2>年龄:{{ age }}</h2>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">修改年龄</button>
    <button @click="showTel">查看联系方式</button>
    <hr>
    <h2>测试:{{ a }}</h2>
    <h2>测试c:{{ c }}</h2>
    <button @click="b">测试</button>
  </div>
</template>

<script lang="ts">
  export default {
    name:'persion',
    data() {
      return{
        a:100,
        c:this.name
      }
    },
    methods:{
      b(){
        alert('测试')
      }
    },
    setup() {
      //console.log('@@',this) //setup中this是undefined,Vue3中已经弱化this了
      //数据
      let name = '张三' //此时的name不是响应式的
      let age = 18  //此时的age不是响应式的
      let tel = '12345667787'

      //方法
      function changeName (){
        console.log(1)
        name = 'zhang-san' //注意,这样修改name,页面是没有变化的,页面确实改了,但是没有响应式
      }
      function changeAge (){
        console.log(2)
        age+=1
      }
      function showTel (){
        console.log(3)
        alert(tel)
      }
      return {name,age,changeName,changeAge,showTel}
    }
  }
</script>

<style scoped>
  .person {
    background-color: skyblue;
    box-shadow: 0 0 10px;
    border-radius: 10px;
    padding: 20px;
  }
  button {
    margin: 0 10px;
  }
</style>