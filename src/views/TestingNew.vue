 <template>
    <v-container>
        <v-row>
            <v-col cols="4">
                 <v-img :src="require('../assets/coffee3.jpg')" class="my-5"/>   
            </v-col>
            <v-col cols="4">
                <v-img :src="require('../assets/coffee2.jpg')" class="my-4"></v-img>
            </v-col>
        </v-row>
        <v-row>
            <v-col>
                <h1 class="display-3 font-weight-bold">
                    {{ title }}
                </h1>

            </v-col>
        </v-row>

    </v-container> 
 </template>
 <script>

 export default {
    data: () =>({
       title: 'this is the title'
    })
 }
 </script>
