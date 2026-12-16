<template>
    <v-card 
      class="bg-primary w-100 rounded-t-xl rounded-sm-xl pa-4" 
      max-width="450"
      elevation="8"
    >
      <v-card-text>
        <h2 class="text-h4 font-weight-bold mb-1">Connexion</h2>
        <p class="mb-8 text-medium-emphasis">Saisissez vos identifiants</p>
        
        <v-text-field label="Adresse e-mail" type="email" variant="outlined"></v-text-field>
        <v-text-field label="Mot de passe" type="password" variant="outlined"></v-text-field>
        
        <v-btn class="w-100 py-6 rounded-pill text-subtitle-1 mt-2">
          Se Connecter
        </v-btn>
        
        <p class="text-center mt-7 mb-2">Aucun compte ?</p>
        
        <v-btn class="w-100 py-6 rounded-pill text-subtitle-1" id="createAccount">
          Créer un compte
        </v-btn>
      </v-card-text>
    </v-card>
  </template>
  

<script setup lang="ts">
import 'vuetify/styles'
</script>