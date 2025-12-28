<template>
  <div class="login-page">
    <nav class="nav-bar">
      <router-link to="/">Home</router-link> | 
      <span>About</span> | 
      <router-link to="/login">Login</router-link>
    </nav>
    <hr />

    <div class="content">
      <div v-if="!$store.state.isLogin">
        <el-button type="primary" @click="handleLogin">登陆</el-button>
      </div>
      
      <div v-else>
        <el-button type="info" @click="handleLogout">退出登陆</el-button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Login',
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
  text-align: center;
}
.nav-bar a {
  font-weight: bold;
  color: #2c3e50;
  text-decoration: none;
  margin: 0 10px;
}
.nav-bar a.router-link-exact-active {
  color: #42b983;
}
.content {
  text-align: center;
  margin-top: 50px;
}
</style>