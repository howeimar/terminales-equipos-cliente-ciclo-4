# Registro de Visitas

Aplicación web sencilla en Flask para registrar visitantes. Guarda un nombre y la fecha y hora (`America/Bogota`) en SQLite, y muestra la lista ordenada de la más reciente a la más antigua.

Este repositorio incluye el **kit de despliegue reproducible** con Ansible para montar dos ambientes separados en un mismo servidor Ubuntu 24 (probado en GitHub Codespaces):
- **Pruebas:** usuario `registro`, carpeta `/opt/registro`, puerto `5000`.
- **Producción (segmentada):** usuario `registro-prod`, carpeta `/opt/registro-prod` (`0750`), puerto `5001`.

---

## Estructura principal del kit

- `app.py`, `crear_db.py`, `requirements.txt`: código de la aplicación Flask y sus dependencias fijadas.
- `requirements-infra.txt`: versión fijada de `ansible-core` (`==2.21.6`).
- `provisionar.yml`: playbook idempotente para montar el servidor de pruebas.
- `produccion.yml`: playbook idempotente para montar producción segmentada en el mismo servidor.
- `inspeccionar.sh`: script de solo lectura para revisar el servidor de pruebas sin mostrar la clave.
- `PROVISION.md` y `VERIFICACION_AMBIENTES.md`: evidencias de idempotencia, alcance, datos sensibles y verificación de aislamiento/equivalencia.

---

## Cómo reconstruir los dos ambientes desde cero

Sigue estos pasos en orden dentro de un **GitHub Codespace nuevo (Ubuntu 24)**, ubicado en la carpeta raíz de este repositorio.

### 1. Definir tus propias claves (obligatorio)

La aplicación **no arranca** sin clave y **nunca** debes escribir claves dentro de archivos del repositorio. Necesitas **dos claves distintas**:
- `REGISTRO_CLAVE` (para pruebas)
- `REGISTRO_CLAVE_PROD` (para producción)

**Opción A (recomendada en GitHub Codespaces):**
1. En GitHub ve a **Settings → Codespaces → Codespaces secrets**.
2. Crea los secretos `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` con valores propios distintos y dales acceso a este repositorio.
3. Abre un Codespace nuevo para que carguen automáticamente en el entorno.

**Opción B (manual en la terminal actual, sin guardarlas en el historial):**
```bash
read -s -p "REGISTRO_CLAVE: " REGISTRO_CLAVE && echo "" && export REGISTRO_CLAVE
read -s -p "REGISTRO_CLAVE_PROD: " REGISTRO_CLAVE_PROD && echo "" && export REGISTRO_CLAVE_PROD
```

**Comprobar que quedaron definidas y son distintas (sin imprimir sus valores):**
```bash
echo "Pruebas: ${REGISTRO_CLAVE:+definida} | Producción: ${REGISTRO_CLAVE_PROD:+definida}"
test "$REGISTRO_CLAVE" != "$REGISTRO_CLAVE_PROD" && echo "OK: son distintas" || echo "ERROR: deben ser distintas"
```
Debes ver `definida` en ambas y `OK: son distintas`.

---

### 2. Instalar Ansible

Instala `ansible-core` con la versión fijada y agrega el directorio de binarios locales al `PATH`:

```bash
pip install -r requirements-infra.txt
export PATH="$HOME/.local/bin:$PATH"
ansible-playbook --version
```

> **Nota:** si más adelante abres otra terminal en el Codespace y aparece `ansible-playbook: command not found`, vuelve a ejecutar `export PATH="$HOME/.local/bin:$PATH"`.

---

### 3. Montar el ambiente de pruebas (`provisionar.yml`)

Ejecuta el playbook **dos veces**:

```bash
ansible-playbook provisionar.yml
ansible-playbook provisionar.yml
```

- En la **primera corrida** se instalan `sqlite3` y `python3-venv`, se crea el usuario `registro`, `/opt/registro`, el entorno virtual con `/usr/bin/python3`, `/opt/registro/registro.env` (`0600`), la base `/opt/registro/registro.db` y la visita `'Prueba de aprovisionamiento'`.
- En la **segunda corrida** el `PLAY RECAP` debe terminar con **`changed=0`** y **`failed=0`** (idempotencia).

Para inspeccionar el estado del servidor de pruebas sin exponer la clave:

```bash
bash inspeccionar.sh
```
En la sección `5. Configuración` debe mostrar `REGISTRO_CLAVE=********`.

---

### 4. Montar el ambiente de producción segmentado (`produccion.yml`)

Ejecuta el playbook de producción **dos veces**:

```bash
ansible-playbook produccion.yml
ansible-playbook produccion.yml
```

- En la **primera corrida** se crea el usuario `registro-prod`, la carpeta `/opt/registro-prod` con permisos `0750`, su propio entorno virtual, `/opt/registro-prod/registro.env` (`0600`) con `REGISTRO_CLAVE_PROD` y una base de datos **vacía** (sin datos de prueba).
- En la **segunda corrida** el `PLAY RECAP` también debe terminar con **`changed=0`** y **`failed=0`**.

---

### 5. Arrancar las dos aplicaciones

> En GitHub Codespaces el usuario `codespace` tiene `sudo` sin contraseña solo hacia `root` (`(root) NOPASSWD: ALL`), por eso se usa `sudo runuser -u ...` para cambiar a `registro` o `registro-prod` sin pedir contraseña.

**App de pruebas (puerto `5000`):**
```bash
sudo runuser -u registro -- bash -c 'set -a; . /opt/registro/registro.env; set +a; cd /opt/registro; exec venv/bin/python app.py'
```
Abre la pestaña **PORTS** → puerto **5000** → **Open in Browser**. Debes ver la visita `'Prueba de aprovisionamiento'` y las nuevas visitas deben quedar con la hora de Colombia (`America/Bogota`).

**App de producción (puerto `5001`):**
Si quieres tener ambos ambientes arriba al mismo tiempo, abre una **segunda terminal** en el Codespace y ejecuta:
```bash
sudo runuser -u registro-prod -- bash -c 'set -a; . /opt/registro-prod/registro.env; set +a; cd /opt/registro-prod; exec venv/bin/flask --app app run --host 127.0.0.1 --port 5001'
```
Abre la pestaña **PORTS** → puerto **5001** → **Open in Browser** (si el puerto `5001` no aparece automáticamente en la lista, usa **Forward a Port** y escribe `5001`). Al iniciar por primera vez debe mostrar *"Todavia no hay visitas registradas."*

Para detener cualquiera de los servidores, presiona `Ctrl + C` en su terminal.

---

### 6. Comprobar el aislamiento y validaciones de seguridad

1. **Los archivos `.env` no son legibles por otros usuarios (`0600`):**
   ```bash
   cat /opt/registro/registro.env
   cat /opt/registro-prod/registro.env
   ```
   Ambos comandos deben responder **`Permission denied`**.

2. **El usuario de pruebas (`registro`) no puede acceder a producción (`/opt/registro-prod` en `0750`):**
   ```bash
   sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ: acceso permitido" || echo "NO: acceso denegado"
   sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
   ```
   Debes ver **`NO: acceso denegado`** y **`Error: unable to open database ...: unable to open database file`**.

3. **Los playbooks rechazan claves faltantes o repetidas:**
   ```bash
   env -u REGISTRO_CLAVE ansible-playbook provisionar.yml
   REGISTRO_CLAVE_PROD="$REGISTRO_CLAVE" ansible-playbook produccion.yml
   ```
   Ambos deben detenerse en el `assert` (`failed=1`) sin modificar el servidor.
