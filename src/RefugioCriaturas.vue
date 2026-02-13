<script setup>
import { ref, computed } from "vue";

// Estado del formulario
const criaturaForm = ref({
  nombre: "",
  edad: null,
  especie: "",
  peligro: "",
  cuarentena: false,
  comentarios: ""
});

//lista de criaturas
const criaturas = ref([]);

//control de edición
const editIndex = ref(null);

//índice de Riesgo Total (computed)
const indiceRiesgo = computed(() => {
  return criaturas.value
    .filter(c => c.peligro === "Alto")
    .reduce((acc, c) => acc + (c.edad || 0), 0);
});

//guardar criatura (función)
function guardarCriatura() {
  if (editIndex.value !== null) {
    criaturas.value[editIndex.value] = { ...criaturaForm.value };
    editIndex.value = null;
  } else {
    criaturas.value.push({ ...criaturaForm.value });
  }
  limpiarFormulario();
}

//Eliminar criatura
function eliminarCriatura(index) {
  criaturas.value.splice(index, 1);
}

// Función: Editar criatura
function editarCriatura(index) {
  criaturaForm.value = { ...criaturas.value[index] };
  editIndex.value = index;
}

// Función: Reporte de cuarentena
function reporteCuarentena() {
  const enCuarentena = criaturas.value
    .filter(c => c.cuarentena)
    .map(c => c.nombre);
  console.log("Criaturas en cuarentena:", enCuarentena.join(", "));
}

// Función: Limpiar formulario
function limpiarFormulario() {
  criaturaForm.value = {
    nombre: "",
    edad: null,
    especie: "",
    peligro: "",
    cuarentena: false,
    comentarios: ""
  };
}
</script>

<template>
  <div class="container mt-4" style="background-color: aliceblue; padding: 20px; border-radius: 10px;">
    <!-- Título dinámico -->
    <h2>
      {{ editIndex !== null 
        ? `Actualizando a ${criaturaForm.nombre}` 
        : "🌟 Registrando nueva criatura 🌟" }}
    </h2>

    <!-- Formulario -->
    <form @submit.prevent="guardarCriatura">
      <div class="mb-3">
        <label>Nombre</label>
        <input v-model.trim="criaturaForm.nombre" class="form-control" />
      </div>

      <div class="mb-3">
        <label>Edad estimada</label>
        <input v-model.number="criaturaForm.edad" type="number" class="form-control" />
      </div>

      <div class="mb-3">
        <label>Especie</label>
        <select v-model="criaturaForm.especie" class="form-select">
          <option value="">Seleccione...</option>
          <option>Sasquatch</option>
          <option>Hada</option>
          <option>Yeti</option>
          <option>Dragón</option>
        </select>
      </div>

      <div class="mb-3">
        <label>Nivel de Peligro</label><br />
        <input type="radio" value="Bajo" v-model="criaturaForm.peligro" /> Bajo
        <input type="radio" value="Medio" v-model="criaturaForm.peligro" /> Medio
        <input type="radio" value="Alto" v-model="criaturaForm.peligro" /> Alto
      </div>

      <div class="mb-3">
        <input type="checkbox" v-model="criaturaForm.cuarentena" /> En cuarentena
      </div>

      <div class="mb-3">
        <label>Bitácora de comportamiento</label>
        <textarea v-model.lazy="criaturaForm.comentarios" class="form-control"></textarea>
      </div>

      <button 
        class="btn btn-primary" 
        :disabled="criaturaForm.nombre.length < 3">
        Guardar
      </button>
    </form>

    <!-- Panel de Control -->
    <h3 class="mt-4">Panel de Control</h3>
    <div v-if="criaturas.length === 0" class="alert alert-info">
      El refugio está vacío.
    </div>
    <table v-else class="table table-striped">
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Edad</th>
          <th>Especie</th>
          <th>Peligro</th>
          <th>Cuarentena</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(c, index) in criaturas" :key="index">
          <td>{{ c.nombre }}</td>
          <td>{{ c.edad }}</td>
          <td>{{ c.especie }}</td>
          <td>{{ c.peligro }}</td>
          <td>{{ c.cuarentena ? "Sí" : "No" }}</td>
          <td>
            <button class="btn btn-warning btn-sm" @click="editarCriatura(index)">Editar</button>
            <button class="btn btn-danger btn-sm" @click="eliminarCriatura(index)">Eliminar</button>
          </td>
        </tr>
      </tbody>
    </table>

    <!-- Índice de Riesgo -->
    <div class="mt-3">
      <strong>Índice de Riesgo Total:</strong> {{ indiceRiesgo }}
    </div>
    <div v-if="indiceRiesgo > 100" class="alert alert-danger mt-2">
      ⚠️ ¡Advertencia! El índice de riesgo supera el límite permitido.
    </div>

    <!-- Botón de reporte -->
    <button class="btn btn-secondary mt-3" @click="reporteCuarentena">
      Generar reporte de cuarentena
    </button>
  </div>
</template>