<script setup>
import { ref, computed, onMounted } from "vue";

const poundLive = ref("");
const allPounds = ref([]);
const displayIndex = ref(0);
const gbpAmount = ref(1); // Default to 1 GBP

// Get live rate every 60 seconds
setInterval(() => {
  fetch("https://api.frankfurter.app/latest?from=GBP&to=EUR")
    .then((response) => response.json())
    .then((data) => {
      const rate = data.rates.EUR;
      poundLive.value = `1 GBP = ${rate} EUR`;
      console.log("Updated live rate:", poundLive.value);
    })
    .catch((error) => console.error("Error:", error));
}, 60000);

// Get historical rates
const today = new Date().toISOString().split("T")[0];

fetch(`https://api.frankfurter.app/2000-01-01..${today}?from=GBP&to=EUR`)
  .then((res) => res.json())
  .then((data) => {
    allPounds.value = Object.entries(data.rates).map(([date, rate]) => ({
      date,
      rate: rate.EUR,
    }));

    displayIndex.value = allPounds.value.length - 1;
  });

// Computed value to show selected rate
const selectedRate = computed(() => {
  if (!allPounds.value.length) return null;
  return allPounds.value[displayIndex.value];
});

const convertedAmount = computed(() => {
  if (!selectedRate.value) return null;
  return (selectedRate.value.rate * gbpAmount.value).toFixed(4);
});

onMounted(() => {
  // Initial fetch for live rate
  fetch("https://api.frankfurter.app/latest?from=GBP&to=EUR")
    .then((response) => response.json())
    .then((data) => {
      const rate = data.rates.EUR;
      poundLive.value = `1 GBP = ${rate} EUR`;
      console.log("Initial live rate:", poundLive.value);
    })
    .catch((error) => console.error("Error:", error));
});
</script>

<template>
  <header>
    <h1>Retro Pound</h1>
  </header>

  <main>
    <p>Live GBP to EUR Exchange Rate:</p>
    <p>{{ poundLive }}</p>

    <div v-if="!allPounds.length">
      <p>Loading historical exchange rates...</p>
    </div>

    <div v-else>
      <div class="separator" />

      <div>
        <label for="gbpAmount"><strong>Amount in GBP:</strong></label>
        <input
          id="gbpAmount"
          type="number"
          min="0"
          v-model.number="gbpAmount"
          style="margin-left: 10px; width: 100px"
        />
      </div>

      <p>
        <strong>{{ gbpAmount }} GBP =</strong>
        {{ convertedAmount }} EUR on <mark>{{ selectedRate.date }}</mark>
      </p>
      <small>
        Today's date: {{ new Date(selectedRate.date).toLocaleDateString() }}. If
        <mark>{{ selectedRate.date }}</mark> is in the past, the rate is historical.
      </small>

      <input
        type="range"
        min="0"
        :max="allPounds.length - 1"
        v-model="displayIndex"
      />
    </div>
  </main>
</template>

<style scoped>
h1 {
  font-family: "Courier New", Courier, monospace;
  color: #333;
}

p {
  font-family: "Courier New", Courier, monospace;
  color: #e6e6e6;
  font-size: 1.2em;
}

header {
  background-color: #f0f0f0;
  padding: 20px;
  text-align: center;
}

main {
  padding: 20px;
  text-align: center;
}

input[type="range"] {
  width: 100%;
  margin-top: 20px;
}

.separator {
  height: 1px;
  background-color: #ccc;
  margin: 20px 0;
}
</style>
