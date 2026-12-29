# Bitácora Semana 04 - Sesión 07

Código: A01 (reemplazar por tu código)
Entorno: Linux (Terminal Zsh)
Estado: ejecutado
Caso simulado de Tiendas Mass, Perú.

## Ejercicio 1: Preparar e inspeccionar archivos con modo 600

### Antes

Se preparan los archivos `reporte.txt` y `traspaso.txt` con contenido simulado (`"Reporte simulado de Tiendas Mass"`). Se predice que al aplicar `chmod 600` ambos archivos quedarán restringidos exclusivamente para lectura y escritura del propietario bloqueando al grupo y a otros usuarios.

### Comandos y salida real

```text
ls -l
-rw------- 1 parrot7 parrot7 33 dic 29 16:52 reporte.txt
-rw------- 1 parrot7 parrot7 33 dic 29 16:53 traspaso.txt
```

### Después

Ambos archivos muestran `-rw-------` (modo `600`). El primer `-` confirma que son archivos regulares, `rw-` otorga lectura y escritura al usuario `parrot7`, y `------` niega todo acceso tanto al grupo `parrot7` como al resto de usuarios (`otros`).

### Comprobación y recuperación

- **¿Qué resultado esperaba?** Confirmar que ambos archivos tuvieran permisos estrictos `-rw-------`.
- **¿Qué obtuve?** Salida exacta esperada (`-rw------- 1 parrot7 parrot7 33`).
- **¿Qué restauré?** No aplicó restauración en este paso; `600` es la línea base segura.

## Ejercicio 2: Agregar y retirar lectura del grupo

### Antes

`reporte.txt` inicia en modo `600` (`-rw-------`). Se predice que `chmod g+r` habilitará únicamente el permiso de lectura para el grupo (`-rw-r-----`), y que `chmod g-r` lo retirará devolviendo el archivo a `-rw-------`.

### Comandos y salida real

```text
chmod g+r reporte.txt
ls -l
total 8
-rw-r----- 1 parrot7 parrot7 33 dic 29 16:52 reporte.txt
-rw------- 1 parrot7 parrot7 33 dic 29 16:53 traspaso.txt

chmod g-r reporte.txt
ls -l
total 8
-rw------- 1 parrot7 parrot7 33 dic 29 16:52 reporte.txt
-rw------- 1 parrot7 parrot7 33 dic 29 16:53 traspaso.txt
```

### Después

Con `g+r`, la sección del grupo cambió de `---` a `r--` (`-rw-r-----`), permitiendo que miembros del grupo `parrot7` lean el reporte sin poder alterarlo, mientras `traspaso.txt` permaneció intacto en `600`. Luego, `g-r` eliminó ese permiso y devolvió el archivo a su estado privado inicial.

### Comprobación y recuperación

- **¿Qué resultado esperaba?** Agregar lectura temporal al grupo (`r--`) y posteriormente revocarla.
- **¿Qué obtuve?** Transición exacta de `-rw-------` a `-rw-r-----` y regreso a `-rw-------`.
- **¿Qué restauré?** Se retiró el permiso de lectura del grupo con `chmod g-r reporte.txt`, restaurando el modo `600`.

## Ejercicio 3: Aplicar 640 y explicar 600, 640 y 644

### Antes

`reporte.txt` se encuentra en `600` (`-rw-------`). Se predice que al aplicar notación octal con `chmod 640` se obtendrá la misma máscara `-rw-r-----` del ejercicio anterior, dando control total al dueño (`6`), solo lectura al grupo (`4`) y cero acceso a otros (`0`).

### Comandos y salida real

```text
chmod 640 reporte.txt
ls -l
total 8
-rw-r----- 1 parrot7 parrot7 33 dic 29 16:52 reporte.txt
-rw------- 1 parrot7 parrot7 33 dic 29 16:53 traspaso.txt
```

### Después

`reporte.txt` quedó en `-rw-r-----`. Esto afecta al grupo `parrot7` habilitando su lectura, mientras mantiene bloqueados a usuarios externos.

