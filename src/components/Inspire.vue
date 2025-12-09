<script setup>
import Card from "./Card.vue";
import axios from "axios";
import { ref } from "vue";

const imagens = ref([]);

async function carregarImagens() {
  const res = await axios.get("https://picsum.photos/v2/list?page=3&limit=30");
  imagens.value = res.data;
}
carregarImagens();
</script>

<template>
  <h2>Inspire-se</h2>

  <section class="inspire">
    <Card
      v-for="img in imagens"
      :key="img.id"
      :imagem="img.download_url"
    />
  </section>
</template>

<style scoped lang="scss">
.inspire {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 10px;
  margin: 2rem;
}
</style>
