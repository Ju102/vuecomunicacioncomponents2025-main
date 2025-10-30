<template>
    <div style="background-color: darkkhaki; padding-top: 20px; padding-bottom: 20px;">
        <div>
            <h2>{{ mensaje }}</h2>
        </div>
        <table v-if="numero != 0"
            style="margin-left: auto; margin-right: auto; border-collapse: collapse; box-shadow: 0 4px 8px rgba(0,0,0,0.2); background-color: white; border-radius: 8px; overflow: hidden;">
            <thead>
                <tr style="background-color: #2c3e50; color: white;">
                    <th style="padding: 12px 20px; text-align: center; font-weight: bold;">Operación</th>
                    <th style="padding: 12px 20px; text-align: center; font-weight: bold;">Resultado</th>
                </tr>
            </thead>
            <tbody v-html="html">
            </tbody>
        </table>
    </div>
</template>

<script>
export default {
    name: "TablaMultiplicar",
    data() {
        return {
            html: "",
            numero: 0
        }
    },
    mounted() {
        //LOS PARAMETROS SIEMPRE SON STRING, NO IMPORTA SI SON NUMERICOS
        let num = this.$route.params.numero;
        this.numero = parseInt(num);
        console.log("Generando tabla del " + this.numero);
        this.generarTabla();

    },

    watch: {
        '$route.params.numero'(nextVal, oldVal) {
            if (nextVal != oldVal) {
                this.numero = parseInt(this.$route.params.numero);
                this.generarTabla();
                console.log("Generando tabla del " + this.numero);

            }
        }
    },
    methods: {
        generarTabla() {
            let aux = "";
            this.numero = parseInt(this.$route.params.numero);
            for (var i = 1; i <= 10; i++) {
                aux += "<tr style='border-bottom: 1px solid #ddd;''>";
                aux += "<td style='padding: 10px 20px; text-align: center;'>" + this.numero + " x " + i + "</td>";
                aux += "<td style='padding: 10px 20px; text-align: center;'>" + this.numero * i + "</td>";
                aux += "</tr>";
            }
            this.html = aux;
        }
    }
}
</script>

<style></style>