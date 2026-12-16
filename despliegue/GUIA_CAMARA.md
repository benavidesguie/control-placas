# Guía: instalar la cámara en otra sede y conectarla al servidor

Esta guía explica, paso a paso, cómo instalar la cámara de placas en una sede
nueva (otra oficina, otra red, otro computador) para que el sistema del
servidor la vea y lea las placas.

Está pensada para dos personas:

- **Parte A – Persona en la sede** (técnico o encargado). Instala la cámara,
  la configura y deja un computador funcionando como "puente".
- **Parte B – Administrador del sistema**. Aprueba la conexión y configura el
  servidor.

Al final hay una **hoja de datos** (sección 13) que la persona de la sede debe
llenar y enviar al administrador.

---

## Cómo funciona (en una imagen)

```
                  INTERNET (túnel cifrado de Tailscale)
 ┌────────────────────┐                 ┌──────────────────────────────┐
 │ Servidor del       │◄───────────────►│ Computador puente (sede)     │
 │ sistema de placas  │                 │ Windows o Raspberry Pi,      │
 │ (en la nube)       │                 │ encendido siempre            │
 └────────────────────┘                 └──────────────┬───────────────┘
                                                       │ red local de la sede
                                        ┌──────────────┴───────────────┐
                                        │ Router de la sede             │
                                        └──────────────┬───────────────┘
                                                       │ cable de red
                                        ┌──────────────┴───────────────┐
                                        │ Cámara Hikvision              │
                                        └──────────────────────────────┘
```

- La cámara **no** se conecta a internet ni se abren puertos en el router.
- El servidor llega a la cámara a través del **computador puente**, que tiene
  instalado Tailscale (un programa de red privada).
- Si el computador puente se apaga, se suspende o pierde internet, **el sistema
  deja de ver la cámara**. Por eso tiene que estar encendido siempre.

---

# PARTE A – Persona en la sede

## 1. Lo que se necesita

| Qué | Detalle |
|---|---|
| Cámara | Hikvision **DS-2CD1643G2-LIZU** (4 MP, zoom motorizado, luz híbrida). |
| Alimentación | Un **switch PoE** o un **inyector PoE** (802.3af). Otra opción: adaptador de **12 V DC**. Ojo: el router de una casa u oficina normalmente **no** da PoE. |
| Cables | Cable de red (UTP cat 5e o cat 6) desde la cámara hasta el switch PoE o el router. Máximo 100 m. |
| Computador puente | Un PC con **Windows 10/11** que pueda quedar encendido 24/7, conectado **por cable** a la misma red que la cámara. También sirve una Raspberry Pi o un mini PC con Linux (ver sección 8.2). |
| Internet | Velocidad de **subida** de al menos **5 Mbps** estables en la sede (se puede medir en fast.com → "Mostrar más información" → "Velocidad de subida"). |
| Programas | **SADP** (de Hikvision), **VLC** y **Tailscale**. Se explica cómo bajarlos en cada paso. |
| Del administrador | Una **clave de autorización de Tailscale** (empieza con `tskey-auth-`). Pedirla antes de empezar. |

---

## 2. Conectar la cámara

1. Conectar un extremo del cable de red a la cámara y el otro a un puerto
   **PoE** del switch (o a la salida "PoE / Data+Power" del inyector).
2. Si se usa inyector: conectar su entrada "LAN / Data" al router con otro cable.
3. Si se usa adaptador de 12 V: conectarlo a la cámara y el cable de red
   directamente al router.
4. Esperar **2 minutos**: la cámara tarda en arrancar.
5. Comprobar:
   - En el puerto del switch o router donde está la cámara, **las luces del
     puerto deben encenderse** (y la verde parpadear).
   - Si la cámara está en un lugar oscuro, se puede ver un brillo rojo tenue
     en los LED infrarrojos.

> Si las luces del puerto no encienden: el cable está mal, el puerto no da PoE
> o la cámara no tiene corriente. No seguir hasta resolverlo.

---

## 3. Averiguar los datos de la red de la sede

En el **computador puente**:

