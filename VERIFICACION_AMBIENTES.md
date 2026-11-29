# Verificación de ambientes — Pruebas vs. Producción

Este documento recoge las pruebas reales ejecutadas en el **GitHub Codespace (Ubuntu 24)** para comprobar el aislamiento y la equivalencia entre el ambiente de pruebas (`/opt/registro`) y el ambiente de producción (`/opt/registro-prod`) en el mismo servidor.

---

## 1. Intento controlado de acceso

> **Nota sobre el comando en Codespaces:** en este entorno, `sudo -l` reportó `(root) NOPASSWD: ALL`, por lo que `sudo -u registro` solicita contraseña mientras que `sudo runuser -u registro -- ...` cambia al usuario `registro` sin pedir contraseña y mantiene exactamente los mismos permisos de ese usuario.

### A. Antes de segmentar (copia "con prisa" sin aislar)

Para comprobar el riesgo real de desplegar producción copiando `provisionar.yml` sin cambiar usuario, permisos ni quitar datos de prueba, se montó temporalmente una copia sin segmentar (`sed 's#/opt/registro#/opt/registro-prod#g' provisionar.yml > produccion_con_prisa.yml`), se insertaron tres clientes simulados y se intentó leer y borrar desde el usuario `registro`:

```bash
sudo sqlite3 /opt/registro-prod/registro.db "INSERT INTO visitas (nombre, momento) VALUES ('Marta Gómez','2026-11-24 08:12'), ('Luis Herrera','2026-11-24 09:40'), ('Ana Ríos','2026-11-24 10:05');"
sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"
sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```

**Salida real obtenida:**

```text
SÍ: pruebas puede leer la clave de producción
Prueba de aprovisionamiento
Marta Gómez
Luis Herrera
Ana Ríos
0
```

**Conclusión:** sin segmentación, el usuario de pruebas `registro` pudo leer la clave de producción, ver los nombres reales de los clientes (además de mezclarse el dato `'Prueba de aprovisionamiento'`) y **borrar todas las visitas** dejando la tabla en `0`.

*(Después de esta demostración, se eliminó `produccion_con_prisa.yml`, se borró `/opt/registro-prod` y se reconstruyó producción con `ansible-playbook produccion.yml`.)*

---

### B. Después de segmentar (`produccion.yml`)

Con `produccion.yml` aplicado (usuario propio `registro-prod`, carpeta `/opt/registro-prod` en `0750`, `registro.env` en `0600` y clave `REGISTRO_CLAVE_PROD` distinta), se repitieron los mismos intentos desde el usuario de pruebas `registro`:

```bash
sudo sqlite3 /opt/registro-prod/registro.db "INSERT INTO visitas (nombre, momento) VALUES ('Marta Gómez','2026-11-24 08:12'), ('Luis Herrera','2026-11-24 09:40'), ('Ana Ríos','2026-11-24 10:05');"
sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"
sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```

**Salida real obtenida:**

```text
NO: acceso denegado
Error: unable to open database "/opt/registro-prod/registro.db": unable to open database file
Error: unable to open database "/opt/registro-prod/registro.db": unable to open database file
9
```

**Conclusión:** la segmentación funcionó. El usuario `registro` no pudo leer `registro.env` ni abrir o borrar `registro.db`, y los `9` registros existentes en producción (3 de pruebas previas en navegador + inserciones del ejercicio) permanecieron intactos al consultar como administrador.

---

## 2. Equivalencia entre pruebas y producción

Siguiendo el **Factor X (*Dev/prod parity*) de *The Twelve-Factor App***, pruebas y producción deben coincidir en las dependencias, la versión del lenguaje, el esquema de la base de datos y la zona horaria para que una prueba exitosa en pruebas realmente prediga el comportamiento en producción.

Al mismo tiempo, **sí deben ser distintos** el usuario del sistema (`registro` vs. `registro-prod`), los permisos restrictivos (`0750`), las claves secretas (`REGISTRO_CLAVE` vs. `REGISTRO_CLAVE_PROD`), los datos almacenados y el puerto de escucha (`5000` vs. `5001`).

