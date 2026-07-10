# CLAUDE.md — Contexto del proyecto AutoMake

> Este archivo es leído automáticamente por Claude Code. Contiene todo el contexto
> necesario para administrar, diagnosticar y mantener el VPS de AutoMake.
> **Si editas la infraestructura, actualiza también este archivo.**

---

## 1. Qué es este proyecto

**AutoMake** es un SaaS de agendamiento de citas con IA para salones de belleza en Colombia
(uñas, masajes, peluquería). Un bot conversacional atiende WhatsApp/Telegram, agenda/cancela/reprograma
citas, las sincroniza con Google Calendar y guarda todo en PostgreSQL.

- **Negocio activo:** Maryo Nails (Telegram). CH Salon Sabaneta (WhatsApp) quedó **descontinuado**
  el 2026-07-10: sus tablas de datos se borraron y su workflow está inactivo y roto (ver sección 7).
- **Dueño / operador:** Kevin (correo: automakeventas@gmail.com)
- **WhatsApp de ventas:** 573206048017
- **Modelo de negocio:** suscripción mensual en USD (protección ante el peso colombiano).
  Planes: Esencial $74.99 USD (~$259.900 COP) · Profesional $89.99 USD (~$309.900 COP).
  21 días de prueba gratis. Costo operativo ~$3/mes por cliente.

---

## 2. Servidor e infraestructura

| Elemento | Valor |
|----------|-------|
| Proveedor | Vultr Cloud Compute ($12/mes) |
| OS | Ubuntu 24.04 LTS |
| Recursos | 2 GB RAM · 1 vCPU · 55 GB SSD · 5.3 GB swap |
| IP pública | 45.77.116.178 |
| Acceso | `ssh root@45.77.116.178` |
| Dominio | automake.fyi (Namecheap) |
| DNS | Registros A: `@` y `*` → 45.77.116.178 |
| SSL | Let's Encrypt, renovación automática (vence 2026-09-25) |

**Acceso a la base de datos desde PC (túnel SSH):**
```
ssh -L 5432:127.0.0.1:5432 root@45.77.116.178
```

---

## 3. Servicios (contenedores Docker)

Todo corre en Docker sobre la red interna `n8n_default`. Los contenedores se comunican entre sí
por nombre (n8n usa el host `postgres`, no una IP).

| Contenedor | Servicio | Puerto (solo localhost) | URL pública (vía nginx) |
|------------|----------|-------------------------|--------------------------|
| n8n-n8n-1 | n8n (automatizaciones) | 127.0.0.1:5678 | https://automake.fyi/n8n/ |
| n8n-postgres-1 | PostgreSQL | 127.0.0.1:5432 | — |
| evolution-evolution-1 | Evolution API (WhatsApp) | 127.0.0.1:8080 | https://automake.fyi/evolution/ |
| (adminer) | Adminer (gestor DB) | 127.0.0.1:8090 | https://automake.fyi/admin/ (auth básica) |

**IMPORTANTE de seguridad:** ningún puerto de servicio está expuesto a internet.
Solo nginx escucha en 80/443. Nunca abrir 5678, 8080, 5432 ni 8090 al exterior.

---

## 4. Rutas clave en el servidor

| Qué es | Ruta |
|--------|------|
| docker-compose de n8n | `/root/n8n/docker-compose.yml` |
| **Secretos de n8n/Postgres** | `/root/n8n/.env` ← contraseñas, no subir a Git |
| docker-compose de Evolution | `/root/evolution/docker-compose.yml` |
| **Secretos de Evolution** | `/root/evolution/.env` ← contraseñas, no subir a Git |
| Plantillas de variables (sin valores) | `/root/n8n/.env.example` · `/root/evolution/.env.example` |
| Datos de n8n (SQLite / Postgres) | `/root/.n8n/` |
| Página web | `/var/www/automake/index.html` |
| Config de nginx | `/etc/nginx/sites-available/automake` |
| Certificados SSL | `/etc/letsencrypt/live/automake.fyi/` |
| Backups de la DB | `/root/backups/` |
| Scripts propios | `/root/scripts/` |
| Repositorio Git | `/root/automake-repo/` |
| .gitignore del repo | `/root/automake-repo/.gitignore` |

---

## 5. Base de datos PostgreSQL

- **DB:** `n8n` · **Usuario:** `n8n` · **Password:** ver `/root/n8n/.env` (variable `POSTGRES_PASSWORD`)
- Acceso rápido: `docker exec -it n8n-postgres-1 psql -U n8n -d n8n`

