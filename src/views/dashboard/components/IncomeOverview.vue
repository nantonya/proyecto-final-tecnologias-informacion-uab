<script setup lang="ts">
import { computed, ref, onMounted } from 'vue';
import { useTheme } from 'vuetify';
import Papa from 'papaparse';
import UiTitleCard from '@/components/shared/UiTitleCard.vue';

const theme = useTheme();
const InfoColor = theme.current.value.colors.info;

// === DATOS DEL CSV ===
const pieSeries = ref<number[]>([]);
const pieLabels = ref<string[]>([]);
const loading = ref(true);
const totalGeneral = ref(0);
const diasRegistrados = ref(0);
const consumosIndividuales = ref<{nombre: string, total: number, porcentaje: number}[]>([]);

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
      diasRegistrados.value = filasValidas.length;

      console.log('Días registrados:', diasRegistrados.value);
      console.log('Primera fila válida:', filasValidas[0]);

      // Extraer nombres de columnas (excluyendo "Time")
      const columns = Object.keys(filasValidas[0]).filter(c => c !== "Time" && c !== "");
      console.log('Columnas para el gráfico:', columns);
      
      if (columns.length === 0) {
        console.error('No se encontraron columnas válidas (excepto Time)');
        loading.value = false;
        return;
      }

      // Calcular el total de CADA COLUMNA (suma de todas sus filas)
      const consumos = columns.map(col => {
        const totalColumna = filasValidas.reduce((sum, row) => {
          const value = row[col];
          return sum + (typeof value === 'number' ? value : 0);
        }, 0);
        console.log(`Total para ${col}:`, totalColumna);
        return {
          nombre: col,
          total: totalColumna
        };
      });

      // Calcular total general (suma de todos los consumos)
      totalGeneral.value = consumos.reduce((sum, consumo) => sum + consumo.total, 0);
      
      // Calcular porcentajes y preparar datos para el pie chart
      consumosIndividuales.value = consumos.map(consumo => ({
        ...consumo,
        porcentaje: totalGeneral.value > 0 ? (consumo.total / totalGeneral.value) * 100 : 0
      }));

      // Ordenar de mayor a menor consumo
      consumosIndividuales.value.sort((a, b) => b.total - a.total);

      // Preparar datos para el pie chart
      pieLabels.value = consumosIndividuales.value.map(c => c.nombre);
      pieSeries.value = consumosIndividuales.value.map(c => c.total);

      console.log('Datos finales para pie chart:', {
        labels: pieLabels.value,
        series: pieSeries.value,
        totalGeneral: totalGeneral.value,
        consumosIndividuales: consumosIndividuales.value
      });
      
      loading.value = false;
    },
    error: (error) => {
      console.error('Error cargando CSV:', error);
      loading.value = false;
    }
  });
}

// Colores para el pie chart
const pieColors = computed(() => {
  return [
    InfoColor,
    '#00E396', // verde
    '#FEB019', // amarillo
    '#FF4560', // rojo
    '#775DD0', // morado
    '#546E7A', // gris azulado
    '#26A69A', // teal
    '#D10CE8'  // magenta
  ];
});

