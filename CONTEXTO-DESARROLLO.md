# Familypool · Contexto para desarrollo de la app

Documento interno de Nexo4Pymes. Resume todo lo que sabemos del proyecto a día de hoy para que cualquiera que se ponga a construir la app real parta del mismo punto. No es para el cliente — el material de cliente es la demo (`docs/`) y el [GUION-DEMO.md](GUION-DEMO.md).

**Última actualización:** 27 de agosto de 2026.
**Estado:** presupuesto/alcance sin cerrar. Bloqueado por un dato que falta del cliente (ver [§ Bloqueante](#bloqueante-antes-de-presupuestar)).

---

## 1. El cliente

**Familypool Mallorca, S.L.**
- CIF B75544817
- Calle Cristòfor Colom 36, 07609, Llucmajor, Illes Balears
- Tel. 633 84 34 05 · L–V 8:00–20:00
- Web: [piscinasfamilypool.com](https://www.piscinasfamilypool.com/)
- Eslogan: *"no worries, be happy!"*
- +30 años en el sector, gestionan **200+ piscinas** en toda Mallorca, 5,0★ en Google
- Servicios actuales: construcción/rehabilitación de piscinas, reparaciones, mantenimiento integral, tratamiento de agua (piscinas, aljibes, spas, ósmosis/descalcificadores en hogares)

Hoy gestionan el mantenimiento **en papel / de cabeza**: sin app, sin CRM. Este proyecto es su primera digitalización.

---

## 2. Qué nos han pedido (textual, de la conversación con el cliente)

1. Una app donde **cada operario marque el pH y otros datos de cada piscina**. Los campos concretos **todavía no nos los han pasado** — es el bloqueante nº1, ver abajo.
2. Que se **sincronice con la oficina** — matizado después: *"no hace falta que sea al segundo"*. Sincronización periódica/al cerrar parte es suficiente.
3. **Permisos por operario**: cada uno ve solo sus piscinas asignadas; la oficina lo ve todo.
4. Un **CRM visual** con los clientes.
5. La app tiene que ser **instalable/descargable, no necesariamente de Play Store** — lo que importa es que el empleado no entre por navegador. (Esto abre la puerta a construirla como PWA instalable en vez de nativa — ver § Arquitectura.)
6. **Desde el panel de administración tienen que poder controlarlo todo**: asignar piscinas a operarios, gestionar zonas/rutas, y en general dar de alta/baja y editar todo lo que compone el sistema (clientes, piscinas, operarios, productos…) sin depender de nosotros para cada cambio. No es un panel de solo lectura — es la herramienta de gestión diaria de la oficina.
7. Pidieron una **demo visual antes de comprometerse**, sin la cual no avanzaban. Está entregada (ver § Demo).

## 3. Bloqueante antes de presupuestar

**No tenemos la lista de campos que quieren registrar por piscina.** En la demo usamos como ejemplo (inventado por nosotros, con criterio genérico de mantenimiento de piscinas): pH, cloro libre, sal (solo piscinas salinas), temperatura, transparencia del agua, checklist de trabajos (skimmers, prefiltro, fondo, filtro, nivel), productos aplicados con cantidad, fotos, firma del cliente y observaciones/incidencia.

**Sin esa lista real no se puede:**
- Cerrar el modelo de datos definitivo del parte de mantenimiento
- Dar precio y plazo en firme
- Saber si necesitan cálculos de dosificación automáticos (y con qué fórmula — la de la demo es orientativa, señalada como tal)

**Acción:** en el cierre de la demo se les pide explícitamente esta lista. Es la tarea pendiente de ellos, no nuestra. Cuando llegue, hay que además preguntar:
- ¿Los campos son iguales para todas las piscinas o cambian según tipo (privada / comunidad / hotel / spa)?
- ¿Hay parámetros por normativa (piscinas de uso colectivo/hoteles en Baleares suelen tener analítica oficial obligatoria) que deban quedar registrados de forma específica?

---

## 4. La demo ya construida

- **Repo:** [github.com/grupovegalliteras-cpu/familypool-demo](https://github.com/grupovegalliteras-cpu/familypool-demo)
- **En vivo (GitHub Pages):** https://grupovegalliteras-cpu.github.io/familypool-demo/
- **Vercel:** conectado al mismo repo, sirviendo desde `/docs` vía `vercel.json` (`outputDirectory: docs`)
- **Guion de presentación:** [GUION-DEMO.md](GUION-DEMO.md)

Es un **prototipo frontend puro, sin backend ni base de datos**: un único `docs/index.html` (~180 KB) con HTML/CSS/JS vainilla, estado en memoria (`localStorage` no incluso), datos de ejemplo hardcodeados (18 piscinas, 13 clientes, 4 operarios) ubicados en poblaciones reales de Mallorca. Sirve para validar UX y flujo con el cliente, **no es código reutilizable para producción** salvo como referencia visual y de interacción (paleta, tipografía, jerarquía de pantallas, copy en español).

Decisiones de marca ya validadas ahí, reutilizables en la app real:
- Azul primario `#14ACE3`, navy `#1A193A`, tipografía **Montserrat** (+ `Cookie` solo para el claim manuscrito) — extraídos de su web real, no inventados.
- Logo: `docs/logo.png` (250×86, descargado de su web).

---

## 5. Arquitectura recomendada para la app real

### 5.1 Enfoque: PWA instalable, no apps nativas por tienda

El propio cliente dijo que no hace falta pasar por Play Store — solo que el operario no entre por navegador. Una **Progressive Web App (PWA)** cumple exactamente eso y evita duplicar desarrollo en iOS/Android:

- Instalable vía "Añadir a pantalla de inicio" (Android e iOS), sin cuentas de tienda ni revisiones
- **Service Worker** para funcionamiento **offline-first**: el parte se guarda local (IndexedDB) y se sincroniza en segundo plano al recuperar red (`Background Sync API` donde esté soportada; fallback a reintento al abrir la app)
- Actualizaciones automáticas, una sola base de código para todos los operarios
- Si más adelante quieren presencia en Play Store, una PWA se empaqueta con TWA (Trusted Web Activity) casi sin coste añadido

Esto valida directamente el punto 5 y 2 de sus peticiones (instalable sin tienda + sync no crítica en tiempo real).

### 5.2 Stack sugerido

No hay stack impuesto por el cliente — sugerencia de partida, a discutir con quien lo vaya a construir:

- **Frontend:** React/Next.js o similar, con soporte PWA (`next-pwa`, `vite-plugin-pwa`, o Remix). Mobile-first para la vista operario, desktop-first para la vista oficina — probablemente dos apps/rutas distintas dentro del mismo proyecto, compartiendo API y modelo de datos, tal como se separó visualmente en la demo (`app` vs `office`).
- **Backend:** API REST o similar con auth por roles (operario / oficina / admin). Postgres como base de datos relacional (piscinas, clientes, partes, productos, usuarios) encaja bien con las relaciones 1-N-N de este dominio.
- **Almacenamiento de fotos/firmas:** blob storage (S3-compatible) — las fotos se comprimen en cliente antes de subir (mencionado en la demo: "una ruta de 12 piscinas con fotos no llega a 10 MB", hay que sostener esa promesa).
- **Sincronización offline:** cola local de partes pendientes (IndexedDB) + endpoint idempotente de subida (evitar duplicados si el reintento se dispara dos veces).

### 5.3 Roles y permisos (ya validado en la demo con el cliente)

Tres perfiles mínimos:
1. **Operario** — solo ve/edita las piscinas que la oficina le ha asignado. No ve otros operarios ni clientes fuera de su ruta.
2. **Oficina** — ve todo: piscinas, partes, CRM, mapa, asignación de rutas.
3. **Administración** (opcional en fase 1) — todo lo de oficina + facturación.

La asignación operario↔piscina la gestiona la oficina (no el operario).

### 5.4 El panel de administración tiene que ser de gestión completa, no de solo lectura

Requisito explícito del cliente: **quieren controlarlo todo ellos mismos**, sin depender de nosotros para el día a día. La demo enseña la navegación y el CRM visual, pero cualquier dato que ahí aparece "ya cargado" (piscinas, operarios, zonas) en la app real tiene que poder **crearse, editarse y darse de baja desde el propio panel**. Como mínimo, el panel de administración/oficina debe permitir CRUD completo sobre:

- **Piscinas** — alta/baja, datos (volumen, tipo de tratamiento, dirección/geolocalización) y **reasignación de operario** en cualquier momento (arrastrar de un operario a otro, o por lote si se reorganiza una ruta entera).
- **Zonas/rutas** — crear y editar las zonas geográficas (hoy son Llucmajor–Palma, Campos–Santanyí, Palma–Calvià, Alcúdia–Pollença, a modo de ejemplo en la demo) y qué piscinas caen en cada una, para poder reorganizar rutas sin tocar código.
- **Operarios** — alta/baja de usuarios, asignación de zona/piscinas, activar/desactivar acceso (p. ej. si se pierde un móvil o alguien deja la empresa).
- **Clientes** — alta/baja, datos de contacto, estado de contrato (el tablero CRM de la demo), cuota, frecuencia.
- **Productos** — catálogo de lo que se aplica en cada parte (nombre, unidad), para que si cambian de proveedor o añaden un producto nuevo no haga falta desarrollo.
- **Campos del parte de mantenimiento** (una vez definidos con el cliente, § 3) — valorar si conviene que los propios rangos "ideales" por parámetro (ej. pH 7,2–7,6) sean configurables desde el panel en vez de fijos en código, ya que pueden variar por tipo de piscina o cambiar con el tiempo.

Esto condiciona el diseño de backend: no basta con endpoints de lectura para la oficina, hace falta una capa de administración completa desde el arranque, con validaciones (p. ej. no dejar una piscina sin operario asignado, o avisar si se desactiva un operario con partes pendientes).

### 5.5 Modelo de datos de partida (a confirmar con los campos reales del cliente)

Entidades identificadas en la demo, como punto de partida para el diseño de base de datos real:

- **Cliente** (nombre, tipo: hotel/comunidad/particular/agroturismo/restauración/club, población, persona de contacto, teléfono, email, cuota mensual, frecuencia, estado de contrato: presupuesto/activo/renovación/baja, operario asignado)
- **Zona** (nombre, operario_id asignado — para agrupar piscinas y organizar rutas desde el panel, editable sin tocar código)
- **Piscina** (cliente_id, zona_id, nombre/ubicación, dirección, volumen m³, tipo de tratamiento: cloro/sal, operario_id asignado, geolocalización para el mapa)
- **Parte de mantenimiento** (piscina_id, operario_id, fecha/hora, **campos de análisis — pendientes de definir con el cliente**, checklist de trabajos realizados, productos aplicados + cantidad, fotos, firma del cliente, observaciones, estado: ok/alerta)
- **Producto** (nombre, unidad, quizás enlazado a stock/almacén — mencionado en la demo como "fase 2": el consumo que marca el operario podría descontar stock y reflejarse en factura)
- **Usuario/Operario** (nombre, rol, credenciales, zona)
- **Aviso/Incidencia** (generado automáticamente cuando un parte sale fuera de rango, o abierto manualmente por el operario desde observaciones)

### 5.6 Fuera de alcance de la fase 1 (pero mencionado como venta a futuro en la demo — ojo con las expectativas)

- Facturación automática ligada al consumo de productos
- Informe mensual en PDF automático por cliente
- Gestión de stock/almacén

Están en la demo como "esto es lo que viene después" para dar horizonte de producto, **no comprometidos para la primera entrega**. Aclarar con el cliente qué entra en el alcance v1 cuando se cierre precio.

---

## 6. Próximos pasos

1. **Cliente:** entregar la lista de campos de mantenimiento por piscina (bloqueante, § 3).
2. **Nexo4Pymes:** con esa lista, cerrar modelo de datos definitivo, alcance de fase 1 y presupuesto/plazo.
3. Decidir stack definitivo y repositorio de la app real (este repo — `familypool-demo` — es solo la demo; probablemente conviene un repo nuevo, p. ej. `familypool-app`, cuando arranque el desarrollo).
4. Validar con el cliente si necesitan cumplir alguna normativa balear de analítica de piscinas de uso colectivo (hoteles) — puede añadir campos obligatorios no cubiertos en la demo.
