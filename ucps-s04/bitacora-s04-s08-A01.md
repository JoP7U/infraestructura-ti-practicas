# Bitácora Semana 04 - Sesión 08

-Código: A01
-Entorno: Manjaro Linux
-Estado: ejecutado
-Caso simulado de Tiendas Mass, Perú.

## Ejercicio 1: Comprobar nombres antes de crear

### Antes

El sistema está limpio respecto al laboratorio. Se predice que ninguna de las cuentas (`ucps_caja_s04`, `ucps_audit_s04`), el grupo (`ucps_s04`) ni la carpeta `/srv/ucps-s04` existen todavía.

### Comandos y salida real

```text
getent passwd ucps_caja_s04
getent passwd ucps_audit_s04
getent group ucps_s04
ls -ld /srv/ucps-s04
ls: no se puede acceder a '/srv/ucps-s04': No existe el fichero o el directorio
```

### Después

No hubo cambios en el sistema porque fueron comandos de solo consulta. Se confirmó que los nombres están libres para evitar
conflictos con cuentas previas.

### Comprobación y recuperación

Esperaba salidas vacías en `getent` y error de directorio inexistente en `ls`; obtuve exactamente eso. No hubo nada que restaurar.

## Ejercicio 2: Crear usuarios y grupo; comprobar con id

### Antes

No existen los usuarios ni el grupo de práctica. Se predice que se crearán el grupo `ucps_s04` y las dos cuentas sin contraseña (`--disabled-password`), pero ninguna estará dentro de `ucps_s04` aún.

### Comandos y salida real

```text
sudo groupadd ucps_s04
sudo adduser --disabled-password --gecos "" ucps_caja_s04
sudo adduser --disabled-password --gecos "" ucps_audit_s04
id ucps_caja_s04
uid=1001(ucps_caja_s04) gid=1002(ucps_caja_s04) grupos=1002(ucps_caja_s04)
id ucps_audit_s04
uid=1002(ucps_audit_s04) gid=1003(ucps_audit_s04) grupos=1003(ucps_audit_s04)
```

### Después

Se crearon a nivel global el grupo `ucps_s04` y ambos usuarios con sus carpetas en `/home`. Por defecto, cada usuario solo pertenece a su propio grupo primario.

### Comprobación y recuperación

Esperaba ver los UID y GID recién asignados sin incluir `ucps_s04`; obtuve la salida confirmada con `id`. No se requirió restauración.

## Ejercicio 3: Agregar caja al grupo y comparar con audit

### Antes

Ninguno de los dos usuarios pertenece a `ucps_s04`. Se predice que al usar `usermod -aG`, solo `ucps_caja_s04` pasará a formar parte del grupo sin perder su grupo primario, mientras `ucps_audit_s04` quedará fuera.

### Comandos y salida real

```text
sudo usermod -aG ucps_s04 ucps_caja_s04
id ucps_caja_s04
uid=1001(ucps_caja_s04) gid=1002(ucps_caja_s04) grupos=1002(ucps_caja_s04),1001(ucps_s04)
id ucps_audit_s04
uid=1002(ucps_audit_s04) gid=1003(ucps_audit_s04) grupos=1003(ucps_audit_s04)
```

### Después

`ucps_caja_s04` ahora incluye `1001(ucps_s04)` en su lista de grupos suplementarios. `ucps_audit_s04` no fue modificado y sigue sin acceso de grupo al laboratorio.

### Comprobación y recuperación

Esperaba que solo `caja` mostrara el grupo `ucps_s04` en `id`; obtuve exactamente eso. No hubo cambios que revertir.

## Ejercicio 4: Preparar carpeta 770 y reporte 660

### Antes

La carpeta `/srv/ucps-s04` no existe. Se predice que al crearla, asignarla a `root:ucps_s04` con permisos `770` y copiar `reporte.txt` con `660`, solo `root` y los miembros de `ucps_s04` podrán entrar y editar el archivo.

### Comandos y salida real