1. Abrir el menú Inicio, escribir **cmd** y abrir **Símbolo del sistema**.
2. Escribir `ipconfig` y presionar Enter.
3. Buscar el adaptador que está conectado (normalmente "Adaptador de Ethernet")
   y anotar:

   | Dato | Ejemplo | Dónde sale |
   |---|---|---|
   | IP del computador | 192.168.**0**.25 | "Dirección IPv4" |
   | Máscara | 255.255.255.0 | "Máscara de subred" |
   | Puerta de enlace | 192.168.**0**.1 | "Puerta de enlace predeterminada" |

4. **La red de la sede** son los tres primeros números de la IP. En el ejemplo,
   la red es `192.168.0.x`, que se escribe **`192.168.0.0/24`**.

### 3.1 Elegir la IP para la cámara

La cámara necesita una IP **fija** de esa misma red, que no use nadie más.

1. Usar los mismos tres primeros números y como último número uno alto, por
   ejemplo **64** → `192.168.0.64`.
2. Comprobar que está libre: en el Símbolo del sistema escribir
   `ping 192.168.0.64`.
   - Si dice **"Tiempo de espera agotado"** o **"Host de destino inaccesible"**:
     está libre, se puede usar.
   - Si dice **"Respuesta desde 192.168.0.64"**: está ocupada; probar con 65, 66…
3. Recomendado: en la página del router, **reservar** esa IP o dejarla fuera
   del rango que el router reparte automáticamente (DHCP), para que nunca se la
   entregue a otro equipo.

### 3.2 Revisar que la red no choque con otras

**Importante:** la red de la sede **no puede ser igual** a la de otra sede que
ya esté conectada al sistema, ni a estas redes que usa el servidor:

- `172.31.x.x`
- `172.17.x.x`, `172.18.x.x`, `172.19.x.x`
- `100.x.x.x` (la usa Tailscale)

Hoy ya está en uso la red **`192.168.100.0/24`** (sede original). Si la sede
nueva también usa `192.168.100.x`, **avisar al administrador antes de seguir**:
habrá que cambiar el rango del router de la sede o desconectar la otra sede.

---

## 4. Encontrar la cámara con SADP

SADP es el programa oficial de Hikvision para encontrar cámaras en la red,
aunque tengan una IP de otra red.

1. Descargar SADP desde la página de Hikvision
   (buscar **"Hikvision SADP tool download"**; es gratis) e instalarlo en el
   computador puente.
2. Abrir SADP. En unos segundos muestra la lista de equipos Hikvision.
3. Buscar la fila con el modelo **DS-2CD1643G2-LIZU** y anotar:
   - **Status:** `Active` (activa) o `Inactive` (sin activar).
   - **IPv4 Address:** la IP que tiene ahora.
   - **Serial No.** (número de serie).

> **¿No aparece en SADP?**
> - Revisar la sección 2 (luces del puerto, corriente).
> - Desactivar por un momento cualquier VPN del computador.
> - Presionar **Refresh**.
> - Probar con el cable de la cámara conectado al mismo switch que el computador.

### 4.1 Si la cámara viene de otra sede y no se sabe la contraseña

Hay que devolverla a fábrica:

1. Con la cámara encendida, ubicar el botón **RESET** (debajo de la tapa
   donde va la tarjeta de memoria).
2. Mantenerlo presionado **15 segundos** y soltarlo.
3. Esperar 2 minutos y presionar **Refresh** en SADP. Debe salir como
   **Inactive**, normalmente con la IP de fábrica `192.168.1.64`.

---

## 5. Activar la cámara y ponerle la IP fija

### 5.1 Activar (solo si sale "Inactive")

1. En SADP, marcar la casilla de la cámara.
2. En el panel de la derecha ("Activate the Device") escribir una
   **contraseña nueva** dos veces:
   - De 8 a 16 caracteres.
   - Con mayúsculas, minúsculas, números y algún símbolo.
   - Que no contenga la palabra "admin".
   - Evitar los caracteres `@ : / ? #` (dan problemas en la dirección del video).
