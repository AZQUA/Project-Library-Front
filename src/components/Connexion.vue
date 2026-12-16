<template>
    <v-bottom-sheet persistent :model-value="true">
        <v-card rounded="t-xl" class="bg-primary -secondary">
            <v-card-text>
                <h2 class="text-display-medium">Connexion</h2>
                <p class="mt-n5 mb-8">saisissez vos identifiants</p>
                <v-text-field label="Adresse e-mail" type="email" variant="outlined"></v-text-field>
                <v-text-field label="Mot de passe" type="password" variant="outlined"></v-text-field>
                <v-btn class="w-100 mx-10% py-6 rounded-pill text-headline-small">
                    Se Connecter
                </v-btn>
                <p class="text-center mt-7 mb-2"> Aucun compte ?</p>
                <v-btn class="w-100 mx-10% py-6 rounded-pill text-headline-small" id="createAccount">
                    Créer un compte
                </v-btn>
            </v-card-text>
        </v-card>
    </v-bottom-sheet>
</template>

<script setup lang="js">

</script>