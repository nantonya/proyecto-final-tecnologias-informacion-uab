<script setup lang="ts">
import { computed, ref, onMounted } from 'vue';
import { useTheme } from 'vuetify';
import Papa from 'papaparse';

const theme = useTheme();
const primaryColor = theme.current.value.colors.primary;
const darkprimaryColor = theme.current.value.colors.darkprimary;

// === DATOS DEL CSV ===
const labels = ref<string[]>([]);
const series = ref<any[]>([]);
const tab = ref("one");
const loading = ref(true);

// === LEER CSV AUTOMÁTICAMENTE ===
onMounted(() => {
  loadCSV('/src/assets/datos.csv'); // Cambia la ruta según donde esté tu CSV
});

function loadCSV(path: string) {
  Papa.parse(path, {
    download: true,
    header: true,
    dynamicTyping: true,
    complete: (result) => {
      const rows = result.data as any[];
      console.log('Datos CSV cargados:', rows); // Para debug

      if (!rows || rows.length === 0) {
        console.error('No hay datos en el CSV');
        loading.value = false;
        return;
      }

      // Extraer nombres de columnas
      const columns = Object.keys(rows[0]);
      console.log('Columnas encontradas:', columns); // Para debug

      // X = columna "Time" (asegúrate que existe en tu CSV)
      labels.value = rows.map((r) => r.Time).filter(time => time != null);

      // Series = formato correcto para ApexCharts
      series.value = columns
        .filter((c) => c !== "Time")
        .map((col) => ({
          name: col,
          data: rows.map((r) => r[col]).filter(val => val != null)
        }));

      console.log('Series preparadas:', series.value); // Para debug
      loading.value = false;
    },
    error: (error) => {
      console.error('Error cargando CSV:', error);
      loading.value = false;
    }
  });
}

// === OPCIONES PARA APEXCHART ===
const chartOptionsCSV = computed(() => {
  return {
    chart: {
      type: 'area',
      height: 450,
      fontFamily: `inherit`,
      foreColor: 'rgba(var(--v-theme-secondary), var(--v-high-opacity))',
      toolbar: {
        show: false
      }
    },
    colors: [
      primaryColor,
      darkprimaryColor,
      '#ff9800',
      '#03a9f4',
      '#e91e63',
      '#ff0000'
    ],
    xaxis: {
      categories: labels.value,
      title: { text: "Tiempo Dias" }
    },
    yaxis: {
      title: { text: "Valores en KW" }
    },
    dataLabels: { 
      enabled: false 
    },
    stroke: {
      curve: 'smooth',
      width: 2
    },
    fill: {
      type: 'gradient',
      gradient: {
        shadeIntensity: 1,
        opacityFrom: 0.7,
        opacityTo: 0.4,
        stops: [0, 100]
      }
    },
    grid: {
      borderColor: 'rgba(var(--v-theme-borderLight), var(--v-high-opacity))'
    },
    legend: {
      show: true,
      position: 'top'
    },
    tooltip: {
      theme: 'dark'
    },
    noData: {
      text: loading.value ? 'Cargando datos...' : 'No hay datos disponibles',
      align: 'center',
      verticalAlign: 'middle'
    }
  };
});
</script>

<template>
  <v-card class="title-card" variant="text">
    <v-card-item class="pb-2 px-0 pt-0">
      <div class="d-flex justify-space-between">
        <v-card-title class="text-h5">Consumo</v-card-title>
        
        <div class="d-flex flex-wrap">
          <v-tabs v-model="tab" color="primary" class="tabBtn" density="compact" hide-slider>
            <v-tab value="one" class="mr-1" variant="outlined" rounded="md">Ver Datos</v-tab>
          </v-tabs>
        </div>
      </div>
    </v-card-item>

    <v-card-text class="rounded-md overflow-hidden">
      <v-window v-model="tab">
        <v-window-item value="one">
          <div v-if="loading" class="text-center py-4">
            <v-progress-circular 
              indeterminate 
              color="primary"
            />
            <div class="mt-2">Cargando datos...</div>
          </div>
          <apexchart
            v-else
            type="area"
            height="450"
            :options="chartOptionsCSV"
            :series="series"
          />
        </v-window-item>
      </v-window>
    </v-card-text>
  </v-card>
</template>