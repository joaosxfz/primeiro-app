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
            <div class="ion-text-center ion-padding">
                <h2> versão 1.0</h2>
                <h1>João Victor</h1>
            </div>
        </ion-content>
    </ion-page>
</template>

<script setup lang="ts">
import { IonContent, IonButton, IonPage, IonHeader, IonToolbar, IonButtons } from '@ionic/vue';
</script>