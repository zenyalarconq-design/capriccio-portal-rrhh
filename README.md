# Capriccio Portal RRHH

Portal web estático para colaboradores y administración de RRHH, conectado a Supabase PostgreSQL.

## Arquitectura

- Frontend: HTML, Tailwind CDN y JavaScript; se publica como Static Site en Render.
- Backend: Supabase Auth + PostgreSQL + PostgREST.
- La aplicación utiliza exclusivamente la clave `publishable` de Supabase en el navegador. Nunca agregar `service_role` o `secret` keys al repositorio.
- La autorización de los registros se aplica en PostgreSQL mediante Row Level Security (RLS), no solamente mediante controles visuales.

## Módulos de datos

`companies` → `branches`, `job_positions`, `employment_types`, `employees` → `employee_contracts`, `rrhh_tickets` → `ticket_status_history`; además `rit_documents`, `app_settings`, `profiles` y `audit_logs`.

## Primer acceso y alta de usuarios

1. En Supabase Authentication, crear usuarios con correo y contraseña (no habilitar el registro público libre).
2. Para cada colaborador, RRHH crea o importa su ficha en `employees`.
3. Vincular la cuenta Auth con la ficha: `employees.auth_user_id = auth.users.id` y `profiles.employee_id = employees.id`.
4. Crear el perfil con rol `colaborador` o `rrhh_admin`. El primer administrador debe ser asignado desde el SQL Editor de Supabase por el propietario del proyecto; nunca se permite autoasignarse el rol desde el navegador.
5. Para que RRHH pueda crear y modificar fichas, su fila `profiles.role` debe ser `rrhh_admin`.

Ejemplo SQL de asignación inicial (reemplazar el correo y los UUID reales):

```sql
select id, email from auth.users where email = 'admin@empresa.com';

insert into public.profiles(user_id, role, display_name)
select id, 'rrhh_admin', 'Administrador RRHH'
from auth.users where email = 'admin@empresa.com'
on conflict (user_id) do update set role='rrhh_admin';
```

Para asociar un colaborador ya creado:

```sql
update public.employees
set auth_user_id = (select id from auth.users where email='colaborador@empresa.com')
where document_number = 'NUMERO_DOCUMENTO';

insert into public.profiles(user_id, employee_id, role, display_name)
select u.id, e.id, 'colaborador', e.first_name || ' ' || e.last_name
from auth.users u
join public.employees e on e.document_number='NUMERO_DOCUMENTO'
where u.email='colaborador@empresa.com'
on conflict (user_id) do update
set employee_id=excluded.employee_id, role='colaborador';
```

## Seguridad y datos personales

- El código fuente no incluye el padrón de trabajadores que venía incrustado en el HTML original.
- Cada colaborador consulta solo su ficha, contratos y tickets asociados a su cuenta.
- RRHH administra los registros mediante el rol `rrhh_admin`.
- La eliminación de colaboradores desde el portal es una baja lógica (`is_active=false`) para preservar el historial laboral. Las solicitudes de RRHH sí pueden eliminarse por un administrador.
- Las contraseñas se gestionan en Supabase Auth; no se usa el PIN compartido anterior.
- La integración Gemini queda deshabilitada hasta implementarse mediante una Edge Function con la clave de Google almacenada como secreto del servidor. No colocar claves privadas en el HTML.

## Despliegue en Render

Crear un Static Site desde este repositorio, rama `main`, Build Command vacío y Publish Directory `.`. No requiere variables de entorno porque la URL y la publishable key son identificadores públicos; las reglas RLS protegen los datos.

## Pendiente antes de producción

- Crear la cuenta inicial RRHH y vincular los perfiles.
- Importar el padrón vigente desde el Excel de RRHH, revisando duplicados y campos obligatorios.
- Completar las sedes/cargos/tipos de contrato oficiales.
- Probar login de colaborador, login RRHH, CRUD, importación Excel y flujos de tickets con usuarios de prueba.
- Revisar la política de privacidad y los avisos de tratamiento de datos personales.
