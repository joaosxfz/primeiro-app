<template>
    <ion-page>
        <ion-header>
            <ion-toolbar>
                <ion-buttons slot="end">
                    <ion-button color="primary" router-link="/">Voltar</ion-button>
                </ion-buttons>
            </ion-toolbar>
        </ion-header>
        <ion-content>
            <ion-title>Olá contato</ion-title>
            <ion-button shape="round" fill="solid" size="large" :disabled="desabilitarBotao"
                @click="incrementar()">Contar
                <ion-icon slot="icon-only" :icon="addOutline"></ion-icon>

            </ion-button>

            <ion-title>{{ valor }}</ion-title>
        </ion-content>
    </ion-page>
</template>


<script setup lang="ts">
import { IonContent, IonTitle, IonButton, IonPage, IonHeader, IonToolbar, IonButtons } from '@ionic/vue';
import { addOutline } from 'ionicons/icons';
import { ref, computed } from 'vue';

const valor = ref(0);

const incrementar = () => {
    valor.value = valor.value + 1;
}
const desabilitarBotao = computed(() => { return valor.value === 10 });

</script>