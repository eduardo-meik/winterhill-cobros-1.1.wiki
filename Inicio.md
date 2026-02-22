# Winterhill Cobros Wiki

Esta wiki documenta la operación funcional y técnica de la aplicación Winterhill Cobros.

## Estado
- ✅ Base inicial creada
- ✅ Sección de workflows funcionales
- ⏳ Pendiente: arquitectura, modelo de datos, runbooks y troubleshooting avanzado

## Índice
1. [Workflows funcionales](01-Workflows.md)
2. Arquitectura de la aplicación *(pendiente)*
3. Modelo de datos y RLS *(pendiente)*
4. Integraciones (Supabase, email, PDF) *(pendiente)*
5. Operación y soporte *(pendiente)*

## Alcance de esta wiki
- Flujo de trabajo para roles `ADMIN`, `ASIST`, `READONLY` y `guardian`.
- Ruta de navegación principal por módulo.
- Puntos de control operativos para reducir errores de permisos/datos.

## Fuentes usadas
- `README.md`
- `MANUAL_USUARIO_PLATAFORMA.md`
- `WORKFLOW_UPDATE_SUMMARY.md`
- Código de rutas y módulos (`src/App.jsx`, `src/components/matricula/MatriculaWizard.jsx`, `src/components/payments/PaymentsPage.jsx`, `src/hooks/usePermissions.ts`)
