<template>
  <div id="app">
    <h1 class="center-text">你好</h1>
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #f5f5f5;
}

.center-text {
  font-size: 48px;
  color: #333;
  font-family: "Microsoft YaHei", "PingFang SC", sans-serif;
}
</style>