3. Presionar **Activate**.
4. **Guardar la contraseña en un lugar seguro.** Si se pierde, hay que
   resetear la cámara (sección 4.1).

### 5.2 Ponerle la IP fija

1. En SADP, marcar la cámara.
2. En el panel "Modify Network Parameters":
   - **Enable DHCP:** desmarcado.
   - **IPv4 Address:** la IP elegida en el paso 3.1 (ej. `192.168.0.64`).
   - **IPv4 Subnet Mask:** `255.255.255.0` (o la que salió en `ipconfig`).
   - **IPv4 Gateway:** la puerta de enlace del paso 3 (ej. `192.168.0.1`).
   - **IPv4 DNS:** la misma puerta de enlace (ej. `192.168.0.1`).
   - **Port:** dejar `8000`. **HTTP Port:** dejar `80`.
3. Escribir la **contraseña de admin** abajo, en "Administrator Password".
4. Presionar **Modify**. Esperar a que diga que se modificó.
5. Presionar **Refresh** y confirmar que ahora sale con la IP nueva.

---

## 6. Ajustar la cámara desde el navegador

1. En el computador puente, abrir Chrome o Edge y entrar a
   `http://IP_DE_LA_CAMARA` (ej. `http://192.168.0.64`).
2. Entrar con usuario **`admin`** y la contraseña.
3. Si el idioma está en inglés, se puede cambiar arriba a la derecha.

> Los nombres de los menús pueden variar un poco según la versión. Abajo se
> indica el nombre en español y entre paréntesis el nombre en inglés.

### 6.1 Fecha, hora y zona horaria

La cámara viene de fábrica con la zona horaria de China. Hay que cambiarla
para que la hora de las fotos sea correcta.

1. Ir a **Configuración → Sistema → Configuración del sistema → Hora**
   (Configuration → System → System Settings → Time Settings).
2. **Zona horaria:** `(GMT-04:00) Caracas` (o la que corresponda a la sede).
3. Marcar **NTP** con servidor `pool.ntp.org`, intervalo 60 minutos. Si la
   cámara no tiene salida a internet, usar **"Sincronizar con la hora del
   PC"** (Sync. with computer time).
4. **Guardar.**

### 6.2 Video (para que se lean bien las placas y no se trabe)

1. Ir a **Configuración → Vídeo/Audio → Vídeo** (Video/Audio → Video).
2. Con **Tipo de stream: Stream principal** (Main Stream), poner:

   | Opción | Valor |
   |---|---|
   | Resolución | `2560*1440` |
   | Tipo de tasa de bits (Bitrate Type) | Variable |
   | Calidad de vídeo | Alta (Higher) |
   | Velocidad de fotogramas (Frame Rate) | `15` |
   | Tasa de bits máx. (Max. Bitrate) | `4096` Kbps |
   | Codificación de vídeo (Video Encoding) | **H.264** |
   | H.264+ / H.265+ / Smart codec | **Desactivado** |
   | Intervalo I-Frame | `30` |

3. **Guardar.**

> ¿Por qué 4096 Kbps? Porque el video viaja por el internet de la sede. Con
> 4 Mbps de video se necesitan unos 5 Mbps de subida. Si la sede tiene menos,
> bajar a `2048` Kbps y avisar al administrador.

### 6.3 Crear un usuario solo para el sistema

Para no guardar la contraseña de `admin` en el servidor:

1. Ir a **Configuración → Sistema → Gestión de usuarios**
   (System → User Management) → **Agregar** (Add).
2. **Nombre de usuario:** `placas`.
3. **Nivel:** **Usuario** (User). **No** "Operador" ni "Administrador".
4. **Contraseña:** una distinta a la de admin, con las mismas reglas del 5.1
   (sin `@ : / ? #`).
5. En permisos, dejar marcado **solo "Vista en vivo remota"**
   (Remote: Live View). Desmarcar todo lo demás.
6. Escribir la contraseña de admin para confirmar y **Aceptar**.

### 6.4 Revisar que RTSP esté encendido

Viene encendido de fábrica; solo comprobar:

