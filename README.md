# Control de Ventas - Ejercitación de Programación

Aplicación **cliente-servidor** full-stack para la práctica de manipulación de datos.

| Capa | Tecnología |
|------|------------|
| Frontend | React + Vite + Material UI |
| Backend | Node.js + Express + **Sequelize ORM** |
| Base de datos | **MySQL 8+** (XAMPP compatible) |

---

## Criterios de la práctica cumplidos

### DISEÑO DE INTERFAZ

| # | Criterio | Implementación |
|---|----------|----------------|
| 1 | Login y roles de usuarios | `Login.jsx` + 4 roles (administrador, vendedor, inventario, reportes) |
| 2 | Menú de navegación | Sidebar con acceso según rol del usuario |
| 3 | Validación de datos | Validación en frontend y backend (teléfono, montos, fechas) |
| 4 | Mínimo 15 formularios | **20 formularios** (ver lista abajo) |
| 5 | Contraseña cifrada | **bcrypt** en tabla `usuarios` |

### ACCESO A DATOS

| # | Criterio | Implementación |
|---|----------|----------------|
| 1 | Sistema gestor de BD | MySQL relacional |
| 2 | Respaldo y restauración | `/api/backup/crear`, `/api/backup/restaurar` |
| 3 | Modelo de datos | `docs/MODELO_DATOS.md` + `sql/schema.sql` |
| 4 | Operaciones CRUD | REST completo para todas las entidades |
| 5 | Mínimo 20 tablas | **22 tablas** |

### REPORTES

| # | Criterio | Implementación |
|---|----------|----------------|
| 1 | Reporte de Factura | `/api/reportes/factura/:id` |
| 2 | Maestro-Detalle | `/api/reportes/maestro-detalle-facturas` |
| 3 | Reportes con parámetros | Fecha, cliente, producto, sucursal, etc. |
| 4 | Mínimo 15 reportes | **17 reportes** |

### OTROS

- Arquitectura **cliente-servidor** (React ↔ Express ↔ MySQL)
- **ORM Sequelize** para acceso a datos
- Modelo **E-R y Relacional** documentado

---

## Formularios incluidos (20)

1. Login | 2. Registro Usuario | 3. Cambiar Contraseña | 4. Clientes
5. Proveedores | 6. Registrar Producto | 7. Nuevo Pedido/Venta | 8. Categorías
9. Marcas | 10. Sucursales | 11. Empleados | 12. Pagos | 13. Compras
14. Movimientos Inventario | 15. Devoluciones | 16. Promociones
17. Direcciones Cliente | 18. Reportes (parametrizados) | 19. Respaldo BD
20. Configuración del Sistema

---

## Instalación paso a paso

### 1. Base de datos (XAMPP / phpMyAdmin)

1. Iniciar **MySQL** en XAMPP.
2. Abrir `http://localhost/phpmyadmin`.
3. Pestaña **SQL** → ejecutar todo el contenido de `sql/schema.sql`.

### 2. Backend

```bash
cd backend
npm install
npm run dev
```

Verificar: `GET http://localhost:3001/api/health`

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Abrir: `http://localhost:5173`

---

## Usuarios de prueba

| Usuario | Contraseña | Rol |
|---------|------------|-----|
| `admin` | `12345678` | administrador (acceso total) |
| `vendedor1` | `12345678` | vendedor |
| `inventario1` | `12345678` | inventario |

---

## Estructura del proyecto

```text
backend/
  config/database.js    Configuración Sequelize
  models/index.js       22 modelos ORM + asociaciones
  routes/auth.js        Login, roles, usuarios
  routes/crud.js        CRUD de todas las entidades
  routes/reportes.js    17 reportes
  routes/backup.js      Respaldo y restauración
  server.js             API REST
docs/
  MODELO_DATOS.md       Modelo E-R y relacional
frontend/
  src/Login.jsx         Pantalla de login
  src/App.jsx           20 formularios + menú por rol
sql/
  schema.sql            22 tablas + datos iniciales
```

---

## API principal

Base: `http://localhost:3001/api`

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/login` | Inicio de sesión (bcrypt) |
| GET/POST/PUT/DELETE | `/clientes`, `/productos`, `/proveedores`... | CRUD |
| POST | `/facturas` | Venta con detalle (maestro-detalle) |
| GET | `/reportes` | Lista de 17 reportes |
| POST | `/backup/crear` | Crear respaldo SQL |
| POST | `/backup/restaurar` | Restaurar respaldo |

---

## Variables de entorno (`backend/.env`)

```env
PORT=3001
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_PORT=3306
DB_NAME=control_ventas
```

---

## Solución de problemas

- **API no disponible**: Verificar que MySQL (XAMPP) y el backend estén corriendo.
- **ER_BAD_DB_ERROR**: Ejecutar `sql/schema.sql` en phpMyAdmin.
- **Login falla**: Usar usuarios del schema (`admin` / `12345678`).
