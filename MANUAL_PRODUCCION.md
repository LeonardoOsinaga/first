# Firts — Manual de Producción

> Complemento al README técnico. Este documento cubre todo lo que el equipo debe saber para operar el sistema **ya desplegado en un servidor público**. No repite la arquitectura ni los seeders — para eso está el README.

---

## Índice

1. [Lista de verificación al subir al servidor](#1-lista-de-verificación-al-subir-al-servidor)
2. [Variables de entorno en producción](#2-variables-de-entorno-en-producción)
3. [Cron jobs obligatorios](#3-cron-jobs-obligatorios)
4. [PagoFácil en producción](#4-pagofácil-en-producción)
5. [Stripe en producción](#5-stripe-en-producción)
6. [Roles y gestión de usuarios](#6-roles-y-gestión-de-usuarios)
7. [Operación diaria por rol](#7-operación-diaria-por-rol)
8. [Gestión de pagos y pedidos](#8-gestión-de-pagos-y-pedidos)
9. [Bitácora de auditoría](#9-bitácora-de-auditoría)
10. [Menú dinámico](#10-menú-dinámico)
11. [Imágenes de productos](#11-imágenes-de-productos)
12. [Solución de problemas frecuentes](#12-solución-de-problemas-frecuentes)

---

## 1. Lista de verificación al subir al servidor

Marcar cada ítem antes de considerar el despliegue completo.

### Archivos y build

- [ ] `npm run build` ejecutado — carpeta `public/build/` generada y subida
- [ ] `composer install --no-dev --optimize-autoloader` ejecutado en el servidor
- [ ] `.env` configurado con los valores de producción (ver sección 2)
- [ ] `php artisan config:cache` ejecutado tras editar `.env`
- [ ] `php artisan route:cache` ejecutado
- [ ] `php artisan view:cache` ejecutado
- [ ] `php artisan migrate` ejecutado (sin `--seed` si la BD ya tiene datos reales)
- [ ] `storage/` con permisos de escritura para el servidor web (`chmod -R 775 storage/`)
- [ ] `php artisan storage:link` ejecutado (para imágenes subidas localmente)

### Pagos

- [ ] `PAGOFACIL_COMMERCE_ID` configurado con el ID real del comercio
- [ ] `PAGOFACIL_TOKEN_SERVICE` y `PAGOFACIL_TOKEN_SECRET` con credenciales reales
- [ ] `STRIPE_KEY`, `STRIPE_SECRET` y `STRIPE_WEBHOOK_SECRET` reales configurados
- [ ] Webhook de Stripe registrado en el panel de Stripe apuntando a `https://tudominio.com/stripe/webhook`

### Cron

- [ ] Cron de Laravel activo (ver sección 3)
- [ ] Verificar que `pagos:sincronizar-pagofacil` corre cada 15 minutos
- [ ] Verificar que `pagos:cobrar-cuotas` corre diariamente

### Verificación final

- [ ] Hacer login con un usuario de cada rol y confirmar que el menú y permisos son correctos
- [ ] Generar un QR de PagoFácil de prueba y verificar que llega el callback automático
- [ ] Confirmar que la bitácora registra eventos (login, logout)

---

## 2. Variables de entorno en producción

El archivo `.env` **nunca se sube al repositorio**. Configurarlo directamente en el servidor.

```dotenv
APP_ENV=production
APP_DEBUG=false
APP_URL=https://tudominio.com          # ← con HTTPS, sin barra final

# Base de datos (sin cambios respecto al desarrollo)
DB_CONNECTION=pgsql
DB_HOST=db.tecnoweb.org.bo
DB_PORT=5432
DB_DATABASE=db_grupo21sa
DB_USERNAME=grupo21sa
DB_PASSWORD=grup021grup021*

# PagoFácil — credenciales reales del comercio
PAGOFACIL_URL=https://masterqr.pagofacil.com.bo/api/services/v2
PAGOFACIL_COMMERCE_ID=tu_commerce_id_real
PAGOFACIL_TOKEN_SERVICE=tu_token_service_real
PAGOFACIL_TOKEN_SECRET=tu_token_secret_real
PAGOFACIL_PAYMENT_METHOD_ID=34
PAGOFACIL_CURRENCY=2

# Stripe — claves reales (o test si es académico)
STRIPE_KEY=pk_live_...
STRIPE_SECRET=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...        # ← obtenido desde el panel de Stripe
STRIPE_BOB_USD_RATE=6.96              # tipo de cambio BOB/USD actualizable
```

> **`APP_DEBUG=false` es obligatorio en producción.** Con `true`, cualquier error expone rutas internas, credenciales y estructura de la BD al navegador.

Después de editar `.env`:

```bash
php artisan config:clear
php artisan config:cache
```

---

## 3. Cron jobs obligatorios

El sistema tiene dos comandos programados que **deben correr automáticamente en el servidor**.

### Configurar cron de Laravel

Agregar una sola línea al crontab del servidor (`crontab -e`):

```cron
* * * * * cd /ruta/al/proyecto && php artisan schedule:run >> /dev/null 2>&1
```

Esto es suficiente — Laravel se encarga internamente de ejecutar cada comando en su frecuencia correcta.

### Qué hace cada comando

| Comando | Frecuencia | Función |
|---------|------------|---------|
| `pagos:sincronizar-pagofacil` | Cada 15 min | Consulta el estado de transacciones PagoFácil pendientes vía `query-transaction`. Si el cliente ya pagó y el callback no llegó, este comando lo detecta y confirma el pedido. También pre-genera QR para cuotas próximas a vencer. |
| `pagos:cobrar-cuotas` | Diario | Cobra cuotas Stripe vencidas de forma off-session (con tarjeta guardada del cliente). |

### Verificar que el cron funciona

```bash
php artisan schedule:list          # muestra todos los comandos y su próxima ejecución
php artisan pagos:sincronizar-pagofacil  # ejecutar manualmente para probar
```

---

## 4. PagoFácil en producción

### Por qué en local no llegaba el callback

PagoFácil **rechaza** `localhost` e IPs privadas como URL de callback. En local el sistema enviaba un placeholder para no bloquear la generación del QR, pero el callback automático nunca llegaba.

**En el servidor con dominio público esto se resuelve solo.** El código detecta automáticamente si el host es público y envía la URL real (`https://tudominio.com/pagofacil/callback`).

### Flujo completo en producción

```
Cliente escanea QR con app de banco
        ↓
Banco procesa el pago
        ↓
PagoFácil envía POST a /pagofacil/callback  ← automático, llega en segundos
        ↓
Sistema confirma pedido + registra en bitácora
        ↓
Cliente ve estado actualizado al refrescar
```

Si el callback falla por cualquier razón (red, reinicio del servidor), el comando `pagos:sincronizar-pagofacil` recupera el estado en los siguientes 15 minutos.

### Red de seguridad: "Ya pagué, verificar"

El botón **"Ya pagué, verificar"** en la pantalla de pago consulta directamente a PagoFácil el estado de la transacción. El cliente puede usarlo si la página no se actualizó automáticamente.

### Credenciales de PagoFácil

Solicitarlas al comercio en [pagofacil.com.bo](https://pagofacil.com.bo). Se necesitan:
- `COMMERCE_ID` — ID del comercio registrado
- `TOKEN_SERVICE` — token de servicio
- `TOKEN_SECRET` — secreto para firmar requests

El token de acceso se renueva automáticamente con caché interna — no requiere intervención manual.

---

## 5. Stripe en producción

> La integración está en modo TEST por limitaciones de Bolivia con Stripe live. Esta sección aplica si en el futuro se activa modo live, o para cualquier entrega que requiera el webhook funcionando.

### Registrar el webhook en Stripe

1. Ir al [panel de Stripe → Desarrolladores → Webhooks](https://dashboard.stripe.com/webhooks)
2. Agregar endpoint: `https://tudominio.com/stripe/webhook`
3. Seleccionar eventos:
   - `checkout.session.completed`
   - `payment_intent.succeeded`
   - `payment_intent.payment_failed`
   - `setup_intent.succeeded`
4. Copiar el **Signing secret** (`whsec_...`) al `.env` como `STRIPE_WEBHOOK_SECRET`

### Sin el webhook

Sin `STRIPE_WEBHOOK_SECRET` correcto, los pagos con Stripe **no se confirman** en el sistema. El cliente puede ver la pantalla de éxito de Stripe pero el pedido quedará en estado PENDIENTE.

### Tipo de cambio BOB/USD

`STRIPE_BOB_USD_RATE` se usa para convertir los precios en bolivianos al momento de cobrar con Stripe (que trabaja en USD). Actualizar este valor si el tipo de cambio varía significativamente.

---

## 6. Roles y gestión de usuarios

### Tabla de niveles

| Nivel | Rol | Qué puede hacer |
|-------|-----|-----------------|
| 4 | **Administrador** | Todo. Único que modifica el menú dinámico y ve estadísticas completas. |
| 3 | **Propietario** | Gestiona usuarios, reportes, estadísticas y bitácora. No puede tocar el menú. |
| 2 | **Vendedor** | Productos, inventario, pedidos. No ve usuarios ni reportes financieros. |
| 1 | **Cliente** | Solo su cuenta: catálogo, carrito, favoritos, pedidos propios, métodos de pago. |
| 0 | **Invitado** | Solo lectura: home, catálogo, búsqueda. |

### Crear un usuario de staff

1. Ir a **Gestión → Usuarios → Crear usuario**
2. Completar CI, nombre, apellido, email, contraseña
3. Seleccionar rol: Vendedor, Propietario o Administrador
4. Guardar

> El sistema mapea internamente `admin` → `PROPIETARIO` en la columna legada de la BD. Esto es transparente — no afecta el funcionamiento.

### Desactivar un usuario

Desde **Gestión → Usuarios → Editar**, marcar "Inactivo". El usuario no podrá iniciar sesión pero sus datos y pedidos se conservan.

### Cambiar contraseña de un usuario

Desde **Gestión → Usuarios → Editar**, ingresar nueva contraseña en el campo correspondiente. Si se deja vacío, la contraseña actual no cambia.

---

## 7. Operación diaria por rol

### Vendedor

**Mañana:**
- Revisar **Gestión → Pedidos** filtrando por estado `PENDIENTE`
- Confirmar pedidos pagados cambiando estado a `CONFIRMADO`

**Durante el día:**
- Gestionar stock en **Gestión → Inventario** (registrar entradas de mercadería)
- Agregar/editar productos en **Gestión → Productos**

**Al recibir una venta:**
1. El pedido llega en estado `PENDIENTE`
2. Al confirmar pago → cambiar a `CONFIRMADO`
3. Al preparar el envío → `ENVIADO`
4. Al entregar → `ENTREGADO`

### Propietario

- Revisar **Sistema → Bitácora** periódicamente para detectar logins sospechosos o errores
- Revisar **Reportes** para ver ingresos del período
- Crear/editar usuarios de vendedor cuando haya rotación de personal
- Acceder a **Estadísticas** para ver gráficos de ventas, pedidos por estado y productos más vendidos

### Administrador

Todo lo del Propietario, más:
- Mantener el **menú dinámico** (Sistema → Menú Dinámico) si se agregan o reorganizan secciones
- Gestionar ítems del menú visibles por rol

---

## 8. Gestión de pagos y pedidos

### Estados de un pedido

```
PENDIENTE → CONFIRMADO → ENVIADO → ENTREGADO
```

Solo los usuarios de staff (Vendedor+) pueden cambiar el estado. El cliente solo puede ver.

### Pagos con PagoFácil

| Situación | Qué hacer |
|-----------|-----------|
| El cliente dice que pagó pero el pedido sigue PENDIENTE | Esperar hasta 15 min (el cron sincroniza). Si persiste, el cliente puede usar "Ya pagué, verificar" en la pantalla de su pedido. |
| El QR venció | El cliente debe volver a la pantalla de pago y generar un nuevo QR. El sistema permite regenerar. |
| Pago de cuota | Cada cuota tiene su propio QR. El cliente los ve en el detalle de su pedido y paga de a uno. |

### Simular/verificar un callback manualmente (herramienta de diagnóstico)

```bash
curl -X POST https://tudominio.com/pagofacil/callback \
  -H "Content-Type: application/json" \
  -d '{"PedidoID":"P15-U","Fecha":"2026-07-01","Hora":"10:00:00","MetodoPago":4,"Estado":2}'
```

Reemplazar `P15-U` con el `paymentNumber` real (`P{id_pedido}-U` para pago único, `P{id_pedido}-C{n}` para cuota n).

### Pagos con Stripe

- **Pago único**: el cliente es redirigido a Stripe Checkout. Al completar, Stripe envía webhook → el sistema confirma automáticamente.
- **Cuotas**: la primera cuota se cobra al momento. Las siguientes se cobran automáticamente con el comando diario.
- Si un cobro automático de cuota falla, la cuota queda en `PENDIENTE` y se reintenta al día siguiente.

---

## 9. Bitácora de auditoría

Accesible en **Sistema → Bitácora** (Propietario y Administrador).

### Eventos registrados

| Acción | Módulo | Cuándo ocurre |
|--------|--------|---------------|
| `LOGIN` | `auth` | Login exitoso |
| `LOGIN_FALLIDO` | `auth` | Credenciales incorrectas (sin usuario_id) |
| `LOGOUT` | `auth` | Cierre de sesión |
| `REGISTRO` | `auth` | Registro de nuevo cliente |
| `PAGO` | `stripe` / `pagofacil` | Pago confirmado por webhook o callback |
| `INVENTARIO` | `inventario` | Movimiento de inventario registrado |

### Filtros disponibles

- Por módulo (`auth`, `pagofacil`, `stripe`, `inventario`)
- Por acción específica
- Paginación de 50 registros por página

### Qué revisar periódicamente

- `LOGIN_FALLIDO` repetidos desde la misma IP → posible ataque de fuerza bruta
- `PAGO` con descripción de error → pagos que fallaron y requieren atención
- Ausencia de eventos `PAGO` en días de actividad normal → verificar que los webhooks/callbacks llegan

---

## 10. Menú dinámico

Solo el **Administrador** puede modificarlo desde **Sistema → Menú Dinámico**.

### Cómo funciona

Cada ítem del menú tiene:
- **Label**: texto que se muestra
- **Ruta**: nombre de ruta Laravel (ej. `admin.productos.index`)
- **Nivel mínimo**: nivel de rol que puede ver ese ítem (0 = todos, 4 = solo admin)
- **Padre**: si pertenece a un submenú (ej. "Gestión", "Sistema")

### Agregar un ítem nuevo

1. **Sistema → Menú Dinámico → Crear ítem**
2. Completar label, ruta y nivel mínimo
3. Si debe estar dentro de un grupo (como "Gestión"), seleccionar el ítem padre
4. Guardar — el cambio es inmediato para todos los usuarios

### Ítems recomendados para no tocar

Los ítems `Inicio`, `Catálogo` y `Promociones` con nivel 0 deben permanecer visibles para invitados — son la puerta de entrada pública del sistema.

---

## 11. Imágenes de productos

### Opciones disponibles al crear/editar un producto

1. **Subir archivo** (JPEG/PNG/WebP, máx. 2 MB): se guarda en `storage/app/public/productos/`. Requiere que `php artisan storage:link` haya sido ejecutado.
2. **URL externa**: pegar una URL pública de imagen. El sistema la muestra directamente sin descargarla.

### Si una imagen aparece rota

El sistema tiene un fallback automático: cualquier `<img>` que no cargue se reemplaza por un ícono SVG de placeholder. Esto aplica a imágenes heredadas del sistema Java anterior.

Para corregir: editar el producto y subir una imagen nueva o ingresar una URL válida.

### Múltiples imágenes

Cada producto puede tener varias imágenes. La primera en la lista es la imagen principal mostrada en el catálogo. Se pueden reordenar o eliminar desde el formulario de edición del producto.

---

## 12. Solución de problemas frecuentes

### El sistema muestra un error 500

1. Verificar que `APP_DEBUG=false` en producción — si está en `true`, el error se muestra en pantalla
2. Revisar el log: `storage/logs/laravel.log` (últimas líneas)
3. Si el error es de BD: verificar conexión con `php artisan tinker` → `DB::connection()->getPdo()`

### Los pagos PagoFácil no se confirman automáticamente

1. Verificar que el dominio tiene HTTPS válido (PagoFácil requiere HTTPS para el callback)
2. Ejecutar manualmente: `php artisan pagos:sincronizar-pagofacil`
3. Verificar en la bitácora si aparecen eventos `PAGO` del módulo `pagofacil`
4. Si ningún QR se genera: verificar `PAGOFACIL_TOKEN_SERVICE` y `PAGOFACIL_TOKEN_SECRET` en `.env`

### Los pagos Stripe no se confirman

1. Verificar que el webhook está registrado en el panel de Stripe y apunta a `https://tudominio.com/stripe/webhook`
2. Verificar `STRIPE_WEBHOOK_SECRET` en `.env`
3. Revisar el log de entregas del webhook en el panel de Stripe (sección Desarrolladores → Webhooks)

### El cron no parece correr

```bash
# Verificar que el crontab está activo
crontab -l

# Ejecutar manualmente para probar
php artisan schedule:run

# Ver próximas ejecuciones
php artisan schedule:list
```

### Un usuario no puede iniciar sesión

- Verificar que su cuenta está activa (**Gestión → Usuarios → Editar**)
- Verificar email correcto (los emails de demo usan `@firts.bo`)
- Restablecer contraseña desde **Gestión → Usuarios → Editar**

### Las imágenes subidas no aparecen

```bash
php artisan storage:link    # crear el enlace simbólico storage → public/storage
```

### Caché desactualizada tras cambios en código

```bash
php artisan config:clear && php artisan config:cache
php artisan route:clear  && php artisan route:cache
php artisan view:clear   && php artisan view:cache
```

---

## Credenciales de demo (solo para pruebas, cambiar en producción real)

| Rol | Email | Contraseña |
|-----|-------|------------|
| Administrador | `admin.carlos@firts.bo` | `Password123!` |
| Propietario | `propietario.lucia@firts.bo` | `Password123!` |
| Vendedor | `vendedor.marco@firts.bo` | `Password123!` |
| Cliente | cualquier cliente de la lista | `Password123!` |

> En un despliegue real, crear nuevos usuarios con contraseñas seguras y desactivar o eliminar las cuentas de demo.