1. **Configuración → Red → Configuración básica → Puerto** (Network → Basic
   Settings → Port).
2. **Puerto RTSP:** `554`. Si dice otro número, anotarlo en la hoja de datos.

### 6.5 Luz (noche)

1. **Configuración → Imagen → Configuración de visualización → Luz
   suplementaria** (Image → Display Settings → Supplement Light).
2. Recomendado para placas: **Modo IR** (luz infrarroja). La luz blanca puede
   encandilar la placa (las placas son reflectivas) y molestar a los
   conductores.

---

## 7. Ubicar y apuntar la cámara

La lectura de placas depende mucho de cómo se ve la placa en la imagen.

1. **Distancia y zoom:** la placa debe verse **grande**. Regla práctica: el
   ancho de la placa debe ocupar **al menos 1/18 del ancho de la imagen**
   (unos 140 píxeles de 2560). Mejor si ocupa 1/10.
   - Esta cámara tiene **zoom motorizado**: en **Vista en vivo** (Live View)
     usar los botones de **zoom +/–** y luego **enfoque** (o "Enfoque
     automático" / "One-touch focus").
2. **Ángulo:** la cámara debe ver la placa **lo más de frente posible**.
   Máximo unos 30° de lado y 30° hacia abajo.
3. **Altura:** entre 1,5 y 3 metros.
4. **Punto de lectura:** apuntar donde el carro **baja la velocidad o se
   detiene** (frente a la barrera, portón o caseta).
5. **Evitar:** sol directo de frente a la cámara, luces de los carros
   apuntando al lente, ramas o letreros que tapen la placa.
6. **Comprobar:** pasar o estacionar un carro en el punto de lectura, tomar
   una captura desde Vista en vivo (botón de cámara fotográfica) y verificar
   que la placa se lee con claridad a simple vista. **Hacerlo también de
   noche.**

---

## 8. Instalar Tailscale en el computador puente

### 8.1 Windows (recomendado)

**a) Evitar que el computador se apague o se suspenda**

1. **Configuración → Sistema → Inicio/apagado y suspensión** (en Windows 11:
   **Sistema → Energía**).
2. **"Cuando está enchufado, suspender después de":** **Nunca**.
3. **"Apagar la pantalla":** puede quedar en 10 minutos (eso no afecta).
4. En **Panel de control → Opciones de energía → Elegir el comportamiento
   del botón de inicio/apagado**: desactivar **"Inicio rápido"**.
5. Si es posible, en la BIOS activar **"Restore on AC Power Loss" → Power
   On**, para que el PC encienda solo después de un corte de luz.

**b) Instalar Tailscale**

1. Descargar desde **https://tailscale.com/download/windows** e instalar
   (siguiente, siguiente, finalizar).
2. **No** iniciar sesión con la ventana que aparece; se hace con la clave en el
   paso c.

**c) Conectar el puente con la clave del administrador**

1. Abrir el menú Inicio, escribir **PowerShell**, clic derecho →
   **Ejecutar como administrador**.
2. Pegar este comando, cambiando la clave y la red de la sede
   (sección 3):

   ```powershell
   & "C:\Program Files\Tailscale\tailscale.exe" up --auth-key=tskey-auth-XXXXXXXX --advertise-routes=192.168.0.0/24 --unattended --hostname=puente-NOMBRE-SEDE
   ```

   - `--auth-key=` → la clave que dio el administrador.
   - `--advertise-routes=` → la red de la sede terminada en `.0/24`.
   - `--unattended` → que siga funcionando aunque nadie haya iniciado sesión
     en Windows.
   - `--hostname=` → un nombre fácil, sin espacios ni tildes
     (ej. `puente-sede-valencia`).
3. Si no muestra error, quedó conectado. Comprobar con:

   ```powershell
   & "C:\Program Files\Tailscale\tailscale.exe" status
   ```

   Debe aparecer el puente y **`servidor-placas`** en la lista.

**d) Avisar al administrador** que el puente está listo (y enviar la hoja de
datos de la sección 13). Él tiene que **aprobar la red** (Parte B, paso 10).