```text
sudo mkdir /srv/ucps-s04
sudo chown root:ucps_s04 /srv/ucps-s04
sudo chmod 770 /srv/ucps-s04
sudo cp ~/Do/I/Modulo4/i/practicas-TI/ucps-s04/reporte.txt /srv/ucps-s04/reporte.txt
sudo chown root:ucps_s04 /srv/ucps-s04/reporte.txt
sudo chmod 660 /srv/ucps-s04/reporte.txt
ls -ld /srv/ucps-s04 && ls -l /srv/ucps-s04/reporte.txt
drwxrwx--- 2 root ucps_s04 4096 dic 29 18:10 /srv/ucps-s04
-rw-rw---- 1 root ucps_s04   33 dic 29 18:10 /srv/ucps-s04/reporte.txt
```

### Después

Tanto `/srv/ucps-s04` (`drwxrwx---`) como `reporte.txt` (`-rw-rw----`) quedaron bajo propiedad de `root:ucps_s04`. Esto bloquea por completo a `otros` (incluyendo a `ucps_audit_s04`) y da control de lectura/escritura a los miembros de `ucps_s04`.

### Comprobación y recuperación

Esperaba permisos `770` en la carpeta y `660` en el reporte; obtuve ambos verificados con `ls`. No fue necesaria restauración.

## Ejercicio 5: Contrastar lectura y escritura con ambas cuentas

### Antes

`ucps_caja_s04` pertenece a `ucps_s04` y `ucps_audit_s04` no. Se predice que `caja` podrá leer el archivo y `test -w` devolverá `0` (verdadero), mientras que `audit` recibirá `Permiso denegado` y `test -w` devolverá `1` (falso).

### Comandos y salida real

```text
sudo -u ucps_caja_s04 cat /srv/ucps-s04/reporte.txt
Reporte simulado de Tiendas Mass
sudo -u ucps_audit_s04 cat /srv/ucps-s04/reporte.txt
cat: /srv/ucps-s04/reporte.txt: Permiso denegado

sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
echo $?
0
sudo -u ucps_audit_s04 test -w /srv/ucps-s04/reporte.txt
echo $?
1
```

### Después

Se comprobó el aislamiento por grupo sin alterar el contenido del archivo: `ucps_caja_s04` tiene lectura y escritura (`0`), mientras que `ucps_audit_s04` cae en la categoría `otros` (`---`) y tiene el acceso denegado (`1`).

### Comprobación y recuperación

Esperaba acceso exitoso (`0`) para `caja` y bloqueo (`1`) para `audit`; obtuve el resultado esperado. El archivo no se modificó.

## Ejercicio 6: Cambiar a 640, comprobar y restaurar 660

### Antes

`reporte.txt` está en `660`. Se predice que al bajarlo a `640`, `ucps_caja_s04` perderá el permiso de escritura (`test -w` dará `1`), y al restaurar `660` lo recuperará (`0`).

### Comandos y salida real

```text
sudo chmod 640 /srv/ucps-s04/reporte.txt
sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
echo \$?
1

sudo chmod 660 /srv/ucps-s04/reporte.txt
sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
echo \$?
0
```

### Después

Con `640` (`-rw-r-----`), el grupo pasó de `rw-` a `r--`, quitándole escritura a `ucps_caja_s04` (`1`). **Reto:** `ucps_audit_s04` sigue sin acceso aunque el archivo cambie entre `660` y `640` por dos razones: primero, en ambos modos el último dígito (`otros`) sigue siendo `0` (`---`); y segundo, la carpeta padre `/srv/ucps-s04` tiene permisos `770` (`drwxrwx---`), lo que impide que usuarios fuera de `ucps_s04` siquiera atraviesen el directorio.

### Comprobación y recuperación

Esperaba que `test -w` devolviera `1` en modo `640` y `0` tras volver a `660`; obtuve ambos códigos correctamente. Se restauró `reporte.txt` a modo `660` (`sudo chmod 660 /srv/ucps-s04/reporte.txt`).

## Cierre

Qué aprendí: Aprendí a gestionar usuarios y grupos con `adduser`, `groupadd` y `usermod -aG`, a restringir carpetas compartidas mediante `770` y `660`, y a validar permisos reales usando `sudo -u` y `test -w` junto con `echo $?`.
Qué quedó pendiente y por qué: Todo quedó ejecutado y verificado.
