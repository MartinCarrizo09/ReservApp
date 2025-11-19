# 🎾 ReservApp - Sistema de Gestión de Canchas Deportivas

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![SQLite](https://img.shields.io/badge/SQLite-3-green.svg)](https://www.sqlite.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Sistema completo de gestión para complejos deportivos con reservas, pagos, torneos y reportes. Desarrollado con Python, SQLite y CustomTkinter.

---

## 📋 Características Principales

### ✅ Gestión Completa
- 👥 **Clientes**: Registro con validación de emails únicos
- 🏟️ **Canchas**: Múltiples tipos de superficie, iluminación, precios por hora
- 📅 **Reservas**: Sistema de disponibilidad automática, estados (pendiente/confirmada/cancelada)
- 💰 **Pagos**: Múltiples métodos de pago, vinculación con reservas
- 🏆 **Torneos**: Organización de torneos con múltiples reservas
- ⏰ **Horarios**: Bloques horarios configurables

### 📊 Reportes y Análisis
- 📈 **Gráficos**: Ingresos mensuales, reservas por cancha, métodos de pago
- 📄 **PDFs**: Generación automática de reportes profesionales
- 💵 **Costos**: Dashboard con ingresos totales y por cancha

### 🔐 Validaciones Inteligentes
- Email único por cliente
- Disponibilidad de cancha/horario en tiempo real
- Integridad referencial con claves foráneas
- Cálculo automático de montos

---

## 🚀 Instalación Rápida

### Requisitos Previos
- Python 3.8 o superior
- pip (gestor de paquetes de Python)

### Paso 1: Clonar el repositorio
```bash
git clone https://github.com/MartinCarrizo09/ReservApp.git
cd ReservApp
```

### Paso 2: Instalar dependencias
```bash
pip install customtkinter pillow matplotlib reportlab faker
```

### Paso 3: Inicializar la base de datos
```bash
python -m scripts.crear_bd
python -m scripts.poblar_bd
```

### Paso 4: Ejecutar la aplicación
```bash
python -m ui.main
```

---

## 📁 Estructura del Proyecto

```
ReservApp/
├── 📂 dao/                    # Capa de acceso a datos (CRUD)
│   ├── conexion.py           # Gestión de conexiones SQLite
│   ├── cliente_dao.py        # CRUD clientes
│   ├── cancha_dao.py         # CRUD canchas
│   ├── reserva_dao.py        # CRUD reservas + disponibilidad
│   ├── pago_dao.py           # CRUD pagos
│   ├── torneo_dao.py         # CRUD torneos
│   └── costos_dao.py         # Consultas de ingresos
│
├── 📂 models/                 # Modelos de dominio
│   ├── cliente.py            # Entidad Cliente
│   ├── cancha.py             # Entidad Cancha
│   ├── reserva.py            # Entidad Reserva
│   ├── pago.py               # Entidad Pago
│   └── torneo.py             # Entidad Torneo
│
├── 📂 services/               # Lógica de negocio
│   ├── cliente_service.py    # Validaciones de clientes
│   ├── reserva_service.py    # Verificación de disponibilidad
│   ├── pago_service.py       # Registro de pagos
│   └── costos_service.py     # Cálculos financieros
│
├── 📂 ui/                     # Interfaz gráfica
│   ├── main.py               # Ventana principal
│   └── views/                # Vistas por módulo
│       ├── clientes_view.py
│       ├── reservas_view.py
│       ├── pagos_view.py
│       └── reportes_view.py
│
├── 📂 utils/                  # Utilidades
│   ├── reportes.py           # Generación de datos
│   ├── pdf_reportes.py       # Creación de PDFs
│   └── graficos.py           # Gráficos matplotlib
│
├── 📂 scripts/                # Scripts de inicialización
│   ├── crear_bd.py           # Crear estructura BD
│   ├── crear_tablas.sql      # Schema SQL
│   └── poblar_bd.py          # Datos de prueba
│
├── 📂 data/                   # Base de datos
│   └── dao_canchas.db        # SQLite database
│
└── 📂 reportes/              # PDFs generados
```

---

## 🗄️ Modelo de Datos

### Diagrama de Relaciones

```
┌─────────────┐
│   CLIENTE   │
└──────┬──────┘
       │ 1
       │
       │ N
┌──────▼──────────┐         ┌─────────────┐
│    RESERVA      │ N────1  │   CANCHA    │
└──────┬──────────┘         └─────────────┘
       │ 1                  
       │                    ┌─────────────┐
       │ N              N   │   TORNEO    │
┌──────▼──────┐        ┌───┴─────────────┘
│    PAGO     │        │ torneo_reserva
└─────────────┘        └─────────────────
                              (N:M)
```

### Tablas Principales

| Tabla | Descripción | Campos Clave |
|-------|-------------|--------------|
| `cliente` | Información de clientes | `email` UNIQUE |
| `cancha` | Canchas disponibles | `nombre`, `tipo_superficie`, `precio_hora` |
| `horario` | Bloques horarios | `hora_inicio`, `hora_fin` |
| `reserva` | Reservas realizadas | UNIQUE(`fecha`, `id_cancha`, `id_horario`) |
| `pago` | Pagos registrados | `metodo`, `monto`, FK `id_reserva` |
| `torneo` | Torneos organizados | `nombre`, `categoria` |
| `torneo_reserva` | Relación N:M | PK(`id_torneo`, `id_reserva`) |

---

## 💻 Uso de la Aplicación

### Panel de Clientes
1. Registrar nuevos clientes con validación de email
2. Modificar datos existentes
3. Eliminar clientes (validación de reservas activas)
4. Búsqueda y filtrado

### Panel de Reservas
1. Crear reserva seleccionando:
   - Fecha
   - Cliente
   - Cancha
   - Horario
2. Sistema verifica disponibilidad automáticamente
3. Calcula monto según precio de cancha
4. Confirmar/Cancelar reservas existentes

### Panel de Pagos
1. Seleccionar reserva pendiente
2. Ingresar monto y método de pago
3. Registrar → actualiza estado de reserva a "confirmada"

### Panel de Reportes
1. **Reservas**: Filtrar por rango de fechas
2. **Ingresos**: Ver totales y desglose por cancha
3. **Clientes**: Estadísticas de actividad
4. **Exportar**: Generar PDF con gráficos incluidos

---

## 🛠️ Tecnologías Utilizadas

| Componente | Tecnología | Versión |
|------------|------------|---------|
| **Backend** | Python | 3.8+ |
| **Base de Datos** | SQLite | 3 |
| **UI Framework** | CustomTkinter | Latest |
| **Gráficos** | matplotlib | 3.x |
| **PDFs** | ReportLab | 4.x |
| **Datos Prueba** | Faker | 18.x |

---

## 🔧 Configuración Avanzada

### Cambiar Ruta de Base de Datos
Editar `dao/conexion.py`:
```python
DB_PATH = Path(__file__).resolve().parent.parent / "data" / "dao_canchas.db"
```

### Personalizar Datos de Prueba
Modificar `scripts/poblar_bd.py`:
```python
# Cantidad de registros a generar
NUM_CLIENTES = 30
NUM_CANCHAS = 8
NUM_RESERVAS = 148
```

### Agregar Nuevos Horarios
```bash
python -c "from services.horario_service import HorarioService; HorarioService.crear_horario('18:00', '19:00')"
```

---

## 📊 Ejemplos de Reportes

### Reporte de Ingresos
- Total recaudado por período
- Ingresos por cancha (gráfico de barras)
- Métodos de pago más utilizados (gráfico circular)

### Reporte de Reservas
- Cantidad de reservas por cancha
- Distribución temporal
- Clientes más frecuentes

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas! Para contribuir:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## 📝 Roadmap

- [ ] Sistema de notificaciones por email
- [ ] API REST para integración con apps móviles
- [ ] Dashboard web con estadísticas en tiempo real
- [ ] Módulo de facturación automática
- [ ] Sistema de descuentos y promociones
- [ ] Integración con pasarelas de pago

---

## 🐛 Reportar Problemas

Si encuentras un bug o tienes una sugerencia:
1. Revisa los [Issues existentes](https://github.com/MartinCarrizo09/ReservApp/issues)
2. Si no existe, crea un nuevo Issue con:
   - Descripción detallada del problema
   - Pasos para reproducirlo
   - Screenshots (si aplica)
   - Información del sistema

---

## 👨‍💻 Autor

**Martín Carrizo**
- GitHub: [@MartinCarrizo09](https://github.com/MartinCarrizo09)

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

---

## 🙏 Agradecimientos

- CustomTkinter por el framework de UI moderno
- Comunidad de Python por las excelentes librerías
- Todos los contribuidores del proyecto

---

## 📞 Soporte

¿Necesitas ayuda? Opciones disponibles:
- 📧 Email: [Crear Issue en GitHub](https://github.com/MartinCarrizo09/ReservApp/issues)
- 📖 Documentación: Ver [RESUMEN_ARQUITECTURA.md](RESUMEN_ARQUITECTURA.md)
- 💬 Discusiones: [GitHub Discussions](https://github.com/MartinCarrizo09/ReservApp/discussions)

---

**⭐ Si te gustó el proyecto, no olvides darle una estrella!**

---

<div align="center">
  <p>Hecho con ❤️ usando Python</p>
  <p>© 2025 ReservApp - Todos los derechos reservados</p>
</div>
