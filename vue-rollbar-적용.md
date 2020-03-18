처음에 node.js 설치   
npm install -g @vue/cli 입력  
프로젝트 만들 폴더로 가서  
vue create 프로젝트이름(폴더 생성)  
cd 프로젝트이름 (폴더 이동)   
npm run serve  

### Rollbar 설치 (https://rollbar.com/blog/error-tracking-vue-js/)  
https://docs.rollbar.com/docs/vue-js 

npm install  
npm install vue-rollbar --save

코드 수정
App.vue
```
<template>
  <div id="app">
    <img alt="Vue logo" src="./assets/logo.png">
    <HelloWorld msg="Welcome to Your Vue.js App"/>
    <li>
      <button v-on:click="parse">Generate an error</button>
    </li>
  </div>
</template>

<script>
import Vue from 'vue'
import HelloWorld from './components/HelloWorld.vue'

export default {
  name: 'App',
  components: {
    HelloWorld
  },
  data: () => ({
    clicks: 0,
    json: '{ "not quite: json" }'
  }),
  methods: {
    parse: function () {
      try {
        JSON.parse(this.json)
      } catch(e) {
        Vue.rollbar.error(e)
      }
    }
  }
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

```

main.js 수정  
```
import Vue from 'vue'
import App from './App.vue'

var Rollbar = require('vue-rollbar');

Vue.config.productionTip = false

Vue.use(Rollbar, {
  accessToken: '2895f7bbb6b94437ab05bde69d5fca1e',
  captureUncaught: true,
  captureUnhandledRejections: true,
  enabled: true,
  source_map_enabled: true,
  environment: 'production',
  payload: {
    client: {
         javascript: {
            code_version: '1.0'
         }
    }
  }
});

new Vue({
  render: h => h(App),
}).$mount('#app')
```