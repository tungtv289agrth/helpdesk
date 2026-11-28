<script setup lang="ts">
import { Icon } from "frappe-ui/experimental";

const props = defineProps({
  name: {
    type: String,
    required: true,
  },
});
</script>

<!--
  frappe-ui 1.0.0-rc.1 dropped the FeatherIcon component. This local shim keeps
  the name-based API the app already uses, rendering through frappe-ui's lucide
  sprite Icon instead (the sprite is injected by spritePlugin in main.js).
  stroke-width 2 matches feather's default so existing icons keep their weight.
-->
<template>
  <Icon :name="props.name.replace(/^lucide-/, '')" :stroke-width="2" />
</template>
