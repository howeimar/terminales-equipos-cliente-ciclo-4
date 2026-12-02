# Registro de provisión — Registro de Visitas

## 1. Punto de partida

Este proyecto parte del repositorio de referencia del docente (`DacVar/terminales-equipos-cliente-ciclo-4`), incorporado en el commit `"base"` (`c64b5b4`, 29 de noviembre de 2026), que incluía `provisionar.yml`, `requirements-infra.txt` e `inspeccionar.sh`.

> **Nota sobre el reto del 27-oct:** No realicé el reto del 27 de octubre, por lo que no copio una bitácora propia de esa fecha; `BITACORA_RETO.md` venía únicamente dentro de los archivos base de referencia.

**Qué cambié o construí sobre ese punto de partida:**
- **`provisionar.yml`:** agregué `ansible_python_interpreter: /usr/bin/python3` en `vars`, `python3-packaging` en `apt`, y cambié `virtualenv_command` y `crear_db.py` para usar `/usr/bin/python3` en lugar de `python3` genérico (porque en Codespaces el `python3` del `PATH` apuntaba a `/home/codespace/.python/...` y causaba `Permission denied` para el usuario `registro`, además de `No module named 'packaging'` al correr con `become: true`).
- **`produccion.yml`:** creado a partir de `provisionar.yml` con usuario propio `registro-prod`, carpeta `/opt/registro-prod` en `0750`, clave `REGISTRO_CLAVE_PROD` distinta de `REGISTRO_CLAVE`, sin datos de prueba y sin banner de pruebas en `.bashrc`.
- **`README.md`:** reescrito con el paso a paso completo y verificado para reconstruir ambos ambientes desde cero en un Codespace nuevo.
- **`VERIFICACION_AMBIENTES.md`:** creado con las pruebas reales de acceso controlado (antes y después de segmentar), equivalencia con `diff`, diferencia no prevista y decisión de aislamiento para una tienda pequeña.

---

## 2. Verificación de idempotencia

En Ansible las tareas declaran el estado deseado (`state: present`, `creates:`, `when: conteo.stdout == "0"`), de modo que la segunda ejecución comprueba que todo ya coincide y no vuelve a modificar el servidor (`changed=0`).

### Servidor de pruebas (`ansible-playbook provisionar.yml`, Codespace nuevo)

**1.ª corrida (tras ajuste de `/usr/bin/python3`):**
```text
PLAY RECAP **********************************************************************
localhost                  : ok=14   changed=6    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

**2.ª corrida (idempotencia):**
```text
PLAY RECAP **********************************************************************
localhost                  : ok=13   changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
```
*(La tarea de insertar `'Prueba de aprovisionamiento'` sale en `skipped` porque `conteo.stdout` ya es `"1"`.)*

### Servidor de producción (`ansible-playbook produccion.yml`, Codespace nuevo)

**1.ª corrida (tras ajuste de `/usr/bin/python3`; usuario, carpeta y copia ya estaban de la corrida previa):**
```text
PLAY RECAP **********************************************************************
localhost                  : ok=11   changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

