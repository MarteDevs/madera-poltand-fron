<template>
  <PageLayout title="Licencias y Equipos Autorizados">
    <template #actions>
      <button class="btn btn-outline-primary btn-sm" @click="cargarLicencias" :disabled="cargando">
        <i class="bi bi-arrow-clockwise me-1"></i> Actualizar
      </button>
    </template>

    <!-- Resumen rápido -->
    <div class="row g-3 mb-3">
      <div class="col-6 col-md-3">
        <div class="mp-card p-3">
          <div class="text-muted small fw-semibold">Pendientes</div>
          <div class="fs-4 fw-bold text-warning">{{ conteo.pendientes }}</div>
        </div>
      </div>
      <div class="col-6 col-md-3">
        <div class="mp-card p-3">
          <div class="text-muted small fw-semibold">Activos</div>
          <div class="d-flex align-items-baseline gap-2">
            <span class="fs-4 fw-bold text-success">{{ conteo.activos }}</span>
            <span v-if="conteo.expirados > 0" class="badge bg-dark" style="font-size: 0.7rem;">
              {{ conteo.expirados }} expirado{{ conteo.expirados > 1 ? 's' : '' }}
            </span>
          </div>
        </div>
      </div>
      <div class="col-6 col-md-3">
        <div class="mp-card p-3">
          <div class="text-muted small fw-semibold">Revocados</div>
          <div class="fs-4 fw-bold text-danger">{{ conteo.revocados }}</div>
        </div>
      </div>
      <div class="col-6 col-md-3">
        <div class="mp-card p-3">
          <div class="text-muted small fw-semibold">Total Equipos</div>
          <div class="fs-4 fw-bold text-primary">{{ licencias.length }}</div>
        </div>
      </div>
    </div>

    <!-- Filtros y Tabla -->
    <div class="mp-card p-0 overflow-hidden">
      <div class="p-3 border-bottom d-flex flex-wrap gap-2 bg-light bg-opacity-50 align-items-center">
        <div class="position-relative" style="max-width: 280px; flex-grow: 1;">
          <i class="bi bi-search position-absolute top-50 translate-middle-y text-muted" style="left: 12px; font-size: 0.9rem;"></i>
          <input
            type="text"
            class="form-control form-control-sm ps-4"
            placeholder="Buscar usuario, PC o HWID..."
            v-model="busqueda"
          >
        </div>

        <select class="form-select form-select-sm" style="width: auto; min-width: 170px;" v-model="filtroApp">
          <option value="">Todos los programas</option>
          <option v-for="app in appsDisponibles" :key="app" :value="app">{{ app }}</option>
        </select>

        <select class="form-select form-select-sm" style="width: auto; min-width: 150px;" v-model="filtroEstado">
          <option value="">Todos los estados</option>
          <option value="PENDIENTE">Pendiente</option>
          <option value="ACTIVO">Activo</option>
          <option value="EXPIRADO">Expirado</option>
          <option value="REVOCADO">Revocado</option>
        </select>
      </div>

      <div class="table-responsive">
        <table class="table table-hover mb-0">
          <thead>
            <tr>
              <th>Programa</th>
              <th>Solicitante / PC</th>
              <th>HWID</th>
              <th>Estado</th>
              <th>Expiración</th>
              <th>Último Acceso</th>
              <th>Notas</th>
              <th class="text-end">Acciones</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="cargando">
              <td colspan="8" class="text-center py-4 text-muted">
                <div class="spinner-border spinner-border-sm me-2"></div>Cargando equipos...
              </td>
            </tr>
            <tr v-else-if="licenciasFiltradas.length === 0">
              <td colspan="8" class="text-center py-4 text-muted">
                No hay equipos registrados con los filtros actuales.
              </td>
            </tr>
            <tr v-for="item in licenciasFiltradas" :key="item.id" class="align-middle">
              <td>
                <span class="badge bg-primary bg-opacity-10 text-primary border border-primary border-opacity-25">
                  {{ item.app_codigo }}
                </span>
              </td>
              <td>
                <div class="fw-semibold">{{ item.usuario_solicitante || 'Sin nombre' }}</div>
                <div class="small text-muted">
                  <i class="bi bi-pc-display me-1"></i>{{ item.nombre_pc || 'PC desconocida' }}
                  <span v-if="item.ultima_ip" class="ms-2 text-secondary">({{ item.ultima_ip }})</span>
                </div>
              </td>
              <td>
                <div class="d-flex align-items-center gap-1">
                  <code class="small text-dark bg-light px-2 py-1 rounded border">{{ item.hwid.slice(0, 12) }}...</code>
                  <button class="btn btn-link btn-sm p-0 text-muted" @click="copiarHwid(item.hwid)" title="Copiar HWID completo">
                    <i class="bi bi-clipboard"></i>
                  </button>
                </div>
              </td>
              <td>
                <span class="badge" :class="estaExpirado(item) ? 'bg-dark' : badgeEstado(item.estado)">
                  {{ estaExpirado(item) ? 'EXPIRADO' : item.estado }}
                </span>
              </td>
              <td class="small" :class="estaExpirado(item) ? 'text-danger fw-semibold' : ''">
                <i v-if="estaExpirado(item)" class="bi bi-exclamation-triangle-fill me-1" title="Licencia vencida"></i>
                {{ item.fecha_expiracion ? formatearFecha(item.fecha_expiracion) : 'Sin límite' }}
              </td>
              <td class="small text-muted">
                {{ item.ultimo_acceso ? formatearFechaHora(item.ultimo_acceso) : 'Nunca' }}
              </td>
              <td class="small text-muted" style="max-width: 180px;">
                <span class="text-truncate d-inline-block" style="max-width: 170px;" :title="item.notas || ''">
                  {{ item.notas || '—' }}
                </span>
              </td>
              <td class="text-end text-nowrap">
                <button
                  v-if="item.estado !== 'ACTIVO'"
                  class="btn btn-sm btn-success me-1"
                  @click="cambiarEstadoRapido(item, 'ACTIVO')"
                  title="Aprobar acceso"
                >
                  <i class="bi bi-check-lg"></i> Aprobar
                </button>
                <button
                  v-if="item.estado !== 'REVOCADO'"
                  class="btn btn-sm btn-outline-danger me-1"
                  @click="cambiarEstadoRapido(item, 'REVOCADO')"
                  title="Revocar acceso"
                >
                  <i class="bi bi-slash-circle"></i> Revocar
                </button>
                <button
                  class="btn btn-sm btn-outline-primary me-1"
                  @click="editarLicencia(item)"
                  title="Editar expiración y notas"
                >
                  <i class="bi bi-pencil"></i>
                </button>
                <button
                  class="btn btn-sm btn-outline-secondary"
                  @click="eliminarLicencia(item)"
                  title="Eliminar registro"
                >
                  <i class="bi bi-trash"></i>
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </PageLayout>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import Swal from 'sweetalert2';
import api from '../api/axios';
import PageLayout from '../components/PageLayout.vue';
import { useToastStore } from '../stores/toast.store';

