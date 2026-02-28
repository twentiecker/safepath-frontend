<script setup>
import { onMounted, ref } from "vue";
import L from "leaflet";
import axios from "axios";

let map;
let hazardLayer;
let startMarker;
let endMarker;
let shortestPolyline;
let safestPolyline;

const startIcon = L.icon({
  iconUrl: "https://maps.google.com/mapfiles/ms/icons/green-dot.png",
  iconSize: [32, 32],
});

const endIcon = L.icon({
  iconUrl: "https://maps.google.com/mapfiles/ms/icons/red-dot.png",
  iconSize: [32, 32],
});

onMounted(() => {
  map = L.map("map").setView([-6.2, 106.8], 14);

  L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
    attribution: "© OpenStreetMap contributors",
  }).addTo(map);

  // ===== HAZARD LAYER =====
  hazardLayer = L.layerGroup().addTo(map);

  setInterval(() => {
    if (start.value && end.value) {
      fetchRoute();
    }
  }, 5000); // setiap 5 detik
});

const BASE_URL = import.meta.env.VITE_BASE_URL;
const fetchRoute = async () => {
  const res = await axios.post(
    `${BASE_URL}/evacuate?start=${start.value}&end=${end.value}`,
  );
  console.log(BASE_URL);
  console.log(res.data);

  hazardLayer.clearLayers();

  res.data.hazards.forEach((zone) => {
    L.circle([zone.lat, zone.lng], {
      radius: zone.radius * 111000, // convert approx degree to meter
      color: "red",
      fillColor: "red",
      fillOpacity: 0.3,
    }).addTo(hazardLayer);
  });

  const shortestCoords = res.data.shortest_coords;
  const safestCoords = res.data.safest_coords;

  if (startMarker) map.removeLayer(startMarker);
  if (endMarker) map.removeLayer(endMarker);
  if (shortestPolyline) map.removeLayer(shortestPolyline);
  if (safestPolyline) map.removeLayer(safestPolyline);

  startMarker = L.marker(safestCoords[0], { icon: startIcon })
    .addTo(map)
    .bindPopup("Start");
  endMarker = L.marker(safestCoords[safestCoords.length - 1], { icon: endIcon })
    .addTo(map)
    .bindPopup("Shelter");

  let color = "green";
  if (res.data.safest_risk_level.toLowerCase() === "high") color = "red";
  if (res.data.safest_risk_level.toLowerCase() === "medium") color = "orange";

  shortestPolyline = L.polyline(shortestCoords, {
    color: "blue",
    dashArray: "5,5",
  }).addTo(map);
  safestPolyline = L.polyline(safestCoords, { color }).addTo(map);
  map.fitBounds(safestPolyline.getBounds());
};

const nodes = ref(Array.from({ length: 25 }, (_, i) => `N${i + 1}`));
const start = ref(null);
const end = ref(null);
</script>

<template>
  <div class="flex flex-col gap-3">
    <div id="map" class="h-[500px] rounded-xl shadow"></div>
    <div class="flex gap-3 mb-4">
      <Select v-model="start" :options="nodes" placeholder="Start" />
      <Select v-model="end" :options="nodes" placeholder="End" />
      <Button label="Evakuasi" @click="fetchRoute" />
    </div>
  </div>
</template>