### Comandos ejecutados y salida real

```bash
diff -u <(/opt/registro/venv/bin/python -m pip freeze | sort) <(sudo /opt/registro-prod/venv/bin/python -m pip freeze | sort) && echo "IGUALES: dependencias Python"
diff -u <(/opt/registro/venv/bin/python --version) <(sudo /opt/registro-prod/venv/bin/python --version) && echo "IGUALES: versión de Python"
diff -u <(sqlite3 /opt/registro/registro.db ".schema") <(sudo sqlite3 /opt/registro-prod/registro.db ".schema") && echo "IGUALES: esquema SQLite"
diff -u <(sudo grep '^TZ=' /opt/registro/registro.env) <(sudo grep '^TZ=' /opt/registro-prod/registro.env) && echo "IGUALES: zona horaria TZ"
```

```text
IGUALES: dependencias Python
IGUALES: versión de Python
IGUALES: esquema SQLite
IGUALES: zona horaria TZ
```

---

## 3. Diferencia no prevista y decisión

Aunque las cuatro comparaciones con `diff` resultaron idénticas, al ejecutar las dos aplicaciones en el servidor apareció una diferencia en el **modo de ejecución de Flask**:

- **Pruebas (`5000`):** arranca con `venv/bin/python app.py`, lo cual ejecuta `app.run(host="127.0.0.1", port=5000, debug=True)` con el depurador interactivo de Werkzeug y recarga automática activos.
- **Producción (`5001`):** arranca con `venv/bin/flask --app app run --host 127.0.0.1 --port 5001`, sin entrar al bloque `if __name__ == "__main__":`, por lo que corre **sin `debug=True`**.

*(También se observó que `/opt/registro` conserva permisos `drwxr-sr-x` heredando el bit `setgid` de `/opt`, mientras `/opt/registro-prod` fija explícitamente `0750` `drwxr-x---` para bloquear la entrada de otros usuarios.)*

**Argumentos evaluados:**
- *A favor de corregir la diferencia de `debug`:* si ambos corrieran sin `debug`, una falla en el servidor se comportaría exactamente igual en pruebas y en producción (sin el *reloader* ni páginas de error interactivas).
- *A favor de aceptarla:* mantener `debug=True` en pruebas facilita detectar errores durante el desarrollo, mientras que habilitarlo en producción expondría el depurador interactivo y sería un riesgo de seguridad grave.

**Decisión:** **Aceptar la diferencia**, manteniendo `debug=True` solo en pruebas y desactivado en producción (sin alterar `app.py` ni `provisionar.yml`).

---

## 4. Decisión sobre el aislamiento (cuánto puede pagar una tienda pequeña)

Se evaluaron tres niveles de aislamiento para una tienda pequeña que utiliza *Registro de Visitas*:

| Nivel de aislamiento | Costo adicional | Qué protege | Decisión |
|---|---|---|---|
| **Sin segmentación** (mismo usuario y carpeta) | \$0 | Nada: pruebas puede leer la clave y borrar datos reales. | **Descartado** (inaceptable). |
| **Mismo servidor segmentado** (`registro` vs. `registro-prod`, `/opt/registro-prod` en `0750`, `0600` y claves distintas) | \$0 extra en infraestructura | Evita que un error o acceso indebido en pruebas lea secretos o modifique la BD de producción. | **Elegido** para una tienda pequeña. |
| **Dos servidores / VMs completamente separados** | El doble de servidor y mantenimiento | Aísla también fallos de kernel, recursos (CPU/disco) o compromiso de `root`. | **Pospuesto** (solo si el negocio escala). |

**Justificación:** una tienda pequeña no puede duplicar su gasto mensual de infraestructura ni la carga operativa para una aplicación sencilla de registro de visitas. Segmentar en el mismo servidor con usuarios del sistema distintos, carpeta `0750`, archivos `.env` en `0600` y claves independientes ofrece el mejor equilibrio entre **protección real de los datos de clientes** y **costo \$0 adicional**. Solo se justificaría pagar servidores independientes si el sistema creciera para manejar datos financieros, pagos o tráfico alto.