**Patrón desde 2026-07-10: cada negocio tiene sus propias tablas, con sufijo `_<slug_negocio>`.**
Nunca se comparten tablas de citas/chats entre negocios distintos (antes sí se compartían con
CH Salon y causaba bugs de disponibilidad cruzada — ver sección 15 para el proceso al agregar uno).

**Tablas de Maryo Nails (único negocio activo hoy):**

| Tabla | Descripción |
|-------|-------------|
| `citas_maryo_nails` | id, chat_id, nombre, fecha, hora, estado, notas, calendar_event_id, estilista, reprogramaciones, creado_en |
| `chats_maryo_nails` | id, session_id, message (JSONB), creado_en — memoria del AI Agent, la gestiona el nodo Postgres Chat Memory de n8n directamente, no tocar su esquema |
| `reporte_semanal_maryo_nails` | id, semana_inicio, semana_fin, total_clientes, creado_en — histórico semanal, lo llena el workflow "Reporte semanal Maryo Nails" |

**Tablas compartidas/legacy (no específicas de un negocio):**

| Tabla | Descripción |
|-------|-------------|
| `usuarios_ch_salon` | id, chat_id (UNIQUE), nombre, creado_en, ultima_interaccion — pese al nombre, hoy la usa `registrar_usuario` de Maryo Nails; se dejó así a propósito, no separada |
| `estadisticas_mensuales` | id, mes, chat_id, total_mensajes, total_citas_agendadas, total_citas_canceladas, total_citas_reprogramadas, creado_en — desactualizada/no usada activamente, reemplazada en la práctica por `reporte_semanal_<slug>` por negocio |

⚠️ `citas_ch_salon`, `chats_ch_salon` y `estilistas_ch_salon` **ya no existen** (se borraron el
2026-07-10 al descontinuar CH Salon). Si ves un workflow que las referencia, está roto.

---

## 6. nginx — rutas configuradas

| Ruta | Destino |
|------|---------|
| `/` | `/var/www/automake/index.html` (página de ventas) |
| `/webhook` | proxy a localhost:5678 (webhooks de n8n) |
| `/n8n/` | proxy a localhost:5678 (panel de n8n) |
| `/evolution/` | proxy a localhost:8080 (Evolution API) |
| `/admin/` | proxy a localhost:8090 (Adminer, con auth básica) |

---

## 7. n8n — workflows

| Workflow | id | Estado | Función |
|----------|----|--------|---------|
| Automatizacion agendamiento de citas maryo nails | `i55fbefDDTtZFNAc` | ACTIVO | Bot de Maryo Nails (Telegram) |
| Recordatorio de citas | `YBIabR6F1zoozWiu` | Activo | Recordatorio diario 2pm Bogotá, 24h antes, apunta a `citas_maryo_nails` |
| Reporte semanal Maryo Nails | `QB0uJHiee5zWeGNl` | **Inactivo** — activar desde la UI | Lunes 8am, cuenta clientes distintos que escribieron en 7 días, manda por Telegram |
| Manejador de errores | `ZGbRFGQBBDqgueP8` | Activo | Notifica errores por Telegram al admin (chat_id `6537900397`) |
| Automatizacion agendamiento de citas whatsapp | `eWY87ZVqvZE9LvTq` | Inactivo, **roto** | Era CH Salon; referencia tablas `_ch_salon` que ya no existen |
| Automatizacion agendamiento de citas copy copy | `ohpItrrXE9xF0Dah` | Inactivo | Copia vieja, sin usar |
| Verificacion de webhook | — | Inactivo | Era para Meta WhatsApp API, ya no se usa |

### Estructura del workflow de Maryo Nails
```
Telegram Trigger
  → Selector de tipo de mensaje (Code JS)
  → Clasificador de input (Switch): audio / texto / imagen / documento
     · Audio: Obtener archivo → Descargar → Whisper (whisper-1)
  → Merge
  → Code JS (genera fechaHoy / fechaManana, zona America/Bogota)
  → AI Agent
  → Send a text message (Telegram)
```

### AI Agent — herramientas conectadas
- **Modelo:** OpenAI GPT-4.1 mini
- **Memoria:** Postgres Chat Memory → tabla `chats_maryo_nails`, session_id = chat_id de Telegram
- **Google Calendar:** crear / eliminar / actualizar eventos (credencial ligada a `maryonails20@gmail.com`) — verificado funcionando 2026-07-09
- **Postgres tools:** verificar disponibilidad · consultar citas activas · guardar cita (con calendar_event_id, en `citas_maryo_nails`) · cancelar · reprogramar · registrar usuario (en `usuarios_ch_salon`, ver sección 5)

