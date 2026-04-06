<script setup lang="ts">
import { useSession } from "~~/lib/auth-client";

const nuxtApp = useNuxtApp();
const renderedOn = ref<"server" | "client">("server");

if (import.meta.client && !nuxtApp.isHydrating) {
  renderedOn.value = "client";
}

const { data: session } = await useSession(useFetch);
</script>

<template>
  <UContainer class="py-8 space-y-4">
    <h1 class="text-2xl font-bold">Dashboard</h1>
    <p class="text-(--ui-text-muted)">This page is only accessible to authenticated users.</p>

    <UPageCard v-if="session">
      <div class="space-y-2">
        <p><strong>Email:</strong> {{ session.user.email }}</p>
        <p><strong>Name:</strong> {{ session.user.name }}</p>
        <p class="text-(--ui-text-muted) text-sm">
          This page was rendered on the <strong>{{ renderedOn }}</strong
          >. Navigate here via a link to see "client", or reload the page to see "server".
        </p>
      </div>
    </UPageCard>
  </UContainer>
</template>
