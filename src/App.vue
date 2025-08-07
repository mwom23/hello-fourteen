<template>
<!-- <disCard></disCard>
<disCard>Card Content</disCard>
<disCard><h2>Card Content</h2></disCard>
<disCard><img src="https://picsum.photos/200"/></disCard>

<disCard>
  <template v-slot:header>
    <h3>Header</h3>
  </template>
  <template v-slot:default>
    <img src="https://picsum.photos/200"/>
  </template>
    <template v-slot:footer>
    <button>View Details</button>
  </template>
</disCard> -->
<NameList>
  <template v-slot:default="slotProps">
    {{ slotProps.firstName }}  {{ slotProps.lastName }} 
  </template>
</NameList>

<NameList>
  <template v-slot:default="slotProps">
    {{ slotProps.lastName }}  {{ slotProps.firstName }} 
  </template>
</NameList>

<NameList>
  <template v-slot:default="slotProps">
    {{ slotProps.firstName }}
  </template>
</NameList>
</template>

<script>
// import disCard from './components/Kard.vue'
import NameList from './components/NameList.vue';


export default {
  name: 'App',
  components: {
    // disCard,
    NameList

  },
  data() {
    return{}
  },
  methods: {},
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