### Lógica del system prompt (Sofía, asistente de Maryo Nails)
- Horario: Lunes a sábado, 9am-5pm, última entrada 4pm. Cada cita dura 1 hora.
- Servicios: Corte, Tinte, Manicure, Pedicure, Alisado, Peinados, Tratamientos capilares.
- **Agendar:** verificar disponibilidad → confirmar → crear evento en Google Calendar →
  guardar en Postgres con el calendar_event_id devuelto → registrar usuario.
- **Cancelar:** UPDATE estado en Postgres RETURNING calendar_event_id → eliminar evento en Google Calendar.
- **Reprogramar:** UPDATE fecha/hora en Postgres RETURNING calendar_event_id → actualizar evento en Google Calendar.
- Zona horaria: America/Bogota (UTC-5). Formato fecha ISO: `2026-06-17T09:00:00-05:00`.
- Formato de horas: 9am=09 ... 4pm=16. NUNCA confundir AM/PM.

### Envío de respuestas (CH Salon / WhatsApp, workflow roto — referencia histórica)
```
POST https://automake.fyi/evolution/message/sendText/automake
Header: apikey: <ver EVOLUTION_API_KEY en /root/evolution/.env>
Body: {"number": "{{ remoteJid }}", "text": "{{ output }}"}
```

---

## 8. Evolution API (WhatsApp)

- **Versión:** v2.3.7
- **API Key:** ver variable `EVOLUTION_API_KEY` en `/root/evolution/.env`
- **Instancia:** `automake`
- **Webhook:** `https://automake.fyi/webhook/whatsapp` (byEvents: false, evento MESSAGES_UPSERT)

**Comandos útiles** (sustituir `<APIKEY>` con el valor de `EVOLUTION_API_KEY` en `/root/evolution/.env`):
```bash
# Estado de la conexión (open / connecting / close)
curl "https://automake.fyi/evolution/instance/connectionState/automake" -H "apikey: <APIKEY>"

# Generar QR para reconectar (campo base64 en la respuesta)
curl "https://automake.fyi/evolution/instance/connect/automake" -H "apikey: <APIKEY>"
```

### ⚠️ Tema crítico: vinculación de WhatsApp
La conexión usa Baileys (no oficial). WhatsApp bloquea la vinculación desde IPs de servidor con el
mensaje "no se pueden vincular más dispositivos en este momento". Factores que disparan el bloqueo:
1. Número nuevo sin historial de uso humano.
2. IP de datacenter.
3. Intentos repetidos fallidos (cada intento empeora el bloqueo — esperar 24-48h entre intentos).

**Procedimiento recomendado para vincular un número:**
1. Usar el chip 3-4 días en un teléfono con actividad humana real (mandar/recibir mensajes).
2. Idealmente usar **WhatsApp Business** (no personal), porque muestra al cliente el perfil de empresa:
   nombre, categoría, descripción, horarios, dirección y **catálogo de servicios con fotos y precios**.
   Evolution vincula Business y normal exactamente igual (mismo QR).
3. Desinstalar WhatsApp del teléfono antes de vincular (evita conflicto de sesión).
4. Para clientes: usar un número **dedicado al bot**, no el WhatsApp personal del dueño.
5. A futuro, para clientes con documentos de empresa, evaluar migrar a la **API oficial de WhatsApp**
   (mucho más estable que Evolution/Baileys).

---

## 9. Seguridad activa

### nginx
- **TLS:** solo TLSv1.2 y TLSv1.3 habilitados. TLS 1.0/1.1 bloqueados. Ciphers Mozilla Intermediate.
- **Headers de seguridad:** HSTS (1 año + subdomains), X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy.
- **Rate limiting:** `/webhook` → 10 req/min (burst 5). `/evolution/` → 60 req/min (burst 20). Zonas en `/etc/nginx/conf.d/security.conf`.
- **Doble auth en /n8n/:** basic auth nginx (usuario: `admin`, contraseña: guardada solo por el dueño) + login propio de n8n.
- **X-Forwarded-Proto:** configurado en todos los proxies para que n8n sepa que viene por HTTPS.
- **Backup del config original:** `/etc/nginx/sites-available/automake.bak.*`

### n8n
- **N8N_SECURE_COOKIE=true** — cookies de sesión con flag Secure.

### Evolution API
- **AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES=false** — no expone metadata de instancias públicamente.

