<template>
  <PageLayout title="Ingresos de Madera">
    <template #actions>
      <button class="btn btn-sm shadow-sm" :class="esMinimizado ? 'btn-warning fw-bold' : 'btn-primary'" @click="abrirModalIngreso">
        <i class="bi me-1" :class="esMinimizado ? 'bi-play-circle-fill' : 'bi-plus-lg'"></i>
        {{ esMinimizado ? 'Continuar Registro' : 'Registrar Ingreso' }}
      </button>
    </template>

    <!-- ===== TABS ===== -->
    <ul class="nav nav-tabs mb-4" id="ingresosTabs">
      <li class="nav-item">
        <button
          class="nav-link"
          :class="{ active: tabActiva === 'historial' }"
          @click="cambiarAHistorial"
        >
          <i class="bi bi-clock-history me-2"></i>
          Historial de Ingresos
          <span v-if="store.historial.length > 0" class="badge bg-secondary ms-2">
            {{ store.historial.length }}
          </span>
        </button>
      </li>
      <li class="nav-item">
        <button
          class="nav-link"
          :class="{ active: tabActiva === 'pendientes' }"
          @click="tabActiva = 'pendientes'"
        >
          <i class="bi bi-hourglass-split me-2"></i>
          Pendientes de Entrega
          <span v-if="store.pendientes.length > 0" class="badge bg-warning text-dark ms-2">
            {{ store.pendientes.length }}
          </span>
        </button>
      </li>
    </ul>

    <!-- ===== TAB: PENDIENTES ===== -->
    <div v-show="tabActiva === 'pendientes'">
      <div class="alert alert-info d-flex align-items-center gap-2 mb-4 py-2" style="font-size:0.85rem;">
        <i class="bi bi-info-circle-fill"></i>
        Aquí se muestran todos los ítems <strong>pendientes de entrega</strong>. Registra un ingreso para marcar cantidades recibidas.
      </div>

      <div class="mp-card p-0 overflow-hidden">
        <div class="px-4 py-3 border-bottom d-flex align-items-center justify-content-between">
          <h6 class="mb-0 fw-semibold">
            Items Pendientes de Entrega
            <span class="badge bg-warning text-dark ms-2">{{ store.pendientes.length }}</span>
          </h6>
        </div>
        <div class="table-responsive">
          <table class="table mb-0">
            <thead>
              <tr>
                <th>Código Req.</th>
                <th>Fecha Req.</th>
                <th>Mina</th>
                <th>Artículo</th>
                <th>Proveedor</th>
                <th class="text-end">Pedido</th>
                <th class="text-end">Entregado</th>
                <th class="text-end">Faltante</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="store.cargando">
                <td colspan="8" class="text-center py-5 text-muted">
                  <span class="spinner-border spinner-border-sm me-2"></span>Cargando...
                </td>
              </tr>
              <tr v-else-if="store.pendientes.length === 0">
                <td colspan="8" class="text-center py-5 text-success">
                  <i class="bi bi-check-circle fs-4 d-block mb-2"></i>¡Todo entregado! No hay faltantes.
                </td>
              </tr>
              <tr v-for="item in store.pendientes" :key="item.requerimiento_detalle_id">
                <td><span class="fw-medium text-primary">{{ item.codigo_req }}</span></td>
                <td><span class="badge bg-white text-dark border">{{ formatearFecha(item.fecha) || '—' }}</span></td>
                <td><span class="badge bg-light text-dark border">{{ item.mina }}</span></td>
                <td>{{ item.articulo }}</td>
                <td><span class="text-muted">{{ item.proveedor }}</span></td>
                <td class="text-end fw-medium">{{ item.pedido }}</td>
                <td class="text-end text-success">{{ item.entregado }}</td>
                <td class="text-end text-danger fw-semibold">{{ item.faltante }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- ===== TAB: HISTORIAL ===== -->
    <div v-show="tabActiva === 'historial'">
      <div class="alert alert-secondary d-flex align-items-center gap-2 mb-4 py-2" style="font-size:0.85rem;">
        <i class="bi bi-clock-history"></i>
        Registro de todos los viajes/ingresos de material procesados en el sistema.
      </div>

      <!-- Filtros del historial -->
      <div class="d-flex align-items-center flex-wrap gap-2 mb-3">
        <!-- Buscador -->
        <div class="req-search-box ms-0">
          <i class="bi bi-search"></i>
          <input 
            type="text" 
            v-model="filtroHistorialBuscar" 
            placeholder="Buscar código, viaje, vale..."
            style="width: 240px;"
          />
        </div>

        <!-- Mina -->
        <div class="filter-badge">
          <i class="bi bi-geo-alt-fill text-danger me-1"></i>
          <select v-model="filtroHistorialMina" class="filter-select-clean" style="width: 150px;">
            <option value="">Todas las Minas</option>
            <option v-for="m in catalogStore.minas" :key="m.id" :value="m.nombre">
              {{ m.nombre }}
            </option>
          </select>
        </div>

        <!-- Viajes -->
        <div class="filter-badge">
          <i class="bi bi-truck text-info me-1"></i>
          <select v-model="filtroHistorialViaje" class="filter-select-clean" style="width: 130px;">
            <option value="">Todos los Viajes</option>
            <option v-for="v in uniqueViajesHistorial" :key="v" :value="v">
              {{ v }}
            </option>
          </select>
        </div>

        <!-- Proveedor -->
        <div class="filter-badge">
          <i class="bi bi-building text-purple me-1" style="color:#7c3aed;"></i>
          <select v-model="filtroHistorialProveedor" class="filter-select-clean" style="width: 170px;">
            <option value="">Todos los Proveedores</option>
            <option v-for="p in catalogStore.proveedores" :key="p.id" :value="p.nombre">
              {{ p.nombre }}
            </option>
          </select>
        </div>

        <!-- Destino (tipo_pago) -->
        <div class="filter-badge">
          <i class="bi bi-pin-map-fill text-warning me-1"></i>
          <select v-model="filtroHistorialTipoPago" class="filter-select-clean" style="width: 155px;">
            <option value="">Todo Destino</option>
            <option value="MINA">A Mina</option>
            <option value="DEPOSITO_ORMASAN">Dep. Ormasan</option>
            <option value="DEPOSITO_PROVEEDOR">Dep. Proveedor</option>
            <option value="DIRECTO">Pago Directo</option>
          </select>
        </div>

        <!-- Mes -->
        <div class="filter-badge">
          <i class="bi bi-calendar3 text-success me-1"></i>
          <select v-model="filtroHistorialMes" class="filter-select-clean" style="width: 155px;">
            <option v-for="m in mesesOpciones" :key="m.value" :value="m.value">
              {{ m.label }}
            </option>
          </select>
        </div>

        <!-- Año -->
        <div class="filter-badge">
          <i class="bi bi-calendar-event text-warning me-1"></i>
          <select v-model="filtroHistorialAnio" class="filter-select-clean" style="width: 120px;">
            <option value="">Todos los Años</option>
            <option v-for="a in aniosDisponiblesHistorial" :key="a" :value="a">
              {{ a }}
            </option>
          </select>
        </div>

        <!-- Limpiar -->
        <button class="btn btn-sm btn-outline-secondary" style="border-radius: 20px; padding: 5px 15px;"
          @click="limpiarFiltrosHistorial"
          :disabled="!filtroHistorialBuscar && !filtroHistorialMina && !filtroHistorialViaje && !filtroHistorialProveedor && !filtroHistorialMes && !filtroHistorialAnio && !filtroHistorialTipoPago"
          title="Limpiar filtros">
          <i class="bi bi-trash3 me-1"></i> Limpiar
        </button>
      </div>

      <div class="mp-card p-0 overflow-hidden">
        <div class="px-4 py-3 border-bottom d-flex align-items-center justify-content-between flex-wrap gap-2">
          <h6 class="mb-0 fw-semibold">Ingresos Registrados</h6>
          <div class="d-flex align-items-center gap-3">
            <div class="d-flex align-items-center gap-2" style="font-size:0.8rem;">
              <span class="text-muted">Mostrar</span>
              <select v-model="porPagina" class="form-select form-select-sm" style="width:70px;">
                <option :value="10">10</option>
                <option :value="25">25</option>
                <option :value="50">50</option>
                <option :value="100">100</option>
              </select>
            </div>
            <div class="d-flex gap-2">
              <button class="btn btn-sm btn-outline-secondary" @click="store.cargarHistorial()" :disabled="store.cargandoHistorial">
                <span v-if="store.cargandoHistorial" class="spinner-border spinner-border-sm me-1"></span>
                <i v-else class="bi bi-arrow-clockwise me-1"></i>
                Actualizar
              </button>
            </div>
          </div>
        </div>
        <div class="table-responsive">
          <table class="table mb-0">
            <thead>
              <tr>
                <th>Código Ingreso</th>
                <th>Fecha</th>
                <th>N° Viaje</th>
                <th>Destino</th>
                <th>Vale</th>
                <th>Mina(s)</th>
                <th class="text-center">Ítems</th>
                <th class="text-end">Físico Entregado</th>
                <th class="text-end" style="color:#2563eb;">Total Prov.</th>
                <th class="text-end" style="color:#16a34a;">Total Mina</th>
                <th>Observación</th>
                <th class="text-center">Acciones</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="store.cargandoHistorial">
                <td colspan="11" class="text-center py-5 text-muted">
                  <span class="spinner-border spinner-border-sm me-2"></span>Cargando historial...
                </td>
              </tr>
              <tr v-else-if="store.historial.length === 0">
                <td colspan="12" class="text-center py-5 text-muted">
                  <i class="bi bi-inbox fs-4 d-block mb-2"></i>No hay ingresos registrados aún.
                </td>
              </tr>
              <!-- Fila Ingreso -->
              <tr v-for="ing in historialPaginado" :key="ing.id">
                <td><span class="fw-medium text-primary" style="font-size:0.82rem;">{{ ing.codigo_ingreso }}</span></td>
                <td>{{ ing.fecha }}</td>
                <td>
                  <span v-if="ing.viaje" class="badge bg-light text-dark border">{{ ing.viaje }}</span>
                  <span v-else class="text-muted" style="font-size:0.8rem;">—</span>
                </td>
                <td class="text-center">
                  <template v-if="ing.destino_tipo === 'DEPOSITO_ORMASAN'">
                    <span class="badge bg-warning text-dark border-warning" style="font-size:0.75rem;">
                      <i class="bi bi-box-seam me-1"></i>{{ ing.deposito_ormasan_nombre ? 'Ormasan (' + ing.deposito_ormasan_nombre + ')' : 'Dep. Ormasan' }}
                    </span>
                  </template>
                  <template v-else-if="ing.destino_tipo === 'DEPOSITO_PROVEEDOR'">
                    <span class="badge text-white" style="background-color:#7c3aed; font-size:0.75rem;">
                      <i class="bi bi-building me-1"></i>{{ ing.destino_proveedor_nombre ? 'Dep. ' + ing.destino_proveedor_nombre : 'Dep. Proveedor' }}
                    </span>
                  </template>
                  <template v-else>
                    <span class="badge bg-light text-dark border" style="font-size:0.75rem;">
                      <i class="bi bi-truck me-1 text-primary"></i>A Mina
                    </span>
                  </template>
                  <span v-if="ing.tipo_pago === 'DIRECTO'" class="badge bg-info text-white ms-1" style="font-size:0.70rem;" title="DIRECTO: No pagan por Poltand (Alfredo / Fabiana)">
                    DIRECTO
                  </span>
                </td>
                <td>
                  <span v-if="ing.vale" class="fw-medium">{{ ing.vale }}</span>
                  <span v-else class="text-muted" style="font-size:0.8rem;">—</span>
                </td>
                <td>
                  <span v-if="ing.minas" class="badge bg-light text-dark border" style="font-size:0.75rem;">{{ ing.minas }}</span>
                  <span v-else class="text-muted" style="font-size:0.8rem;">—</span>
                </td>
                <td class="text-center">
                  <span class="badge bg-primary bg-opacity-10 text-primary fw-semibold">{{ ing.total_items }}</span>
                </td>
                <td class="text-end fw-semibold text-success">{{ fmtCant(ing.total_entregado) }}</td>
                <td class="text-end fw-semibold" style="color:#2563eb;">S/ {{ fmtMoney(ing.total_proveedor) }}</td>
                <td class="text-end fw-semibold" style="color:#16a34a;">S/ {{ fmtMoney(ing.total_mina) }}</td>
                <td>
                  <span v-if="ing.observacion" class="text-muted" style="font-size:0.82rem;">{{ ing.observacion }}</span>
                  <span v-else class="text-muted" style="font-size:0.8rem;">—</span>
                </td>
                <td class="text-center">
                  <div class="d-flex justify-content-center gap-1">
                    <button class="btn btn-sm btn-outline-primary" style="font-size:0.78rem;" @click="verDetalle(ing)" title="Ver detalle">
                      <i class="bi bi-eye"></i>
                    </button>
                    <template v-if="authStore.esAdmin">
                      <button class="btn btn-sm btn-outline-secondary" style="font-size:0.78rem;" @click="abrirModalEdicion(ing)" title="Editar">
                        <i class="bi bi-pencil-square"></i>
                      </button>
                      <button class="btn btn-sm btn-outline-danger" style="font-size:0.78rem;" @click="confirmarEliminarIngreso(ing)" title="Eliminar">
                        <i class="bi bi-trash"></i>
                      </button>
                    </template>
                  </div>
                </td>
              </tr>
            </tbody>
            <tfoot v-if="historialFiltrado.length > 0" class="table-light">
              <tr>
                <td colspan="7" class="text-end fw-bold" style="font-size:0.82rem;">
                  {{ (filtroHistorialBuscar || filtroHistorialMina || filtroHistorialViaje || filtroHistorialProveedor || filtroHistorialMes || filtroHistorialAnio || filtroHistorialTipoPago) ? 'TOTAL FILTRADO:' : 'TOTAL GENERAL:' }}
                </td>
                <td class="text-end fw-bold text-success">
                  {{ fmtCant(historialFiltrado.reduce((s, ing) => s + Number(ing.total_entregado), 0)) }}
                </td>
                <td class="text-end fw-bold" style="color:#2563eb;">
                  S/ {{ fmtMoney(historialFiltrado.reduce((s, ing) => s + (ing.tipo_pago === 'DIRECTO' ? 0 : Number(ing.total_proveedor)), 0)) }}
                </td>
                <td class="text-end fw-bold" style="color:#16a34a;">
                  S/ {{ fmtMoney(historialFiltrado.reduce((s, ing) => s + (ing.tipo_pago === 'DIRECTO' ? 0 : Number(ing.total_mina)), 0)) }}
                </td>
                <td colspan="2"></td>
              </tr>
            </tfoot>
          </table>
        </div>

        <!-- Paginación Historial -->
        <div v-if="totalPaginas > 1" class="px-4 py-3 border-top d-flex align-items-center justify-content-between flex-wrap gap-3 bg-light bg-opacity-50">
          <div class="text-muted" style="font-size:0.8rem;">
            Mostrando {{ historialFiltrado.length > 0 ? (paginaActual - 1) * porPagina + 1 : 0 }} - {{ Math.min(paginaActual * porPagina, historialFiltrado.length) }} de {{ historialFiltrado.length }}
          </div>
          <nav aria-label="Paginación de ingresos">
            <ul class="pagination pagination-sm mb-0">
              <li class="page-item" :class="{ disabled: paginaActual === 1 }">
                <button class="page-link shadow-none" @click="paginaActual--" aria-label="Anterior">
                  <i class="bi bi-chevron-left"></i>
                </button>
              </li>
              <li 
                v-for="p in paginasVisibles" 
                :key="p" 
                class="page-item" 
                :class="{ active: p === paginaActual, disabled: p === '...' }"
              >
                <button class="page-link shadow-none" @click="p !== '...' && (paginaActual = p)">{{ p }}</button>
              </li>
              <li class="page-item" :class="{ disabled: paginaActual === totalPaginas }">
                <button class="page-link shadow-none" @click="paginaActual++" aria-label="Siguiente">
                  <i class="bi bi-chevron-right"></i>
                </button>
              </li>
            </ul>
          </nav>
        </div>
      </div>
    </div>

    <!-- ====== MODAL: REGISTRAR INGRESO ====== -->
    <div class="modal fade" id="modalIngreso" tabindex="-1" ref="modalRef">
      <div class="modal-dialog modal-xl modal-dialog-scrollable" style="max-width:1440px;">
        <div class="modal-content">
          <div class="modal-header bg-light py-2">
            <h5 class="modal-title fw-semibold d-flex align-items-center">
              <i class="bi bi-truck me-2 text-primary"></i>
              {{ modoEdicion ? 'Editar Ingreso (Viaje)' : 'Registrar Ingreso (Viaje)' }}
            </h5>
            <div class="ms-auto d-flex align-items-center gap-1">
              <button type="button" class="btn btn-sm btn-link text-secondary text-decoration-none px-2" @click="minimizarModal" title="Minimizar">
                <i class="bi bi-dash-lg fs-5"></i>
              </button>
              <button type="button" class="btn-close" @click="descartarIngreso" title="Descartar y cerrar"></button>
            </div>
          </div>
          <div class="modal-body">
            <!-- Cabecera ingreso -->
            <div class="mb-4">
              <!-- Código preview -->
              <div class="d-flex align-items-center gap-2 mb-3 p-2 bg-dark bg-opacity-10 rounded-3 border" style="font-size:0.78rem;">
                <i class="bi bi-upc-scan text-primary"></i>
                <span class="text-muted">Código:</span>
                <span class="fw-bold text-primary font-monospace">{{ codigoPreview }}</span>
              </div>
              
              <div class="row g-3">
                <div class="col-md-3">
                  <label class="form-label fw-medium mb-1" style="font-size:0.78rem;">Fecha</label>
                  <input ref="refFecha" type="date" class="form-control" :class="{ 'is-invalid': fechaInvalida }"
                    style="height:38px;"
                    v-model="form.fecha" required
                    @blur="fechaTouched = true"
                    @keydown.enter.prevent="refViaje.focusOpen ? refViaje.focusOpen() : refViaje.focus()" />
                  <div v-if="fechaInvalida" class="text-danger mt-1" style="font-size:0.72rem;">
                    <i class="bi bi-exclamation-circle me-1"></i>Ingresa una fecha válida.
                  </div>
                </div>
                <div class="col-md-3">
                  <label class="form-label fw-medium mb-1" style="font-size:0.78rem;">N° Viaje</label>
                  <SearchableSelect ref="refViaje" v-model="form.viaje"
                    :options="opcionesViaje"
                    :disabled="form.destino_tipo !== 'MINA'"
                    :placeholder="form.destino_tipo !== 'MINA' ? 'No aplica (Depósito)' : '— Seleccionar —'"
                    @navigate="refVale.focus()" />
                </div>
                <div class="col-md-3">
                  <label class="form-label fw-medium mb-1" style="font-size:0.78rem;">Vale</label>
                  <input ref="refVale" type="text" class="form-control" style="height:38px;"
                    v-model="form.vale" placeholder="Ej: 2850"
                    @keydown.enter.prevent="refObservacion.focus()" />
                </div>
                <div class="col-md-3">
                  <label class="form-label fw-medium mb-1" style="font-size:0.78rem;">Observación</label>
                  <input ref="refObservacion" type="text" class="form-control" style="height:38px;"
                    v-model="form.observacion" placeholder="Opcional"
                    @keydown.enter.prevent="refFiltroReq?.focus()" />
                </div>
              </div>

              <!-- Tipo de Pago / Destino -->
              <div class="row g-2 mt-2">
                <div class="col-md-12">
                  <!-- 1. Destino Físico (Por defecto A Mina) -->
                  <div class="d-flex flex-wrap align-items-center justify-content-between gap-2 mb-2">
                    <div>
                      <label class="form-label fw-semibold mb-1 text-dark" style="font-size:0.78rem;">
                        <i class="bi bi-geo-alt-fill text-danger me-1"></i>Destino Físico del Material
                      </label>
                      <div class="d-flex align-items-center gap-2">
                        <button type="button" class="btn btn-sm"
                          :class="form.destino_tipo === 'MINA' ? 'btn-primary' : 'btn-outline-secondary'"
                          @click="form.destino_tipo = 'MINA'; form.deposito_ormasan_id = null; form.destino_proveedor_id = null;">
                          <i class="bi bi-truck me-1"></i> A Mina (Normal)
                        </button>
                        <button type="button" class="btn btn-sm"
                          :class="form.destino_tipo === 'DEPOSITO_ORMASAN' ? 'btn-warning text-dark' : 'btn-outline-secondary'"
                          @click="form.destino_tipo = 'DEPOSITO_ORMASAN'; form.viaje = ''; form.destino_proveedor_id = null;">
                          <i class="bi bi-box-seam me-1"></i> Depósito Ormasan
                        </button>
                        <button type="button" class="btn btn-sm"
                          :class="form.destino_tipo === 'DEPOSITO_PROVEEDOR' ? 'text-white' : 'btn-outline-secondary'"
                          :style="form.destino_tipo === 'DEPOSITO_PROVEEDOR' ? 'background-color:#7c3aed; border-color:#7c3aed;' : ''"
                          @click="form.destino_tipo = 'DEPOSITO_PROVEEDOR'; form.viaje = ''; form.deposito_ormasan_id = null;">
                          <i class="bi bi-building me-1"></i> Depósito a Proveedor
                        </button>
                      </div>
                    </div>

                    <!-- 2. Condición Especial de Pago (Normal por defecto, DIRECTO para Alfredo/Fabiana) -->
                    <div>
                      <label class="form-label fw-semibold mb-1 text-dark" style="font-size:0.78rem;">
                        <i class="bi bi-cash-stack text-success me-1"></i>Condición Especial de Pago
                      </label>
                      <div class="d-flex align-items-center gap-2">
                        <button type="button" class="btn btn-sm"
                          :class="form.tipo_pago === 'DIRECTO' ? 'btn-info text-white' : 'btn-outline-secondary'"
                          @click="form.tipo_pago = (form.tipo_pago === 'DIRECTO' ? null : 'DIRECTO')">
                          <i class="bi bi-cash-coin me-1"></i> DIRECTO
                        </button>
                        <span class="text-muted" style="font-size:0.75rem;">
                          {{ form.tipo_pago === 'DIRECTO' ? 'Excepción (Alfredo / Fabiana: no pagan Poltand)' : 'Pago Normal (Poltand liquida a proveedor)' }}
                        </span>
                      </div>
                    </div>
                  </div>

                  <!-- Selectores condicionales según el depósito -->
                  <div v-if="form.destino_tipo === 'DEPOSITO_ORMASAN'" class="destino-callout destino-callout-warning mb-2">
                    <label class="form-label fw-medium mb-1 text-dark" style="font-size:0.78rem;">
                      <i class="bi bi-box-seam text-warning me-1"></i>Seleccionar Cancha / Depósito Ormasan <span class="text-danger">*</span>
                    </label>
                    <SearchableSelect
                      v-model="form.deposito_ormasan_id"
                      :options="catalogStore.depositosOrmasan"
                      placeholder="— Seleccionar Cancha/Depósito Ormasan —" />
                  </div>

                  <div v-if="form.destino_tipo === 'DEPOSITO_PROVEEDOR'" class="destino-callout destino-callout-purple mb-2">
                    <label class="form-label fw-medium mb-1 text-dark" style="font-size:0.78rem;">
                      <i class="bi bi-building me-1" style="color:#7c3aed;"></i>Seleccionar Proveedor del Depósito <span class="text-danger">*</span>
                    </label>
                    <SearchableSelect
                      v-model="form.destino_proveedor_id"
                      :options="catalogStore.proveedores"
                      placeholder="— Seleccionar Proveedor custodio —" />
                  </div>
                </div>
              </div>

              <!-- Mina(s) dinámicas (se calcula de items seleccionados) -->
              <div v-if="minasSeleccionadas.length > 0" class="mt-2 d-flex align-items-center gap-2 flex-wrap">
                <span class="text-muted" style="font-size:0.75rem;">
                  <i class="bi bi-geo-alt-fill me-1"></i>Mina(s):
                </span>
                <span v-for="m in minasSeleccionadas" :key="m"
                  class="badge bg-primary bg-opacity-10 text-primary border border-primary-subtle"
                  style="font-size:0.72rem;">
                  {{ m }}
                </span>
              </div>
            </div>

            <h6 class="fw-semibold mb-2">Selecciona los ítems entregados en este viaje</h6>
            <p class="text-muted mb-3" style="font-size:0.8rem;">
              Solo aparecen los ítems con faltante. Marca el checkbox e ingresa la cantidad entregada en este viaje.
            </p>

            <!-- SECCIÓN: ARTÍCULOS EXTRA (agrupados por Proveedor + Mina) -->
            <div class="mb-4">
              <div class="d-flex align-items-center justify-content-between mb-2">
                <div>
                  <h6 class="fw-bold mb-0 text-dark">Artículos No Solicitados (Extras)</h6>
                  <p class="text-muted mb-0" style="font-size:0.75rem;">Añade artículos que llegaron pero no estaban en el requerimiento.</p>
                </div>
                <button class="btn btn-sm btn-success px-3 shadow-sm" @click="agregarGrupoExtra" type="button">
                  <i class="bi bi-plus-lg me-1"></i> Agregar Extra
                </button>
              </div>

              <div v-if="gruposExtra.length > 0" class="d-flex flex-column gap-3 mt-3">
                <div v-for="(grupo, gIdx) in gruposExtra" :key="gIdx" class="card shadow-sm border-0 bg-white extra-card">
                  <div class="ing-extra-number">{{ gIdx + 1 }}</div>
                  <div class="card-header bg-white py-2 d-flex align-items-center justify-content-between border-bottom-0 ps-4">
                    <span class="text-muted fw-semibold" style="font-size:0.75rem; letter-spacing:0.03em;">GRUPO DE EXTRAS</span>
                    <button class="btn btn-link text-danger p-0 border-0 shadow-none" @click="eliminarGrupoExtra(gIdx)" title="Eliminar grupo" type="button">
                      <i class="bi bi-trash3-fill"></i>
                    </button>
                  </div>
                  <div class="card-body p-3 ps-4">
                    <div class="row g-3 mb-2">
                      <div class="col-md-6">
                        <label class="form-label mb-1 fw-semibold text-secondary" style="font-size: 0.72rem;">Proveedor</label>
                        <SearchableSelect
                          :ref="el => { if (el) refProveedorGrupo[gIdx] = el }"
                          v-model="grupo.proveedor_id"
                          :options="catalogStore.proveedores"
                          placeholder="Seleccionar proveedor..."
                          @update:modelValue="onProveedorGrupoChange(gIdx)"
                          @navigate="refMinaGrupo[gIdx]?.focusOpen()"
                        />
                      </div>
                      <div class="col-md-6">
                        <label class="form-label mb-1 fw-semibold text-secondary" style="font-size: 0.72rem;">Mina / Destino</label>
                        <SearchableSelect
                          :ref="el => { if (el) refMinaGrupo[gIdx] = el }"
                          v-model="grupo.mina_id"
                          :options="catalogStore.minas"
                          placeholder="Destino final..."
                          @navigate="refArticuloItem[gIdx + '_0']?.focusOpen()"
                        />
                      </div>
                    </div>

                    <div class="d-flex flex-column gap-2">
                      <div v-for="(item, iIdx) in grupo.articulos" :key="iIdx" class="row g-2 align-items-end">
                        <div class="col-md-4">
                          <label v-if="iIdx === 0" class="form-label mb-1 fw-semibold text-secondary" style="font-size: 0.7rem;">Artículo</label>
                          <SearchableSelect
                            :ref="el => { if (el) refArticuloItem[gIdx + '_' + iIdx] = el }"
                            v-model="item.articulo_id"
                            :options="catalogStore.articulos"
                            placeholder="Buscar artículo..."
                            @update:modelValue="onArticuloChange(gIdx, iIdx)"
                            @navigate="refCantidadItem[gIdx + '_' + iIdx]?.focus()"
                          />
                        </div>
                        <div class="col-md-2">
                          <label v-if="iIdx === 0" class="form-label mb-1 fw-semibold text-secondary" style="font-size: 0.7rem;">Cantidad</label>
                          <input
                            :ref="el => { if (el) refCantidadItem[gIdx + '_' + iIdx] = el }"
                            type="number"
                            v-model.number="item.cantidad_entregada"
                            class="form-control text-center fw-bold border-2 border-primary bg-light-subtle"
                            min="0"
                            step="0.01"
                            placeholder="0"
                            style="font-size: 0.9rem; height: 38px;"
                            @keydown.enter.prevent="agregarArticuloAGrupo(gIdx)"
                          />
                        </div>
                        <div class="col-md-3">
                          <label v-if="iIdx === 0" class="form-label mb-1 fw-semibold text-secondary" style="font-size: 0.7rem;">Precio Prov.</label>
                          <div class="input-group">
                            <span class="input-group-text bg-light text-muted border-end-0 fw-bold" style="height:38px;">S/.</span>
                            <input type="number" v-model.number="item.precio_proveedor" class="form-control border-start-0 text-end fw-semibold" step="0.01" style="font-size: 0.9rem; height: 38px; color:#2563eb;" />
                          </div>
                        </div>
                        <div class="col-md-2">
                          <label v-if="iIdx === 0" class="form-label mb-1 fw-semibold text-secondary" style="font-size: 0.7rem;">Precio Mina</label>
                          <div class="input-group">
                            <span class="input-group-text bg-light text-muted border-end-0 fw-bold" style="height:38px;">S/.</span>
                            <input type="number" v-model.number="item.precio_mina" class="form-control border-start-0 text-end fw-semibold" step="0.01" style="font-size: 0.9rem; height: 38px; color:#16a34a;" />
                          </div>
                        </div>
                        <div class="col-md-1 text-end">
                          <button class="btn btn-link text-danger p-0 border-0 shadow-none" @click="eliminarArticuloDeGrupo(gIdx, iIdx)" title="Eliminar artículo" type="button">
                            <i class="bi bi-x-circle-fill"></i>
                          </button>
                        </div>
                      </div>
                    </div>

                    <button class="btn btn-link btn-sm text-decoration-none ps-0 mt-2" @click="agregarArticuloAGrupo(gIdx)" type="button">
                      <i class="bi bi-plus-lg me-1"></i> Agregar artículo
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <!-- Filtros y Controles -->
            <div class="d-flex flex-column gap-3 mb-3 bg-light p-3 rounded-3 border">
              <div class="d-flex align-items-center justify-content-between">
                <h6 class="fw-bold mb-0 text-secondary" style="font-size:0.85rem; letter-spacing:0.02em;">
                  FILTRAR ÍTEMS PENDIENTES
                </h6>
                <div class="form-check form-switch">
                  <input class="form-check-input" type="checkbox" id="switchSoloMarcados" v-model="mostrarSoloMarcados">
                  <label class="form-check-label fw-medium" for="switchSoloMarcados" style="font-size:0.8rem; cursor:pointer;">
                    Solo marcados ({{ itemsMarcados.length }})
                  </label>
                </div>
              </div>
              
              <div class="row g-2">
                <div class="col-md-4">
                  <select ref="refFiltroReq" v-model="filtroCodigoReq" class="form-select form-select-sm">
                    <option value="">— Todos los Req —</option>
                    <option v-for="req in uniqueRequerimientos" :key="req.codigo" :value="req.codigo">{{ req.codigo }} — {{ req.mina }}{{ req.fecha ? ` (${formatearFecha(req.fecha)})` : '' }}</option>
                  </select>
                </div>
                <div class="col-md-4">
                  <select v-model="filtroMina" class="form-select form-select-sm">
                    <option value="">— Todas las Minas —</option>
                    <option v-for="m in catalogStore.minas" :key="m.id" :value="m.nombre">{{ m.nombre }}</option>
                  </select>
                </div>
                <div class="col-md-4">
                  <select v-model="filtroProveedor" class="form-select form-select-sm">
                    <option value="">— Todos los Proveedores —</option>
                    <option v-for="p in catalogStore.proveedores" :key="p.id" :value="p.nombre">{{ p.nombre }}</option>
                  </select>
                </div>
              </div>
            </div>

            <!-- Tabla de ítems -->
            <div class="table-responsive mp-card p-0" style="max-height:380px; overflow-y: auto; border:1px solid #e2e8f0; border-radius: 8px;">
              <table class="table table-sm table-hover mb-0" style="font-size:0.85rem;">
                <thead class="table-dark sticky-top" style="z-index: 10;">
                  <tr>
                    <th style="width:40px;" class="ps-3"></th>
                    <th style="width:100px;">REQ.</th>
                    <th>MINA</th>
                    <th>ARTÍCULO</th>
                    <th>PROVEEDOR</th>
                    <th class="text-end" style="width:80px;">PEDIDO</th>
                    <th class="text-end" style="width:80px; color:#22c55e;">ENTREGADO</th>
                    <th class="text-end" style="width:80px;">FALTANTE</th>
                    <th style="width:120px;" class="text-center pe-3">CANTIDAD</th>
                  </tr>
                </thead>
                <tbody>
                  <!-- SECCIÓN: MARCADOS (Siempre visibles) -->
                  <template v-if="itemsMarcados.length > 0">
                    <tr 
                      v-for="item in itemsMarcados" 
                      :key="'marked-' + item.requerimiento_detalle_id" 
                      class="table-primary table-opacity-10 align-middle"
                    >
                      <td class="text-center ps-3">
                        <input type="checkbox" class="form-check-input custom-checkbox"
                          v-model="seleccionados[item.requerimiento_detalle_id]"
                          @change="onCheck(item)" />
                      </td>
                      <td><span class="text-primary fw-bold">{{ item.codigo_req }}</span><span v-if="item.fecha" class="text-muted d-block" style="font-size:0.72rem;">{{ formatearFecha(item.fecha) }}</span></td>
                      <td><span class="badge bg-white text-dark border">{{ item.mina }}</span></td>
                      <td class="fw-medium">{{ item.articulo }}</td>
                      <td class="text-muted">{{ item.proveedor }}</td>
                      <td class="text-end">{{ item.pedido }}</td>
                      <td class="text-end fw-bold" style="color:#22c55e;">{{ item.entregado }}</td>
                      <td class="text-end text-danger fw-bold">{{ item.faltante }}</td>
                      <td class="pe-3">
                        <input type="number" class="form-control form-control-sm text-center fw-bold"
                          v-model.number="cantidades[item.requerimiento_detalle_id]"
                          :min="0.01" :max="item.faltante" step="0.01" />
                      </td>
                    </tr>
                    <tr v-if="!mostrarSoloMarcados && itemsFiltradosNoMarcados.length > 0">
                      <td colspan="9" class="py-2 px-3 text-secondary bg-light border-bottom border-top" style="font-size:0.7rem; font-weight:700;">
                        <i class="bi bi-arrow-down-short"></i> RESTO DE ÍTEMS PENDIENTES
                      </td>
                    </tr>
                  </template>

                  <!-- SECCIÓN: FILTRADOS (no marcados) -->
                  <template v-if="!mostrarSoloMarcados">
                    <tr
                      v-for="item in itemsFiltradosPaginados"
                      :key="'filt-' + item.requerimiento_detalle_id"
                      class="align-middle"
                    >
                      <td class="text-center ps-3">
                        <input type="checkbox" class="form-check-input custom-checkbox"
                          v-model="seleccionados[item.requerimiento_detalle_id]"
                          @change="onCheck(item)" />
                      </td>
                      <td><span class="text-primary">{{ item.codigo_req }}</span><span v-if="item.fecha" class="text-muted d-block" style="font-size:0.72rem;">{{ formatearFecha(item.fecha) }}</span></td>
                      <td><span class="badge bg-light text-dark border">{{ item.mina }}</span></td>
                      <td>{{ item.articulo }}</td>
                      <td class="text-muted">{{ item.proveedor }}</td>
                      <td class="text-end">{{ item.pedido }}</td>
                      <td class="text-end fw-semibold" style="color:#22c55e;">{{ item.entregado }}</td>
                      <td class="text-end text-danger fw-semibold">{{ item.faltante }}</td>
                      <td class="pe-3">
                        <input type="number" class="form-control form-control-sm text-center"
                          v-model.number="cantidades[item.requerimiento_detalle_id]"
                          :min="0.01" :max="item.faltante" step="0.01"
                          :disabled="!seleccionados[item.requerimiento_detalle_id]" />
                      </td>
                    </tr>
                  </template>

                  <!-- Sin resultados -->
                  <tr v-if="!mostrarSoloMarcados && itemsFiltradosNoMarcados.length === 0 && itemsMarcados.length === 0">
                    <td colspan="9" class="text-center py-5 text-muted">
                      <i class="bi bi-inbox fs-2 d-block mb-2 opacity-25"></i>
                      No hay ítems pendientes que coincidan con los filtros.
                    </td>
                  </tr>
                  <tr v-if="mostrarSoloMarcados && itemsMarcados.length === 0">
                    <td colspan="9" class="text-center py-5 text-muted">
                      <i class="bi bi-check2-square fs-2 d-block mb-2 opacity-25"></i>
                      No has seleccionado ningún ítem todavía.
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>

            <!-- Paginación Pendientes -->
            <div v-if="!mostrarSoloMarcados && totalPaginasPendientes > 1" class="d-flex align-items-center justify-content-between mt-3 mb-2 px-1">
              <span class="text-muted" style="font-size: 0.8rem;">
                Mostrando <strong>{{ itemsFiltradosPaginados.length }}</strong> de <strong>{{ itemsFiltradosNoMarcados.length }}</strong> resultados
              </span>
              <nav>
                <ul class="pagination pagination-sm mb-0">
                  <li class="page-item" :class="{ disabled: paginaPendientesActual === 1 }">
                    <button class="page-link shadow-none" @click="paginaPendientesActual--" type="button">
                      <i class="bi bi-chevron-left"></i>
                    </button>
                  </li>
                  <li class="page-item active">
                    <span class="page-link px-3 fw-bold">{{ paginaPendientesActual }} / {{ totalPaginasPendientes }}</span>
                  </li>
                  <li class="page-item" :class="{ disabled: paginaPendientesActual === totalPaginasPendientes }">
                    <button class="page-link shadow-none" @click="paginaPendientesActual++" type="button">
                      <i class="bi bi-chevron-right"></i>
                    </button>
                  </li>
                </ul>
              </nav>
            </div>

            <div v-if="mensajeError" class="alert alert-danger mt-3 py-2" style="font-size:0.85rem;">
              <i class="bi bi-exclamation-circle me-2"></i>{{ mensajeError }}
            </div>
            <div v-if="mensajeExito" class="alert alert-success mt-3 py-2" style="font-size:0.85rem;">
              <i class="bi bi-check-circle me-2"></i>{{ mensajeExito }}
            </div>
          </div>
          <div class="modal-footer ing-modal-footer">
            <div v-if="itemsMarcados.length > 0 || extrasValidosCount > 0" class="ing-totals-bar">
              <span v-if="itemsMarcados.length > 0" class="ing-totals-item">
                <i class="bi bi-circle-fill" style="font-size:0.5rem; color:#60a5fa;"></i>
                {{ itemsMarcados.length }} ítem{{ itemsMarcados.length === 1 ? '' : 's' }} marcado{{ itemsMarcados.length === 1 ? '' : 's' }}
              </span>
              <span v-if="extrasValidosCount > 0" class="ing-totals-item">
                <i class="bi bi-circle-fill" style="font-size:0.5rem; color:#4ade80;"></i>
                {{ extrasValidosCount }} extra{{ extrasValidosCount === 1 ? '' : 's' }}
              </span>
            </div>
            <div class="ing-modal-footer-actions">
              <button class="btn btn-outline-secondary" data-bs-dismiss="modal">Cancelar</button>
              <button class="btn btn-primary" @click="guardar" :disabled="guardando">
                <span v-if="guardando" class="spinner-border spinner-border-sm me-2"></span>
                {{ guardando ? 'Guardando...' : (modoEdicion ? 'Guardar Cambios' : 'Registrar Ingreso') }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ====== MODAL: DETALLE DE INGRESO ====== -->
    <div class="modal fade" id="modalDetalleIngreso" tabindex="-1" ref="modalDetalleRef">
      <div class="modal-dialog modal-xl modal-dialog-scrollable">
        <div class="modal-content">
          <div class="modal-header d-flex flex-column align-items-start position-relative pb-3">
            <button type="button" class="btn-close position-absolute top-0 end-0 m-3" data-bs-dismiss="modal"></button>
            <div class="w-100">
              <div class="text-muted d-flex align-items-center mb-2" style="font-size:0.8rem;">
                <i class="bi bi-truck me-1"></i>
                <span class="font-monospace">{{ ingresoSeleccionado?.codigo_ingreso }}</span>
              </div>
              <div class="d-flex flex-wrap align-items-center gap-4 text-dark">
                <div class="d-flex flex-column">
                  <span class="text-secondary fw-semibold" style="font-size: 0.75rem; text-transform: uppercase;">Fecha</span>
                  <span class="fw-bold fs-5"><i class="bi bi-calendar3 me-1 text-primary"></i>{{ ingresoSeleccionado?.fecha }}</span>
                </div>
                <div v-if="ingresoSeleccionado?.viaje" class="d-flex flex-column">
                  <span class="text-secondary fw-semibold" style="font-size: 0.75rem; text-transform: uppercase;">Viaje</span>
                  <span class="fw-bold fs-5"><i class="bi bi-signpost-2 me-1 text-success"></i>{{ ingresoSeleccionado?.viaje }}</span>
                </div>
                <div v-if="ingresoSeleccionado?.vale" class="d-flex flex-column">
                  <span class="text-secondary fw-semibold" style="font-size: 0.75rem; text-transform: uppercase;">Vale</span>
                  <span class="fw-bold fs-5"><i class="bi bi-receipt me-1 text-warning"></i>{{ ingresoSeleccionado?.vale }}</span>
                </div>
                <div v-if="ingresoSeleccionado?.minas" class="d-flex flex-column">
                  <span class="text-secondary fw-semibold" style="font-size: 0.75rem; text-transform: uppercase;">Mina(s)</span>
                  <span class="fw-bold fs-5"><i class="bi bi-geo-alt-fill me-1 text-danger"></i>{{ ingresoSeleccionado?.minas }}</span>
                </div>
              </div>
            </div>
          </div>
          <div class="modal-body">
            <p v-if="ingresoSeleccionado?.observacion" class="alert alert-light py-2 mb-3" style="font-size:0.85rem;">
              <i class="bi bi-chat-left-text me-2"></i>{{ ingresoSeleccionado.observacion }}
            </p>

            <div v-if="store.cargandoDetalle" class="text-center py-4 text-muted">
              <span class="spinner-border spinner-border-sm me-2"></span>Cargando detalle...
            </div>
            <div v-else-if="store.detalleActual.length === 0" class="text-center py-4 text-muted">
              <i class="bi bi-inbox d-block fs-4 mb-2"></i>Sin detalle disponible
            </div>
            <div v-else class="table-responsive mp-card p-0 overflow-hidden">
              <table class="table table-sm mb-0">
                <thead>
                  <tr>
                    <th>Req.</th>
                    <th>Artículo</th>
                    <th>Proveedor</th>
                    <th class="text-end text-muted" style="font-size:0.75rem;">P. Prov</th>
                    <th class="text-end" style="color:#2563eb;">T. Prov</th>
                    <th class="text-end text-muted" style="font-size:0.75rem;">P. Mina</th>
                    <th class="text-end" style="color:#16a34a;">T. Mina</th>
                    <th class="text-end">Pedido</th>
                    <th class="text-end" title="Entregado en este viaje específico">Viaje</th>
                    <th class="text-end" title="Lo que falta o sobra entregar en total">Faltante</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="d in store.detalleActual" :key="d.id" class="align-middle">
                    <td>
                      <span v-if="d.es_extra" class="badge bg-warning text-dark" style="font-size:0.7rem;">EXTRA</span>
                      <span v-else class="text-primary fw-medium" style="font-size:0.82rem;">{{ d.codigo_req }}</span>
                    </td>
                    <td style="font-size:0.85rem;">{{ d.articulo }}</td>
                    <td class="text-muted" style="font-size:0.85rem;">{{ d.proveedor }}</td>
                    <td class="text-end text-muted" style="font-size:0.75rem;">{{ fmtMoney(d.precio_proveedor) }}</td>
                    <td class="text-end fw-semibold" style="color:#2563eb;">{{ fmtMoney(Number(d.precio_proveedor) * Number(d.cantidad_entregada)) }}</td>
                    <td class="text-end text-muted" style="font-size:0.75rem;">{{ fmtMoney(d.precio_mina) }}</td>
                    <td class="text-end fw-semibold" style="color:#16a34a;">{{ fmtMoney(Number(d.precio_mina) * Number(d.cantidad_entregada)) }}</td>
                    <td class="text-end fw-medium">{{ d.pedido || '—' }}</td>
                    <td class="text-end fw-bold text-success">{{ fmtCant(d.cantidad_entregada) }}</td>
                    <td class="text-end fw-semibold">
                      <template v-if="!d.es_extra">
                        <span v-if="(d.pedido - d.entregado_total) === 0" class="text-success fw-bold">
                          <i class="bi bi-check-lg"></i> 0
                        </span>
                        <span v-else-if="(d.pedido - d.entregado_total) < 0" class="badge bg-primary bg-opacity-10 text-primary border border-primary px-2 py-1">
                          +{{ fmtCant(Math.abs(d.pedido - d.entregado_total)) }} (Exceso)
                        </span>
                        <span v-else class="text-danger fw-bold">
                          {{ fmtCant(d.pedido - d.entregado_total) }}
                        </span>
                      </template>
                      <span v-else class="text-muted small">Extra</span>
                    </td>
                  </tr>
                </tbody>
                <tfoot class="table-light">
                  <tr>
                    <td colspan="4" class="text-end fw-semibold" style="font-size:0.85rem; text-transform:uppercase;">Costo total del viaje:</td>
                    <td class="text-end fw-bold" style="color:#2563eb;">
                      S/ {{ fmtMoney(store.detalleActual.reduce((s, d) => s + (Number(d.cantidad_entregada) * Number(d.precio_proveedor)), 0)) }}
                    </td>
                    <td></td>
                    <td class="text-end fw-bold" style="color:#16a34a;">
                      S/ {{ fmtMoney(store.detalleActual.reduce((s, d) => s + (Number(d.cantidad_entregada) * Number(d.precio_mina)), 0)) }}
                    </td>
                    <td class="text-end fw-semibold" style="font-size:0.85rem;">Físico total:</td>
                    <td class="text-end fw-bold text-success">
                      {{ fmtCant(store.detalleActual.reduce((s, d) => s + Number(d.cantidad_entregada), 0)) }}
                    </td>
                    <td></td>
                  </tr>
                </tfoot>
              </table>
            </div>
          </div>
          <div class="modal-footer">
            <button class="btn btn-outline-secondary" data-bs-dismiss="modal">Cerrar</button>
          </div>
        </div>
      </div>
    </div>
  </PageLayout>
</template>

<script setup>
import { ref, reactive, computed, onMounted, nextTick, watch } from 'vue';
import { Modal } from 'bootstrap';
import Swal from 'sweetalert2';
import 'sweetalert2/dist/sweetalert2.min.css';
import PageLayout from '../components/PageLayout.vue';
import SearchableSelect from '../components/SearchableSelect.vue';
import { useAuthStore } from '../stores/auth.store';
import { useIngresosStore } from '../stores/ingresos.store';
import { useToastStore } from '../stores/toast.store';
import { useCatalogosStore } from '../stores/catalogos.store';

const authStore = useAuthStore();
const store = useIngresosStore();
const toastStore = useToastStore();
const catalogStore = useCatalogosStore();

// Cantidades físicas (no monetarias): sin ceros decimales de relleno
// ("35.00" -> "35"), pero conserva decimales reales si los hay ("35.5").
const fmtCant = (v) => Number(v || 0).toLocaleString('es-PE', { maximumFractionDigits: 2 });
// Montos en soles: mismo criterio, sin ceros decimales de relleno.
const fmtMoney = (v) => Number(v || 0).toLocaleString('es-PE', { maximumFractionDigits: 2 });
const formatearFecha = (f) => {
  if (!f) return '';
  const parts = f.split('-');
  if (parts.length === 3) return `${parts[2]}/${parts[1]}/${parts[0]}`;
  return f;
};
const modalRef = ref(null);
const modalDetalleRef = ref(null);
let bsModal = null;
let bsModalDetalle = null;

// Refs de navegación por Enter en el modal de registro
const refFecha = ref(null);
const refViaje = ref(null);
const refVale = ref(null);
const refObservacion = ref(null);
const refFiltroReq = ref(null);

// Refs para navegación en extras (grupo: gIdx; artículo dentro del grupo: `${gIdx}_${iIdx}`)
const refProveedorGrupo = reactive({});
const refMinaGrupo = reactive({});
const refArticuloItem = reactive({});
const refCantidadItem = reactive({});

// Opciones de viaje para el SearchableSelect
const opcionesViaje = computed(() => 
  catalogStore.viajes.map(v => ({ id: v.nombre, nombre: v.nombre }))
);

// Estado de tabs
const tabActiva = ref('historial');
const esMinimizado = ref(false);

const modoEdicion = ref(false);
const ingresoEditId = ref(null);

// Estado del modal de registro
const guardando = ref(false);
const mensajeError = ref('');
const mensajeExito = ref('');
const fechaTouched = ref(false);
const fechaInvalida = computed(() => fechaTouched.value && !form.value.fecha);
const seleccionados = reactive({});
const cantidades = reactive({});
const form = ref({
  fecha: new Date().toISOString().split('T')[0],
  viaje: '',
  vale: '',
  observacion: '',
  destino_tipo: 'MINA',
  deposito_ormasan_id: null,
  destino_proveedor_id: null,
  tipo_pago: null
});

// Minas de los items seleccionados (dinámico)
const minasSeleccionadas = computed(() => {
  const minasNormales = store.pendientes
    .filter(p => seleccionados[p.requerimiento_detalle_id])
    .map(p => p.mina);
  const minasExtras = gruposExtra.value
    .filter(g => g.mina_id)
    .map(g => {
      const m = catalogStore.minas.find(mi => mi.id === g.mina_id);
      return m ? m.nombre : '';
    })
    .filter(n => n);
  return [...new Set([...minasNormales, ...minasExtras])].sort();
});

const seleccionarTipoPago = (tipo) => {
  if (form.value.tipo_pago === tipo) {
    form.value.tipo_pago = null;
  } else {
    form.value.tipo_pago = tipo;
    form.value.viaje = ''; // Limpiar número de viaje si es depósito o directo
  }
};

// Preview del código de ingreso
const codigoPreview = computed(() => {
  if (modoEdicion.value) return ingresoEditId.value ? 'Editando...' : '';
  const f = form.value.fecha;
  if (!f) return 'ENT-________-___';
  const d = new Date(f + 'T00:00:00'); // Evitar timezone issues
  const yyyymmdd = `${d.getFullYear()}${String(d.getMonth()+1).padStart(2,'0')}${String(d.getDate()).padStart(2,'0')}`;
  let viaje = 'SV';
  if (form.value.destino_tipo === 'DEPOSITO_ORMASAN') {
    viaje = 'DEP-ORM';
  } else if (form.value.destino_tipo === 'DEPOSITO_PROVEEDOR') {
    viaje = 'DEP-PROV';
  } else if (form.value.tipo_pago === 'DIRECTO') {
    viaje = form.value.viaje ? `DIR-${form.value.viaje.replace(/\s+/g, '-').toUpperCase()}` : 'DIR';
  } else {
    viaje = form.value.viaje ? form.value.viaje.replace(/\s+/g, '-').toUpperCase() : 'SV';
  }
  return `ENT-${yyyymmdd}-${viaje}-###`;
});

// Artículos extras (que no están en requerimiento), agrupados por Proveedor + Mina:
// cada grupo se selecciona una sola vez y puede contener varias líneas de artículo.
const gruposExtra = ref([]);

const nuevaLineaArticulo = () => ({
  articulo_id: null,
  cantidad_entregada: null,
  precio_proveedor: 0,
  precio_mina: 0
});

const agregarGrupoExtra = () => {
  gruposExtra.value.push({
    proveedor_id: null,
    mina_id: null,
    articulos: [nuevaLineaArticulo()]
  });
  const gIdx = gruposExtra.value.length - 1;
  nextTick(() => setTimeout(() => refProveedorGrupo[gIdx]?.focusOpen(), 100));
};

const eliminarGrupoExtra = (gIdx) => {
  // Limpiar los refs de este grupo antes del splice, para no dejar
  // referencias colgando a nodos DOM ya desmontados (afecta navegación
  // por teclado, no los datos).
  delete refProveedorGrupo[gIdx];
  delete refMinaGrupo[gIdx];
  gruposExtra.value[gIdx]?.articulos.forEach((_, iIdx) => {
    delete refArticuloItem[`${gIdx}_${iIdx}`];
    delete refCantidadItem[`${gIdx}_${iIdx}`];
  });
  gruposExtra.value.splice(gIdx, 1);
};

const agregarArticuloAGrupo = (gIdx) => {
  const grupo = gruposExtra.value[gIdx];
  if (!grupo) return;
  grupo.articulos.push(nuevaLineaArticulo());
  const iIdx = grupo.articulos.length - 1;
  nextTick(() => setTimeout(() => refArticuloItem[`${gIdx}_${iIdx}`]?.focusOpen(), 100));
};

const eliminarArticuloDeGrupo = (gIdx, iIdx) => {
  delete refArticuloItem[`${gIdx}_${iIdx}`];
  delete refCantidadItem[`${gIdx}_${iIdx}`];
  gruposExtra.value[gIdx]?.articulos.splice(iIdx, 1);
};

const onArticuloChange = (gIdx, iIdx) => {
  const grupo = gruposExtra.value[gIdx];
  const item = grupo?.articulos[iIdx];
  if (!item) return;
  if (!item.articulo_id) {
    item.precio_proveedor = 0;
    item.precio_mina = 0;
    return;
  }
  const precios = catalogStore.getPrecio(item.articulo_id, grupo.proveedor_id);
  item.precio_proveedor = precios.precio_proveedor;
  item.precio_mina = precios.precio_mina;
};

// Al cambiar el proveedor de un grupo, recalcular precios de TODAS sus líneas
// (antes cada línea tenía su propio proveedor; ahora comparten uno solo).
const onProveedorGrupoChange = (gIdx) => {
  const grupo = gruposExtra.value[gIdx];
  if (!grupo) return;
  grupo.articulos.forEach((item) => {
    if (!item.articulo_id) return;
    const precios = catalogStore.getPrecio(item.articulo_id, grupo.proveedor_id);
    item.precio_proveedor = precios.precio_proveedor;
    item.precio_mina = precios.precio_mina;
  });
};

// Estado del modal de detalle
const ingresoSeleccionado = ref(null);

// ---- Paginación y Filtros Historial ----
const filtroHistorialBuscar = ref('');
const filtroHistorialBuscarDebounced = ref('');
let timerHistorialBuscar = null;
watch(filtroHistorialBuscar, (val) => {
  clearTimeout(timerHistorialBuscar);
  timerHistorialBuscar = setTimeout(() => {
    filtroHistorialBuscarDebounced.value = val;
  }, 200);
});
const filtroHistorialMina = ref('');
const filtroHistorialViaje = ref('');
const filtroHistorialProveedor = ref('');
const filtroHistorialTipoPago = ref('');
const filtroHistorialMes = ref('');
const filtroHistorialAnio = ref('');

const mesesOpciones = [
  { value: '', label: 'Todos los meses' },
  { value: '01', label: 'Enero' },
  { value: '02', label: 'Febrero' },
  { value: '03', label: 'Marzo' },
  { value: '04', label: 'Abril' },
  { value: '05', label: 'Mayo' },
  { value: '06', label: 'Junio' },
  { value: '07', label: 'Julio' },
  { value: '08', label: 'Agosto' },
  { value: '09', label: 'Septiembre' },
  { value: '10', label: 'Octubre' },
  { value: '11', label: 'Noviembre' },
  { value: '12', label: 'Diciembre' }
];

const aniosDisponiblesHistorial = computed(() => {
  const anios = store.historial
    .map(i => {
      if (!i.fecha) return null;
      return i.fecha.substring(0, 4);
    })
    .filter(Boolean);
  return [...new Set(anios)].sort((a, b) => b - a);
});

const uniqueViajesHistorial = computed(() => {
  const viajes = store.historial
    .filter(i => (!i.destino_tipo || i.destino_tipo === 'MINA') && i.viaje)
    .map(i => i.viaje)
    .filter(v => v && v.trim() !== '');
  return [...new Set(viajes)].sort();
});

const limpiarFiltrosHistorial = () => {
  filtroHistorialBuscar.value = '';
  filtroHistorialBuscarDebounced.value = '';
  filtroHistorialMina.value = '';
  filtroHistorialViaje.value = '';
  filtroHistorialProveedor.value = '';
  filtroHistorialTipoPago.value = '';
  filtroHistorialMes.value = '';
  filtroHistorialAnio.value = '';
};

const historialFiltrado = computed(() => {
  const q = filtroHistorialBuscarDebounced.value.trim().toLowerCase();
  const mina = filtroHistorialMina.value;
  const viaje = filtroHistorialViaje.value;
  const prov = filtroHistorialProveedor.value;
  const tipoPago = filtroHistorialTipoPago.value;
  const mes = filtroHistorialMes.value;
  const anio = filtroHistorialAnio.value;

  return store.historial.filter(ing => {
    const matchBuscar = !q || 
      ing.codigo_ingreso.toLowerCase().includes(q) ||
      (ing.viaje || '').toLowerCase().includes(q) ||
      (ing.vale || '').toLowerCase().includes(q);
    const matchMina = !mina || (ing.minas || '').includes(mina);
    const esViajeValido = !ing.destino_tipo || ing.destino_tipo === 'MINA';
    const matchViaje = !viaje || (esViajeValido && ing.viaje === viaje);
    const matchProv = !prov || (ing.proveedores || '').includes(prov);
    const matchTipoPago = !tipoPago || 
      (tipoPago === 'DIRECTO' ? ing.tipo_pago === 'DIRECTO' : 
      (tipoPago === 'MINA' ? (!ing.destino_tipo || ing.destino_tipo === 'MINA') : 
      (ing.destino_tipo === tipoPago)));
    const matchMes = !mes || (ing.fecha && ing.fecha.substring(5, 7) === mes);
    const matchAnio = !anio || (ing.fecha && ing.fecha.substring(0, 4) === anio);
    return matchBuscar && matchMina && matchViaje && matchProv && matchTipoPago && matchMes && matchAnio;
  });
});

const paginaActual = ref(1);
const porPagina = ref(25);

const totalPaginas = computed(() => Math.ceil(historialFiltrado.value.length / porPagina.value));

const historialPaginado = computed(() => {
  const inicio = (paginaActual.value - 1) * porPagina.value;
  return historialFiltrado.value.slice(inicio, inicio + porPagina.value);
});

watch([filtroHistorialBuscarDebounced, filtroHistorialMina, filtroHistorialViaje, filtroHistorialProveedor, filtroHistorialTipoPago, filtroHistorialMes, filtroHistorialAnio], () => {
  paginaActual.value = 1;
});

const paginasVisibles = computed(() => {
  const total = totalPaginas.value;
  const actual = paginaActual.value;
  if (total <= 7) return Array.from({ length: total }, (_, i) => i + 1);
  
  if (actual <= 4) return [1, 2, 3, 4, 5, '...', total];
  if (actual >= total - 3) return [1, '...', total - 4, total - 3, total - 2, total - 1, total];
  return [1, '...', actual - 1, actual, actual + 1, '...', total];
});

watch(() => store.historial.length, () => { paginaActual.value = 1; });
watch(porPagina, () => { paginaActual.value = 1; });

// Buscador del modal de ingreso
const buscarReq = ref('');
const filtroMina = ref('');
const filtroProveedor = ref('');
const filtroCodigoReq = ref('');
const mostrarSoloMarcados = ref(false);

const uniqueRequerimientos = computed(() => {
  const map = new Map();
  store.pendientes.forEach(p => {
    if (!map.has(p.codigo_req)) {
      map.set(p.codigo_req, { mina: p.mina, fecha: p.fecha });
    }
  });
  return Array.from(map, ([codigo, data]) => ({ codigo, mina: data.mina, fecha: data.fecha })).sort((a, b) => b.codigo.localeCompare(a.codigo, undefined, { numeric: true }));
});

// ---- Paginación Items Pendientes (en modal) ----
const paginaPendientesActual = ref(1);
const porPaginaPendientes = 10;

// Items ya marcados (siempre se muestran arriba, sin importar el filtro)
const itemsMarcados = computed(() =>
  store.pendientes.filter(item => seleccionados[item.requerimiento_detalle_id])
);

// Resumen en vivo para el footer del modal (no perder la cuenta mientras se
// scrollea la tabla de pendientes + la sección de extras)
const extrasValidosCount = computed(() =>
  gruposExtra.value
    .filter(g => g.proveedor_id && g.mina_id)
    .reduce((acc, g) => acc + g.articulos.filter(a => a.articulo_id && a.cantidad_entregada > 0).length, 0)
);

// Items que coinciden con búsqueda pero NO están marcados
const itemsFiltradosNoMarcados = computed(() => {
  const q = buscarReq.value.trim().toLowerCase();
  const mina = filtroMina.value;
  const prov = filtroProveedor.value;

  const noMarcados = store.pendientes.filter(item => !seleccionados[item.requerimiento_detalle_id]);
  
  return noMarcados.filter(item => {
    const matchesSearch = !q || (item.codigo_req.toLowerCase().includes(q) || item.articulo.toLowerCase().includes(q));
    const matchesMina = !mina || item.mina === mina;
    const matchesProv = !prov || item.proveedor === prov;
    const matchesReq = !filtroCodigoReq.value || item.codigo_req === filtroCodigoReq.value;
    return matchesSearch && matchesMina && matchesProv && matchesReq;
  });
});

const totalPaginasPendientes = computed(() => Math.ceil(itemsFiltradosNoMarcados.value.length / porPaginaPendientes));

const itemsFiltradosPaginados = computed(() => {
  const inicio = (paginaPendientesActual.value - 1) * porPaginaPendientes;
  return itemsFiltradosNoMarcados.value.slice(inicio, inicio + porPaginaPendientes);
});

watch([buscarReq, filtroMina, filtroProveedor, filtroCodigoReq], () => {
  paginaPendientesActual.value = 1;
});

onMounted(async () => {
  await Promise.all([
    store.cargarPendientes(),
    store.cargarHistorial(),
    catalogStore.cargarCatalogos()
  ]);
  bsModal = new Modal(modalRef.value);
  bsModalDetalle = new Modal(modalDetalleRef.value);

  // Auto focus al abrir el modal de ingreso
  modalRef.value.addEventListener('shown.bs.modal', () => {
    if (refFecha.value) {
      refFecha.value.focus();
    }
  });

  if (store.borrador) {
    const b = store.borrador;
    form.value = { ...b.form };
    Object.assign(seleccionados, b.seleccionados);
    Object.assign(cantidades, b.cantidades);
    gruposExtra.value = JSON.parse(JSON.stringify(b.gruposExtra || []));
    modoEdicion.value = b.modoEdicion;
    ingresoEditId.value = b.ingresoEditId;
    esMinimizado.value = true;
    
    if (store.debeAbrirModal) {
      store.debeAbrirModal = false;
      setTimeout(() => reanudarModal(), 100);
    }
  }
});

watch(() => store.debeAbrirModal, (val) => {
  if (val) {
    store.debeAbrirModal = false;
    abrirModalIngreso();
  }
});

// ── Tab historial ──
const cambiarAHistorial = async () => {
  tabActiva.value = 'historial';
  if (store.historial.length === 0) {
    await store.cargarHistorial();
  }
};

// ── Modal registrar ingreso ──
const limpiarFormulario = () => {
  form.value = { 
    fecha: new Date().toISOString().split('T')[0], 
    viaje: '', 
    vale: '', 
    observacion: '',
    destino_tipo: 'MINA',
    deposito_ormasan_id: null,
    destino_proveedor_id: null,
    tipo_pago: null
  };
  gruposExtra.value = []; // Reset extras
  buscarReq.value = '';
  filtroMina.value = '';
  filtroProveedor.value = '';
  filtroCodigoReq.value = '';
  mostrarSoloMarcados.value = false;
  paginaPendientesActual.value = 1;
  Object.keys(seleccionados).forEach(k => delete seleccionados[k]);
  Object.keys(cantidades).forEach(k => delete cantidades[k]);
  mensajeError.value = '';
  mensajeExito.value = '';
  fechaTouched.value = false;
  modoEdicion.value = false;
  ingresoEditId.value = null;
};

const minimizarModal = () => {
  store.guardarBorrador({
    form: { ...form.value },
    seleccionados: { ...seleccionados },
    cantidades: { ...cantidades },
    gruposExtra: JSON.parse(JSON.stringify(gruposExtra.value)),
    modoEdicion: modoEdicion.value,
    ingresoEditId: ingresoEditId.value
  });
  esMinimizado.value = true;
  bsModal.hide();
};

const reanudarModal = () => {
  esMinimizado.value = false;
  bsModal.show();
};

const descartarIngreso = async () => {
  const result = await Swal.fire({
    title: '<span class="fw-bold">¿Descartar ingreso?</span>',
    html: 'Se perderán todos los datos seleccionados y los artículos extras agregados.',
    icon: 'warning',
    showCancelButton: true,
    confirmButtonColor: '#dc3545',
    cancelButtonColor: '#6c757d',
    confirmButtonText: '<i class="bi bi-trash me-1"></i> Sí, descartar',
    cancelButtonText: 'No, volver',
    reverseButtons: true,
    heightAuto: false,
    customClass: {
      popup: 'rounded-4 border-0 shadow',
      confirmButton: 'rounded-pill px-4',
      cancelButton: 'rounded-pill px-4'
    }
  });

  if (result.isConfirmed) {
    limpiarFormulario();
    store.limpiarBorrador();
    esMinimizado.value = false;
    if (bsModal) bsModal.hide();
  }
};

const abrirModalIngreso = () => {
  if (esMinimizado.value) {
    reanudarModal();
  } else {
    limpiarFormulario();
    bsModal.show();
    // Enfocar el primer campo al abrir el modal
    nextTick(() => {
      setTimeout(() => refFecha.value?.focus(), 300);
    });
  }
};

const abrirModalEdicion = async (ing) => {
  limpiarFormulario();
  modoEdicion.value = true;
  ingresoEditId.value = ing.id;
  
  form.value.fecha = ing.fecha;
  form.value.destino_tipo = ing.destino_tipo || 'MINA';
  form.value.deposito_ormasan_id = ing.deposito_ormasan_id || null;
  form.value.destino_proveedor_id = ing.destino_proveedor_id || null;
  form.value.tipo_pago = ing.tipo_pago || null;
  if (form.value.destino_tipo !== 'MINA') {
    form.value.viaje = '';
  } else {
    form.value.viaje = ing.viaje || '';
  }
  form.value.vale = ing.vale || '';
  form.value.observacion = ing.observacion || '';

  bsModal.show();
  
  toastStore.addToast('Cargando detalles del ingreso...', 'info');
  await store.cargarDetalleIngreso(ing.id);
  
  // Poblar selecciones y extras (agrupando filas planas del backend por proveedor+mina)
  store.detalleActual.forEach(d => {
    if (d.es_extra) {
      let grupo = gruposExtra.value.find(g => Number(g.proveedor_id) === Number(d.proveedor_id) && Number(g.mina_id) === Number(d.mina_id));
      if (!grupo) {
        grupo = { proveedor_id: d.proveedor_id, mina_id: d.mina_id, articulos: [] };
        gruposExtra.value.push(grupo);
      }
      grupo.articulos.push({
        articulo_id: d.articulo_id,
        cantidad_entregada: Number(d.cantidad_entregada),
        precio_proveedor: Number(d.precio_proveedor),
        precio_mina: Number(d.precio_mina)
      });
    } else {
      seleccionados[d.requerimiento_detalle_id] = true;
      cantidades[d.requerimiento_detalle_id] = Number(d.cantidad_entregada);
    }
  });
};

const onCheck = (item) => {
  if (seleccionados[item.requerimiento_detalle_id]) {
    // Si se acaba de marcar, inicializar cantidad con vacío para obligar al usuario a escribir
    if (cantidades[item.requerimiento_detalle_id] === undefined) {
      cantidades[item.requerimiento_detalle_id] = '';
    }
  } else {
    delete cantidades[item.requerimiento_detalle_id];
  }
};

const toggleSeleccion = (item) => {
  const id = item.requerimiento_detalle_id;
  seleccionados[id] = !seleccionados[id];
  onCheck(item);
};

const guardar = async () => {
  mensajeError.value = '';
  mensajeExito.value = '';

  if (!form.value.fecha || isNaN(new Date(form.value.fecha).getTime())) {
    fechaTouched.value = true;
    mensajeError.value = 'La fecha es obligatoria y debe ser válida. Verifica el día, mes y año.';
    refFecha.value?.focus();
    return;
  }

  const detallesNormales = Object.entries(seleccionados)
    .filter(([, val]) => val)
    .map(([id]) => ({
      requerimiento_detalle_id: parseInt(id),
      cantidad_entregada: cantidades[id]
    }))
    .filter(d => d.cantidad_entregada > 0);

  // Validar extras: aplanar grupos válidos (proveedor+mina presentes) a la forma
  // flat que espera el backend, duplicando proveedor_id/mina_id en cada línea.
  const extrasValidos = gruposExtra.value
    .filter(g => g.proveedor_id && g.mina_id)
    .flatMap(g => g.articulos
      .filter(a => a.articulo_id && a.cantidad_entregada > 0)
      .map(a => ({ ...a, proveedor_id: g.proveedor_id, mina_id: g.mina_id }))
    );

  if (detallesNormales.length === 0 && extrasValidos.length === 0) {
    mensajeError.value = 'Selecciona al menos un artículo o agrega un extra válido.';
    return;
  }

  const esDeposito = form.value.destino_tipo === 'DEPOSITO_ORMASAN' || form.value.destino_tipo === 'DEPOSITO_PROVEEDOR';
  if (form.value.destino_tipo === 'DEPOSITO_ORMASAN' && !form.value.deposito_ormasan_id) {
    mensajeError.value = 'Debes seleccionar la cancha o depósito de Ormasan.';
    return;
  }
  if (form.value.destino_tipo === 'DEPOSITO_PROVEEDOR' && !form.value.destino_proveedor_id) {
    mensajeError.value = 'Debes seleccionar el proveedor del depósito.';
    return;
  }
  const payload = {
    fecha: form.value.fecha,
    viaje: esDeposito ? null : (form.value.viaje || null),
    vale: form.value.vale,
    observacion: form.value.observacion,
    destino_tipo: form.value.destino_tipo || 'MINA',
    deposito_ormasan_id: form.value.destino_tipo === 'DEPOSITO_ORMASAN' ? form.value.deposito_ormasan_id : null,
    destino_proveedor_id: form.value.destino_tipo === 'DEPOSITO_PROVEEDOR' ? form.value.destino_proveedor_id : null,
    tipo_pago: form.value.tipo_pago || null,
    detalles: [...detallesNormales, ...extrasValidos]
  };

  guardando.value = true;
  let result;
  if (modoEdicion.value) {
    result = await store.actualizarIngreso(ingresoEditId.value, payload);
  } else {
    result = await store.crearIngreso(payload);
  }
  guardando.value = false;

  if (result.success) {
    toastStore.addToast(result.mensaje || `Ingreso ${result.codigo} registrado exitosamente.`, 'success');
    store.limpiarBorrador();
    esMinimizado.value = false;
    setTimeout(() => bsModal.hide(), 1000);
  } else {
    mensajeError.value = result.mensaje;
    toastStore.addToast(result.mensaje, 'danger');
  }
};

const confirmarEliminarIngreso = async (ing) => {
  const result = await Swal.fire({
    title: '<span class="fw-bold">¿Eliminar ingreso?</span>',
    html: `Se eliminará el registro <strong>${ing.codigo_ingreso}</strong>.<br>Esto puede revertir el estado de los requerimientos asociados.<br><br><span class="text-danger fw-bold">Esta acción no se puede deshacer.</span>`,
    icon: 'error',
    showCancelButton: true,
    confirmButtonColor: '#dc3545',
    cancelButtonColor: '#6c757d',
    confirmButtonText: '<i class="bi bi-trash me-1"></i> Sí, eliminar',
    cancelButtonText: 'Cancelar',
    reverseButtons: true,
    heightAuto: false,
    customClass: {
      popup: 'rounded-4 border-0 shadow',
      confirmButton: 'rounded-pill px-4',
      cancelButton: 'rounded-pill px-4'
    }
  });

  if (result.isConfirmed) {
    toastStore.addToast('Eliminando...', 'info');
    const res = await store.eliminarIngreso(ing.id);
    if (res.success) {
      toastStore.addToast(res.mensaje, 'success');
    } else {
      toastStore.addToast(res.mensaje, 'danger');
    }
  }
};

// ── Modal detalle de ingreso ──
const verDetalle = async (ing) => {
  ingresoSeleccionado.value = ing;
  bsModalDetalle.show();
  await store.cargarDetalleIngreso(ing.id);
};
</script>

<style scoped>
/* Footer del modal de ingreso: resumen en vivo a la izquierda, acciones a
   la derecha, para no perder la cuenta de lo marcado/extras al scrollear. */
.ing-modal-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
}
.ing-modal-footer-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-left: auto;
}
.ing-totals-bar {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  padding: 10px 16px;
  border-radius: 10px;
  background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
  box-shadow: 0 4px 12px rgba(15, 23, 42, 0.25);
  font-size: 0.82rem;
  font-weight: 600;
  color: #e2e8f0;
}
.ing-totals-item {
  display: flex;
  align-items: center;
  gap: 7px;
}

