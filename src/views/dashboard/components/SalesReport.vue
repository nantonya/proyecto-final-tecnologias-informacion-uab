<script setup lang="ts">
import { computed, ref, onMounted } from 'vue';
import { useTheme } from 'vuetify';
import Papa from 'papaparse';

const theme = useTheme();

// === DATOS DEL CSV ===
const barSeries = ref<any[]>([]);
const barLabels = ref<string[]>([]);
const loading = ref(true);
const totalConsumo = ref(0);
const items = ref(['Today', 'This month', 'This year']);

// === LEER CSV AUTOMÁTICAMENTE ===
onMounted(() => {
  loadCSV('/src/assets/datos.csv'); // Ajusta la ruta según tu archivo
});

function loadCSV(path: string) {
  Papa.parse(path, {
    download: true,
    header: true,
    dynamicTyping: true,
    complete: (result) => {
      console.log('Resultado completo de PapaParse:', result);
      
      const rows = result.data as any[];
      console.log('Filas procesadas:', rows);

      if (!rows || rows.length === 0) {
        console.error('No hay datos en el CSV');
        loading.value = false;
        return;
      }

      // Filtrar filas válidas (que tengan Time)
      const filasValidas = rows.filter(row => row.Time != null && !isNaN(row.Time));

      // Extraer nombres de columnas (excluyendo "Time")
      const columns = Object.keys(filasValidas[0]).filter(c => c !== "Time" && c !== "");
      console.log('Columnas para el gráfico:', columns);
      
      if (columns.length === 0) {
        console.error('No se encontraron columnas válidas (excepto Time)');
        loading.value = false;
        return;
      }

      // Calcular el total de CADA COLUMNA (suma de todas sus filas) y formatear a 3 decimales
      const consumos = columns.map(col => {
        const totalColumna = filasValidas.reduce((sum, row) => {
          const value = row[col];
          return sum + (typeof value === 'number' ? value : 0);
        }, 0);
        // Formatear a 3 decimales para evitar precisión excesiva
        return parseFloat(totalColumna.toFixed(3));
      });

      // Preparar datos para el bar chart
      barLabels.value = columns;
      barSeries.value = [
        {
          name: 'Consumo Total (kWh)',
          data: consumos
        }
      ];

      totalConsumo.value = parseFloat(consumos.reduce((a, b) => a + b, 0).toFixed(3));
      
      console.log('Datos finales para bar chart:', {
        labels: barLabels.value,
        series: barSeries.value,
        totalConsumo: totalConsumo.value
      });
      
      loading.value = false;
    },
    error: (error) => {
      console.error('Error cargando CSV:', error);
      loading.value = false;
    }
  });
}

const chartOptions = computed(() => {
  return {
    chart: {
      type: 'bar',
      height: 360,
      fontFamily: `inherit`,
      foreColor: 'rgba(var(--v-theme-secondary), var(--v-high-opacity))',
      offsetY: 20,
      toolbar: {
        show: false
      }
    },
    dataLabels: {
      enabled: false
    },
    plotOptions: {
      bar: {
        columnWidth: '45%',
        borderRadius: 4,
        distributed: false,
        horizontal: false,
      }
    },
    xaxis: {
      categories: barLabels.value,
      labels: {
        style: {
          colors: 'rgba(var(--v-theme-secondary), var(--v-high-opacity))',
          fontSize: '12px'
        }
      }
    },
    yaxis: {
      title: {
        text: 'Consumo Total (kWh)',
        style: {
          color: 'rgba(var(--v-theme-secondary), var(--v-high-opacity))',
          fontSize: '12px'
        }
      },
      labels: {
        style: {
          colors: 'rgba(var(--v-theme-secondary), var(--v-high-opacity))',
          fontSize: '11px'
        },
        formatter: function(val: number) {
          return val.toFixed(2) + ' kWh'; // Mostrar 2 decimales en el eje Y
        }
      }
    },
    colors: ['rgba(var(--v-theme-primary), var(--v-high-opacity))'],
    stroke: {
      curve: 'smooth',
      width: 2,
      colors: ['transparent']
    },
    fill: {
      opacity: 1
    },
    legend: {
      position: 'top',
      horizontalAlign: 'right',
      markers: {
        width: 15,
        height: 15
      },
      labels: {
        colors: 'rgba(var(--v-theme-secondary), var(--v-high-opacity))'
      }
    },
    grid: {
      borderColor: 'rgba(var(--v-theme-borderLight), var(--v-high-opacity))'
    },
    tooltip: {
      theme: 'dark',
      y: {
        formatter: function(val: number) {
          return val.toFixed(3) + ' kWh'; // Mostrar 3 decimales en tooltip
        }
      }
    },
    responsive: [
      {
        breakpoint: 400,
        options: {
          plotOptions: {
            bar: {
              columnWidth: '65%'
            }
          }
        }
      },
      {
        breakpoint: 450,
        options: {
          plotOptions: {
            bar: {
              columnWidth: '55%'
            }
          }
        }
      },
      {
        breakpoint: 550,
        options: {
          plotOptions: {
            bar: {
              columnWidth: '45%'
            }
          }
        }
      },
      {
        breakpoint: 650,
        options: {
          plotOptions: {
            bar: {
              columnWidth: '35%'
            }
          }
        }
      },
      {
        breakpoint: 768,
        options: {
          plotOptions: {
            bar: {
              columnWidth: '30%'
            }
          }
        }
      },
      {
        breakpoint: 960,
        options: {
          plotOptions: {
            bar: {
              columnWidth: '30%'
            }
          }
        }
      },
      {
        breakpoint: 1150,
        options: {
          plotOptions: {
            bar: {
              columnWidth: '35%'
            }
          }
        }
      },
      {
        breakpoint: 1280,
        options: {
          plotOptions: {
            bar: {
              columnWidth: '30%'
            }
          }
        }
      },
      {
        breakpoint: 1360,
        options: {
          plotOptions: {
            bar: {
              columnWidth: '35%'
            }
          }
        }
      }
    ]
  };
});
</script>

<template>
  <v-card class="title-card" variant="text" rounded="md">
    <v-card-item class="pb-2 px-0 pt-0">
      <div class="d-flex justify-space-between">
        <v-card-title class="text-h5">Reporte de Consumo</v-card-title>
        <div style="min-width: 160px">
          <v-autocomplete
            id="autocomplete-input"
            model-value="Today"
            :items="items"
            color="primary"
            variant="outlined"
            hide-details
            density="compact"
          ></v-autocomplete>
        </div>
      </div>
    </v-card-item>
    <v-card-text variant="outlined" class="rounded-md">
      <div class="pt-5">
        <h6 class="text-h6 text-lightText mb-3">Consumo Total</h6>
        <h4 class="text-h4 mb-0">
          {{ loading ? 'Cargando...' : totalConsumo.toFixed(3) + ' kWh' }}
        </h4>
      </div>
      
      <div v-if="loading" class="text-center py-8">
        <v-progress-circular indeterminate color="primary" />
        <div class="mt-2">Cargando datos...</div>
      </div>
      
      <apexchart 
        v-else
        type="bar" 
        height="360" 
        class="consumoReport" 
        :options="chartOptions" 
        :series="barSeries"
      />
    </v-card-text>
  </v-card>
</template>

<style lang="scss">
.consumoReport {
  margin-top: -50px;
  .apexcharts-legend {
    .apexcharts-legend-series {
      display: flex !important;
      align-items: center;
    }
  }
}
</style>