**2.ª corrida (idempotencia):**
```text
PLAY RECAP **********************************************************************
localhost                  : ok=11   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

---

## 3. Tabla de alcance

| Supuesto del ambiente base | Cómo se maneja en el kit |
|---|---|
| Sistema operativo **Ubuntu 24** | **Verificado con `assert`** al inicio de `provisionar.yml` y `produccion.yml`. |
| Python del sistema **`/usr/bin/python3`** disponible | **Declarado / fijado** con `ansible_python_interpreter: /usr/bin/python3` y `python3-venv` + `python3-packaging` vía `apt`. |
| Permisos de administrador **`sudo`** (en Codespaces: `(root) NOPASSWD: ALL`) | **Descrito** en `README.md` (`become: true` en playbooks y `sudo runuser -u ...` para arrancar los servicios). |
| Acceso a **internet** para `apt` y PyPI (`pip`) | **Declarado** como requisito previo del entorno. |
| Paquete **`tzdata`** (`/usr/share/zoneinfo/America/Bogota`) presente en la imagen | **Verificado** manualmente en el Codespace (`TZ=America/Bogota date` mostró `-05`). |
| Claves **`REGISTRO_CLAVE`** y **`REGISTRO_CLAVE_PROD`** distintas en el entorno | **Descrito** en `README.md` y **verificado con `assert`** en ambos playbooks. |

---

## 4. Tratamiento de datos sensibles

- **Dónde viven las claves:** nunca dentro del repositorio. Se definen como secretos de GitHub Codespaces o en la terminal con `read -s` y `export` (sin quedar en archivos ni en el historial).
- **Cómo las leen los playbooks:** con `lookup('ansible.builtin.env', 'REGISTRO_CLAVE')` en `provisionar.yml` y `lookup('ansible.builtin.env', 'REGISTRO_CLAVE_PROD')` en `produccion.yml`.
- **Qué pasa si faltan o se repiten:** `ansible.builtin.assert` (con `quiet: true`) detiene el playbook antes de tocar el servidor si `REGISTRO_CLAVE` está vacía, si `REGISTRO_CLAVE_PROD` está vacía o si `REGISTRO_CLAVE_PROD == REGISTRO_CLAVE`.
- **Cómo quedan en el servidor:** se escriben en `/opt/registro/registro.env` y `/opt/registro-prod/registro.env` con **`mode: "0600"`** (solo el usuario dueño `registro` o `registro-prod` puede leerlo) y **`no_log: true`** para que Ansible no imprima secretos en consola.
- **Auditoría del repositorio:** al ejecutar `git grep -n "REGISTRO_CLAVE=" HEAD`, solo aparecen ejemplos (`tu_clave`), la máscara `REGISTRO_CLAVE=********` de `inspeccionar.sh` y las plantillas `{{ registro_clave }}` / `{{ registro_clave_prod }}`. No ha habido claves reales en la versión actual ni en el historial de Git.

---

## 5. Uso de IA

Para terminar el proyecto trabajé asistido por un agente de IA siguiendo un plan paso a paso y probando cada cambio en un GitHub Codespace nuevo:

- **Qué le pedí al agente (por archivo):**
  - Diagnóstico inicial del repositorio y creación de `planning.md` como hoja de ruta.
  - Explicación tarea por tarea de `provisionar.yml`, `requirements-infra.txt` e `inspeccionar.sh`.
  - Creación de `produccion.yml` segmentado a partir de `provisionar.yml`.
  - Comandos para las pruebas de acceso controlado y equivalencia, y redacción de `VERIFICACION_AMBIENTES.md` con las salidas reales obtenidas.
  - Actualización de `README.md` para reconstrucción desde cero y redacción de este `PROVISION.md`.
- **Qué cambié o ajusté tras probar en el Codespace:**
  - Al ejecutar la app de pruebas como `registro`, falló con `/opt/registro/venv/bin/python: Permission denied` porque el `venv` apuntaba a `/home/codespace/.python/...`; se ajustó `provisionar.yml` para usar `/usr/bin/python3`.
  - Al probar en un Codespace nuevo, `ansible.builtin.pip` falló con `No module named 'packaging'` bajo `root`; se fijó `ansible_python_interpreter: /usr/bin/python3` y se agregó `python3-packaging` en `apt` en ambos playbooks.
  - Como `sudo -l` en el Codespace tenía `(root) NOPASSWD: ALL`, se adaptaron los comandos de ejecución y pruebas de usuario a `sudo runuser -u ...` en lugar de `sudo -u ...`.
- **Qué verifiqué yo personalmente en el Codespace nuevo:**
  - Ejecución en dos corridas de `provisionar.yml` (`changed=0` en la segunda) y `produccion.yml` (`changed=0` en la segunda).
  - Fallo controlado de `assert` con `env -u REGISTRO_CLAVE` y con `REGISTRO_CLAVE_PROD="$REGISTRO_CLAVE"`.
  - `Permission denied` en `cat /opt/registro/registro.env`, salida enmascarada de `bash inspeccionar.sh`, apps funcionando en puertos `5000` (hora de Colombia) y `5001` (producción), prueba de acceso antes y después de segmentar, y `diff` de equivalencia (`IGUALES`).
