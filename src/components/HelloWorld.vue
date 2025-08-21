<template>
  <v-container style="background-color: blueviolet;" height="100%">
    <v-row class="text-center">
      <v-col>
        <h1>{{ title }}</h1>
      </v-col>
    </v-row>
    <v-row>
      <v-col cols="4">
        <v-text-field label="Enter your name" v-model=name :disabled=enter @keydown.enter=dimText></v-text-field>
      </v-col>
      <v-col cols="8">
        <h3>Hello: {{ name }}</h3>
      </v-col>
    </v-row>
    <v-row>
      <v-col cols="8">
        <v-text-field label="What will you do" v-model="todo"></v-text-field>
      </v-col>
      <v-col cols="4">
        <v-text-field label="how much time take" v-model="duration"></v-text-field>
      </v-col>

    </v-row>

    <!-- <v-row>
      <v-col cols="6">
        <v-btn @click="addList()" prepend-icon="mdi-plus">ADD</v-btn>
      </v-col>
      <v-col>
        <v-btn @click="removeList()" prepend-icon="mdi-delete-forever">Remove</v-btn>
      </v-col>
    </v-row> -->

         <v-row>
      <v-col cols="12">

        <v-table theme="dark">
          <thead>
            <tr>
              <th class="text-left">
                No
              </th>
              <th class="text-left">
                Title
              </th>
              <th class="text-left">
                duration
              </th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in list" :key="item.id">
              <td>{{ item.id }}</td>
              <td>{{ item.title }}</td>
              <td>{{ item.duration }} hrs.</td>
                <td v-if="item.duration>1">boring</td>
             <td v-if="item.duration<1">Active</td>
              <!-- <td><v-btn @click="deleteItem(item.id)" prepend-icon="mdi-delete-circle">delete</v-btn></td> -->
            
            </tr>
          </tbody>
        </v-table>

      </v-col>
    </v-row>
  </v-container>
</template>

<script>

export default {
  name: 'HelloWorld',

  data: () => ({
     title: 'This is to-do list project',
    name: '',
    enter: false,
    todo:'',
    duration:0,
    list: ([
      {
        id: 1,
        title: 'Learning vue',
        duration: 2
      }

    ]),
   
  }),
  methods: {
    dimText() {
      this.enter = true
    },
    // addList(){
    //   console.log(this.todo, this.duration)
    //   this.list.push({id:this.list.length+1,title: this.todo, duration: this.duration })
    // },
    // removeList(){
    //   this.list.pop()
    // },
    // deleteItem(id){
    //   this.list= this.list.filter(td => td.id !=id)
    // }
  }
}

</script>
