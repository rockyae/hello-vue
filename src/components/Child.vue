<template>
    <div>子组件接收到   {{ msg }}</div>
    

    
</template>
<script>
export default {
 name: "ChildComponent",
 props:{
    msg:{
        type:String,
        required:true
    }
 }
}

</script>
<style scoped>
div {
    border: 1px solid #333;
    padding: 8px;
    margin: 8px 0;
    border-radius: 4px;
}
</style>