### Adminer
- **restart: "no"** — no arranca automáticamente. Levantar manualmente solo cuando se necesita:
  ```bash
  cd /root/n8n && docker compose up -d adminer   # encender
  docker compose stop adminer                     # apagar
  ```

### Sistema
- **fail2ban:** banea IPs que fallan SSH (5 intentos → ban 1 hora). Ver: `fail2ban-client status sshd`
- **UFW:** solo permite puertos 22, 80, 443. Ver: `ufw status`
- **Puertos de servicio:** solo escuchan en 127.0.0.1 (no accesibles desde internet).
- **HTTPS:** todo el tráfico web cifrado, certificado Let's Encrypt con renovación automática.
- **Consola de emergencia:** si SSH falla o te bloqueas, usar "View Console" en el panel de Vultr.

### ⚠️ Pendiente de seguridad — SSH con clave
SSH todavía acepta contraseñas. Para desactivarlo (recomendado):
1. Genera un par de claves en tu PC: `ssh-keygen -t ed25519 -C "automake-vps"`
2. Copia la clave pública al servidor: `ssh-copy-id root@45.77.116.178`
3. Verifica que puedes entrar con la clave (nueva sesión, sin cerrar la actual).
4. Solo entonces: `sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config && systemctl restart sshd`
Si te equivocas y pierdes acceso: usar la consola web de Vultr.

---

## 10. Tareas automáticas (crontab)

```
10 1 * * *   apt update && apt upgrade -y           # actualizar sistema
0  2 * * *   pg_dump de la DB → ~/backups/          # backup diario
10 3 * * *   borrar backups > 15 días               # limpieza
0  3 * * 0   actualizar n8n (domingos)              # docker compose pull + up
30 3 * * 0   actualizar Evolution API (domingos)
0  4 * * 1   docker image prune (lunes)             # liberar disco
0  1 1 * *   estadísticas mensuales + limpiar chats # script propio
```
Ver tareas: `crontab -l` · Script de estadísticas: `~/scripts/estadisticas_mensuales.sh`

---

## 11. Backups

- Automáticos cada día 2am en `~/backups/` como `n8n_AAAAMMDD.sql` (se guardan 15 días).
- **Backup manual:** `docker exec n8n-postgres-1 pg_dump -U n8n n8n > ~/backups/manual_$(date +%Y%m%d_%H%M).sql`
- **Descargar a PC:** `scp root@45.77.116.178:/root/backups/n8n_*.sql .`
- **Restaurar:** `cat ~/backups/ARCHIVO.sql | docker exec -i n8n-postgres-1 psql -U n8n -d n8n`
- ⚠️ Los backups viven en el mismo servidor. Descargar copias a la nube con regularidad (regla 3-2-1).

---

## 12. Control de versiones

- **Repo privado:** https://github.com/Jajaitssanty/automatizacion-con-n8n
- **Carpeta local en el VPS:** `~/automake-repo/`
- **Versionado:** docker-compose-n8n.yml, docker-compose-evolution.yml, nginx.conf, index.html
- ⚠️ Nunca subir credenciales/tokens al repo (aunque sea privado).

---

## 13. Comandos de diagnóstico rápido

```bash
docker ps                                    # servicios corriendo (deben estar "Up")
docker logs --tail 50 n8n-n8n-1              # logs de n8n
docker logs --tail 50 evolution-evolution-1  # logs de Evolution
free -h                                       # memoria
df -h /                                        # disco
crontab -l                                     # tareas programadas
fail2ban-client status sshd                    # IPs baneadas
certbot certificates                           # estado del SSL
```

**Reiniciar servicios:**
```bash
cd ~/n8n && docker compose restart
cd ~/evolution && docker compose restart
systemctl restart nginx
```

---

## 14. ESTADO ACTUAL Y PENDIENTES (orden de prioridad)

### 🔴 Problemas críticos a resolver
1. **WhatsApp descontinuado** — CH Salon (el negocio que usaba WhatsApp/Evolution) se dio de baja el
   2026-07-10. Si en el futuro se retoma WhatsApp para un cliente nuevo, seguir el proceso de la
   sección 15 en vez de reactivar el workflow viejo (sus tablas ya no existen).
2. ~~Google Calendar no agenda~~ — **resuelto/verificado 2026-07-09.** El workflow de Maryo Nails
   crea el evento y guarda el `calendar_event_id` real en Postgres correctamente.
3. **Whisper no funciona** — error: `Project does not have access to model whisper-1`.
   Solución: en platform.openai.com, usar una API key del proyecto "Default" (acceso a todos los modelos)
   o habilitar whisper-1 en los límites del proyecto actual. Verificar también saldo/método de pago.