**Diferencias entre `600`, `640` y `644` (Caso Tiendas Mass):**

- **`600` (`-rw-------`):** Solo el propietario lee y escribe. Ideal para archivos confidenciales individuales (ej. `traspaso.txt`).
- **`640` (`-rw-r-----`):** El propietario lee y escribe; el grupo asignado solo puede leer; otros no tienen acceso. Ideal para reportes que deben ser auditados por supervisores sin riesgo de edición.
- **`644` (`-rw-r--r--`):** El propietario lee y escribe; tanto el grupo como cualquier otro usuario del sistema pueden leer. Solo apto para información pública o no sensible.

### Comprobación y recuperación

- **¿Qué resultado esperaba?** Que `640` produjera `-rw-r-----` en `reporte.txt`.
- **¿Qué obtuve?** `-rw-r-----`, comprobando la equivalencia entre `600 + g+r` y el modo octal `640`.
- **¿Qué restauré?** Se mantuvo `640` en `reporte.txt` según lo solicitado por el ejercicio (puede devolverse a `chmod 600 reporte.txt` si se requiere cierre estricto).

## Ejercicio 4: Cambiar propietario y recuperar traspaso.txt

### Antes

`traspaso.txt` pertenece a `parrot7:parrot7` con permisos `600` (`-rw-------`). Se predice que al transferir la propiedad a `root:root`, el usuario `parrot7` perderá acceso de lectura sobre el archivo hasta recuperar su titularidad mediante `id -un` e `id -gn`.

### Comandos y salida real

```text
sudo chown root:root traspaso.txt
ls -l
total 8
-rw-r----- 1 parrot7 parrot7 33 dic 29 16:52 reporte.txt
-rw------- 1 root    root    33 dic 29 16:53 traspaso.txt

cat traspaso.txt
cat: traspaso.txt: Permiso denegado

sudo chown "(id -un):(id -gn)" traspaso.txt
cat traspaso.txt
Reporte simulado de Tiendas Mass

ls -la
total 16
drwxr-xr-x 2 parrot7 parrot7 4096 dic 29 16:53 .
drwxr-xr-x 4 parrot7 parrot7 4096 dic 29 16:50 ..
-rw-r----- 1 parrot7 parrot7   33 dic 29 16:52 reporte.txt
-rw------- 1 parrot7 parrot7   33 dic 29 16:53 traspaso.txt
```

### Después

Al cambiar el propietario a `root:root`, los permisos siguieron siendo `-rw-------`, pero al pertenecer ahora a `root`, el intento de lectura con `cat traspaso.txt` devolvió `Permiso denegado` para `parrot7`. Tras ejecutar `sudo chown "$(id -un):$(id -gn)" traspaso.txt`, el sistema resolvió `parrot7:parrot7` y devolvió el control al usuario actual, permitiendo leer el contenido `"Reporte simulado de Tiendas Mass"`.

### Comprobación y recuperación

- **¿Qué resultado esperaba?** Bloquear temporalmente el acceso de `parrot7` al pasar la propiedad a `root:root` y recuperarlo dinámicamente.
- **¿Qué obtuve?** Error `Permiso denegado` confirmado al intentar leer como usuario normal, seguido de la lectura exitosa tras restaurar el dueño.
- **¿Qué restauré?** La propiedad original (`parrot7:parrot7`) de `traspaso.txt` usando sustitución de comandos con `id -un` e `id -gn`.

## Cierre

Qué aprendí: Aprendí a interpretar los permisos en formato simbólico y octal (`600`, `640`, `644`, `755`), cómo afectan los permisos según quién sea el `propietario:grupo` del archivo, y cómo transferir y recuperar la propiedad usando `sudo chown` con `$(id -un):$(id -gn)`.
Qué quedó pendiente y por qué: Todos los ejercicios fueron ejecutados y verificados
Enlace al commit en GitHub:
