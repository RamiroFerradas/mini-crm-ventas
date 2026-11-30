# mini-crm-ventas

## Cómo correr el proyecto

El proyecto tiene dos procesos independientes que hay que levantar por separado.

**1. Servidor de WebSockets**
```bash
pnpm socket
```
Levanta el servidor de socket.io en `http://localhost:3001`. Necesario para recibir actualizaciones de oportunidades en tiempo real.

**2. Frontend**
```bash
pnpm dev
```
Levanta la app Next.js en `http://localhost:3000`.

> Ambos procesos deben estar corriendo al mismo tiempo para que el realtime funcione.

### Con Docker

```bash
docker compose up --build
```
Levanta los dos procesos en contenedores separados: frontend en `http://localhost:3000` y socket.io en `http://localhost:3001`.

Para detenerlo: `docker compose down`. Requiere Docker corriendo y los puertos 3000 y 3001 libres.

El navegador es quien se conecta al socket, por eso la URL se resuelve en build time. Para apuntar a otro host:
```bash
NEXT_PUBLIC_SOCKET_URL=https://mi-host:3001 docker compose up --build
```

**Diferencias con `pnpm dev`:**

- La imagen corre el build de producción (`NODE_ENV=production`), por lo que **MirageJS no arranca** (sólo lo hace en `development`). El sync con `fakeApi` funciona igual porque no depende de Mirage.
- Los datos viven en el IndexedDB del navegador, no en el contenedor. La app arranca vacía (dashboard en 0) y los datos persisten entre reinicios de Docker mientras uses el mismo navegador.
- Si cambiás `NEXT_PUBLIC_SOCKET_URL` hay que reconstruir la imagen (`--build`), porque el valor queda fijo en el bundle.

---

## Documentación mínima de implementación

### Estado global y normalización
Toda la gestión de clientes, oportunidades y productos se maneja con Zustand, usando un store por entidad en `app/store/`. Los datos están normalizados y cada store se encarga de su persistencia y sincronización.

### SEO y rutas dinámicas
Cada cliente tiene su propia página en `app/(pages)/clients/[id]/page.tsx`, donde se generan los meta tags dinámicos para SEO usando la función `generateMetadata`.

### Optimistic UI
Al crear o editar oportunidades, la interfaz refleja los cambios de inmediato. Si la API rechaza la operación, se revierte el estado y se muestra un mensaje de error (ver lógica en los stores de entidad y el toast global).

### Lazy loading
El módulo de estadísticas (`app/(pages)/analytics/page.tsx`) y los avatares de clientes usan carga diferida para optimizar el rendimiento.

### Websockets y eventos en tiempo real
Las actualizaciones de oportunidades en tiempo real se manejan con socket.io-client (`app/lib/socket.ts` y `server/socket-server.ts`). Además, MirageJS simula eventos en tiempo real en desarrollo.

### Soporte offline y sincronización
Se usa IndexedDB con Dexie.js (`app/db/indexedDb.ts`) para persistencia local. El hook `useSyncLifecycle` gestiona la sincronización automática cuando vuelve la conexión.

### API Mocking
MirageJS y fakeApi (`app/lib/mirage/` y `app/lib/fakeApi.ts`) simulan el backend y los eventos en tiempo real para desarrollo sin servidor real.

### Formularios dinámicos y validaciones
Los formularios usan react-hook-form. En el de oportunidades, si el producto es “Membresía Premium” aparece el campo de duración, y si el monto supera el umbral, se pide aprobación de gerente. El formulario de clientes valida el email en tiempo real.

### Buscador indexable
La lista de clientes (`ClientList.tsx`) tiene un buscador por nombre/email, accesible y amigable para SEO.

### Feedback visual de sincronización
El estado de sincronización (online, offline, pendientes, errores) se muestra siempre en el header con el componente `SyncStatusIndicator`.


