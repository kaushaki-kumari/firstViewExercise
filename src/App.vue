<template>
  <div class="app">
    <h1>Vue Exercise 1</h1>
    <UserInfo />
    <UserList />
  </div>
</template>

<script>
import UserInfo from "./components/UserInfo.vue";
import UserList from "./components/UserList.vue";

export default {
  components: {
    UserInfo,
    UserList,
  },
};
</script>

<style scoped>
.app {
  max-width: 700px;
  margin: 0 auto;
  background-color: #f7f3f3;
  padding: 1rem;
}
h1 {
  text-align: center;
  color: #333;
  font-size: 2rem;
  margin: 0;
  margin-bottom: 1rem;
}
</style>
