<template>
  <div class="home">
    <nav>
      <router-link to="/">Home</router-link> | 
      <span>About</span> | 
      <router-link to="/login">Login</router-link>
    </nav>
    <hr>

    <div v-if="$store.state.isLogin">
      <p style="color: green; font-size: 20px;">已经登录！</p>
    </div>

    <div v-else>
      <p style="color: red;">尚未登录，请前往登陆<router-link to="/login">Login</router-link></p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HomeView',
  methods: {
    handleLogin() {
      this.$store.commit('login');
    },
    handleLogout() {
      this.$store.commit('logout');
    }
  }
}
</script>

<style scoped>
.nav-bar {
  padding: 20px;
  font-size: 18px;
}
.content-area {
  margin-top: 50px;
  text-align: center;
}
</style>