    <template>
      <v-container>

        <v-row class="text-center">
          <v-col cols="4">
            <v-img :src="require('../assets/coffee3.jpg')" class="my-3" contain height="200" />
          </v-col>
          <v-col cols="4">
            <v-img :src="require('../assets/coffee.jpg')" class="my-3" contain height="200" />
          </v-col>
          <v-col cols="4">
            <v-img :src="require('../assets/coffee2.jpg')" class="my-3" contain height="200" />
          </v-col>
        </v-row>

        <v-row>
          <v-col class="mb-5">
            <h1 class="display-4 font-weight-bold mb-3">
              {{ title }}
            </h1>
          </v-col>
        </v-row>

        <v-row>
          <ol>
            <li v-for="(no, i) in phone" :key='i' class="subheading my-9">Phone:{{ no.number }},Location:{{
              no.address }} </li>

          </ol>
        </v-row>

        <v-row>
          <v-col cols="12">
            <v-btn v-on:click="click()">click me</v-btn>
          </v-col>
        </v-row>


      </v-container>
    </template>
<script>

export default {
  data: () => ({
    phone: [{ number: '(+95)99840242', address: 'Myanmar' }, { number: '(+95)88796654', address: 'jp' }],
    title: 'this is the title'

  }),
  methods: {
    click() {
      console.log("hello world");
    }
  }
}
</script>
