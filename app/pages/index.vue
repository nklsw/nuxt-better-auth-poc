<script setup lang="ts">
import { useSession } from "~~/lib/auth-client";

const { data: session } = await useSession(useFetch);
</script>

<template>
  <UContainer class="py-12">
    <UPageCard>
      <div class="text-center space-y-4 py-4">
        <h1 class="text-2xl font-bold">Nuxt 4 + better-auth</h1>
        <p class="text-(--ui-text-muted)">
          A minimal reference implementation demonstrating authentication with
          <a href="https://www.better-auth.com/" target="_blank" class="underline">better-auth</a>
          in a Nuxt 4 fullstack application, supporting both SSR and CSR.
        </p>
        <div v-if="!session" class="flex gap-3 justify-center">
          <UButton to="/login">Login</UButton>
          <UButton to="/register" variant="outline">Register</UButton>
        </div>
        <div v-else class="flex gap-3 justify-center">
          <UButton to="/dashboard">Go to Dashboard</UButton>
        </div>
      </div>
    </UPageCard>
  </UContainer>
</template>