.extra-card {
  position: relative;
  transition: all 0.2s ease;
  border: 1px solid #dee2e6 !important;
  border-left: 5px solid #0d6efd !important; /* Acento de color lateral */
  background-color: #f8fbff !important; /* Fondo sutil azulado */
}

/* Callouts de "Destino Físico" (Depósito Ormasan / Depósito a Proveedor):
   mismo lenguaje visual que .extra-card (acento solo en el borde izquierdo)
   en vez de un fondo sólido de color que choca con los botones de arriba. */
.destino-callout {
  padding: 10px 14px;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  background-color: #fff;
}
.destino-callout-warning {
  border-left: 4px solid #f0ad4e;
  background-color: #fffdf7;
}
.destino-callout-purple {
  border-left: 4px solid #7c3aed;
  background-color: #faf8ff;
}

/* Numeración por extra, mismo lenguaje visual que las líneas de Requerimientos */
.ing-extra-number {
  position: absolute;
  top: -10px;
  left: -10px;
  width: 24px; height: 24px;
  border-radius: 50%;
  background: linear-gradient(135deg, #3b82f6, #0d6efd);
  color: #fff;
  font-size: 0.72rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 6px rgba(13, 110, 253, 0.4);
  z-index: 1;
}

.extra-card:hover {
  border-color: #0d6efd !important;
  box-shadow: 0 8px 24px rgba(13, 110, 253, 0.12) !important;
  transform: translateY(-3px);
}

.extra-card .card-header {
  border-bottom: 1px dashed #cbd5e1 !important;
  background-color: transparent !important;
}

.extra-card label {
  letter-spacing: 0.02em;
  color: #475569;
}

.extra-card .form-control:focus {
  background-color: #fff !important;
  border-color: #0d6efd !important;
  box-shadow: 0 0 0 0.25rem rgba(13, 110, 253, 0.15) !important;
}

.table-opacity-10 {
  background-color: rgba(13, 110, 253, 0.03) !important;
}

.custom-checkbox {
  width: 1.25rem;
  height: 1.25rem;
  cursor: pointer;
  border: 2px solid #0d6efd !important;
  background-color: #fff;
  transition: all 0.2s ease;
}

.custom-checkbox:checked {
  background-color: #0d6efd !important;
  border-color: #0d6efd !important;
}

.custom-checkbox:hover {
  transform: scale(1.15);
  border-color: #0a58ca !important;
}

/* Estilos Barra Minimizado */
.minimizado-bar {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  z-index: 1060;
  animation: slideInUp 0.3s ease-out;
}

@keyframes slideInUp {
  from {
    transform: translateY(100%) scale(0.8);
    opacity: 0;
  }
  to {
    transform: translateY(0) scale(1);
  }
}
</style>
