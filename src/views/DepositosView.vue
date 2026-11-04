<template>
  <PageLayout title="Almacenes / Depósitos">
    <template #actions>
      <button class="btn-mp-primary" @click="abrirModal()">
        <i class="bi bi-plus-lg me-1"></i> Nuevo Almacén
      </button>
    </template>

    <!-- Stats Row -->
    <div class="row g-3 mb-4">
      <div class="col-6 col-md-6">
        <div class="mp-stat-card">
          <div class="mp-stat-icon" style="background:rgba(245,158,11,0.1);color:#d97706;">
            <i class="bi bi-building-fill"></i>
          </div>
          <div>
            <div class="mp-stat-value">{{ depositos.length }}</div>
            <div class="mp-stat-label">Almacenes / Canchas Activas</div>
          </div>
        </div>
      </div>
      <div class="col-6 col-md-6">
        <div class="mp-stat-card">
          <div class="mp-stat-icon" style="background:rgba(239,68,68,0.08);color:var(--mp-danger);">
            <i class="bi bi-archive"></i>
          </div>
          <div>
            <div class="mp-stat-value">{{ depositosDesactivados.length }}</div>
            <div class="mp-stat-label">Desactivados</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Tabs Activos / Desactivados -->
    <ul class="nav nav-tabs mb-4">
      <li class="nav-item">
        <button class="nav-link" :class="{ active: tabActiva === 'activos' }" @click="tabActiva = 'activos'">
          <i class="bi bi-building-fill me-1"></i> Almacenes Activos ({{ depositos.length }})
        </button>
      </li>
      <li class="nav-item">
        <button class="nav-link" :class="{ active: tabActiva === 'desactivados' }" @click="tabActiva = 'desactivados'">
          <i class="bi bi-archive me-1"></i> Desactivados ({{ depositosDesactivados.length }})
        </button>
      </li>
    </ul>

    <!-- TAB 1: ACTIVOS -->
    <div v-show="tabActiva === 'activos'" class="mp-card p-0 overflow-hidden">
      <div class="mp-card-header flex-wrap gap-2">
        <h6 class="mb-0 fw-semibold">Almacenes y Canchas Ormasan</h6>
        <div class="d-flex align-items-center gap-3">
          <div class="mp-search-box">
            <i class="bi bi-search"></i>
            <input type="text" v-model="busqueda" placeholder="Buscar almacén o cancha..." />
          </div>
          <span class="text-muted" style="font-size:0.8rem;">{{ depositosFiltrados.length }} resultados</span>
        </div>
      </div>
      <div class="table-responsive">
        <table class="table mp-table mb-0">
          <thead>
            <tr>
              <th style="width:60px;">#</th>
              <th>Nombre del Almacén / Cancha</th>
              <th>Fecha de Creación</th>
              <th class="text-center" style="width:120px;">Acciones</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="cargando">
              <td colspan="4" class="text-center py-5 text-muted">
                <div class="spinner-border spinner-border-sm me-2"></div>Cargando almacenes...
              </td>
            </tr>
            <tr v-else-if="depositosFiltrados.length === 0">
              <td colspan="4" class="text-center py-5">
                <div class="mp-empty-state">
                  <i class="bi bi-building"></i>
                  <p>No hay almacenes registrados</p>
                </div>
              </td>
            </tr>
            <tr v-for="(d, i) in depositosFiltrados" :key="d.id" class="mp-table-row" :style="{ animationDelay: `${i * 30}ms` }">
              <td class="text-muted fw-medium" style="font-size:0.8rem;">{{ d.id }}</td>
              <td>
                <div class="d-flex align-items-center gap-2">
                  <div class="mp-avatar-icon" style="background:rgba(245,158,11,0.1);color:#d97706;">
                    <i class="bi bi-box-seam"></i>
                  </div>
                  <div>
                    <span class="fw-semibold text-dark">{{ d.nombre }}</span>
                    <span class="badge bg-warning bg-opacity-10 text-dark border border-warning ms-2" style="font-size:0.68rem;">Ormasan</span>
                  </div>
                </div>
              </td>
              <td class="text-muted" style="font-size:0.85rem;">{{ d.created_at?.split('T')[0] || '—' }}</td>
              <td class="text-center">
                <div class="mp-action-group">
                  <button class="mp-action-btn mp-action-edit" @click="abrirModal(d)" title="Editar">
                    <i class="bi bi-pencil"></i>
                  </button>
                  <button class="mp-action-btn mp-action-delete" @click="desactivar(d.id, 'Pasará a la pestaña de Desactivados.')" title="Desactivar">
                    <i class="bi bi-trash"></i>
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- TAB 2: DESACTIVADOS -->
    <div v-show="tabActiva === 'desactivados'" class="mp-card p-0 overflow-hidden">
      <div class="mp-card-header flex-wrap gap-2">
        <h6 class="mb-0 fw-semibold">Almacenes Desactivados</h6>
        <div class="d-flex align-items-center gap-3">
          <div class="mp-search-box">
            <i class="bi bi-search"></i>
            <input type="text" v-model="busquedaDesactivados" placeholder="Buscar almacén desactivado..." />
          </div>
          <span class="text-muted" style="font-size:0.8rem;">{{ depositosDesactivadosFiltrados.length }} resultados</span>
        </div>
      </div>

      <div class="table-responsive">
        <table class="table mp-table mb-0">
          <thead>
            <tr>
              <th style="width:60px;">#</th>
              <th>Nombre</th>
              <th>Fecha de Creación</th>
              <th class="text-center" style="width:180px;">Acciones</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="cargandoDesactivados">
              <td colspan="4" class="text-center py-5 text-muted">
                <div class="spinner-border spinner-border-sm me-2"></div>Cargando almacenes desactivados...
              </td>
            </tr>
            <tr v-else-if="depositosDesactivadosFiltrados.length === 0">
              <td colspan="4" class="text-center py-5">
                <div class="mp-empty-state">
                  <i class="bi bi-check2-circle text-success" style="font-size:2rem;"></i>
                  <p class="mt-2 text-muted">No hay almacenes desactivados</p>
                </div>
              </td>
            </tr>
            <tr v-for="d in depositosDesactivadosFiltrados" :key="d.id" class="mp-table-row">
              <td class="text-muted fw-medium" style="font-size:0.8rem;">{{ d.id }}</td>
              <td>
                <span class="text-decoration-line-through me-2 text-muted">{{ d.nombre }}</span>
                <span class="badge bg-danger-subtle text-danger" style="font-size:0.7rem;">Inactivo</span>
              </td>
              <td class="text-muted" style="font-size:0.85rem;">{{ d.created_at?.split('T')[0] || '—' }}</td>
              <td class="text-center">
                <div class="d-flex justify-content-center gap-1">
                  <button class="btn btn-sm btn-outline-success d-flex align-items-center gap-1 py-1 px-2" @click="reactivar(d.id, 'Volverá al catálogo de almacenes activos.')" title="Reactivar almacén" style="font-size:0.78rem;">
                    <i class="bi bi-arrow-counterclockwise"></i> Reactivar
                  </button>
                  <button class="mp-action-btn mp-action-delete" @click="eliminarDefinitivo(d.id, 'Si el almacén no tiene ingresos asociados, se eliminará permanentemente.')" title="Eliminar definitivamente">
                    <i class="bi bi-trash"></i>
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Drawer Crear / Editar -->
    <CrudDrawer
      :open="drawerOpen"
      :title="(editando ? 'Editar' : 'Nuevo') + ' Almacén / Cancha'"
      :can-submit="isFormValid"
      :submitting="guardando"
      :progress-text="progressText"
      @close="drawerOpen = false"
      @submit="guardar"
    >
      <CrudField
        label="Nombre del Almacén o Cancha"
        required
        v-model="form.nombre"
        :error="displayError('nombre')"
        :touched="!!fieldTouched.nombre"
        hint="Ej: Cancha Ormasan Principal, Depósito San Martín, etc."
        placeholder="Nombre del almacén"
        @touch="validarCampo('nombre')"
      />
      <div v-if="error" class="alert alert-danger py-2 mt-2" style="font-size:0.85rem;">{{ error }}</div>
    </CrudDrawer>
  </PageLayout>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import PageLayout from '../components/PageLayout.vue';
