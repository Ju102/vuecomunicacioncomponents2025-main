<template>
    <div
        style="background: linear-gradient(135deg, #5f9ea0 0%, #4a7c7e 100%); padding: 20px; box-shadow: 0 2px 10px rgba(0,0,0,0.1);">
        <h2
            style="color: white; text-align: center; margin-bottom: 20px; font-size: 24px; text-shadow: 2px 2px 4px rgba(0,0,0,0.2);">
            MENÚ DE TABLAS</h2>
        <ul id="menu" style="text-align: center; padding: 0; margin: 0;">
            <li v-for="num in numeros" :key="num" style="display: inline-block; margin: 5px;">
                <router-link :to="'/tabla/' + num"
                    style="display: inline-block; padding: 10px 20px; background-color: white; color: #2c3e50; text-decoration: none; border-radius: 25px; font-weight: bold; transition: all 0.3s; box-shadow: 0 2px 5px rgba(0,0,0,0.2);">
                    Tabla del {{ num }}
                </router-link>
            </li>
        </ul>
    </div>
</template>

<script>
export default {
    name: "MenuTablaMultiplicar",
    data() {
        return {
            numeros: []
        }
    },
    mounted() {
        for (var i = 0; i < 5; i++) {
            var rand = parseInt(Math.random() * 9) + 1;
            this.numeros.push(rand);
        }
    }
}
</script>

<style>
ul#menu li {
    display: inline-block;
}

a:hover {
    background-color: #2c3e50 !important;
    color: white !important;
    transform: translateY(-2px);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3) !important;
}
</style>