const toast = useToastStore();

const licencias = ref([]);
const cargando = ref(false);
const busqueda = ref('');
const filtroApp = ref('');
const filtroEstado = ref('');

const cargarLicencias = async () => {
  cargando.value = true;
  try {
    const { data } = await api.get('/licencias');
    licencias.value = data;
  } catch (error) {
    toast.error(error.response?.data?.mensaje || 'Error al cargar las licencias');
  } finally {
    cargando.value = false;
  }
};

const appsDisponibles = computed(() => {
  const set = new Set(licencias.value.map((l) => l.app_codigo).filter(Boolean));
  return Array.from(set).sort();
});

const hoyLocalYMD = () => {
  const d = new Date();
  const y = d.getFullYear();
  const m = String(d.getMonth() + 1).padStart(2, '0');
  const day = String(d.getDate()).padStart(2, '0');
  return `${y}-${m}-${day}`;
};

const estaExpirado = (item) => {
  if (!item || item.estado !== 'ACTIVO' || !item.fecha_expiracion) return false;
  return formatearFecha(item.fecha_expiracion) < hoyLocalYMD();
};

const conteo = computed(() => ({
  pendientes: licencias.value.filter((l) => l.estado === 'PENDIENTE').length,
  activos: licencias.value.filter((l) => l.estado === 'ACTIVO' && !estaExpirado(l)).length,
  expirados: licencias.value.filter((l) => estaExpirado(l)).length,
  revocados: licencias.value.filter((l) => l.estado === 'REVOCADO').length,
}));

const licenciasFiltradas = computed(() => {
  const q = busqueda.value.trim().toLowerCase();
  return licencias.value.filter((item) => {
    if (filtroApp.value && item.app_codigo !== filtroApp.value) return false;
    if (filtroEstado.value === 'EXPIRADO') {
      if (!estaExpirado(item)) return false;
    } else if (filtroEstado.value === 'ACTIVO') {
      if (item.estado !== 'ACTIVO' || estaExpirado(item)) return false;
    } else if (filtroEstado.value && item.estado !== filtroEstado.value) {
      return false;
    }
    if (!q) return true;
    return (
      (item.usuario_solicitante || '').toLowerCase().includes(q) ||
      (item.nombre_pc || '').toLowerCase().includes(q) ||
      (item.hwid || '').toLowerCase().includes(q) ||
      (item.notas || '').toLowerCase().includes(q)
    );
  });
});

