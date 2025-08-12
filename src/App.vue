
<template>
  <h1>Vue 3 + Vite 測試</h1>
  <button @click="callApi">呼叫後端 API</button>
</template>

<script setup>
  async function callApi() {
    try {
      const res = await fetch("/api/hello");
      const data = await res.text();
      alert("後端回傳：" + data);
    } catch (err) {
      alert("呼叫 API 失敗：" + err);
    }
  }
</script>

<style>
button {
  padding: 8px 16px;
  background-color: #42b983;
  color: white;
  border: none;
  cursor: pointer;
}
button:hover {
  background-color: #369f6e;
}
</style>