### 🟡 Mejoras pendientes
4. **SSH solo con claves** — ver instrucciones en sección 9 (Pendiente de seguridad). Hasta que no se configure una clave SSH, el servidor acepta autenticación por contraseña.
5. ~~Verificar disponibilidad antes de agendar~~ — **hecho.** El tool `verificar_disponibilidad` ya
   existe en el workflow de Maryo Nails y el system prompt lo usa antes de confirmar.
6. **Verificar Adminer** — detenido intencionalmente (seguridad). Ver sección 9 para encenderlo cuando se necesite.
7. **Activar "Reporte semanal Maryo Nails"** — quedó creado pero inactivo (ver sección 7), falta un
   click en la UI de n8n.

### 🟢 Negocio
8. **Maryo Nails** es hoy el único cliente activo (piloto/demo vía Telegram). Segundo prospecto:
   salón de masajes — usar el proceso de la sección 15 para darlo de alta con sus propias tablas.

---

## 15. Proceso para agregar un nuevo cliente/negocio

Desde 2026-07-10 cada negocio tiene sus **propias tablas** (patrón `_<slug_negocio>`, ver sección 5)
y su **propio workflow** de agendamiento — nunca comparten tablas de citas/chats entre sí (compartirlas
causó un bug real: `verificar_disponibilidad` bloqueaba horarios entre negocios distintos).

1. **Backup primero** (sección 11): `docker exec n8n-postgres-1 pg_dump -U n8n n8n > ~/backups/manual_pre_<slug>_$(date +%Y%m%d_%H%M).sql`
2. Elegir un `slug` corto en minúsculas para el negocio (ej. `maryo_nails`, `salon_masajes`).
3. Crear sus tablas dedicadas en Postgres:
   - `citas_<slug>` — mismas columnas que `citas_maryo_nails` (sección 5).
   - `chats_<slug>` — mismas columnas que `chats_maryo_nails`. No le agregues columnas propias: la
     escribe directo el nodo Postgres Chat Memory de n8n y una columna NOT NULL extra rompe sus inserts.
   - `reporte_semanal_<slug>` — si el cliente quiere el reporte de valor, mismas columnas que
     `reporte_semanal_maryo_nails`.
4. En n8n, duplicar el workflow de un cliente existente (ej. "Automatizacion agendamiento de citas
   maryo nails", id `i55fbefDDTtZFNAc`) y ajustar:
   - Trigger y credencial del canal (Telegram Trigger + credencial de bot, o Webhook + Evolution API si es WhatsApp).
   - Credencial de Google Calendar del nuevo cliente.
   - Las queries de `guardar_cita`, `verificar_disponibilidad`, `consultar_citas_activas`,
     `cancelar_cita`, `reprogramar_cita` → apuntar a `citas_<slug>`.
   - `tableName`/`sessionKey` del nodo Postgres Chat Memory → `chats_<slug>`.
   - System prompt del AI Agent: nombre del negocio, horario, servicios.
5. Duplicar "Recordatorio de citas" apuntando a `citas_<slug>` y al chat_id del admin de ese negocio.
6. Si aplica, duplicar "Reporte semanal Maryo Nails" apuntando a `chats_<slug>` / `reporte_semanal_<slug>`,
   y **activarlo manualmente desde la UI** de n8n (un workflow importado/creado por script queda
   inactivo; activarlo por base de datos no lo registra en el scheduler del proceso ya corriendo).
7. Probar de punta a punta: agendar, cancelar, reprogramar, y forzar una ejecución manual del
   recordatorio desde la UI.
8. Actualizar este archivo: agregar el negocio a la sección 1, sus tablas a la sección 5, y su
   workflow a la tabla de la sección 7.

---

## 16. Reglas de trabajo para Claude en este servidor

- **Es producción.** Antes de cualquier cambio que toque datos (DB, migración, borrado), hacer backup.
- **No exponer puertos** de servicio a internet. Todo pasa por nginx.
- **No subir secretos** a Git. Los `.env` están en `.gitignore` y tienen permisos `600`.
- **Las contraseñas NO están en este archivo.** Están en `/root/n8n/.env` y `/root/evolution/.env`.
  Claude no debe leer esos archivos salvo que el usuario lo autorice explícitamente.
- **Confirmar antes de pasos peligrosos** (migraciones, restauraciones, borrados). Trabajar paso a paso.
- **Si SSH se bloquea**, la consola web de Vultr es el salvavidas.
- **Mantener este archivo actualizado** cuando cambie la infraestructura.
