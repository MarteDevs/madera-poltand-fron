# Madera Poltand — Frontend Web

Panel administrativo web para la gestión diaria de una empresa maderera: carga y seguimiento de pedidos de compra (requerimientos), registro de ingresos de mercadería, mantenimiento de catálogos y reportes. Consume la [API backend](../backend) y es el equivalente de escritorio de la [app Android](../MaderaApp).

## Stack

- **Vue 3** (`<script setup>`) + **Vite**
- **Vue Router** para la navegación
- **Pinia** para el estado global (stores por dominio)
- **Axios** con interceptores (token JWT automático, logout en 401)
- **Bootstrap 5** + **Bootstrap Icons** para la UI
- **Chart.js** / **vue-chartjs** para los gráficos de análisis
- **SweetAlert2** para confirmaciones y notificaciones

## Estructura

```
src/
├── api/axios.js           # instancia de Axios con interceptores de auth
├── stores/                 # un store Pinia por dominio
├── views/                  # una vista por sección (ruta)
├── components/              # componentes reutilizables (drawers, selects, layout)
├── composables/              # lógica compartida entre vistas (ej. useCrudCatalogo)
├── utils/                    # helpers de UI (confirmarConSwal, notificarConSwal)
└── router/index.js           # rutas y guard de autenticación/rol
```

### Vistas principales

| Vista | Qué muestra |
|---|---|
| `DashboardView` | Resumen general |
| `RequerimientosView` | Historial y alta/edición de pedidos de compra, con filtros por estado/mes/proveedor/destino |
| `IngresosView` | Registro de mercadería recibida contra requerimientos pendientes |
| `AnalisisView` | Reportes y gráficos |
| `ArticulosView`, `MinasView`, `ProveedoresView`, `SupervisoresView`, `ViajesView`, `DepositosView` | CRUD de catálogos, todos sobre el mismo patrón (`useCrudCatalogo`) |
| `UsuariosView` | Gestión de usuarios (solo roles admin) |
| `LoginView` | Autenticación |

### Stores (Pinia)

`auth`, `catalogos`, `ingresos`, `requerimientos`, `usuarios`, `toast` — cada uno encapsula las llamadas a su recurso del backend y el estado de carga/error correspondiente.

## Variables de entorno

```bash
VITE_API_URL=http://localhost:3000/api
```

Copiar a `.env.local` apuntando al backend que corresponda (local o el dominio de producción).

## Instalación y uso

```bash
npm install
npm run dev       # servidor de desarrollo (Vite)
npm run build     # build de producción
npm run preview   # previsualizar el build
```

## Seguridad / validaciones del lado cliente

El formulario de "Nuevo Requerimiento" valida fecha, mina, proveedor y que cada línea tenga artículo, cantidad y **precio de proveedor/mina mayores a 0** antes de permitir guardar — la misma regla que se exige en el backend, para que el usuario vea el error antes de hacer el request. La autorización real (qué puede crear/editar cada rol) siempre se decide en el backend; el router solo oculta rutas por UX.