> Si Windows pregunta por el **Firewall** de Tailscale, elegir **Permitir**.
> Si hay un antivirus corporativo, pedir que permitan `tailscale.exe` y
> `tailscaled.exe`.

### 8.2 Alternativa: Raspberry Pi o mini PC con Linux

Útil si no hay un Windows que pueda quedar encendido siempre. Conectarlo por
cable al router o switch de la cámara. En una terminal:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
sudo tailscale up --auth-key=tskey-auth-XXXXXXXX --advertise-routes=192.168.0.0/24 --hostname=puente-NOMBRE-SEDE
tailscale status
```

Tailscale arranca solo cada vez que el equipo se enciende.

---

## 9. Prueba en la sede (antes de avisar)

### 9.1 Ver el video con VLC

1. Instalar VLC desde **https://www.videolan.org**.
2. **Medio → Abrir ubicación de red** y escribir:

   ```
   rtsp://placas:CONTRASEÑA@192.168.0.64:554/Streaming/Channels/101
   ```

   (con la contraseña del usuario `placas` y la IP de la cámara).
3. Debe verse el video en vivo con la fecha y hora correctas.

| Si pasa esto | Causa probable |
|---|---|
| Pide usuario y contraseña o dice "no se puede abrir" | Contraseña equivocada, o el usuario `placas` no tiene "Vista en vivo remota". |
| No conecta | IP equivocada, cámara apagada o RTSP en otro puerto. |
| Se ve pero muy entrecortado | Red local saturada o cable defectuoso. |

### 9.2 Lista final de la sede

- [ ] La cámara tiene IP fija y responde en el navegador.
- [ ] Fecha, hora y zona horaria correctas.
- [ ] Video en H.264, 15 fps, 4096 Kbps.
- [ ] Usuario `placas` creado, solo con Vista en vivo.
- [ ] VLC muestra el video con el usuario `placas`.
- [ ] La placa de un carro se ve clara de día y de noche.
- [ ] El PC puente no se suspende y está conectado por cable.
- [ ] `tailscale status` muestra `servidor-placas`.
- [ ] Hoja de datos (sección 13) enviada al administrador.

---

# PARTE B – Administrador del sistema

## 10. Antes y después de la instalación en la sede

### 10.1 Antes: generar la clave para el puente

1. Entrar a **https://login.tailscale.com/admin/settings/keys**.
2. **Generate auth key…**
   - **Reusable:** no.
   - **Expiration:** 7 días (lo que dure la instalación).
   - **Ephemeral:** **no** (si es efímera, el puente desaparece al apagarse).
3. Copiar la clave (`tskey-auth-…`) y enviarla a la persona de la sede por un
   medio privado. Se usa una sola vez.

### 10.2 Después: aprobar la red de la sede

1. Entrar a **https://login.tailscale.com/admin/machines**.
2. Buscar el puente (`puente-NOMBRE-SEDE`). Tendrá la etiqueta **Subnets** con
   un aviso.
3. Menú **⋯ → Edit route settings…** → marcar la red (ej. `192.168.0.0/24`)
   → **Save**.
4. En el mismo menú **⋯ → Disable key expiry**. Hacer lo mismo con
   **`servidor-placas`**. Si no, Tailscale los desconecta solos a los 180 días.

### 10.3 Si la cámara se mudó de la sede original

La sede original anunciaba `192.168.100.0/24` desde el Mac. Si la cámara ya no
está allí, quitar esa ruta para que no queden rutas viejas:

- En el Mac: `tailscale set --advertise-routes=`
- En el panel de Tailscale: desmarcar la ruta del Mac.

---

## 11. Configurar el servidor

Conectarse al servidor:

```bash
ssh ubuntu@32.202.128.172
cd ~/control-placas
```

### 11.1 Comprobar que el servidor llega a la cámara

```bash
ip route show table 52 | grep 192.168      # debe salir la red de la sede por tailscale0
nc -zv -w 5 192.168.0.64 554               # debe decir "succeeded"
```

Si `nc` falla:
- Revisar que la ruta esté aprobada (10.2) y que el puente aparezca
  **conectado** en el panel de Tailscale.
- En el servidor: `tailscale ping puente-NOMBRE-SEDE`.
- En el servidor debe estar activo "aceptar rutas":
  `sudo tailscale set --accept-routes`.

### 11.2 Probar el video desde el contenedor

```bash
sudo docker exec -e OPENCV_FFMPEG_CAPTURE_OPTIONS="rtsp_transport;tcp" control-placas-camara-1 \
  python -c "import cv2; c=cv2.VideoCapture('rtsp://placas:CLAVE@192.168.0.64:554/Streaming/Channels/101'); ok,f=c.read(); print(ok, f.shape if ok else '')"
