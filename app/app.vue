<script setup lang="ts">
import { authClient, useSession } from "~~/lib/auth-client";

const { data: session } = await useSession(useFetch);
</script>

<template>
  <UApp>
    <UHeader>
      <template #left>
        <NuxtLink to="/">
          <AppLogo />
        </NuxtLink>
      </template>

      <template #right>
        <UButton to="/dashboard" variant="ghost">Dashboard</UButton>
        <template v-if="session">
          <UButton @click="authClient.signOut()" variant="ghost">Logout</UButton>
        </template>
        <template v-else>
          <UButton to="/login" variant="ghost">Login</UButton>
          <UButton to="/register" variant="ghost">Register</UButton>
        </template>
        <UColorModeButton />
      </template>
    </UHeader>

    <UMain>
      <NuxtPage />
    </UMain>
  </UApp>
</template>
