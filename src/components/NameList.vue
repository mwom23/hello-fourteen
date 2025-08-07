<template>
    <h3 v-for="name in names" :key="name.firstnames">
        <slot :firstName="name.firstnames" :lastName="name.lastnames"></slot>
    </h3>
</template>

<script>
    export default {
        name: 'NameList',
        data(){
            return {
                names: [{
                    firstnames: 'Bruce',
                    lastnames:'Wayne',
                },
                {
                    firstnames: 'Clark',
                    lastnames:'Kent',
                },
                {
                    firstnames: 'Princess',
                    lastnames:'Diana',
                },
            ],
            }
        }
    }
</script>

<style scoped>

</style>