const chartOptionsPie = computed(() => {
  return {
    chart: {
      type: 'pie',
      height: 350,
      fontFamily: `inherit`,
      foreColor: '#a1aab2',
      toolbar: {
        show: false
      }
    },
    labels: pieLabels.value,
    colors: pieColors.value,
    dataLabels: {
      enabled: true,
      formatter: function (val: number) {
        return Math.round(val) + '%';
      },
      style: {
        fontSize: '12px',
        fontFamily: 'inherit',
        fontWeight: '400'
      },
      dropShadow: {
        enabled: false
      }
    },
    legend: {
      position: 'right',
      fontSize: '14px',
      fontFamily: 'inherit',
      fontWeight: '400',
      labels: {
        colors: '#a1aab2'
      },
      itemMargin: {
        horizontal: 10,
        vertical: 5
      }
    },
    plotOptions: {
      pie: {
        expandOnClick: true,
        donut: {
          size: '60%',
          labels: {
            show: true,
            name: {
              show: true,
              fontSize: '14px',
              fontFamily: 'inherit',
              color: '#a1aab2'
            },
            value: {
              show: true,
              fontSize: '20px',
              fontFamily: 'inherit',
              fontWeight: '600',
              color: theme.current.value.colors.primary,
              formatter: function (val: string) {
                return Math.round(parseFloat(val)).toString();
              }
            },
            total: {
              show: true,
              label: 'Total',
              color: '#a1aab2',
              fontSize: '14px',
              formatter: function (w: any) {
                return Math.round(w.globals.seriesTotals.reduce((a: number, b: number) => a + b, 0)).toString();
              }
            }
          }
        }
      }
    },
    stroke: {
      show: true,
      width: 2,
      colors: ['transparent']
    },
    tooltip: {
      theme: 'dark',
      y: {
        formatter: function (val: number) {
          return Math.round(val) + ' KW';
        }
      }
    },
    responsive: [{
      breakpoint: 768,
      options: {
        chart: {
          height: 300
        },
        legend: {
          position: 'bottom'
        }
      }
    }]
  };
});
</script>

<template>
  <UiTitleCard title="Distribución de Consumo Total" class-name="pt-5 px-0 rounded-md overflow-hidden">
    <div class="px-5 pb-4">
      <h6 class="text-h6 text-lightText mb-2">Resumen de 32 días</h6>
      <div class="d-flex justify-space-between align-center">
        <h3 class="text-h3 mb-0">
          {{ loading ? 'Cargando...' : Math.round(totalGeneral).toLocaleString() }} KW
        </h3>
        <v-chip color="primary" variant="outlined">
          {{ diasRegistrados }} días
        </v-chip>
      </div>
    </div>
    
    <div v-if="loading" class="text-center py-8">
      <v-progress-circular indeterminate color="primary" />
      <div class="mt-2">Cargando datos...</div>
    </div>
    
    <div v-else-if="pieSeries.length === 0" class="text-center py-8">
      <div class="text-h6 text-warning">No hay datos disponibles</div>
      <div class="text-caption mt-2">Verifica que el CSV tenga el formato correcto</div>
    </div>
    
    <div v-else class="d-flex flex-wrap">
      <!-- Gráfico de Pastel -->
      <div class="flex-grow-1" style="min-width: 300px;">
        <apexchart 
          type="pie" 
          height="350" 
          :options="chartOptionsPie" 
          :series="pieSeries"
        />
      </div>
      
      <!-- Información Detallada -->
      <div class="flex-shrink-1 pa-4" style="min-width: 250px; max-width: 300px;">
        <h6 class="text-h6 text-lightText mb-3">Desglose por Dispositivo</h6>
        <v-list density="compact" class="bg-transparent">
          <v-list-item 
            v-for="(consumo, index) in consumosIndividuales" 
            :key="consumo.nombre"
            class="px-0"
          >
            <template v-slot:prepend>
              <v-avatar :color="pieColors[index % pieColors.length]" size="20" />
            </template>
            <v-list-item-title class="text-body-2">
              {{ consumo.nombre }}
            </v-list-item-title>
            <v-list-item-subtitle class="text-caption">
              {{ Math.round(consumo.total).toLocaleString() }} KW
            </v-list-item-subtitle>
            <template v-slot:append>
              <v-chip size="small" color="primary" variant="outlined">
                {{ Math.round(consumo.porcentaje) }}%
              </v-chip>
            </template>
          </v-list-item>
        </v-list>
        
        <v-divider class="my-3" />
        
        <div class="text-center">
          <div class="text-caption text-lightText">Promedio diario</div>
          <div class="text-h6 text-primary">
            {{ Math.round(totalGeneral / diasRegistrados) }} KW/día
          </div>
        </div>
      </div>
    </div>
  </UiTitleCard>
</template>