<template>
  <div id="app">
    <h1>Daily Routine</h1>
    <List />
  </div>
</template>

<script>
import List from './components/List.vue'

export default {
  name: 'App',
  components: {
    List
  },
  created () {
    if ('Notification' in window) {
      Notification.requestPermission()
    }
  }
}
</script>

<style lang="scss">
* {
  box-sizing: border-box;

  &:focus {
    outline: 0;
    box-shadow: 0 0 0 4px rgba(207, 106, 135, 1.0);
  }
}

html {
  font-size: 62.5%;
}

body {
  font-family: "Montserrat", Avenir, Helvetica, Arial, sans-serif;
  background-color: #f3a683;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#app {
  color: #cf6a87;
  margin: 60px 30px;
}

h1 {
  text-align: center;
  font-size: 4.6rem;
}

input,
select,
button {
  border: 0;
  background: transparent;
  font-size: 1.6rem;
  padding: 1rem 1.5rem;
  appearance: none;
  border-radius: 0;
  color: #ecf0f1;
}
</style>
