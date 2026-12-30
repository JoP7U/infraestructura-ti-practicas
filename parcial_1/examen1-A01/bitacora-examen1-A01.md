# Examen 1 Compucenter

Código: Joel Aguilar Uchiri
Entorno: Manjaro Linux (Terminal Zsh)
Ruta del repositorio: https://github.com/JoP7U/infraestructura-ti-practicas.git
Rama de trabajo: main
Estado: ejecutado

## 1. Preparar el espacio

### Antes y predicción

Dentro del repositorio del curso (`practicas-TI`), en la subcarpeta `parcial_1`, aún no existe la carpeta del examen. Se predice que al crear `examen1-A01` junto con `entrada`, `salida` y `backup`, quedará lista la estructura de trabajo conservando las prácticas anteriores (`ucps-s04`).

### Comandos y salida real

```text
pwd
/home/parrot7/Documentos/IngenieriaInformatica/Modulo4/infraestructura_de_TI/practicas-TI/parcial_1

mkdir -p examen1-A01/entrada examen1-A01/salida examen1-A01/backup
cd examen1-A01
ls
backup  entrada  salida
```

### Después y explicación

Se creó el directorio `examen1-A01` con sus tres carpetas internas (`backup`, `entrada` y `salida`) sin afectar los archivos previos de `ucps-s04`.

## 2. Crear el registro

### Antes y predicción

La carpeta `entrada` está vacía. Se predice que al crear `entrada/ordenes.txt` e ingresar las cinco órdenes simuladas del taller Compucenter, se guardarán exactamente los 5 registros sin datos reales de clientes.

### Comandos y salida real

```text
nvim entrada/ordenes.txt
cat entrada/ordenes:.txt
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
```

### Después y explicación

El archivo `entrada/ordenes.txt` quedó creado con las cinco líneas exactas, estructuradas con el delimitador `|` para filtrar estados posteriormente.

## 3. Obtener pendientes

### Antes y predicción

La carpeta `salida` está vacía. Se predice que al filtrar con `grep "PENDIENTE"` y redirigir la salida a `salida/pendientes.txt`, se guardarán solo las órdenes `"PENDIENTE"`, manteniendo `entrada/ordenes.txt` sin modificaciones.

### Comandos y salida real

```text
grep "PENDIENTE" entrada/ordenes.txt > salida/pendientes.txt
cat salida/pendientes.txt
OT201|PC|RAM|PENDIENTE
OT203|PC|FUENTE|PENDIENTE

cat entrada/ordenes.txt
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
```

### Después y explicación

`salida/pendientes.txt` almacenó únicamente las 2 órdenes pendientes, mientras `entrada/ordenes.txt` conservó intactas sus 5 líneas originales.

- **Explicación de la redirección (`>`):** El operador `>` captura la salida estándar (`stdout`) que imprime `grep` y la redirige directamente hacia el archivo `salida/pendientes.txt` (creándolo o sobrescribiendo su contenido) en lugar de mostrarla solo en consola.

## 4. Conservar respaldo

### Antes y predicción

La carpeta `backup` está vacía. Se predice que copiando `entrada/ordenes.txt` a `backup/ordenes-copia.txt` con `cp` y renombrándolo con `mv` a `backup/ordenes-respaldo.txt`, se conservará un respaldo íntegro mientras el original sigue en `entrada/`.

### Comandos y salida real

```text
cp entrada/ordenes.txt backup/ordenes-copia.txt
mv backup/ordenes-copia.txt backup/ordenes-respaldo.txt
ls -la backup entrada
backup:
total 12
drwxr-xr-x 2 parrot7 parrot7 4096 dic 29 19:11 .
drwxr-xr-x 5 parrot7 parrot7 4096 dic 29 19:05 ..
-rw-r--r-- 1 parrot7 parrot7  132 dic 29 19:10 ordenes-respaldo.txt

entrada:
total 12
drwxr-xr-x 2 parrot7 parrot7 4096 dic 29 19:07 .
drwxr-xr-x 5 parrot7 parrot7 4096 dic 29 19:05 ..
-rw-r--r-- 1 parrot7 parrot7  132 dic 29 19:07 ordenes.txt

cat backup/ordenes-respaldo.txt
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
```

