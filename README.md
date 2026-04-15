# 🖥️ Proxmox VE — Guía de Instalación y Configuración Desde Cero

> **Guía completa** para montar un servidor de virtualización profesional con Proxmox VE, desde la instalación hasta la optimización avanzada con scripts, alias y herramientas de monitorización.

---

## 📋 Índice

1. [¿Qué es Proxmox VE?](#-qué-es-proxmox-ve)
2. [Requisitos mínimos](#-requisitos-mínimos)
3. [Fase 1 — Preparar el USB de instalación](#-fase-1--preparar-el-usb-de-instalación)
4. [Fase 2 — Instalación en el servidor](#-fase-2--instalación-en-el-servidor)
5. [Fase 3 — Primer acceso y ajustes visuales](#-fase-3--primer-acceso-y-ajustes-visuales)
6. [Fase 4 — Post-instalación con Helper Scripts](#-fase-4--post-instalación-con-helper-scripts)
7. [Fase 5 — Herramientas adicionales y optimización](#-fase-5--herramientas-adicionales-y-optimización)
8. [Configuración de Alias en .bashrc](#-configuración-de-alias-en-bashrc)
9. [Paquetes recomendados](#-paquetes-recomendados)
10. [Benchmarking de disco con fio](#-benchmarking-de-disco-con-fio)
11. [Control desde el móvil](#-control-desde-el-móvil)

---

## 🧠 ¿Qué es Proxmox VE?

**Proxmox Virtual Environment (VE)** es un hipervisor de **tipo 1** (bare-metal), lo que significa que se instala directamente sobre el hardware sin necesidad de un sistema operativo host previo. Esto lo diferencia fundamentalmente de soluciones como VirtualBox o VMware Workstation (hipervisores de tipo 2), y lo acerca al rendimiento nativo.

### ¿Por qué Proxmox?

| Característica | Detalle |
|---|---|
| **Tipo de hipervisor** | Tipo 1 (bare-metal) — acceso directo al hardware |
| **Rendimiento** | Prácticamente idéntico al hardware físico |
| **Tecnologías de virtualización** | KVM (máquinas virtuales) + LXC (contenedores) |
| **Interfaz** | Web UI completa, accesible desde cualquier navegador |
| **Licencia** | Open Source (AGPLv3) con repositorios gratuitos disponibles |
| **Coste** | Gratuito (la suscripción es opcional y solo da soporte empresarial) |

---

## 💾 Requisitos mínimos

- **CPU:** Procesador de 64 bits (x86_64/amd64) con soporte para virtualización (Intel VT-x / AMD-V)
- **RAM:** 2 GB mínimo (se recomiendan 8 GB o más para uso real)
- **Almacenamiento:** 32 GB mínimo para el sistema (SSD recomendado)
- **Red:** Conexión por cable Ethernet (imprescindible para la instalación)
- **USB:** Pendrive de al menos 2 GB para el instalador

> ✅ Un ordenador antiguo o un portátil viejo son perfectamente válidos para empezar.

---

## 🔧 Fase 1 — Preparar el USB de instalación

### 1.1 Descargar la ISO de Proxmox VE

1. Ve a la web oficial: [proxmox.com/downloads](https://www.proxmox.com/en/downloads)
2. Selecciona **Proxmox VE** (no "Backup Server" ni "Mail Gateway")
3. Descarga la última versión estable (`.iso`)

### 1.2 Descargar Balena Etcher

Descarga el programa gratuito para flashear la ISO en el USB:

👉 [etcher.balena.io](https://etcher.balena.io)

### 1.3 Crear el USB de arranque

1. Abre **Balena Etcher**
2. Haz clic en **"Flash from file"** y selecciona la ISO de Proxmox
3. En **"Select target"**, elige tu pendrive USB ⚠️ *(¡comprueba que no es otro disco!)*
4. Pulsa **"Flash!"** e introduce tu contraseña de administrador si te la solicita
5. Espera a que termine el proceso y retira el USB de forma segura

---

## 🖥️ Fase 2 — Instalación en el servidor

### 2.1 Arrancar desde el USB

1. Conecta el pendrive, un teclado y un ratón al equipo servidor
2. Enciéndelo y entra en la **BIOS/UEFI** (busca en Google la tecla según tu modelo: `Del`, `F2`, `F12`, etc.)
3. Busca la opción **"Boot Override"** o cambia el orden de arranque para que el USB sea el primero
4. Guarda y reinicia

### 2.2 Pantalla de instalación

- Selecciona **"Graphical Installation"** (instalación gráfica)
- Acepta los términos de uso (EULA)

### 2.3 Seleccionar disco de destino

- Elige el disco donde instalarás Proxmox
- Haz clic en **"Options"** para configurar el sistema de ficheros:

| Sistema de ficheros | Cuándo usarlo |
|---|---|
| `ext4` | Uso general, sencillo y estable. **Opción por defecto recomendada** |
| `ZFS (RAID 0)` | Si quieres **snapshots** nativos, mejor integridad de datos y tienes varios discos |

> ⚠️ Si usas ZFS con varios discos conectados, **desmarca** los que no quieras incluir para evitar pérdida de datos.

### 2.4 Configuración regional

| Campo | Ejemplo |
|---|---|
| País | Spain |
| Zona horaria | Europe/Madrid |
| Teclado | Spanish |

### 2.5 Contraseña y correo

- Introduce una **contraseña segura** para el usuario `root`
- Introduce un correo electrónico (se usa para alertas del sistema)

### 2.6 Configuración de red

> Es imprescindible estar conectado por **cable Ethernet** en este paso.

| Campo | Ejemplo |
|---|---|
| Hostname | `proxmox.local` |
| IP Address | `192.168.1.100/24` |
| Gateway | `192.168.1.1` (IP de tu router) |
| DNS Server | `1.1.1.1` (Cloudflare) o `8.8.8.8` (Google) |

> 💡 Usa una **IP fija** fuera del rango DHCP de tu router para evitar conflictos.

### 2.7 Finalizar instalación

1. Revisa el resumen y pulsa **"Install"**
2. Espera a que termine (varios minutos)
3. **Retira el USB** cuando el sistema pida reiniciar
4. El equipo arrancará directamente en Proxmox

---

## 🌐 Fase 3 — Primer acceso y ajustes visuales

### 3.1 Acceder al panel web

En la pantalla del servidor verás la dirección de acceso. Desde **otro equipo de tu red**, abre el navegador y entra en:

```
https://<TU_IP>:8006
```

Ejemplo: `https://192.168.1.100:8006`

### 3.2 Saltar el aviso de certificado

El navegador mostrará una advertencia de seguridad porque el certificado SSL es autofirmado. Es completamente normal:

- Chrome/Edge: **"Avanzado"** → **"Acceder a [IP] (no seguro)"**
- Firefox: **"Avanzado"** → **"Aceptar el riesgo y continuar"**

### 3.3 Iniciar sesión

| Campo | Valor |
|---|---|
| **User name** | `root` |
| **Password** | La que creaste en la instalación |
| **Realm** | `Linux PAM standard authentication` |

> Al entrar verás un aviso de "No valid subscription". Haz clic en **"OK"** para ignorarlo (lo eliminaremos en el siguiente paso).

### 3.4 Activar el modo oscuro (opcional)

En la barra superior derecha → **"Color Theme"** → selecciona **"Proxmox Dark"** 🌙

---

## ⚙️ Fase 4 — Post-instalación con Helper Scripts

Esta fase es **crítica**. Por defecto Proxmox tiene repositorios de pago activados y muestra alertas de suscripción. Los **Community Helper Scripts** lo arreglan todo automáticamente.

### 4.1 Post-Install Script (el más importante)

Abre la **Shell** de tu nodo (panel izquierdo → clic en tu nodo → pestaña **"Shell"**) y ejecuta:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"
```

El script te hará varias preguntas. Aquí tienes la guía de respuestas:

| Pregunta | Respuesta | Motivo |
|---|---|---|
| Actualizar paquetes del sistema | ✅ YES | Siempre conveniente |
| Deshabilitar repositorio Enterprise | ✅ YES | Evita errores en `apt update` |
| Habilitar repositorio No-Subscription | ✅ YES | Repositorio gratuito y funcional |
| Eliminar mensaje de suscripción | ✅ YES | Limpia la UI |
| Habilitar Alta Disponibilidad (HA) | ❌ NO | Solo para clústeres multi-nodo |
| Habilitar Corosync | ❌ NO | Solo para clústeres multi-nodo |

Cuando termine, **reinicia el nodo** si te lo solicita.

### 4.2 CPU Scaling Governor

Optimiza el consumo de energía y el rendimiento de la CPU:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/scaling-governor.sh)"
```

### 4.3 Kernel Clean

Elimina kernels antiguos que ocupan espacio innecesariamente:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/kernel-clean.sh)"
```

### 4.4 Microcode

Instala los parches de microcódigo del procesador (Intel/AMD) para seguridad y estabilidad:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/microcode.sh)"
```

---

## 🚀 Fase 5 — Herramientas adicionales y optimización

### 5.1 ProxMenux (Menú interactivo de la comunidad)

Una herramienta **imprescindible** que añade un menú interactivo con decenas de utilidades, instalación de servicios con un clic, y opciones de personalización avanzadas.

```bash
bash -c "$(wget -qLO - https://raw.githubusercontent.com/MacRimi/ProxMenux/main/install_proxmenux.sh)"
```

Una vez instalado, ábrelo en cualquier momento escribiendo:

```bash
menu
```

Desde ProxMenux puedes hacer cosas como:

- Instalar **AdGuard Home**, **Pi-hole**, **Nginx Proxy Manager**, etc., con un par de clics
- Acceder a **Settings → Post Install → Customizable** para instalar **Figurine**

### 5.2 Figurine (banner visual + alias automáticos)

Figurine muestra el nombre de tu servidor en ASCII art con colores al abrir la terminal, y lo más importante: **crea automáticamente los alias de mantenimiento** en tu `.bashrc`.

> Se instala desde: ProxMenux → Settings → Post Install → Customizable → Figurine

### 5.3 Clean LXCs

Limpia los contenedores LXC liberando espacio en disco:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/clean-lxcs.sh)"
```

---

## 🛠️ Configuración de Alias en `.bashrc`

Los alias permiten ejecutar tareas de mantenimiento complejas con una sola palabra. Edita el archivo de configuración del shell:

```bash
nano ~/.bashrc
```

Añade el siguiente bloque al final del archivo:

```bash
# ─────────────────────────────────────────────
# PROXMOX — ALIAS DE MANTENIMIENTO
# ─────────────────────────────────────────────

# Actualizar sistema
alias aptup='apt update && apt dist-upgrade'
alias update='apt update && apt dist-upgrade'

# Limpiar contenedores LXC
alias lxcclean='curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/clean-lxcs.sh | bash'
alias clean='curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/clean-lxcs.sh | bash'

# Actualizar todos los LXC
alias lxcupdate='curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/update-lxcs.sh | bash'

# Limpiar kernels antiguos
alias kernelclean='curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/kernel-clean.sh | bash'

# Cambiar governor de CPU
alias cpugov='curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/scaling-governor.sh | bash'

# TRIM en LXC (libera espacio en SSDs)
alias lxctrim='curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/fstrim.sh | bash'

# Actualizar certificados del clúster
alias updatecerts='pvecm updatecerts'

# ─────────────────────────────────────────────
# BENCHMARKING DE DISCO (requiere fio instalado)
# ─────────────────────────────────────────────

# Escritura secuencial
alias seqwrite='sync; fio --randrepeat=1 --ioengine=libaio --direct=1 --name=test --filename=test --bs=4M --size=32G --readwrite=write --ramp_time=4'

# Lectura secuencial
alias seqread='sync; fio --randrepeat=1 --ioengine=libaio --direct=1 --name=test --filename=test --bs=4M --size=32G --readwrite=read --ramp_time=4'

# Escritura aleatoria (4K IOPS)
alias ranwrite='sync; fio --randrepeat=1 --ioengine=libaio --direct=1 --name=test --filename=test --bs=4k --size=4G --readwrite=randwrite --ramp_time=4'

# Lectura aleatoria (4K IOPS)
alias ranread='sync; fio --randrepeat=1 --ioengine=libaio --direct=1 --name=test --filename=test --bs=4k --size=4G --readwrite=randread --ramp_time=4'
```

Guarda el archivo (`Ctrl+O`, `Enter`, `Ctrl+X`) y recarga la configuración:

```bash
source ~/.bashrc
```

### Resumen de alias disponibles

| Alias | Acción |
|---|---|
| `update` / `aptup` | Actualiza el sistema completo |
| `clean` / `lxcclean` | Limpia todos los contenedores LXC |
| `lxcupdate` | Actualiza todos los contenedores LXC |
| `kernelclean` | Elimina kernels antiguos |
| `cpugov` | Configura el governor de CPU |
| `lxctrim` | Ejecuta TRIM en contenedores (SSDs) |
| `updatecerts` | Renueva certificados del clúster |
| `seqwrite` / `seqread` | Benchmark secuencial de disco |
| `ranwrite` / `ranread` | Benchmark aleatorio 4K de disco |

---

## 📦 Paquetes recomendados

Instala estas herramientas básicas de monitorización y gestión de discos:

```bash
apt install lm-sensors htop parted -y
```

| Paquete | Descripción |
|---|---|
| `lm-sensors` | Monitoriza temperaturas de CPU, GPU y discos |
| `htop` | Monitor de procesos interactivo (mejor que `top`) |
| `parted` | Herramienta de gestión de particiones de disco |

### Detectar sensores de temperatura

Tras instalar `lm-sensors`, ejecuta:

```bash
sensors-detect   # Detecta sensores disponibles (responde YES a todo)
sensors          # Muestra temperaturas en tiempo real
```

---

## 📊 Benchmarking de disco con `fio`

Si quieres medir el rendimiento real de tus discos, instala `fio`:

```bash
apt install fio -y
```

Luego usa los alias configurados anteriormente:

```bash
seqwrite    # Prueba escritura secuencial (archivos grandes)
seqread     # Prueba lectura secuencial
ranwrite    # Prueba escritura aleatoria 4K (simula uso real del sistema)
ranread     # Prueba lectura aleatoria 4K
```

> ⚠️ Los tests crean un archivo temporal de 4–32 GB. Asegúrate de tener espacio suficiente y bórralo después con `rm test`.

---

## 📱 Control desde el móvil

Puedes gestionar tu servidor Proxmox desde el smartphone. Busca **"Proxmox"** en la App Store o Google Play. Algunas opciones populares:

- **ProxMon** (iOS/Android) — Gratuita, visualización de métricas
- **Proxmox VE** (app oficial) — Básica pero funcional
- Acceso directo al **WebUI** desde el navegador del móvil en `https://<IP>:8006`

---

## 🔄 Referencia rápida de mantenimiento

Una vez configurado todo, el mantenimiento habitual se reduce a estos comandos:

```bash
# Actualización completa del sistema
update

# Actualizar todos los contenedores LXC de un golpe
lxcupdate

# Limpieza general
clean

# Limpiar kernels viejos (hacer tras actualizaciones grandes)
kernelclean

# Abrir el menú interactivo
menu
```

---

## 🔗 Referencias y recursos

| Recurso | URL |
|---|---|
| Web oficial Proxmox | [proxmox.com](https://www.proxmox.com) |
| Community Helper Scripts | [github.com/community-scripts/ProxmoxVE](https://github.com/community-scripts/ProxmoxVE) |
| ProxMenux | [github.com/MacRimi/ProxMenux](https://github.com/MacRimi/ProxMenux) |
| Balena Etcher | [etcher.balena.io](https://etcher.balena.io) |
| Documentación oficial Proxmox | [pve.proxmox.com/wiki](https://pve.proxmox.com/wiki/Main_Page) |
| Foro oficial | [forum.proxmox.com](https://forum.proxmox.com) |

---

<div align="center">

**¿Te ha sido útil esta guía?** Dale una ⭐ al repositorio

*Hecha con ❤️ para la comunidad homelab*

</div>