const badgeEstado = (estado) => {
  if (estado === 'ACTIVO') return 'bg-success';
  if (estado === 'REVOCADO') return 'bg-danger';
  return 'bg-warning text-dark';
};

const formatearFecha = (val) => {
  if (!val) return '';
  return String(val).slice(0, 10);
};

const formatearFechaHora = (val) => {
  if (!val) return '';
  const d = new Date(val);
  return isNaN(d.getTime()) ? String(val) : d.toLocaleString('es-PE');
};

const copiarHwid = async (hwid) => {
  try {
    await navigator.clipboard.writeText(hwid);
    toast.success('HWID copiado al portapapeles');
  } catch {
    toast.info(hwid);
  }
};

const cambiarEstadoRapido = async (item, nuevoEstado) => {
  const accion = nuevoEstado === 'ACTIVO' ? 'aprobar' : 'revocar';
  const res = await Swal.fire({
    title: `¿${nuevoEstado === 'ACTIVO' ? 'Aprobar' : 'Revocar'} equipo?`,
    text: `${item.usuario_solicitante || item.nombre_pc || item.hwid} (${item.app_codigo})`,
    icon: nuevoEstado === 'ACTIVO' ? 'question' : 'warning',
    showCancelButton: true,
    confirmButtonText: `Sí, ${accion}`,
    cancelButtonText: 'Cancelar',
    confirmButtonColor: nuevoEstado === 'ACTIVO' ? '#198754' : '#dc3545',
  });
  if (!res.isConfirmed) return;

  try {
    await api.put(`/licencias/${item.id}/estado`, {
      estado: nuevoEstado,
      fecha_expiracion: item.fecha_expiracion ? String(item.fecha_expiracion).slice(0, 10) : null,
      notas: item.notas ?? null,
    });
    toast.success(`Equipo actualizado a ${nuevoEstado}`);
    await cargarLicencias();
  } catch (error) {
    toast.error(error.response?.data?.mensaje || 'No se pudo actualizar el estado');
  }
};

const escaparHtmlAttr = (str) =>
  String(str || '')
    .replace(/&/g, '&amp;')
    .replace(/"/g, '&quot;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;');

const editarLicencia = async (item) => {
  const expActual = item.fecha_expiracion ? String(item.fecha_expiracion).slice(0, 10) : '';
  const { value: formValues } = await Swal.fire({
    title: 'Editar Licencia',
    html: `
      <div class="text-start">
        <label class="form-label small fw-bold">Estado</label>
        <select id="swal-estado" class="form-select form-select-sm mb-3">
          <option value="PENDIENTE" ${item.estado === 'PENDIENTE' ? 'selected' : ''}>PENDIENTE</option>
          <option value="ACTIVO" ${item.estado === 'ACTIVO' ? 'selected' : ''}>ACTIVO</option>
          <option value="REVOCADO" ${item.estado === 'REVOCADO' ? 'selected' : ''}>REVOCADO</option>
        </select>
        <label class="form-label small fw-bold">Fecha de expiración (opcional)</label>
        <input id="swal-exp" type="date" class="form-control form-control-sm mb-3" value="${expActual}">
        <label class="form-label small fw-bold">Notas / Oficina</label>
        <input id="swal-notas" type="text" class="form-control form-control-sm" value="${escaparHtmlAttr(item.notas)}" placeholder="Ej: PC Operaciones Mina">
      </div>
    `,
    focusConfirm: false,
    showCancelButton: true,
    confirmButtonText: 'Guardar',
    cancelButtonText: 'Cancelar',
    preConfirm: () => ({
      estado: document.getElementById('swal-estado').value,
      fecha_expiracion: document.getElementById('swal-exp').value || null,
      notas: document.getElementById('swal-notas').value || null,
    }),
  });

  if (!formValues) return;

  try {
    await api.put(`/licencias/${item.id}/estado`, formValues);
    toast.success('Licencia actualizada');
    await cargarLicencias();
  } catch (error) {
    toast.error(error.response?.data?.mensaje || 'Error al guardar cambios');
  }
};

const eliminarLicencia = async (item) => {
  const res = await Swal.fire({
    title: '¿Eliminar registro?',
    text: `Se eliminará ${item.usuario_solicitante || item.nombre_pc || item.hwid}. Si vuelve a abrir la app, se registrará como PENDIENTE.`,
    icon: 'warning',
    showCancelButton: true,
    confirmButtonText: 'Eliminar',
    cancelButtonText: 'Cancelar',
    confirmButtonColor: '#dc3545',
  });
  if (!res.isConfirmed) return;

  try {
    await api.delete(`/licencias/${item.id}`);
    toast.success('Registro eliminado');
    await cargarLicencias();
  } catch (error) {
    toast.error(error.response?.data?.mensaje || 'Error al eliminar');
  }
};

onMounted(cargarLicencias);
</script>