### Después y explicación

Se verificó con `ls -la` y `cat` que `backup/ordenes-respaldo.txt` contiene las cinco órdenes completas, mientras `entrada/ordenes.txt` sigue existiendo sin cambios.

## 5. Cambiar permisos

### Antes y predicción

`salida/pendientes.txt` inicia con permisos por defecto (`644`). Se predice que `chmod 600` dejará acceso exclusivo al propietario (`-rw-------`) y `chmod 640` habilitará lectura al grupo (`-rw-r-----`) sin alterar el contenido.

### Comandos y salida real

```text
chmod 600 salida/pendientes.txt
ls -l salida/pendientes.txt
-rw------- 1 parrot7 parrot7 49 dic 29 19:09 salida/pendientes.txt

chmod 640 salida/pendientes.txt
ls -l salida/pendientes.txt
-rw-r----- 1 parrot7 parrot7 49 dic 29 19:09 salida/pendientes.txt

id -un && id -gn
parrot7
parrot7
```

### Después y explicación

- **Propietario y grupo reales:** Propietario `parrot7`, grupo `parrot7`.
- **Cambios observados (`600` → `640`):**
  - **Propietario (`parrot7`):** Sin cambios (`rw-`, lectura y escritura).
  - **Grupo (`parrot7`):** Pasó de sin acceso (`---`) a solo lectura (`r--`).
  - **Otros:** Sin cambios (`---`, sin acceso).
- **¿Cambió el contenido?:** No; el archivo conserva sus 49 bytes y las 2 líneas filtradas, ya que `chmod` solo modifica metadatos de permisos.

## 6. Resolver preguntas de roles

### Antes y predicción

Se interpreta la línea `-rw-rw---- tecnico cc_taller orden.txt` (`660`), donde `tecnico` es el propietario, `tecnico02` pertenece al grupo `cc_taller` y `ventas01` es un usuario externo (`otros`), sin crear cuentas ni ejecutar el comando ficticio.

### Comandos y salida real

```text
Evaluación teórica sobre:
-rw-rw----  tecnico  cc_taller  orden.txt
```

### Después y explicación

- **a) ¿Quién puede leer y escribir?**
  Pueden leer y escribir **`tecnico`** (como propietario con `rw-`) y **`tecnico02`** (como miembro del grupo `cc_taller` con `rw-`). El usuario `ventas01` cae en `otros` (`---`), así que no tiene acceso.
- **b) Si el modo pasa de `660` a `640`, ¿qué cambia para `tecnico02`?**
  Los permisos del grupo `cc_taller` cambian de `rw-` (`6`) a `r--` (`4`). **`tecnico02` conserva la lectura, pero pierde el permiso de escritura** (ya no puede editar `orden.txt`).
- **c) ¿Qué modificaría `sudo chown supervisor:cc_taller orden.txt` y qué diferencia tiene con `chmod`?**
  - **Qué modifica:** Cambia al **usuario propietario** de `tecnico` a `supervisor`, conservando el grupo `cc_taller` y los permisos (`rwx`). `supervisor` hereda los permisos de propietario (`rw-`) y `tecnico` deja de ser el dueño.
  - **Diferencia con `chmod`:** **`chown`** (_change owner_) modifica la **propiedad** (`propietario:grupo`), mientras que **`chmod`** (_change mode_) modifica los **permisos de acción** (`r`, `w`, `x`) asignados a cada categoría.

## 7. Registrar y entregar

### Antes y predicción

Se prepararán en Git `bitacora-examen1-A01.md` dentro de `parcial_1/examen1-A01/`.

### Después y explicación

Se subieron al repositorio remoto en GitHub la bitácora del examen y los archivos en la rama `main`.

## Cierre

Se subieron en GitHub `bitacora-examen1-A01.md` y `salida/pendientes.txt` con permisos `640`.
Qué quedó pendiente: Ningún punto pendiente; todas las tareas fueron completadas.
Incidencia técnica (sin credenciales): Ninguna incidencia técnica.
Enlace de entrega: o_o
