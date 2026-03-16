<template>
    <div class="container">
        <h1>Lista de tareas</h1>
        <div class="flex-row">
            <h2>Pendientes: {{ pendientes }}</h2>            
            <div class="dropdown">
            <button class="dropbtn">Mostrar:</button>
            <div class="dropdown-content">
                <a href="#" @click.prevent="filtroActual = 'todas'">Ver Todas</a>
                <a href="#" @click.prevent="filtroActual = 'pendientes'">Solo Pendientes</a>
                <a href="#" @click.prevent="filtroActual = 'completadas'">Solo Completadas</a>
            </div>
            </div>
        </div>        
        <div class="input-group">
        <input v-model="input" placeholder="Ingrese tarea a agregar..." @keyup.enter="agregarTarea"/>  
        <button @click="agregarTarea">Agregar</button>
        </div>

        <ul class="lista-tareas">
        <li v-for="t in tareasFiltradas" :key="t.id" class="tarea-item">
            <input class="checkbox" v-model="t.completada" type="checkbox">
            <span class="texto-tarea" :class="{'texto-completado': t.completada}">
            {{ t.info }}
            </span>  
            <button @click="eliminarTarea(t.id)" class="btn-eliminar">Eliminar</button>
        </li>
        </ul>
    </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue';
    const tareas = ref([]);
    const input = ref("");
    const filtroActual = ref('todas');
    const pendientes = computed(() => {
        return tareas.value.filter(t => !t.completada).length;
    });

    onMounted(() => {
        const storage = localStorage.getItem('mis-tareas-vue');
        if (storage) {
            tareas.value = JSON.parse(storage);
        } else {
            tareas.value = [{id:1, info:'Aprender Vue.js', activa:true, completada:false}];
        }
    });

    watch(tareas, (nuevasTareas) => {
    localStorage.setItem('mis-tareas-vue', JSON.stringify(nuevasTareas));
    }, { deep: true });

    const agregarTarea=()=>{
        if(input.value.length > 5){
            tareas.value.push(
                {id:tareas.value.length>0?tareas.value[tareas.value.length-1].id+1:1,
                info: input.value, activa : true, completada:false}            
            )            
        }
        input.value = ("");
    }
    
    const tareasFiltradas = computed(() => {
    if (filtroActual.value === 'pendientes') {
        return tareas.value.filter(t => t.completada !== true);
    } else if (filtroActual.value === 'completadas') {
        return tareas.value.filter(t => t.completada == true);
    }
    return tareas.value; 
    });
    
    const eliminarTarea = (id) =>{
        tareas.value = tareas.value.filter(t => t.id !== id); 
    }
</script>

<style>
    body{
    background-color: #010218;
    color: #2C2CA5;
    text-align: center;
    font-size: 18px;
    font-weight: 700;
    }
    *{
    font-family: Impact, Haettenschweiler, 'Arial Narrow Bold', sans-serif;
    margin: 0;
    }
</style>
<style scoped>
    .container {
        max-width: 65%;
        margin: 0 auto;
        padding: 20px;
    }

    /* El grupo de input y botón */
    .input-group {
        display: flex;
        justify-content: center;
        margin-bottom: 10px;
    }

    .lista-tareas {
        padding: 0;
        display: flex;
        flex-direction: column;
        gap: 5px;
    }

    .tarea-item {
        display: flex;
        align-items: stretch;
        border-radius: 0 30px  30px 0;
        background-color: #0F0F38;
        color: #F2F2F2;
    }

    .checkbox {
        width: 50px;
        margin: 0;
        cursor: pointer;
    }

    .texto-tarea {
        flex-grow: 1;
        color: #2C2C2C;
        padding: 10px 15px;
        text-align: left;
        display: flex;
        align-items: center;
        color: #5A5AD3;
    }

    .texto-completado {
        text-decoration: line-through;
        color: #999;
    }
    .btn-eliminar {
        border: none;
        border-radius: 0;
        cursor: pointer;
    }

    h1{ 
        font-size: 40px;
        margin: 20px  
    }
    input{
        padding: 10px 20px;
        border-radius: 30px 0px 0px 30px;
        border: none;
        width: 90%;
        outline: none;
        font-size: 18px;
    }
    :placeholder-shown{
        font-size: 18px;
    }
    button{
        padding: 10px 15px;
        background-color: #4169E1 ;
        color: #F2F2F2;
        font-weight: 700;
        font-size: 16px;
        border: 2px solid #F2F2F2;
        border-radius: 0 30px 30px 0px;
        cursor: pointer;
    }
    .btn-eliminar{
        padding: 10px 15px;
        background-color: #B22222;
        color: #F2F2F2;
        font-weight: 700;
        font-size: 16px;
        border: 2px solid #F2F2F2;
        border-radius: 0 30px 30px 0px;
    }
    button:hover{
        opacity: .9;
    }
    .flex-row{
        display: flex;
        flex-direction: row;
        justify-content: center;
    } 

    .dropdown{
        margin-left: 50px;
        margin-bottom: 20px;
    }

    .dropdown-content{
        display: none;
    }

    .dropbtn{
        padding: 5px 15px;
        background-color: #4169E1 ;
        color: #F2F2F2;
        font-weight: 700;
        font-size: 16px;
        border: 2px solid #F2F2F2;
        border-radius: 2px;
    }

    .dropdown:hover .dropdown-content {
        display: block; 
        position: absolute; /* Para que flote sobre el resto del contenido */
        background-color: #f9f9f9;
        min-width: 160px;
        box-shadow: 0px 8px 16px rgba(0,0,0,0.2);
        z-index: 1;
    }

    .dropdown-content a {
        color: black;
        padding: 12px 16px;
        text-decoration: none;
        display: block;
    }

    .dropdown-content a:hover {
        background-color: #ddd;
    }
</style>