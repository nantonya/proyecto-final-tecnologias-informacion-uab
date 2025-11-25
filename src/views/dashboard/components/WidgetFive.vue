<script setup lang="ts">
import { shallowRef, ref, onMounted } from 'vue';
import { useTheme } from 'vuetify';
import Papa from 'papaparse';

// icons
import { RiseOutlined, FallOutlined } from '@ant-design/icons-vue';

const theme = useTheme();
const loading = ref(true);

// Cards dinámicas basadas en el CSV
const consumptionCards = shallowRef<any[]>([]);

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
      const rows = result.data as any[];
      
      if (!rows || rows.length === 0) {
        console.error('No hay datos en el CSV');
        loading.value = false;
        return;
      }

      // Filtrar filas válidas (que tengan Time)
      const filasValidas = rows.filter(row => row.Time != null && !isNaN(row.Time));

      // Extraer nombres de columnas (excluyendo "Time")
      const columns = Object.keys(filasValidas[0]).filter(c => c !== "Time" && c !== "");
      
      if (columns.length === 0) {
        console.error('No se encontraron columnas válidas (excepto Time)');
        loading.value = false;
        return;
      }

      // Calcular el total de CADA COLUMNA (suma de todas sus filas)
      const consumosIndividuales = columns.map(col => {
        const totalColumna = filasValidas.reduce((sum, row) => {
          const value = row[col];
          return sum + (typeof value === 'number' ? value : 0);
        }, 0);
        return {
          nombre: col,
          total: parseFloat(totalColumna.toFixed(3))
        };
      });

      // Calcular total general
      const totalGeneral = parseFloat(consumosIndividuales.reduce((sum, consumo) => sum + consumo.total, 0).toFixed(3));

      // Crear las cards
      consumptionCards.value = [
        // Primera card: Total General
        {
          name: 'Consumo Total General',
          earn: `${totalGeneral} KW`,
          percent: '100%',
          color: 'primary',
          icon: RiseOutlined,
          text: 'Total acumulado de todos los dispositivos'
        },
        // Cards individuales para cada dispositivo
        ...consumosIndividuales.map((consumo, index) => {
          const porcentaje = totalGeneral > 0 ? ((consumo.total / totalGeneral) * 100).toFixed(1) + '%' : '0%';
          const colors = ['success', 'warning', 'info', 'error', 'secondary'];
          const color = colors[index % colors.length];
          
          return {
            name: `Consumo ${consumo.nombre}`,
            earn: `${consumo.total} KW`,
            percent: porcentaje,
            color: color,
            icon: RiseOutlined,
            text: `Representa el ${porcentaje} del total`
          };
        })
      ];

      console.log('Cards creadas:', consumptionCards.value);
      loading.value = false;
    },
    error: (error) => {
      console.error('Error cargando CSV:', error);
      loading.value = false;
    }
  });
}

// Datos estáticos de respaldo (opcional)
const fallbackCards = shallowRef([
  {
    name: 'Total Page Views',
    earn: '4,42,236',
    percent: '59.3%',
    color: 'primary',
    icon: RiseOutlined,
    text: '35,000'
  },
  {
    name: 'Total Users',
    earn: '78,250',
    percent: '70.5%',
    color: 'success',
    icon: RiseOutlined,
    text: '8,900'
  },
]);
</script>

<template>
  <v-row class="my-0">
    <v-col 
      cols="12" 
      sm="6" 
      md="3" 
      v-for="(card, i) in loading ? fallbackCards : consumptionCards" 
      :key="i" 
      :value="card"
    >
      <v-card elevation="0">
        <v-card variant="outlined">
          <v-card-text>
            <div class="d-flex align-items-center justify-space-between">
              <div>
                <h6 class="text-h6 text-lightText mb-1">{{ card.name }}</h6>
                <h4 class="text-h4 d-flex align-center mb-0">
                  {{ card.earn }}
                  <v-chip 
                    :color="card.color" 
                    :border="`${card.color} solid thin opacity-50`" 
                    class="ml-2" 
                    size="small" 
                    label
                  >
                    <template v-slot:prepend>
                      <component 
                        :is="card.icon" 
                        :style="{ fontSize: '12px' }" 
                        :class="'mr-1 text-' + card.color" 
                      />
                    </template>
                    {{ card.percent }}
                  </v-chip>
                </h4>
                <span class="text-lightText text-caption pt-5 d-block">
                  {{ card.text }}
                </span>
              </div>
            </div>
          </v-card-text>
        </v-card>
      </v-card>
    </v-col>
  </v-row>
</template>