import CrudDrawer from '../components/CrudDrawer.vue';
import CrudField from '../components/CrudField.vue';
import { confirmarConSwal, notificarConSwal } from '../utils/confirmUi';
import { useCrudCatalogo } from '../composables/useCrudCatalogo';
import { useCatalogosStore } from '../stores/catalogos.store';

const catalogStore = useCatalogosStore();
const tabActiva = ref('activos');
const drawerOpen = ref(false);

const {
  items: depositos,
  itemsDesactivados: depositosDesactivados,
  cargando,
  cargandoDesactivados,
  busqueda,
  busquedaDesactivados,
  filtrados: depositosFiltrados,
  desactivadosFiltrados: depositosDesactivadosFiltrados,
  editando,
  guardando,
  error,
  form,
  fieldErrors,
  fieldTouched,
  isFormValid,
  validarCampo,
  displayError,
  cargar: cargarDepositos,
  abrirModal: abrirModalBase,
  guardar: guardarBase,
  desactivar,
  reactivar,
  eliminarDefinitivo
} = useCrudCatalogo({
  resource: '/depositos-ormasan',
  formInicial: () => ({ id: null, nombre: '' }),
  validadores: {
    nombre: (v) => (!v || v.trim().length < 2) ? 'Mínimo 2 caracteres.' : null
  },
  onNotify: (msg, tipo) => {
    notificarConSwal(msg, tipo);
    // Recargar la lista global de depósitos en el store para que el modal de ingresos lo refleje al instante
    catalogStore.cargarCatalogos(true);
  },
  onConfirm: confirmarConSwal
});

const progressText = computed(() =>
  isFormValid.value ? '' : (fieldErrors.value.nombre || 'Completa los campos requeridos')
);

onMounted(() => {
  cargarDepositos();
});

const abrirModal = (d = null) => {
  abrirModalBase(d);
  drawerOpen.value = true;
};

const guardar = async () => {
  if (await guardarBase()) {
    drawerOpen.value = false;
    catalogStore.cargarCatalogos(true);
  }
};
</script>
