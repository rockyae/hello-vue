

<script setup>
import ChildComponent from './components/Child.vue'
 import { ref } from 'vue'

const msg = ref('父传子')

function changeMsg() {
  msg.value = "msg已修改"
}

</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
<style>
.parent-border {
  border: 2px solid #333;
  padding: 20px;
  border-radius: 8px;
  display: inline-block;
}
</style>
<template>
  <div class="parent-border">
    <div>父组件</div>
    <ChildComponent :msg="msg" />
    <input v-model="msg" placeholder="输入内容同步到msg" style="margin: 12px 0; padding: 4px 8px;">
    <button @click="changeMsg">修改父组件的msg</button>
  </div>
</template>

