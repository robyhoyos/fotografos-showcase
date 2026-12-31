# App para fotógrafos · Del evento a la entrega

Aplicación de escritorio para fotógrafos independientes que manejan eventos con muchas personas: saber **quién pidió qué, cuánto pagó y si ya recibió sus fotos**.

```mermaid
flowchart LR
  A[Crear evento] --> B[Registrar participantes] --> C[Cobrar] --> D[Entregar] --> E[Recibo y reportes]
```

## Qué hace

| Módulo | Funciones |
|---|---|
| Eventos | Sacramentales, escolares, de estudio, bodas y 15 años, vasos y camisetas, marketing digital |
| Participantes | Detalle de compra por persona, importación masiva desde CSV o Excel y acciones por lote |
| Pagos | Abonos, corrección de pagos y estado automático (sin pago, parcial, total) |
| Entregas | Pendiente, en proceso o entregado, con un mínimo de pago para entregar |
| Gastos | Por evento o generales, con utilidad neta |
| Tablero | Ingresos, cobrado, por cobrar y resultados por categoría |
| Alertas | Equipos dañados, pendientes, próximos eventos y deudas |
| Documentos | Recibo en PDF con la marca del negocio y exportación a Excel |
| Administración | Roles de administrador y ayudante, configuración y respaldos |

## Arquitectura por capas

```mermaid
flowchart LR
  R[React<br/>Zustand + TanStack Query] --> P[Preload] --> H[Handlers IPC<br/>Zod y permisos] --> S[Servicios<br/>reglas] --> Re[Repositorios] --> Pr[Prisma] --> DB[(SQLite)]
```

## Decisiones técnicas
- Capas separadas: cada regla del negocio vive en un solo lugar.
- Toda entrada se valida con Zod antes de guardarse.
- El pago y el estado de cuenta se actualizan en la misma transacción.
- Contraseñas con bcrypt y respaldo de seguridad antes de restaurar.

## Tecnologías
Electron · React 19 · TypeScript · Vite · Prisma · SQLite · Zod · Zustand · TanStack Query · Tailwind CSS · Playwright

El código fuente es privado; puedo mostrarlo en una entrevista.