```

Debe imprimir `True (1440, 2560, 3)`.

### 11.3 Poner la cámara en el sistema

1. Respaldar el archivo de configuración:

   ```bash
   cp -p .env .env.bak-$(date +%Y%m%d-%H%M)
   ```

2. Editar `.env` (`nano .env`) y dejar:

   ```
   CAMARA_URL=rtsp://placas:CLAVE@192.168.0.64:554/Streaming/Channels/101
   CAMARA_NOMBRE=entrada-NOMBRE-SEDE
   REPETIR_VIDEO=0
   ```

   `CAMARA_NOMBRE` es el nombre que aparece en el registro de accesos.

3. Proteger el archivo y reiniciar solo el servicio de la cámara:

   ```bash
   chmod 600 .env
   sudo docker compose up -d camara
   ```

4. Revisar:

   ```bash
   sudo docker compose logs -f camara
   ```

   Debe decir **"Cámara conectada."** y, cuando pase un carro, una línea con
   la placa. En la página web, pestaña **En vivo**, la cámara debe salir
   **🟢 conectada**.

> El sistema hoy maneja **una cámara** (`CAMARA_URL`). Para tener varias sedes
> al mismo tiempo hace falta agregar un servicio `camara` por sede en
> `docker-compose.yml`.

---

## 12. Problemas frecuentes

| Síntoma | Qué revisar |
|---|---|
| En vivo dice **🔴 sin señal** | ¿El PC puente está encendido y con internet? ¿Se suspendió? En el panel de Tailscale, ¿el puente sale conectado? |
| Logs: **"No se pudo abrir la cámara"** | Usuario o contraseña en `CAMARA_URL`; que la cámara siga en la misma IP; probar con VLC en la sede. |
| Logs: **"Se perdió la señal. Reconectando..."** muy seguido | Internet de subida de la sede inestable o insuficiente: bajar la tasa de bits a 2048 Kbps o los fps a 10. |
| Se ve el video pero **no lee placas** | La placa sale muy pequeña o borrosa: más zoom, enfocar, revisar el ángulo (sección 7). De noche: modo IR. |
| La hora de las fotos está mal | Zona horaria de la cámara (6.1). |
| Después de un corte de luz no vuelve | El PC puente no encendió solo (BIOS, 8.1 a) o Windows pidió actualizar. |
| La cámara **cambió de IP** | Se usó DHCP o alguien la reseteó. Repetir sección 5.2 y actualizar `CAMARA_URL`. |
| Dos sedes con la **misma red** | Las rutas chocan; cambiar el rango de una de las sedes (3.2). |

---

## 13. Hoja de datos (la persona de la sede la llena y la envía)

```
Sede / ubicación:
Persona de contacto y teléfono:

Red de la sede (ej. 192.168.0.0/24):
Puerta de enlace (ej. 192.168.0.1):
IP fija de la cámara:
Puerto RTSP (normalmente 554):
Número de serie de la cámara (SADP):

Usuario para el sistema: placas
Contraseña del usuario placas:  (enviar por un medio privado, NO por correo abierto)

Nombre del computador puente en Tailscale:
Sistema del puente (Windows / Raspberry Pi / otro):
Velocidad de subida medida (Mbps):

¿Se probó con VLC? (sí/no):
¿Se probó la lectura de noche? (sí/no):
```

La contraseña de `admin` **no** se envía: la guarda el responsable de la sede.
