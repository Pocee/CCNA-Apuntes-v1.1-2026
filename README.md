# Apuntes CCNA 200-301

_Guía de estudio completa — Examen 200-301_

---

## 1.0 Network Fundamentals

### Modelos de Referencia: TCP/IP y OSI

#### ¿Por qué existen los Modelos en Capas?

Los dispositivos de red hacen muchos trabajos distintos a la vez: transmitir señales físicas, entregar tramas dentro de una LAN, enrutar entre redes, mantener conversaciones extremo a extremo, y ejecutar aplicaciones. Un modelo en capas agrupa estos trabajos relacionados en "capas", donde cada capa tiene un rol específico, usa los servicios de la capa de abajo, y ofrece servicios a la capa de arriba.

**Protocolo:** conjunto de reglas que define cómo se debe comunicar la información entre dispositivos — el "idioma" que hablan los dispositivos.

**Estándar:** especificación acordada de cómo debe funcionar un protocolo/tecnología, para que dispositivos de distintos fabricantes puedan interoperar.

#### Organismos de Estandarización

| Organismo | Nombre Completo | Qué define |
| --- | --- | --- |
| IEEE | Institute of Electrical and Electronics Engineers | Ethernet (802.3), Wi-Fi (802.11) |
| IETF | Internet Engineering Task Force | TCP, IP, UDP, HTTP, DNS... (documentos RFC) |

> ℹ️ **Contexto histórico:** ARPANET (1969, financiada por ARPA, EE.UU.) usaba originalmente el protocolo NCP. En 1974, Vint Cerf y Bob Kahn desarrollaron TCP, que más tarde se dividió en TCP e IP → juntos forman "TCP/IP". ARPANET migró completamente a TCP/IP el 1 de enero de 1983. El modelo OSI (7 capas) lo desarrolló la ISO con intención de sustituir a TCP/IP, pero llegó demasiado tarde y resultó demasiado complejo — TCP/IP "ganó" en el mundo real, pero OSI sobrevive como modelo de referencia y enseñanza.

#### Modelo TCP/IP (5 capas) — el que se usa en la práctica

| Capa | Nombre (TCP/IP) | Equivalente OSI | Función clave / Qué usa |
| --- | --- | --- | --- |
| 5 | Aplicación | Aplicación(7)+Presentación(6)+Sesión(5) | Formatea, envía e interpreta datos de la app. HTTP, FTP, DNS, DHCP... |
| 4 | Transporte | Transporte | Comunicación extremo a extremo entre procesos. Puertos (TCP/UDP) |
| 3 | Internet | Red (Network) | Comunicación extremo a extremo entre hosts, a través de varias redes. IPs y routers |
| 2 | Red Local | Enlace de Datos | Entrega salto a salto dentro de una LAN. MACs y switches |
| 1 | Física | Física | Envía bits como señales eléctricas, ópticas o de radio |

En el modelo TCP/IP "real" de 5 capas, las capas 5, 6 y 7 de OSI (Aplicación, Presentación, Sesión) se combinan en una sola: Aplicación. Por eso "Capa de Aplicación" y "Capa 7" se usan como sinónimos en la práctica, aunque estrictamente TCP/IP solo tiene 5 capas.

#### Modelo OSI (7 capas) — modelo de referencia académico

| Capa | Nombre | Ejemplo / Función |
| --- | --- | --- |
| 7 | Aplicación | HTTP, FTP, DNS, DHCP |
| 6 | Presentación | Formato de datos, cifrado, compresión (SSL/TLS) |
| 5 | Sesión | Establece, gestiona y termina sesiones entre apps |
| 4 | Transporte | TCP, UDP — puertos |
| 3 | Red | IP, ICMP — direcciones IP, routers |
| 2 | Enlace de Datos | Ethernet, Wi-Fi — MACs, switches |
| 1 | Física | Cables, señales, conectores, NICs |

Para el examen no hace falta memorizar OSI al detalle (capas 5 y 6 casi no se mencionan), pero sí identificar "Capa 2", "Capa 3", "Capa 4" y "Capa 7" en dispositivos y protocolos — un switch es "de Capa 2", un router es "de Capa 3".

#### Encapsulación y Desencapsulación (Repaso Ampliado)

**Encapsulación:** al bajar por la pila en el host que envía, cada capa añade su propia cabecera (y en Capa 2, también un trailer) con la información que necesita.

- Aplicación prepara los datos (ej. petición HTTP)
- Transporte añade su header (puertos) → Segmento (TCP) / Datagrama (UDP)
- Internet añade su header (IPs) → Paquete
- Red Local añade header + trailer (MACs + FCS) → Trama
- Física transmite los bits como señales sobre el medio
**Desencapsulación:** proceso inverso en el receptor — cada capa examina y quita su propia cabecera (y trailer) hasta llegar a la Capa de Aplicación.

| Capa | PDU | Notas |
| --- | --- | --- |
| Transporte (L4) | Segmento (TCP) / Datagrama (UDP) | L4PDU |
| Internet (L3) | Paquete | L3PDU — el más usado coloquialmente |
| Red Local (L2) | Trama (Frame) | L2PDU — lo único que viaja "por el cable" |

**Payload:** contenido de una PDU, es decir todo lo que va encapsulado DENTRO de esa capa (sin contar su propia cabecera/trailer). El payload de una trama es un paquete; el payload de un paquete es un segmento o datagrama.

#### Interacción entre Capas

**Adjacent-layer interaction** (capas adyacentes, mismo dispositivo): cada capa presta un servicio a la de arriba y depende de la de abajo. **Same-layer interaction** (misma capa, dispositivos distintos): la Capa de Aplicación de un host "habla" conceptualmente con la del otro host, aunque el mensaje pase físicamente por todas las capas inferiores y dispositivos intermedios.

Por qué importa la separación en capas: es modular — se pueden cambiar los protocolos de una capa sin afectar a las demás (ej. pasar de Ethernet a Wi-Fi sin que Capas 3-5 se enteren).

#### Comparativa Rápida: ¿Qué "ve" cada dispositivo?

| Dispositivo | Capa principal | Qué mira para decidir |
| --- | --- | --- |
| Hub | Capa 1 | Nada — solo repite señal eléctrica |
| Switch (L2) | Capa 2 | Direcciones MAC |
| Router | Capa 3 | Direcciones IP |
| Firewall / L3-L4 | Capa 3-4 (o superior) | IPs, puertos, a veces contenido de app |

**Mini-Quiz de Repaso**

**1. ¿Cuántas capas tiene el modelo TCP/IP "real"?**
→ 5 (Física, Red Local, Internet, Transporte, Aplicación).

**2. ¿Por qué a la Capa de Aplicación de TCP/IP se le suele llamar "Capa 7"?**
→ Porque en OSI de 7 capas, Aplicación es la número 7 (aunque en TCP/IP engloba también Presentación y Sesión).

**3. ¿Nombre de la PDU de Capa 3? ¿Y de Capa 2?**
→ Capa 3: Paquete. Capa 2: Trama.

**4. Un switch reenvía una trama según la MAC de destino. ¿En qué capa opera?**
→ Capa 2.

**5. ¿Diferencia entre "adjacent-layer" y "same-layer interaction"?**
→ Adjacent-layer: cómo interactúan las capas dentro de un mismo dispositivo. Same-layer: cómo "se comunican" conceptualmente las mismas capas entre origen y destino.

### Tipos de Dispositivos de Red, Intro a la CLI y Seguridad Básica

#### Tipos de Dispositivos de Red (Fundamentos)

| Dispositivo | Función | Característica clave |
| --- | --- | --- |
| Switch | Conecta muchos hosts finales dentro de una misma LAN | Muchas interfaces (24-48+); reenvía tramas por MAC (Capa 2) |
| Router | Conecta redes DISTINTAS entre sí | Pocas interfaces; reenvía paquetes por IP (Capa 3) |
| Firewall | Controla y filtra el tráfico según reglas de seguridad | Puede colocarse "fuera" o "dentro" de la red |
| Servidor | Provee una función/servicio a otros (clientes) | Hardware dedicado o cualquier PC actuando como tal |
| Cliente | Accede a un servicio ofrecido por un servidor | Laptop, smartphone, PC — cualquier endpoint |

**Cliente vs Servidor:** es un ROL, no un tipo de hardware fijo — el mismo dispositivo puede ser cliente en una transacción y servidor en otra. Servidores y clientes juntos se conocen como **end hosts** o **endpoints**.

**Firewall de host vs de red:** un firewall de RED es hardware dedicado que filtra tráfico ENTRE redes (lo que estudia el CCNA). Un firewall de HOST es software en un único equipo (ej. firewall de Windows) — capa adicional, no sustituye al de red.

**NGFW (Next-Generation Firewall):** combina filtrado tradicional con funciones avanzadas (ej. IPS). Ejemplos Cisco: ASA y Firepower.

> ℹ️ Regla de oro de examen: "Conectar 30 PCs" → Switch. "Conectar dos redes/dar salida a Internet" → Router. "Filtrar qué tráfico entra/sale" → Firewall. "Impresora/PC pidiendo o sirviendo un archivo" → end hosts, no infraestructura.

#### Introducción a la CLI (Command-Line Interface)

Cisco IOS es el sistema operativo de los dispositivos Cisco — equivalente a Windows en un PC (no confundir con el iOS de Apple). La CLI es la interfaz de texto/comandos para configurarlos; existe también GUI (ej. Cisco ASDM), pero la mayoría de ingenieros prefiere la CLI, y es lo que examina el CCNA.

#### Conexión Física: el Puerto de Consola

La primera conexión a un dispositivo se hace por el **puerto de consola** (RJ45 o USB mini-B). Cable necesario: un **rollover cable** (no confundir con crossover Ethernet) — invierte completamente el orden de los pines (1↔8, 2↔7...). Se necesita adaptador RJ45-a-USB o RJ45-a-DB9, y software emulador de terminal (ej. PuTTY) en modo "Serial".

| Parámetro | Valor por defecto |
| --- | --- |
| Velocidad (baud rate) | 9600 bps |
| Data bits | 8 |
| Stop bits | 1 |
| Paridad | Ninguna |
| Control de flujo | Ninguno |

#### Los 3 Modos Principales de la CLI

| Modo | Símbolo | Qué permite | Comando para entrar |
| --- | --- | --- | --- |
| User EXEC | Router> | Muy limitado — solo ver info básica, nada modificable | Por defecto al conectar |
| Privileged EXEC | Router# | Acceso completo de visualización, reiniciar, guardar | enable |
| Global Configuration | Router(config)# | Cambios reales a la configuración | configure terminal |

#### Ayuda Contextual y Atajos de la CLI

- **?** muestra comandos/opciones disponibles. Sin espacio antes: completa la palabra. Con espacio: muestra las siguientes opciones.
- **Tab:** autocompleta el comando si es inequívoco.
- Se puede escribir la abreviatura MÍNIMA inequívoca (ej. `en` para enable). Si es ambigua (ej. `e`), responde "Ambiguous command".
- **do:** ejecuta un comando de Privileged EXEC desde un modo de configuración inferior sin salir de él.
- **no** delante de un comando: cancela/elimina esa configuración (ej. `no shutdown` activa una interfaz).

#### Running-config vs Startup-config

| Archivo | Qué es |
| --- | --- |
| running-config | Configuración ACTIVA (en RAM). Se pierde si se reinicia sin guardar. |
| startup-config | Configuración que se carga al REINICIAR (guardada en NVRAM). |

3 comandos equivalentes para guardar running-config → startup-config:

```
write
write memory
copy running-config startup-config
```

#### Seguridad Básica de Dispositivo

```
hostname R1
```

**enable password vs enable secret:**

| Comando | Cifrado | Seguridad |
| --- | --- | --- |
| enable password | Ninguno por defecto (texto plano); con service password-encryption, tipo 7 (débil) | Baja |
| enable secret | Siempre cifrado (MD5, tipo 5) | Alta — RECOMENDADO |

```
enable password CCNA   ! Texto plano — evitar en producción
enable secret Cisco    ! SIEMPRE cifrado (MD5) — usar este método
```

> ⚠️ Regla de precedencia: si ambos están configurados, SOLO el **enable secret** es válido — el enable password queda completamente ignorado.

**service password-encryption:** cifra (algoritmo propietario débil, tipo 7) TODAS las contraseñas en texto plano de la config, incluyendo enable password y líneas vty/consola. NO afecta al enable secret (siempre MD5). Si se desactiva, las contraseñas YA cifradas no se descifran — solo las nuevas quedarán en texto plano.

```
username jeremy secret ccna
! Usar SECRET (no PASSWORD): password guarda texto plano incluso con
! service password-encryption activo; secret siempre cifra fuerte.
```

#### Seguridad de la Línea de Consola

```
line console 0
 password ccna   ! Contraseña específica de la línea
 login           ! Obligatorio: exige la contraseña de arriba

! Alternativa más robusta — exigir usuario+contraseña de las cuentas:
line console 0
 login local
 exec-timeout 5 0        ! Cierra sesión tras 5 min 30 s de inactividad
 logging synchronous     ! Evita que logs corten la línea que escribes
```

Solo existe UNA línea de consola (line console 0) — una sola persona puede conectarse físicamente a la vez.

```
show running-config   ! Ver config activa (o "do show run" en config mode)
show startup-config   ! Ver config que se carga al reiniciar
```

#### Checklist — Buenas Prácticas de Seguridad Básica

- Configurar hostname descriptivo (nunca dejar "Router" o "Switch" por defecto).
- Usar enable secret (nunca solo enable password).
- Usar username ... secret ... (nunca password).
- Activar service password-encryption como capa adicional.
- Configurar login local + exec-timeout en consola y VTY.
- Guardar siempre la configuración (write / copy running-config startup-config).

**Mini-Quiz de Repaso**

**1. Configuras enable password CCNA y enable secret Cisco. ¿Cuál se usa?**
→ Solo Cisco (enable secret) — el enable password queda invalidado.

**2. ¿Afecta service password-encryption al enable secret?**
→ No. El enable secret siempre está cifrado con MD5, sin importar este comando.

**3. ¿Qué comando exige usuario Y contraseña por consola en vez de solo contraseña de línea?**
→ login local.

**4. ¿Diferencia entre running-config y startup-config?**
→ running-config: activa en RAM (se pierde al reiniciar si no se guarda). startup-config: se carga automáticamente al reiniciar.

**5. Escribes "e" en User EXEC y responde "Ambiguous command". ¿Por qué?**
→ Hay más de un comando que empieza por "e" en ese modo (enable y exit).

### Arquitecturas LAN

Se refiere a cómo se conectan los dispositivos dentro de un campus o edificio.

#### Topologías Básicas

- **Estrella (Star):**Varios dispositivos conectados a uno central (PC a SW)
- **Full Mesh:**Cada dispositivo está conectado a todos los demás (redundante y caro)
- **Malla Parcial (Partial Mesh):**Algunos dispositivos conectados entre sí, pero no todos

#### Diseño Tradicional Campus

**2 Capas (Collapsed Core)**→ Consta de Acceso y Distribución:

- **Capa de acceso:**Donde se conectan los usuarios finales (PCs, teléfonos, APs). Aquí se aplica seguridad (Port Security, DAI, DHCP Snooping), QoS y PoE.
- **Capa de distribución:**Agrega las conexiones de acceso. Límite entre L2 y L3. Ejecuta OSPF y STP.
**3 Capas**(añade Capa Core/Núcleo a las dos anteriores):

- **Capa Core:**Su único objetivo es el transporte rápido. No se hacen tareas intensivas CPU (nada de seguridad, QoS o STP). Todo es L3. Conecta las distintas capas de distribución.

#### Spine-Leaf (Data Center)

Diseñado para el tráfico Este-Oeste (servidor a servidor), muy común en la virtualización.

**Reglas:**Cada switch Leaf se conecta a todos los switches Spine. No hay conexiones Leaf-to-Leaf ni

Spine-to-Spine.

**Ventajas:**Latencia consistente (todos los servidores están a los mismos "saltos") y fácil escalado.

#### SOHO (Small Office / Home Office)

Redes domésticas o oficinas muy pequeñas. Usan dispositivo Único (router inalámbrico) que hace de router, switch, firewall y AP.

### Interfaces y Cables

- **RJ45:**Conector de cable para Ethernet
- **SFP:**Puerto para Fibra Óptica

#### Estándares Ethernet

| Nombre | Velocidad | Cable | Dist. Máx. |
| --- | --- | --- | --- |
| 10BASE-T | 10 Mbps | UTP (2 pares) | 100 m |
| 100BASE-TX | 100 Mbps | UTP (2 pares) | 100 m |
| 1000BASE-T | 1 Gbps | UTP (4 pares) | 100 m |
| 10GBASE-T | 10 Gbps | UTP (4 pares) | 100 m |

#### Cable UTP (Unshielded Twisted Pair)

- **Straight-through (directo):**PC ↔ Switch / Router ↔ Switch
- **Crossover (cruzado):**SW ↔ SW / RT ↔ RT / PC ↔ PC
- **Auto-MDIX:**Detecta automáticamente y ajusta.

#### Fibra Óptica

| Tipo | Núcleo | Distancia | Coste |
| --- | --- | --- | --- |
| Multimodo | Ancho | hasta 550 m | Barato |
| Monomodo | Estrecho | 10-30 km | Caro |

### Encapsulación (Datos van hacia abajo)

| Capa | Añade | Resultado |
| --- | --- | --- |
| Transporte (4) | Cabecera TCP/UDP | Segmento (TCP) o Datagrama (UDP) |
| Red (3) | Cabecera IP | Paquete |
| Enlace (2) | Cabecera + Trailer Ethernet | Trama |
| Física (1) | Convierte a Señales | Bits |

En la desencapsulación se eliminan las cabeceras capa por capa hasta aplicación (host).

#### PDU (Protocol Data Unit)

| Capa | PDU |
| --- | --- |
| Transporte | Segmento (TCP) / Datagrama (UDP) |
| Red | Paquete |
| Enlace | Trama |

### Header IPv4 (L3)

Se encapsula dentro de la Trama Ethernet.

#### Campos del Header Importantes

| Campo | Tamaño | Función |
| --- | --- | --- |
| Version | 4 bits | Siempre "4" (IPv4) |
| IHL | 4 bits | Longitud del encabezado en palabras de 4 bytes (Mínimo 5) |
| DSCP | 6 bits | Calidad del servicio (QoS) |
| ECN | 2 bits | Notificación congestión |
| Total Length | 16 bits | Longitud total del paquete (encabezado + datos), máx. 65535 |
| Identification | 16 bits | Identifica fragmentos del mismo paquete |
| Flags | 3 bits | Control Fragmentación. DF: Don't Fragment; MF: More Fragments |
| Fragment Offset | 13 bits | Posición del fragmento dentro del paquete original |
| TTL | 8 bits | Número de saltos. Se decrementa en cada router. Si llega a 0, router descarta el paquete "Time Exceeded" |
| Protocol | 8 bits | Protocolo encapsulado. TCP=6, UDP=17, ICMP=1, OSPF=89 |
| Header Checksum | 16 bits | Verifica errores en el encabezado |
| Source IP | 32 bits | Dirección IP origen |
| Destination | 32 bits | Dirección IP destino |
| Options | Variable | Opciones (rara vez usado), máximo 40 bytes |

#### Recordar Protocolos y sus Números

| Protocolo | Número |
| --- | --- |
| ICMP | 1 |
| TCP | 6 |
| UDP | 17 |
| OSPF | 89 |

#### Time to Live (TTL)

- Valor recomendado por defecto: 64
- Cada router que recibe el paquete reduce TTL −1
- Si llega a "0" → Router descarta paquete "Time Exceeded"

#### Fragmentación

- Ocurre cuando el paquete > MTU (1500 bytes). Router fragmenta el paquete en partes más pequeñas.
- Campo Flags en el Header:
```
        DF (Don't Fragment) → Valor 1 → Router no puede fragmentar (si es grande, lo
```

    - descarta)
```
        MF (More Fragments) → Valor 1 → En todos los fragmentos excepto en el último
```

### Subnetting y VLSM

#### Repaso: Direcciones IPv4, Clases y CIDR

Antes de subnetear hay que tener claro el concepto de "prestar bits" (borrowing) del host al network. Una IPv4 es de 32 bits, dividida en 4 octetos de 8 bits, escrita en decimal punteado. El prefijo (ej. /24) indica cuántos bits, de izquierda a derecha, forman la porción de RED — el resto son bits de HOST.

| Clase | Primeros bits | Rango 1er octeto | Prefijo por defecto | Máscara por defecto |
| --- | --- | --- | --- | --- |
| A | 0 | 0 – 127 | /8 | 255.0.0.0 |
| B | 10 | 128 – 191 | /16 | 255.255.0.0 |
| C | 110 | 192 – 223 | /24 | 255.255.255.0 |
| D (Multicast) | 1110 | 224 – 239 | N/A | N/A |
| E (Experimental) | 1111 | 240 – 255 | N/A | N/A |

Solo A, B y C se pueden asignar como direcciones IP de host. El rango 127.0.0.0/8 está reservado para loopback, por eso el rango "usable" de Clase A se suele considerar 1-126.

#### Cálculo del Número de Hosts

**Hosts usables = 2^N − 2**, donde N = bits de host. Se resta 2 porque la primera dirección (host todo 0) es la de RED y la última (host todo 1) es la de BROADCAST — ninguna asignable.

| Dirección | Host bits | Uso |
| --- | --- | --- |
| Dirección de Red | Todos a 0 | Identifica la subred (no asignable) |
| Primera usable | Red + 1 | Primera IP asignable a un host |
| Última usable | Broadcast − 1 | Última IP asignable a un host |
| Broadcast | Todos a 1 | Envía a TODOS los hosts de la subred (no asignable) |

#### CIDR (Classless Inter-Domain Routing)

El sistema classful (A/B/C fijos) desperdiciaba direcciones: un enlace punto a punto solo necesita 2 IPs, pero una red Clase C completa (/24 = 256) desperdicia 252. CIDR (IETF, 1993) elimina la obligación de /8, /16 o /24 según la clase, permitiendo prefijos arbitrarios para ajustar el tamaño exacto — "classless". Las redes resultantes se llaman **subredes (subnets)**.

#### Casos Especiales: /31 y /32

| Prefijo | Host bits | Hosts usables (fórmula) | Uso real |
| --- | --- | --- | --- |
| /31 | 1 | 0 (según fórmula) | SÍ válido en enlaces P2P (RFC 3021): se asignan las 2 IPs directamente, sin red ni broadcast. Más eficiente que /30. |
| /32 | 0 | No aplica | Identifica un host específico: rutas estáticas, loopbacks. Nunca en una interfaz normal. |

En el examen, para un enlace P2P de 2 hosts la respuesta "segura" suele ser /30, aunque /31 es técnicamente correcto y más eficiente.

#### Tabla de Referencia — Subnetting de una Red Clase C

| Prefijo | Máscara | Bits prestados | Nº Subredes (2^x) | Host bits | Hosts usables |
| --- | --- | --- | --- | --- | --- |
| /24 | 255.255.255.0 | 0 | 1 | 8 | 254 |
| /25 | 255.255.255.128 | 1 | 2 | 7 | 126 |
| /26 | 255.255.255.192 | 2 | 4 | 6 | 62 |
| /27 | 255.255.255.224 | 3 | 8 | 5 | 30 |
| /28 | 255.255.255.240 | 4 | 16 | 4 | 14 |
| /29 | 255.255.255.248 | 5 | 32 | 3 | 6 |
| /30 | 255.255.255.252 | 6 | 64 | 2 | 2 |
| /31 | 255.255.255.254 | 7 | 128 | 1 | 0 (excepción P2P) |
| /32 | 255.255.255.255 | 8 | 256 | 0 | N/A |

Truco de memoria: por cada bit prestado, el número de subredes se DUPLICA (2, 4, 8, 16...) y el número de hosts por subred se DIVIDE A LA MITAD (254, 126, 62, 30...). Merece la pena memorizar esta tabla completa.

> ⚠️ El proceso de subnetear es EXACTAMENTE el mismo para Clase A, B o C. Solo cambia de qué octeto empiezas a "prestar" bits (una /16 puede prestar del 3º y 4º octeto; una /8 de los 3 últimos octetos).

#### Metodología Paso a Paso — Subnetting FLSM

"FLSM" (Fixed-Length Subnet Mask) = todas las subredes resultantes tienen el MISMO tamaño.

**Paso 1 — Bits a prestar:** para nº de SUBREDES → 2^X ≥ subredes requeridas. Para nº de HOSTS por subred → 2^N − 2 ≥ hosts requeridos. Si piden ambas cosas, calcula el prefijo mínimo de cada requisito y usa el que deje MÁS bits de host (el prefijo numéricamente más pequeño cumple ambos).

*Ejemplo:* 192.168.1.0/24, necesitas 4 subredes con ≥45 hosts cada una. 2² = 4 → prestar 2 bits → /26. Con /26 quedan 6 bits de host → 2⁶−2 = 62 usables ✅. Usar /26.

**Paso 2 — Calcular el "salto" (block size):** igual al valor del último bit prestado = 256 − valor del octeto de la máscara donde se hizo el préstamo.

*Ejemplo /26 (máscara .192):* 256−192=64 → salto de 64.

| Subred | Rango |
| --- | --- |
| 1 | 192.168.1.0/26 (.0 – .63) |
| 2 | 192.168.1.64/26 (.64 – .127) |
| 3 | 192.168.1.128/26 (.128 – .191) |
| 4 | 192.168.1.192/26 (.192 – .255) |

**Paso 3 — Broadcast de cada subred:** la dirección justo ANTES de que empiece la siguiente (network de la siguiente − 1), o poniendo todos los bits de host a 1.

#### Identificar la Subred de un Host

- Escribe la IP en binario.
- Identifica dónde termina la porción de red (según el prefijo).
- Pon TODOS los bits de host a 0.
- Convierte de vuelta a decimal → esa es la subred del host.
*Ejemplo:* ¿Subred de 192.168.5.57/27? /27 = 3 bits prestados. 57 = 0011 1001. Bits de red "001", resto a 0 → 0010 0000 = 32 → subred **192.168.5.32/27**. Para el broadcast: los bits de host a 1 en vez de a 0.

#### Subnetting de Redes Clase B y Clase A

El proceso es idéntico — solo cambia que hay más bits de host disponibles (16 en Clase B, 24 en Clase A), y se puede prestar bits que abarquen más de un octeto.

- *Clase B:* 172.16.0.0/16, necesitas 80 subredes → 2⁷=128 ≥ 80 → prestar 7 bits → /23
- *Clase B (cruzando octetos):* 172.22.0.0/16, 500 subredes → 2⁹=512 → prestar 9 bits → /25
- *Clase A:* 10.0.0.0/8, 2000 subredes → 2¹¹=2048 → prestar 11 bits → /19 → quedan 13 bits de host → 2¹³−2 = 8190 hosts usables por subred

#### VLSM — Variable-Length Subnet Masks

FLSM obliga a que TODAS las subredes tengan el mismo tamaño, desperdiciando direcciones cuando las necesidades de hosts varían mucho (ej. LAN de 110 hosts junto a un enlace P2P de solo 2). VLSM permite subredes de TAMAÑOS DIFERENTES dentro del mismo bloque, usando el espacio de forma mucho más eficiente.

> ⚠️ **Regla de Oro de VLSM:** asignar SIEMPRE las subredes de mayor a menor tamaño (la más grande primero, al principio del bloque disponible).

#### Pasos del Proceso VLSM

- Ordena los requisitos de mayor a menor nº de hosts (los enlaces P2P, que necesitan solo 2, van casi siempre al final).
- Para la subred MÁS GRANDE: calcula el prefijo mínimo que cumple sus hosts, asígnala desde la primera dirección disponible.
- Calcula la dirección de Broadcast de esa subred.
- La dirección de Red de la SIGUIENTE subred es la de justo después de ese broadcast (broadcast + 1).
- Repite 2-4 para cada subred restante, de mayor a menor, hasta asignarlas todas.

#### Ejemplo Completo de VLSM

Red asignada: 192.168.1.0/24. 5 subredes necesarias: Tokio LAN A (110 hosts), Toronto LAN B (45), Toronto LAN A (29), Tokio LAN B (8), enlace P2P R1-R2 (2).

| Subred | Hosts nec. | Prefijo | Red | Broadcast | Rango usable |
| --- | --- | --- | --- | --- | --- |
| Tokio LAN A | 110 | /25 (126 usables) | 192.168.1.0 | 192.168.1.127 | .1 – .126 |
| Toronto LAN B | 45 | /26 (62 usables) | 192.168.1.128 | 192.168.1.191 | .129 – .190 |
| Toronto LAN A | 29 | /27 (30 usables) | 192.168.1.192 | 192.168.1.223 | .193 – .222 |
| Tokio LAN B | 8 | /28 (14 usables) | 192.168.1.224 | 192.168.1.239 | .225 – .238 |
| Punto a punto | 2 | /30 (2 usables) | 192.168.1.240 | 192.168.1.243 | .241 – .242 |

> ⚠️ **Error común:** para 8 hosts, usar /29 (3 bits host = 2³−2 = 6 usables) NO es suficiente — hace falta /28 (4 bits = 2⁴−2 = 14 usables). Siempre resta 2 al calcular.

Tras asignar las 5 subredes sobra espacio (192.168.1.244–255) — normal y hasta recomendable para crecimiento futuro.

**Convención práctica (Jeremy's IT Lab):** asignar la PRIMERA dirección usable de cada subred al host/PC, y la ÚLTIMA al router (gateway). Lo importante es ser consistente en toda la red.

**Mini-Quiz de Repaso**

**1. Red /24, necesitas 6 subredes. ¿Cuántos bits y qué prefijo?**
→ 2³=8≥6 → prestar 3 bits → /27.

**2. ¿Broadcast de la subred 172.16.64.0/18?**
→ Salto /18 = 64 (256-192); siguiente subred en 172.16.128.0, luego broadcast = 172.16.127.255.

**3. ¿Por qué NO se puede usar /29 para 8 hosts?**
→ /29 deja 3 bits de host → 2³−2=6 usables, insuficiente. Hace falta /28 (14 usables).

**4. En VLSM, ¿en qué orden se asignan las subredes?**
→ Siempre de mayor a menor tamaño (más hosts primero).

**5. ¿Qué prefijo es válido en un P2P sin desperdiciar direcciones, y por qué no se usa por defecto en examen?**
→ /31 (RFC 3021). No se usa por defecto porque muchas preguntas asumen la fórmula clásica 2^N−2, así que /30 es la respuesta "segura" salvo indicación contraria.

### Trama Ethernet (L2)

#### Campos de la Trama

| Campo | Tamaño | Función |
| --- | --- | --- |
| Preamble | 7 bytes | Sincronización Reloj |
| SFD (Start Frame Delimiter) | 1 byte | Indica inicio del frame |
| Destino MAC | 6 bytes | MAC destino |
| Origen MAC | 6 bytes | MAC origen |
| Type/Length | 2 bytes | Indica protocolo encapsulado (ej. 0x0800 = IPv4) o longitud |
| Datos | 46-1500 bytes | Payload (paquete IP) |
| FCS (Frame Check Seq.) | 4 bytes | CRC para detectar errores |

**Tamaño mínimo de trama: 64 bytes**(sin incluir Preamble y SFD). Si < 46 bytes, se añade padding (ceros).

#### Direcciones MAC

```
    Longitud: 48 bits (6 bytes) → 12 dígitos hex. Formato: AAAA.AA00.0001
```

- OUI: Primeros 3 bytes → Fabricante
- Últimos 3 bytes: Id. Única del dispositivo
```
    MAC de broadcast: FFFF.FFFF.FFFF (Se envía a todos los hosts)
```

#### Comportamiento Switch

- **Unicast conocido**→ Reenvía solo por el puerto correspondiente
- **Unicast desconocido**→ Inunda (fiood) por todos los puertos excepto el de entrada
- **Broadcast**→ Inunda (fiood) por todos los puertos excepto el de entrada

#### Tabla de Direcciones MAC

Switch aprende direcciones MAC observando el origen de las tramas. Las entradas se guardan de forma dinámica y expiran tras 5 min de inactividad.

#### ARP (Address Resolution Protocol)

Función: Descubre dirección MAC a partir de IP conocida.

```
    ARP Request: PC manda broadcast MAC ( FFFF.FFFF.FFFF ) "¿Quién tiene la IP X?"
```

- **ARP Reply:**PC manda unicast "Yo tengo esa IP"

### Mini-Temario Repaso

#### Reglas del Encapsulamiento

- El**router (capa 3):**Destruye la trama (capa 2) antigua. Las direcciones MAC cambian en cada salto (de router a router), pero las IP de Origen y Destino NUNCA cambian.
- El**switch (capa 2):**Solo reenvía la trama. Las MAC y las IPs permanecen intactas mientras el paquete cruza switches.

#### Números de Protocolo

| Protocolo de capa 4 | Número | Uso principal |
| --- | --- | --- |
| ICMP | 1 | Ping, Traceroute |
| TCP | 6 | Conexiones fiables (Web, SSH) |
| UDP | 17 | Conexiones rápidas (DNS, Streaming) |
| OSPF | 89 | Enrutamiento dinámico |

#### Fragmentación de Paquetes

Si un paquete es más grande que el MTU (1500 bytes Ethernet), el router lo fragmenta.

- **Identification (ID):**Todos los fragmentos del mismo paquete original comparten este número.
- **Flags (Banderas):**
```
        DF (Don't Fragment) → Valor 1 → Router no puede fragmentar (si es grande, dropa)
        MF (More Fragments) → Valor 1 → En todos los fragmentos excepto el último
```

- **Fragment Offset:**Indica la posición exacta del fragmento para que el destino pueda reensamblar.

#### Tabla de Rutas

**Orden de decisión del router.**Cuando a un router le llega un paquete, evalúa las rutas en este orden estricto:

**Longest Prefix Match (LPM):**Coincidencia más específica (/32 gana a /24)

**Administrative Distance (AD):**Si hay empate de longitud, gana la ruta que viene del protocolo con menor AD.

**Métrica:**Si hay empate de AD (dos rutas OSPF), gana la ruta con la métrica más baja

#### Tabla Distancias Administrativas (AD)

Cuanto más bajo sea el número, más confianza tiene el router en esa ruta.

| Tipo de ruta | Código en 'show ip route' | AD (confianza) |
| --- | --- | --- |
| Conectada (Interfaz propia) | C | 0 |
| Estática (configurada a mano) | S | 1 |
| EIGRP | D | 90 |
| OSPF | O | 110 |
| RIP | R | 120 |

### 1.10 Verificar Parámetros IP en el Cliente (Windows, macOS, Linux)

Comandos básicos para consultar y gestionar la configuración IP de un host final — muy relevantes tanto para el examen como para troubleshooting real.

#### Windows

```
ipconfig /all           ! Ver toda la configuración IP
ipconfig /release       ! Liberar IP DHCP
ipconfig /renew         ! Renovar IP DHCP
ipconfig /flushdns      ! Limpiar caché DNS
nslookup google.com     ! Consultar DNS
```

#### macOS / Linux

```
ifconfig                ! Ver configuración (legacy)
ip addr show            ! Ver configuración (moderno)
ip route show           ! Ver tabla de rutas
ping 8.8.8.8            ! Probar conectividad
traceroute google.com   ! Ver ruta al destino
```

**ipconfig** (Windows) vs **ifconfig / ip addr** (Linux/macOS): mismo propósito — mostrar la configuración IP de las interfaces — pero comandos distintos según el sistema operativo. En Linux moderno, `ip` reemplaza gradualmente a las herramientas legacy (ifconfig, route) heredadas del paquete net-tools.

---

## 2.0 Network Access

### Switch Interfaces en Detalle

#### Diferencia Clave: Interfaces de Router vs Switch (por defecto)

| Dispositivo | Estado por defecto (sin configurar nada) |
| --- | --- |
| Interfaces de Router | Administratively Down / Down — traen shutdown de fábrica; hay que activar con no shutdown |
| Interfaces de Switch | Up/Up si están conectadas a otro dispositivo, o Down/Down si no — NO tienen shutdown por defecto |

> ⚠️ "Down/Down" (switch sin conectar) es distinto de "Administratively Down/Down" (shutdown aplicado manualmente) — aunque ambos aparecen como "down", la causa es diferente.

#### Comandos de Verificación de Interfaces

- `show ip interface brief` — IP, estado Capa 1 (Status) y Capa 2 (Protocol). En switches L2 la columna IP aparece "unassigned" (eso es cosa de las SVI).
- `show interfaces status` — el MÁS específico para switches: Port, Name (descripción), Status, VLAN, Duplex, Speed, Type.
- `show interfaces <interfaz>` — vista detallada Capa 1/2 (y algo de Capa 3) de UNA interfaz, incluyendo contadores de errores.

| Estado ("show interfaces status") | Significado |
| --- | --- |
| connected | Interfaz activa y conectada correctamente |
| notconnect | Sin ningún dispositivo conectado al otro extremo |
| disabled | Shutdown aplicado manualmente ("administratively down") |

#### Configuración de Speed y Duplex

```
interface f0/1
 speed 100        ! Opciones: 10, 100, o auto
 duplex full      ! Opciones: auto (por defecto), full, o half
 description ##Conectado a R1##
```

| Modo | ¿Envía y recibe a la vez? | Dónde se usa hoy |
| --- | --- | --- |
| Half-Duplex | NO — si recibe, debe esperar antes de enviar | Prácticamente en desuso; solo con hubs (Capa 1, obsoletos) |
| Full-Duplex | SÍ — simultáneamente | Estándar en cualquier red moderna con switches |

**Por qué importa el hub:** es un repetidor de Capa 1 que inunda cualquier trama por todos sus puertos, siempre, para cualquier tráfico. Todos comparten un único **collision domain**: si dos envían a la vez, colisión. Por eso deben operar en half-duplex con CSMA/CD.

#### CSMA/CD (Carrier Sense Multiple Access with Collision Detection)

- El dispositivo "escucha" el dominio de colisión antes de transmitir.
- Si nadie más transmite, envía su trama.
- Si ocurre una colisión igualmente, envía una señal de "jamming".
- Cada dispositivo espera un tiempo ALEATORIO antes de reintentar.
No confundir con CSMA/CA (Collision AVOIDANCE), usado en Wi-Fi.

Un switch (a diferencia de un hub) opera en Capa 2, usa MACs para enviar tramas SOLO al destino correspondiente, y NO reenvía dos tramas al mismo host a la vez → cada puerto es su PROPIO dominio de colisión, permitiendo full-duplex sin CSMA/CD.

#### Autonegociación de Speed y Duplex

Por defecto, las interfaces multi-velocidad tienen `speed auto` y `duplex auto`: anuncian sus capacidades y negocian la mejor configuración que ambos soportan.

**Escenario 1 — autonegociación en ambos extremos:** funciona perfectamente, siempre full-duplex si ambos lo permiten.

> ⚠️ **Escenario 2 — autonegociación desactivada en el otro extremo (¡clave para el examen!):** el lado que sí autonegocia intenta "sensar" la velocidad físicamente. Si lo logra la iguala; si no, usa la MÁS BAJA soportada. El duplex NO se puede detectar sin negociación activa, así que aplica esta regla fija:  Velocidad detectada 10 o 100 Mbps → HALF-duplex Velocidad detectada 1000 Mbps o superior → FULL-duplex

#### Duplex Mismatch (error clásico de examen)

Si un extremo queda en half-duplex y el otro en full-duplex, el lado full-duplex envía datos sin importarle si el otro está listo → COLISIONES y muy mal rendimiento.

✅ Recomendación: dejar autonegociación activada (auto/auto) en AMBOS extremos siempre que sea posible — es la causa nº1 de duplex mismatch en redes reales.

#### Configuración de Múltiples Interfaces a la Vez

```
interface range f0/5 - 12
 shutdown
 description ##Puerto sin usar - Seguridad##
! También se pueden combinar rangos no consecutivos:
interface range f0/5 - 6, f0/9 - 12
 no shutdown
```

Buena práctica de seguridad: deshabilitar todos los puertos de switch que no estén en uso, para evitar que un dispositivo no autorizado se conecte físicamente.

#### Contadores de Errores de Interfaz

Se ven al final de `show interfaces <interfaz>` — iguales en routers y switches.

| Contador | Qué cuenta |
| --- | --- |
| Runts | Tramas RECIBIDAS más pequeñas que el mínimo Ethernet (64 bytes) |
| Giants | Tramas RECIBIDAS más grandes que el máximo Ethernet (1518 bytes) |
| CRC | Tramas que fallan el chequeo CRC del FCS — errores de transmisión |
| Frame | Tramas con formato incorrecto o ilegal |
| Input errors | Total combinado de errores de ENTRADA (runts, giants, CRC, frame...) |
| Output errors | Tramas que el dispositivo intentó ENVIAR pero fallaron |

Los contadores de paquetes/bytes totales NO son errores — son estadísticas de tráfico normal. Los errores reales son runts, giants, CRC y frame.

**Mini-Quiz de Repaso**

**1. Conectas un switch nuevo a un PC sin configurar nada. ¿Up/Up o Administratively Down?**
→ Up/Up — las interfaces de switch NO tienen shutdown por defecto.

**2. SW1 autonegocia; SW2 tiene 100 Mbps full-duplex fijo. SW1 detecta 100 Mbps. ¿Qué duplex usará?**
→ Half-duplex (regla 10/100 Mbps sin negociación activa) → duplex mismatch con SW2.

**3. ¿Qué mecanismo usan los half-duplex para evitar/reaccionar a colisiones?**
→ CSMA/CD.

**4. ¿Contador de tramas <64 bytes? ¿Y >1518 bytes?**
→ Runts (pequeñas) y Giants (grandes).

**5. ¿Qué comando muestra "connected"/"notconnect"/"disabled" junto a duplex, velocidad y VLAN?**
→ show interfaces status.

### VLANs (Virtual LAN)

#### ¿Qué es un LAN? — Repaso de Broadcast Domain

Un LAN no es "un edificio": técnicamente es un **dominio de broadcast** — el conjunto de dispositivos que recibirán una trama de broadcast (MAC destino FFFF.FFFF.FFFF) enviada por cualquier miembro del grupo. Los switches inundan (flood) las tramas de broadcast por todas sus interfaces (menos la de origen). Los routers NUNCA reenvían broadcasts entre sus interfaces: ahí termina el dominio.

#### ¿Qué es una VLAN?

Forma de dividir lógicamente un dominio de broadcast de Capa 2 en varios dominios separados, sin necesitar switches físicos distintos.

**Motivos:** **Rendimiento** — menos tráfico de broadcast innecesario por segmento. **Seguridad** — aunque separes PCs en subredes distintas (Capa 3), si siguen en el mismo dominio de broadcast pueden alcanzarse directamente sin pasar por el router, anulando las políticas de seguridad. Las VLANs fuerzan a que el tráfico entre departamentos pase por Capa 3.

> ⚠️ **Regla clave:** un switch NUNCA reenvía tráfico directamente entre VLANs distintas. Para comunicarse, el tráfico debe pasar por un dispositivo de Capa 3 — esto se llama **Inter-VLAN Routing**.

#### VLANs por Defecto en un Switch Cisco

Todas las interfaces están en la VLAN 1 por defecto. Comando: `show vlan brief`. Las VLAN 1 y 1002-1005 existen por defecto y NO se pueden borrar (1002-1005 son residuos de FDDI y Token Ring, no entran en el examen). Rango total: 1 a 4094 (12 bits); VLAN 0 y 4095 reservadas. Normal range: 1-1005 | Extended range: 1006-4094.

#### Access Ports (Puertos de Acceso)

Un puerto de acceso pertenece a una única VLAN — se usa para conectar hosts finales.

```
interface range G1/0-3
 switchport mode access
 switchport access vlan 10
exit
! Si la VLAN 10 no existe, el switch la crea automáticamente
! ("%Access VLAN does not exist. Creating vlan 10.")

vlan 10
 name ENGINEERING
exit
```

Verificación: `show vlan brief` (VLANs y puertos access) y `show interfaces status` (estado y VLAN de cada interfaz).

#### Voice VLAN (Puerto de Acceso con Datos + Voz)

Un puerto de acceso normal solo lleva UNA VLAN, pero un puerto donde se conecta un **IP Phone con un PC detrás** (el teléfono tiene un mini-switch interno) necesita llevar DOS VLANs a la vez: la VLAN de datos (para el PC) y una VLAN de voz aparte (para el teléfono). El teléfono etiqueta su propio tráfico con 802.1Q aunque el puerto siga siendo "access" desde el punto de vista del switch — por eso a veces se le llama informalmente "trunk limitado".

```
interface Gi0/1
 switchport mode access
 switchport access vlan 10        ! VLAN de datos (PC)
 switchport voice vlan 20         ! VLAN de voz (IP Phone)
 spanning-tree portfast           ! Sigue siendo un puerto de acceso a host
```

- El switch confía en el CoS/DSCP que marca el IP Phone (ver Trust Boundaries en QoS), ya que es un dispositivo controlado.
- El PC conectado al teléfono NO necesita saber nada de la VLAN de voz — solo ve su VLAN de datos normal.
- Comando de verificación: `show interfaces gi0/1 switchport` (muestra "Voice VLAN" en la salida).

#### Trunk Ports (Puertos Troncales)

Transporta tráfico de MÚLTIPLES VLANs sobre una única conexión física — se usa switch↔switch o switch↔router, evitando un cable por VLAN. Trunk = puerto "tagged" (etiquetado). Access = "untagged". El switch etiqueta cada trama con el número de VLAN al enviarla por el trunk.

| Protocolo | Tipo | Notas |
| --- | --- | --- |
| ISL | Propietario Cisco | Obsoleto — casi ningún switch moderno lo soporta |
| 802.1Q ("dot1q") | Estándar IEEE | El único relevante hoy. Rango VLAN 1-4094 |

| Campo etiqueta 802.1Q | Tamaño | Función |
| --- | --- | --- |
| TPID | 16 bits | Siempre 0x8100 — "trama etiquetada dot1q" |
| PCP | 3 bits | Prioridad de la trama (CoS) |
| DEI | 1 bit | Indica si se puede descartar en congestión |
| VID | 12 bits | Identifica la VLAN (1-4094) — campo más importante |

```
interface G0/1
 switchport trunk encapsulation dot1q  ! Solo si el switch soporta ISL+dot1q
 switchport mode trunk
exit
```

Verificación: `show interfaces trunk` (modo, encapsulación, native VLAN, VLANs permitidas/activas). `show vlan brief` NO muestra puertos trunk.

```
switchport trunk allowed vlan 10,30     ! Deja SOLO estas VLANs
switchport trunk allowed vlan add 20    ! Añade la VLAN 20
switchport trunk allowed vlan remove 20 ! Quita la VLAN 20
switchport trunk allowed vlan all       ! Permite todas (por defecto)
switchport trunk allowed vlan except 1-5,10  ! Todas menos las indicadas
switchport trunk allowed vlan none      ! Bloquea el trunk
```

#### Native VLAN

Por defecto es la VLAN 1 (802.1Q), configurada por puerto trunk (no es global). El tráfico de la Native VLAN se envía SIN etiqueta por el trunk; si un switch recibe una trama sin etiqueta en un puerto trunk, la asume de su Native VLAN local.

> ⚠️ Es crítico que la Native VLAN coincida en ambos extremos — un mismatch puede impedir el reenvío correcto y es vector de ataque (Double Tagging). Buena práctica: cambiarla a una VLAN sin uso, distinta de la 1.

```
switchport trunk native vlan 1001
```

#### Inter-VLAN Routing — 3 Métodos

**1. Una Interfaz de Router por VLAN** — simple pero no escala (agota interfaces físicas).

**2. Router on a Stick (ROAS)** — una única conexión trunk; subinterfaces lógicas en el router, una por VLAN, cada una con su IP y tag 802.1Q.

```
interface G0/0
 no shutdown          ! La física no lleva IP, solo se activa
interface G0/0.10
 encapsulation dot1q 10
 ip address 192.168.1.62 255.255.255.192
interface G0/0.20
 encapsulation dot1q 20
 ip address 192.168.1.126 255.255.255.192
```

Native VLAN en el router (2 métodos): añadir `native` tras la encapsulation en la subinterfaz, o no usar subinterfaz para esa VLAN y poner la IP directamente en la física. Ventaja ROAS: una sola interfaz física. Desventaja: todo el tráfico inter-VLAN sale al router y vuelve — cuello de botella en redes con mucho tráfico.

**3. Switch Multicapa (Layer 3 Switch) — SVI** — enruta Y conmuta; permite crear SVIs (Switch Virtual Interfaces), una por VLAN, actuando como gateway. Método preferido en redes grandes: el enrutamiento ocurre dentro del propio switch.

```
ip routing                          ! 1. Habilitar Capa 3 (obligatorio)
interface vlan 10                   ! 2. Crear SVIs
 ip address 192.168.1.62 255.255.255.192
 no shutdown                        ! SVIs shutdown por defecto
interface vlan 20
 ip address 192.168.1.126 255.255.255.192
 no shutdown
interface G0/1                      ! 3. Puerto hacia el router = routed port
 no switchport                      ! Clave: convierte el puerto en L3
 ip address 192.168.1.193 255.255.255.252
ip route 0.0.0.0 0.0.0.0 192.168.1.194   ! 4. Ruta por defecto
```

**Requisitos para que una SVI esté UP/UP:**

- La VLAN debe existir en el switch (crear una SVI para una VLAN inexistente NO la crea automáticamente).
- Debe haber al menos un puerto access en esa VLAN up/up, y/o un trunk que la permita y esté up/up.
- La VLAN no debe estar en shutdown.
- La propia SVI no debe estar en shutdown.

| Método | Interfaces físicas | Escalabilidad | Dónde se enruta |
| --- | --- | --- | --- |
| Una interfaz por VLAN | 1 por VLAN | Mala (agota puertos) | Router |
| Router on a Stick | 1 (trunk + subinterfaces) | Media (cuello de botella) | Router |
| SVI en Multicapa | 1 (routed port) | Alta (estándar empresarial) | Switch (localmente) |

**Wireshark:** una trama de una VLAN no nativa en un trunk muestra el campo Type como "802.1Q Virtual LAN" (0x8100) con PCP/DEI/VID. Una trama de la Native VLAN aparece SIN etiqueta — igual que Ethernet normal.

**Mini-Quiz de Repaso**

**1. Asignas un puerto access a una VLAN que no existe. ¿Qué pasa?**
→ El switch la crea automáticamente.

**2. Si creas una SVI para una VLAN que no existe, ¿se crea sola?**
→ No — a diferencia de un puerto access, hay que crear la VLAN manualmente.

**3. ¿Qué comando convierte un puerto de switch en "routed port"?**
→ no switchport

**4. ¿Comando obligatorio en un switch multicapa para inter-VLAN routing vía SVIs?**
→ ip routing

**5. Creas VLANs 10, 20, 30 en un switch nuevo. ¿Cuántas muestra "show vlan brief"?**
→ 8 (las 3 creadas + VLAN 1 + VLANs 1002-1005 por defecto).

### EtherChannel

Agrega múltiples enlaces físicos en 1 lógico.

**Problema:**Mucho cable / largo / único → STP ve muchos canales y los bloquea.

**Con EtherChannel:**STP ve los 4 enlaces como 1 → funciona correctamente.

EtherChannel lógico con 4 interfaces Gigabit.

#### 3 Métodos de Configuración

| SW1 | SW2 | Resultado |
| --- | --- | --- |
| desirable | desirable | ✓ |
| desirable | auto | ✓ |

##### PAgP (Port Aggregation Protocol)

- Propietario Cisco
- Negocia dinámicamente la creación/mantenimiento del EtherChannel

| SW1 | SW2 | Resultado |
| --- | --- | --- |
| active | active | ✓ |
| active | passive | ✓ |

##### LACP (Link Aggregation Control Protocol)

- Estándar público (IEEE 802.3ad)
- Negocia dinámicamente la creación/mantenimiento del EtherChannel

| SW1 | SW2 | Resultado |
| --- | --- | --- |
| on | on | ✓ |

##### Static EtherChannel

- Se configura manualmente
Se pueden usar hasta 8 interfaces en un EtherChannel.

LACP permite hasta 16, pero solo 8 estarán activas y las otras 8 en standby.

#### Lab / Comandos

```
! SW1 y SW2 igual
interface range Gi0/1-2
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
exit
interface Port-channel 1
 switchport mode trunk
end
wr
```

##### Comprobaciones:

```
show etherchannel summary
show etherchannel port-channel
show interfaces Port-channel 1
```

### STP — Spanning Tree Protocol (IEEE 802.1D)

Protocolo de capa 2 para prevenir bucles en topologías de red redundantes, bloqueando enlaces secundarios si el principal falla.

##### Resumen IEEE 802.1D:

- Desactiva puertos redundantes (BLK - Blocking)
- Mantiene esos puertos como backup por si el principal falla
- Estándar abierto (no solo Cisco)

#### Funcionamiento STP

Los switches se comunican entre sí enviando BPDUs cada 2s (Hello timer).

Elegir**Root Bridge**(switch raíz)

Cada switch elige su**Root Port**

Elegir**Designated Port**en cada segmento (el puerto contrario → Blocking)

##### 1. Elección Root Bridge

- Todos los puertos del Root Bridge están en Forwarding (Designated)
- **Forma ANTIGUA (Bridge ID):**número más bajo
```
        Bridge Priority (16 bits) 32768 default + MAC Address (48 bits)
```

- **Versión NUEVA (VLAN ID):**PVST+ número más bajo

| Bridge Priority (4 bits) + VLAN ID (12 bits) + MAC Address (48 |  |
| --- | --- |

|  | bits) |
| --- | --- |

##### 2. Elección Root Port

- Puerto más barato hacia el Root Bridge (solo 1 por switch, menos el Root Bridge)
    - Root Bridge no tiene Root Port, solo los demás
    - Puertos del Root Bridge conectados a un Root Port son Designated

##### Path Cost:

| Velocidad | Costo |
| --- | --- |
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

- Si hay varios puertos con mismo Port Path Cost, se desempata:
    - Caso 1: Menor Bridge ID del vecino
    - Caso 2: Si el Bridge ID empata, se mira el Port ID del vecino más bajo

##### 3. Elección Designated Port

El ganador del desempate explicado abajo es el Designated; el restante queda en Blocking.

Desempate:

Menor Root Path Cost (hacia el bridge)

Menor Bridge ID

Menor Port ID

#### Estados STP (Parte 2)

- **Disabled**→ administrativamente apagado
- **Blocking**→ 20s max age →**Listening**→ 15s →**Learning**→ 15s →**Forwarding**(total ~30s)
- Si detecta cambio de topología:**Forwarding**→ inmediato →**Blocking**

#### Timers

| Timer | Valor | Descripción |
| --- | --- | --- |
| Hello | 2s | Cada cuánto Root envía BPDUs |
| Forward Delay | 15s | Duración de Listening y Learning |
| Max Age | 20s | Cuánto esperar sin recibir BPDUs |

#### Funciones Especiales

**PortFast:**Hace que un puerto salte directamente a Forwarding (0s). Solo para puertos conectados a PC (hosts). Nunca switches.

**BPDU Guard:**Si un puerto con PortFast detecta BPDU (alguien conectó un switch), bloquea el puerto automáticamente → err-disabled.

**Root Guard:**Evita que un switch no autorizado se vuelva Root.

**Loop Guard:**Evita bucles por enlaces unidireccionales.

**BPDU Filter:**A diferencia de BPDU Guard (que apaga el puerto), BPDU Filter simplemente IGNORA/descarta las BPDUs — ni las procesa ni las envía. En modo por-interfaz, además desactiva PortFast en ese puerto si recibe una BPDU. En modo global (aplicado junto a `spanning-tree portfast default`), filtra BPDUs solo en los puertos con PortFast, sin desactivarlo. Riesgo: si se conecta un switch por error, no hay protección (a diferencia de BPDU Guard) — puede causar un bucle silencioso. Por eso, en el examen, **BPDU Guard es la opción recomendada** y BPDU Filter se usa con mucho cuidado.

#### Comandos

```
! PortFast por interfaz
interface Gi0/1
 spanning-tree portfast
! PortFast global
spanning-tree portfast default
! BPDU Guard por interfaz
interface Gi0/1
 spanning-tree bpduguard enable
! BPDU Guard global (aplica a todas las portfast)
spanning-tree portfast bpduguard default
! BPDU Filter por interfaz
interface Gi0/2
 spanning-tree bpdufilter enable
! BPDU Filter global (solo afecta a puertos con portfast)
spanning-tree portfast bpdufilter default
! Activar modo rápido (RSTP)
spanning-tree mode rapid-pvst
! Load balancing
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary
```

### RSTP — Rapid Spanning Tree Protocol (IEEE 802.1w)

Evolución de STP clásico (802.1D). Converge en**~1-2 segundos**(frente a los ~30 s de STP).

PVST+ es la versión original de Cisco (por VLAN).**Rapid PVST+**es la versión rápida de Cisco, equivalente a 802.1w pero una instancia por VLAN.

#### Diferencias Clave con STP Clásico

| Aspecto | STP (802.1D) | RSTP (802.1w) |
| --- | --- | --- |
| Convergencia | ~30 s | ~1-2 s |
| Estados de puerto | 5 (Disabled, Blocking, Listening, Learning, Forwarding) | 3 (Discarding, Learning, Forwarding) |
| Roles de puerto | Root, Designated, Non-designated (Blocking) | Root, Designated, Alternate, Backup |
| BPDUs | Solo el Root Bridge envía BPDUs; otros reenvían | Todos los switches generan BPDUs (cada Hello timer = 2 s) |
| Mecanismo | Timers (20 s Max Age + 2 × 15 s Forward Delay) | Handshake Proposal/Agreement (sin timers) |

#### Estados de Puerto en RSTP

| Estado RSTP | Aprende MACs? | Reenvía tramas? | Equivalente STP |
| --- | --- | --- | --- |
| Discarding | No | No | Blocking + Listening |
| Learning | Sí | No | Learning |
| Forwarding | Sí | Sí | Forwarding |

#### Roles de Puerto en RSTP

- **Root Port:**El puerto más barato hacia el Root Bridge (igual que STP).
- **Designated Port:**El mejor puerto en cada segmento (igual que STP).
- **Alternate Port:**Puerto alternativo bloqueado para llegar al Root Bridge (backup del Root Port). Se activa**inmediatamente**sin esperar timers si el Root Port falla.
- **Backup Port:**Puerto alternativo bloqueado en el mismo segmento (raro, solo cuando el switch tiene dos puertos en el mismo hub/segmento compartido).

#### Mecanismo de Convergencia Rápida (Proposal/Agreement)

RSTP no usa timers. Cuando se activa un nuevo enlace entre dos switches:

El upstream switch pone su puerto en**Discarding**y envía una BPDU con la fiag**Proposal**.

El downstream switch, si acepta (es su mejor camino), bloquea todos sus puertos no-edge y

- responde con una BPDU**Agreement**.
El upstream switch cambia su puerto a**Forwarding**inmediatamente.

#### Puertos Edge (PortFast en RSTP)

Equivalente al PortFast de STP clásico. Son puertos conectados a dispositivos finales (no a switches).

Pasan directamente a Forwarding sin negociación. Si reciben una BPDU, pierden el estado Edge automáticamente.

```
! Activar Rapid PVST+ globalmente
spanning-tree mode rapid-pvst
! PortFast (edge port) por interfaz
interface Gi0/1
 spanning-tree portfast
! PortFast global (aplica a todos los access ports)
spanning-tree portfast default
```

### VTP — VLAN Trunking Protocol

Protocolo**propietario de Cisco**. Permite sincronizar automáticamente la base de datos de VLANs entre switches Cisco de la misma red, evitando tener que crear/borrar VLANs manualmente en cada switch.

**Advertencia:**VTP puede ser peligroso. Un switch mal configurado con un número de revisión alto puede borrar todas las VLANs de tu red en segundos. En entornos de producción se suele desactivar (modo Transparent o VTP versión 3).

#### Conceptos Clave

- **VTP Domain:**Nombre del dominio. Solo los switches con el mismo dominio sincronizan VLANs.
- **VTP Password:**Contraseña opcional para autenticar. Si no coincide, no sincronizan.
- **Configuration Revision Number:**Número que incrementa cada vez que se añade/elimina una
- VLAN en un Server. El switch con el número más alto gana:**los demás actualizan su base de datos al del número más alto.**

#### Modos VTP

| Modo | Puede crear/borrar
VLANs? | ¿Sincroniza? | ¿Reenvía anuncios
VTP? | ¿Guarda VLANs en
NVRAM? |
| --- | --- | --- | --- | --- |
| Server | Sí ✓ | Sí ✓ | Sí ✓ | Sí ✓ |
| Client | No ✗ | Sí ✓ | Sí ✓ | No (solo en RAM) |
| Transparent | Sí (localmente) | No ✗ | Sí ✓ (reenvía sin aplicar) | Sí ✓ |

Por defecto, los switches Cisco están en modo**Server**con dominio vacío. Solo se sincronizan con otro switch si reciben un anuncio VTP de su dominio (o si tienen el dominio vacío, adoptan el primero que escuchan).

#### Versiones VTP

| Versión | Notas |
| --- | --- |
| v1 | Básica. No soporta VLANs extendidas (1006-4094). |
| v2 | Soporte Token Ring. Transparent reenvía mensajes sin validar dominio. |
| v3 | Mejor seguridad (contraseña encriptada). Soporte VLANs extendidas. Protección contra el problema del revision number (introduce un "Primary Server"). |

#### Comandos

```
! Ver estado VTP
show vtp status
! Configurar dominio y modo
vtp domain MI_EMPRESA
vtp mode server
vtp mode client
vtp mode transparent
vtp password MI_PASS
! Resetear revision number (método: cambiar a Transparent y volver a
Server)
vtp mode transparent
vtp mode server
```

### Wireless

#### Radiofrecuencia

Las redes inalámbricas WLAN usan ondas electromagnéticas.

- **Amplitud:**Fuerza/potencia de la onda (potencia dBi)
- **Frecuencia:**Ciclos por segundo (Hertz, Hz)

##### Bandas principales Wi-Fi (802.11):

```
    2,4 GHz → Mayor alcance y penetración de paredes. Mucha interferencia.
    5 GHz → Menor alcance, peor penetración. Más capacidad, canales no superpuestos.
    6 GHz → Introducido con Wi-Fi 6 (802.11ax)
```

#### Problemas de la Señal Inalámbrica

- **Absorción:**Señal atraviesa material y pierde fuerza (paredes)
- **Refiexión:**Señal rebota (metales)
- **Refracción:**Onda se curva al cambiar de medio (agua, vidrio)
- **Difracción:**Onda rodea obstáculos, creando "zonas muertas" detrás
- **Dispersión:**Señal rebota en superficies irregulares (polvo, rugosidades)

#### Método de Acceso al Medio: CSMA/CA

- El cableado usa**CSMA/CD**(Detección de Colisiones)
- El Wi-Fi usa**CSMA/CA**(Evitación de Colisiones)
    - El dispositivo escucha si el canal está libre. Si hay tráfico, espera un tiempo aleatorio antes de intentar transmitir.

#### Canales y Patrón de Panal (Honeycomb)

Para evitar interferencias entre APs cercanos, nunca se deben usar canales superpuestos.

- **Banda 2,4 GHz:**Únicos canales no superpuestos: 1, 6, 11
    - En despliegues con múltiples APs, se alternan estos 3 canales en patrón honeycomb para que sus áreas de cobertura (BSS) se solapen 10-15% (para permitir roaming) pero sus frecuencias no.
- **Banda 5 GHz:**Todos sus canales son inherentemente no superpuestos.

#### Estándares IEEE

| Estándar | Nombre Wi-Fi | Banda | Velocidad máx. |
| --- | --- | --- | --- |
| 802.11a | — | 5 GHz | 54 Mbps |
| 802.11b | — | 2,4 GHz | 11 Mbps |
| 802.11g | — | 2,4 GHz | 54 Mbps |
| 802.11n | Wi-Fi 4 | 2,4/5 GHz | 600 Mbps |
| 802.11ac | Wi-Fi 5 | 5 GHz | 6,93 Gbps |
| 802.11ax | Wi-Fi 6 | 2,4/5/6 GHz | 9,6 Gbps |

#### Conjunto de Servicios (Service Sets)

- **IBSS (Ad-hoc):**Conexión directa entre dispositivos (sin Drop). Sin AP. No escalable.
- **BSS (Infraestructura básica):**Clientes conectados a un AP
    - **SSID:**Nombre de la red
    - **BSSID:**Dirección MAC de la radio del AP (único)
    - **BSA:**Área física donde la señal del AP es usable
- **ESS (Conjunto Extendido):**Varios BSS conectados por sistema cableado (switch)
    - Mismo SSID en todos los APs
    - Distinto BSSID (MAC) y canales no superpuestos en cada AP
    - Permite Roaming (moverse entre APs sin perder conexión)
- **MBSS (Mesh):**Red mallada
    - **RAP (Root AP):**Conectado a la red cableada
    - **MAP (Mesh AP):**Se conecta inalámbricamente al RAP para extender la red

#### Integración con Red Cableada (DS - Distribution System)

AP actúa como puente entre el medio inalámbrico y el cableado.

- **Mapeo SSID**↔**VLAN:**Un AP puede emitir varios SSID. Cada SSID se mapea a una VLAN distinta en el switch.
- **Trunking:**Puerto del switch conectado al AP es en Trunk para permitir VLANs múltiples.
- **BSSIDs Múltiples:**Si AP emite 2 SSIDs, usará 2 BSSIDs distintos (incrementando con la MAC en 1).

#### Modos Especiales de un AP

- **Repetidor:**Extiende rango. 1 radio: usa el canal, lo retransmite con 50% Tx. 2 radios: recibe en 1 canal en la misma radio (modo).
- **Workgroup Bridge (WGB):**Conecta dispositivos sin Wi-Fi a la red inalámbrica (actúa como cliente).
    - uWGB (Cisco): Solo 1 dispositivo cableado
    - WGB (Cisco): Múltiples disp.
- **Outdoor Bridge:**Puente entre edificios (P2P o multipunto — PTMP)

### Arquitecturas de Access Points

#### A) Autonomous APs

- Gestión individual
- Conexión al switch: puerto Trunk (necesario para múltiples SSIDs + VLANs)
- Tráfico: directo a la red cableada (no pasa por ningún controlador)
- Escalabilidad: solo redes pequeñas
- **Desventajas:**
    - Dominios de broadcast grandes
    - Conf. manual de canales y potencia
    - Sin gestión centralizada
Flujo: Cliente → AP → Switch (Trunk) → Red cableada

#### B) Lightweight AP — Split MAC Architecture

- Gestión centralizada mediante WLC (Wireless LAN Controller)
- Funciones divididas:
    - **AP:**Operaciones en tiempo real (TX/RX, RF, encriptación, beacons)
    - **WLC:**Gestión de RF, seguridad, QoS, autenticación, roaming
- Protocolo**CAPWAP**(Control and Provisioning of Wireless Access Points)
    - Túnel de control: UDP 5246 (encriptado por defecto)
    - Túnel de datos: UDP 5247 (No encriptado por defecto; puede usar DTLS)
- Conexión al switch: Puerto Access (no necesita trunk, todo va tunelizado al WLC)
- Tráfico: TODO el tráfico del cliente va primero al WLC
- Escalabilidad: redes medianas/grandes
Flujo: Cliente → AP → CAPWAP → WLC → Red cableada

#### C) Cloud-based APs (Cisco Meraki)

- Gestión: Centralizada en la nube (Meraki Dashboard)
- Tráfico de datos: directo a la red cableada (como Autonomous)
- Tráfico de gestión: va a la nube (Meraki)
- Punto medio entre Autonomous y Lightweight
- Escalabilidad: pequeñas / medianas

|  | Datos | Gestión |
| --- | --- | --- |
| Cloud-based | Cliente → AP → Red cableada | AP → Meraki Cloud |

#### Modos de Lightweight AP

| Modo | Ofrece BSS? | Función |
| --- | --- | --- |
| Local | Sí ✓ | Modo por defecto, operación estándar |
| Flex connect | Sí ✓ | Permite switching local si se pierde conexión WLC |
| Sniffer | No | Captura frames y envía a Wireshark |
| Monitor | No | Detecta dispositivos no autorizados (Rogue devices) |
| Rogue Detector | No | Escucha tráfico cableado (ARP) para detectar rogues |
| SE-connect | No | Análisis de espectro |
| Bridge / Mesh | No | Conectar sitios remotos (PtP / PtMP) |
| Flex + Bridge | No | Bridge/Mesh + FlexConnect |

#### WLC Deployment Models

- **Unified**→ Hardware dedicado → hasta 6000 APs → Campus empresa
- **Cloud-based WLC**→ VM en server cloud → hasta 3000 APs → Data center
- **Embedded WLC**→ Integrado en un switch → hasta 200 APs → Campus pequeño
- **Mobility Express**→ Integrado en un AP → hasta 100 APs → Sucursal pequeña

#### Comparativa Autonomous vs Lightweight

| Característica | Autonomous | Lightweight |
| --- | --- | --- |
| Gestión | Individual | Centralizada (WLC) |
| Puerto switch | Trunk | Access |
| Tráfico | Directo a la red | Tunelizado al WLC (CAPWAP) |
| Canales/Potencia | Manual | Automático (WLC) |
| Roaming | Limitado | Seamless |
| Escalabilidad | Pequeña red | Grande |

### Wireless LAN Controller (WLC) — Configuración

La gestión centralizada de una red Wi-Fi con WLC se realiza a través de su**interfaz web (GUI)**o por CLI.

Aquí se cubren los conceptos y pasos clave de configuración.

#### Interfaces del WLC

El WLC tiene múltiples interfaces lógicas (no físicas):

| Interfaz | Función |
| --- | --- |
| Management Interface | Gestión del WLC (SSH, HTTPS, SNMP). Se accede a la GUI por aquí. Siempre está en una VLAN. |
| Virtual Interface | IP especial (1.1.1.1 típicamente) usada para la redirección de autenticación de clientes (portal cautivo / web auth). No se enruta. |
| Service Port Interface | Puerto físico de gestión fuera de banda (OOB management). Conectado directamente a un switch de gestión. |
| AP-Manager Interface | Gestiona la comunicación CAPWAP con los APs (en versiones antiguas; ahora integrada en Management). |
| Dynamic Interface | Equivale a una SVI del WLC. Cada SSID/VLAN tiene una Dynamic Interface. Son las IPs de gateway para los clientes inalámbricos. |

#### Configuración de una WLAN en WLC (Pasos Clave)

**Crear la Dynamic Interface**(VLAN para los clientes):

```
        Ir a Controller > Interfaces > New
```

    - Nombre de la interfaz, VLAN ID, IP gateway, máscara, DHCP server.
**Crear la WLAN:**

```
        Ir a WLANs > Create New
```

    - Configurar: SSID, estado (Enable), interfaz (Dynamic Interface creada).
```
        Pestaña Security : seleccionar WPA2/WPA3, PSK o 802.1X.
        Pestaña QoS : Silver (datos), Gold (video), Platinum (voz), Bronze (background).
        Pestaña Advanced : Opciones avanzadas (FlexConnect, etc.).
```

**AP Groups (grupos de APs):**Permiten asignar WLANs distintas a grupos de APs diferentes (ej. un

- piso usa WLAN1 y otro piso WLAN2).

#### Comandos CLI WLC (Básicos)

```
! Acceso consola o SSH
show wlan summary ! Ver WLANs configuradas
show interface summary ! Ver interfaces del WLC
show ap summary ! Ver APs conectados
show ap join stats summary ! Ver estado de los APs (unión al WLC)
debug capwap events enable ! Debug para diagnóstico de APs
```

### Port Security

Función de seguridad switches Cisco que permite controlar qué direcciones MAC de origen y cuántas pueden entrar por un puerto switch.

##### Utilidad principal:

Evitar que dispositivos no autorizados se conecten a la red

Mitigar ataques de inundación (MAC Flooding o DHCP Starvation) limitando el número de MACs

- que un puerto puede aprender
```
    Acción por defecto: Si entra una MAC no autorizada, el puerto entra en estado err-disabled
```

- (se apaga)

#### Requisitos Previos de Configuración

Antes de activar Port Security, el puerto NO puede estar en modo dinámico (DTP).

```
    ✗ Fallará si está en dynamic auto o dynamic desirable
```

- ✓ Debes configurarlo como Access o Trunk primero
```
conf t
 switchport mode access
 switchport port-security
```

#### Violation Modes

Determinan qué hace el switch cuando detecta una MAC no autorizada:

| Modo | ¿Se apaga el
puerto? | ¿Genera
syslog? | ¿Descarta tráfico no-
permitido? | ¿Incrementa el contador de
violaciones? |
| --- | --- | --- | --- | --- |
| Shutdown | Sí ✓ (err- disabled) | Sí ✓ | Sí ✓ | Sí (se resetea al recuperar) |
| Restrict | No | Sí ✓ | Sí ✓ | Sí (se acumula) |
| Protect | No | No (Silencioso) | Sí ✓ | No |

#### Recuperación de Puertos (err-disabled)

Si un puerto se apaga por una violación (modo Shutdown), desconectar el dispositivo intruso NO lo reactiva solo. Debes:

##### 1. Manual (Recomendado)

```
interface Gi0/1
 shutdown
 no shutdown
```

##### 2. Automático (Err-disabled Recovery)

```
errdisable recovery cause psecure-violation
errdisable recovery interval 180
```

#### Sticky MAC Addresses

Aprenden y escriben las MACs de todos los PCs en una línea. Junto al modo Sticky:

```
switchport port-security mac-address sticky
Qué hace: Cuando la aprende, la escribe automáticamente en el running-config (aparece static ).
```

#### Envejecimiento de MAC

Por defecto las MAC nunca caducan, pero se puede configurar:

- **Absolute:**MAC se borra a los X minutos
- **Inactivity:**Se borra a los X minutos solo si no ha enviado tráfico
```
switchport port-security aging time 30
switchport port-security aging type inactivity
```

### DHCP Snooping

Es una función de seguridad de los switches Cisco que actúa como "firewall" para los mensajes DHCP. El objetivo es filtrar mensajes DHCP maliciosos/no fiables.

Clasifica los puertos en dos categorías:

##### Puertos Confiables (Trusted):

- Dónde: Puertos Uplink (hacia infraestructura legítima como DHCP server o relay agent)
- Qué hace: Pasa mensajes DHCP sin inspeccionarlos

##### Puertos No Confiables (Untrusted):

- Dónde: Puertos Downlink (hacia usuarios finales/PCs). Todos los puertos son Untrusted por defecto.
- Qué hace: Inspecciona cada mensaje DHCP. Si algo no encaja, lo descarta.

#### Ataques que Mitiga

##### DHCP Starvation:

DHCP Snooping puede limitar la tasa de mensajes DHCP por puerto (Rate Limiting). Si excede demasiados, se apaga (err-disabled).

##### DHCP Poisoning / Rogue DHCP:

DHCP Snooping descarta cualquier mensaje de servidor DHCP que llegue por un puerto no confiable.

#### Reglas de Filtrado

Cuando un mensaje DHCP llega por un puerto Untrusted, el switch aplica estas reglas estrictas:

##### 1. Mensaje de SERVIDOR (offer, ack, nak)

- Acción: Siempre se descartan
- Razón: Un servidor DHCP nunca debería estar conectado a un puerto de usuario final. Esto mitiga los ataques Rogue DHCP.

##### 2. Mensaje de CLIENTE (Discover, request)

- Acción: Switch comprueba si la MAC de origen coincide con Client Hardware Address (chaddr)
    - Si coinciden → Se envía ✓
    - Si no → Se descarta ✗

##### 3. Mensaje de cliente (Release, Decline)

- Acción: El switch comprueba si la IP origen y la interfaz coinciden con la DHCP Snooping Binding Table
    - Si coinciden → Se reenvía ✓
    - Si no → Se descarta ✗ (evita que alguien envíe un RELEASE en nombre de otro PC para liberar su IP)

#### Tabla de Enlaces (Binding Table)

Cuando un cliente obtiene una IP legítimamente, el switch crea una entrada en su base de datos DHCP

Snooping:

- Guarda: MAC del cliente, IP asignada, tiempo de lease, VLAN, número de interfaz
```
    Comando: show ip dhcp snooping binding
```

### Switch Security — Ataques de Capa 2

#### DTP (Dynamic Trunking Protocol) y VLAN Hopping

DTP es un protocolo propietario de Cisco para negociar troncales (Trunks) automáticamente. Por

```
defecto, los puertos de un switch Cisco están en dynamic auto . Si conectas dos switches, forman
```

un Trunk solos.

##### Ataque de VLAN Hopping (Switch Spoofing):

- El atacante conecta un dispositivo (o usa una herramienta como Yersinia) y finge ser un switch para negociar un Trunk con tu switch de acceso.
- Una vez formado el Trunk, el atacante tiene acceso a TODAS las VLANs de la red.
**Mitigación:**Deshabilitar DTP explícitamente en todos los puertos de acceso (hacia PCs, impresoras,

APs).

```
switchport mode access
switchport nonegotiate ! Clave para el examen. Deshabilita DTP.
```

##### Ataque de Double Tagging (802.1Q):

- El atacante envía tramas con DOS etiquetas 802.1Q anidadas.
- El switch de acceso quita la primera etiqueta (que coincide con la VLAN Nativa del Trunk) y reenvía la trama por el Trunk.
- El siguiente switch recibe la trama, ve la segunda etiqueta y la envía a la VLAN destino del atacante.
- Es un ataque**unidireccional**(el atacante no recibe respuesta).

##### Mitigación:

- Nunca usar la VLAN 1 (ni una VLAN de usuarios) como VLAN Nativa en los Trunks.
- Cambiar la VLAN Nativa a una VLAN "muerta" o dedicada que no use nadie.
```
    Forzar los puertos de usuarios a modo access ( switchport mode access ).
    Etiquetar la VLAN nativa en los Trunks globalmente: vlan dot1q tag native .
```

#### Dynamic ARP Inspection (DAI)

Protege contra**ARP Spoofing / ARP Poisoning**(Man-in-the-Middle), donde el atacante envía respuestas

ARP falsas para interceptar el tráfico de la red.

- DAI intercepta los paquetes ARP en puertos Untrusted y los valida antes de permitir que pasen.
- ¿Cómo sabe qué MAC/IP es legítima?**Usa la tabla de DHCP Snooping Binding.**
- Por lo tanto,**DAI requiere que DHCP Snooping esté habilitado y funcionando primero.**
```
ip arp inspection vlan 10,20 ! Habilita DAI en las VLANs indicadas
```

- Los puertos de usuarios (PCs) se quedan en modo**Untrusted**(por defecto).
- Los puertos hacia otros switches, routers o servidores DHCP deben estar en modo**Trusted**.
```
interface g0/1 ! Hacia otro switch
 ip arp inspection trust
```

**Rate Limiting:**DAI limita por defecto la tasa de mensajes ARP en puertos Untrusted a**15 paquetes/segundo**(deshabilitado en Trusted por defecto). Si se supera la tasa, la interfaz pasa a**err- disabled**. Es configurable por interfaz:

```
interface g0/2
 ip arp inspection limit rate 10 ! 10 paquetes/segundo
```

#### IP Source Guard (IPSG)

Protege contra ataques de suplantación de IP (**IP Spoofing**).

- Filtra el tráfico basándose en la IP de origen (y opcionalmente la MAC).
- También depende de la tabla de DHCP Snooping Binding.
- Si un PC intenta usar una IP estática que no le asignó el DHCP (y no está en la tabla), el switch descarta el paquete a nivel de hardware.
```
interface f0/1
 ip verify source ! Filtra por IP. Si añades 'port-security' al final,
filtra IP + MAC
```

#### Buenas Prácticas Generales

**Deshabilitar puertos no usados**(evita que alguien conecte un rogue device):

```
interface range f0/2 - 24
 shutdown
 switchport mode access
```

**BPDU Guard**(protege STP): apaga el puerto (err-disabled) si recibe una BPDU. Ideal para puertos de acceso con PortFast.

```
spanning-tree portfast bpduguard default
```

---

## 3.0 IP Connectivity

### Rutas Estáticas

##### Comando:

```
ip route [red_destino] [máscara] [siguiente-salto/interfaz]
```

#### Tipos de Rutas Estáticas

|  | Tipo | Qué especifica | Ejemplo |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
|  |  | Solo IP siguiente | ip route 192.168.4.0 255.255.255.0 192.168.1.1 |  |  |  |
|  |  |  |  | ip route 192.168.4.0 255.255.255.0 |  |  |
|  | Recursiva | salto | 192.168.1.1 |  |  |  |
|  |  |  |  |  |  |  |
|  | Directamente conectada | Solo interfaz de salida | ip route 192.168.4.0 255.255.0.0 g0/0 |  |  |  |
|  | Completamente | Interfaz + IP | ip route 192.168.4.0 255.255.255.0 g0/0 192.168.1.1 |  |  |  |
|  |  |  |  | ip route 192.168.4.0 255.255.255.0 |  |  |
|  | especificada | siguiente salto | g0/0 192.168.1.1 |  |  |  |
|  |  |  |  |  |  |  |

#### Ruta por Defecto (Default Route)

```
Es una ruta especial que coincide con cualquier destino ( 0.0.0.0/0 ). Se usa para enviar tráfico hacia
```

Internet o hacia un router que conoce el resto de la red.

```
ip route 0.0.0.0 0.0.0.0 192.168.12.1
```

#### Ruta Estática Flotante

Ruta estática con una Distancia Administrativa (AD) más alta que la ruta principal. La ruta se suele aprender mediante OSPF, EIGRP... La ruta fiotante solo aparece en la tabla de rutas si la ruta principal falla.

#### AD por Defecto en Cisco

| Tipo de ruta | AD |
| --- | --- |
| Conectada | 0 |
| Estática | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

#### Códigos en "show ip route"

| Código | Significado |
| --- | --- |
| C | Conectada |
| L | Local (IP propia) |
| S | Estática |
| S* | Ruta por defecto estática |

#### Comandos

```
show ip route ! Ver tabla rutas IPv4
show ip route static ! Ver solo estáticas
show ipv6 route ! Ver tabla IPv6
ping / traceroute ! Verificar conectividad
```

### OSPF — Open Shortest Path First

#### Conceptos Básicos

- **Tipo de protocolo:**Link-State. OSPF crea mapa completo de la topología de la red.
- **Algoritmo SPF:**Algoritmo Dfikstra para calcular ruta hacia cada destino de forma independiente.
- **LSA (Link-State Advertisement):**Paquetes que contienen información sobre las interfaces y redes conectadas.
- **LSDB (Link-State DataBase):**Base de datos que almacena todos los LSAs. Todos los routers dentro de la misma área OSPF deben tener LSDB idéntica.
- **Versiones:**OSPFv2 (IPv4) y OSPFv3 (IPv6). CCNA se centra en OSPFv2.

#### Áreas en OSPF

**Propósito:**En redes grandes, una sola área consume mucha CPU y memoria. Dividir en áreas limita el tamaño de la LSDB y los cálculos SPF.

**Área 0:**Núcleo de OSPF. Todas las demás áreas deben conectarse físicamente a ella.

##### Tipos de Routers:

- **Internal Router:**Todas sus interfaces en la misma área
- **Backbone Router:**Tiene al menos una interfaz en el Área 0
- **Area Border Router (ABR):**Tiene interfaces en múltiples áreas (conecta Área X a Área 0)
- **Autonomous System Boundary Router (ASBR):**Conecta el dominio OSPF con Internet (BGP, etc.)

##### Tipos de rutas:

- **Intra-area:**Destino dentro de la misma área
- **Inter-area:**Destino en un área diferente (requiere pasar por un ABR)

##### Reglas de diseño:

Las áreas deben ser contiguas (no se pueden partir)

Todas las áreas no-backbone deben tener un ABR conectado al área 0

Interfaces en la misma subred deben estar en la misma área OSPF

#### Métrica y Costo

**Métrica:**Costo, basado en ancho de banda de la interfaz de salida.

```
Fórmula: costo = Ancho Banda Referencia / Ancho Banda Interfaz
```

**Problema por defecto:**La referencia es 100Mbps. Por tanto, Fast Ethernet, Gigabit, 10G tienen coste 1 (idéntico). Hay que ajustar.

##### Modificar costo:

```
auto-cost reference-bandwidth <Mbps> ! Debe configurarse idéntico en
todos los routers
ip ospf cost <valor> ! Sobrescribe el cálculo
automático
bandwidth <kbps> ! No recomendado, altera valor
real interfaz y afecta a EIGRP
```

Rutas loopback → coste 1 por defecto.

#### Relación Vecinos y Adyacencias

Para que dos routers sean vecinos y formen adyacencia completa (Full), deben cumplir:

- Estar en la misma área
- Estar en la misma subnet
- Timers Hello y Dead deben coincidir
- Router ID único
- MTU interfaces debe coincidir
- Tipo de red OSPF debe coincidir
- Clave de Autenticación

#### Estados del Vecino (de menor a mayor)

**Down:**No se han enviado/recibido Hellos

**Init:**Se recibió un Hello pero mi propio RID no está en él

**2-Way:**Bidireccional. Se elige DR/BDR (si aplica). Los DROthers se pueden igualar entre sí.

**Exstart:**Negociación Master/Slave (gana el mayor RID) para empezar intercambio.

**Exchange:**Intercambio paquetes DBD (DataBase Description)

**Loading:**Intercambio real LSR (Link State Request), LSU (Link State Update) y LSAck

**Full:**Adyacencia completa. LSDB sincronizada.

#### Tipos de Mensajes OSPF

```
    Type 1: Hello → Descubrimiento y mantenimiento de vecinos. Multicast 224.0.0.5
```

- **Type 2: DBD**→ Describe el contenido de la LSDB
- **Type 3: LSR**→ Pide LSAs específicos que faltan
- **Type 4: LSU**→ Envía los LSAs solicitados
- **Type 5: LSAck**→ Acknowledgement (confirmación) de recepción de LSAs

#### Tipos de Red y Elección DR/BDR

##### Broadcast (Ethernet):

- Requiere elección de DR (Designated Router) y BDR (Backup)
- Los routers DROther solo forman adyacencia Full con DR y BDR. Entre DROthers solo 2-Way.

##### Point-to-Point (Serial PPP/HDLC):

- No eligen DR/BDR. Forman full adyacencia directamente.

##### Elección de DR/BDR:

- Mayor Prioridad OSPF (defecto 1). Prioridad 0 = nunca puede ser DR/BDR.
- Desempate: Mayor Router ID.

#### Tipos de LSA

- **Type 1 (Router LSA)**→ Generado por todos los routers. Describe enlaces directos. Solo inunda dentro de su área.
- **Type 2 (Network LSA)**→ Generado por el DR en redes multi-acceso (Broadcast). Lista los routers conectados a ese subred. Solo inunda en su área.
- **Type 5 (AS External LSA)**→ Generado por el ASBR.

#### Config y Comandos Clave

**Router ID (RID):**Se elige → 1. Conf manual → 2. Mayor IP interfaz Loopback → 3. Mayor IP interfaz.

##### Activar OSPF (Métodos):

```
! Clásico (Global)
router ospf <process-id>
 router-id x.x.x.x
 network <red> <wildcard> area <área>
! Moderno (Interfaz)
ip ospf <process-id> area <área>
```

- **Process ID:**Es localmente solo significativo.
```
    Ruta por defecto: default-information originate (inunda un Type 5 LSA con default
```

- route)
```
    Interfaz pasiva: passive-interface <int> (no envía Hellos, pero sí anuncia la red). Truco:
    passive-interface default y luego no passive-interface <int> para las que se
```

- necesiten.

##### Comandos verificación (show):

```
show ip ospf neighbor ! Estados y RID vecinos
show ip ospf database ! Ver LSDB y tipos LSA
show ip interface brief ! Costes, áreas, DR/BDR
show ip protocols ! Ver RID, áreas, interfaces pasivas
show ip route ospf ! Rutas aprendidas por OSPF, denotadas con
letra O
```

### RIP — Routing Information Protocol

Protocolo de enrutamiento dinámico**Distance Vector**. Es el protocolo de enrutamiento dinámico más antiguo. En entornos modernos prácticamente no se usa, pero puede aparecer en el examen.

- **Métrica:**Hop Count (número de saltos). Máximo 15 saltos (16 = infinito = inalcanzable).
- **Distancia Administrativa:**120
- **Timers:**Update (30 s), Invalid (180 s), Holddown (180 s), Flush (240 s)
- **Versiones:**
    - **RIPv1:**Classful (no envía máscara en las actualizaciones). Obsoleto.
```
        RIPv2: Classless (envía máscara / CIDR). Soporta VLSM. Usa multicast 224.0.0.9 .
```

    - Admite autenticación MD5.

#### Limitaciones de RIP

- Máximo 15 saltos → Redes grandes no son viables.
- Convergencia lenta (timers largos).
- Solo considera la métrica de saltos, no el ancho de banda del enlace.

#### Configuración RIPv2

```
router rip
 version 2
 no auto-summary ! Desactiva la sumarización automática classfull
(obligatorio en VLSM)
 network 192.168.1.0 ! Activa RIP en interfaces que coincidan con
esta red
 network 10.0.0.0
 passive-interface Gi0/1 ! No envía updates por esta interfaz (conectada
a hosts)
 default-information originate ! Distribuye la ruta por defecto a los
vecinos RIP
! Verificación
show ip protocols
show ip rip database
show ip route rip
  El comando network en RIP (y EIGRP) usa la red classfull (sin máscara). RIP activa
```

automáticamente todas las interfaces que caigan dentro de ese rango de red.

### EIGRP — Enhanced Interior Gateway Routing Protocol

Protocolo de enrutamiento dinámico**avanzado Distance Vector (Hybrid/DUAL)**. Propietario de Cisco (aunque Cisco publicó parte de él como RFC 7868). Mucho más eficiente que RIP.

- **Métrica (Composite):**Usa Bandwidth y Delay por defecto. También puede incluir Load, Reliability y MTU (raro).

| Métrica = [K1 × BW + (K2 × BW)/(256 − Load) + K3 × Delay] × |  |
| --- | --- |

|  | [K5/(Reliability + K4)] |
| --- | --- |

    - En la práctica:**solo Bandwidth y Delay**. K1=1, K2=0, K3=1, K4=0, K5=0.
- **Distancia Administrativa:**90 (rutas internas) / 170 (rutas externas redistribuidas)
- **Protocolo:**IP 88 (no usa TCP ni UDP)
```
    Multicast: 224.0.0.10
```

- **Convergencia:**Muy rápida gracias al algoritmo**DUAL (Diffusing Update Algorithm)**.

#### Tablas EIGRP

| Tabla | Descripción | Comando |
| --- | --- | --- |
| Neighbor Table | Lista de vecinos EIGRP adyacentes | show ip eigrp neighbors |

|  |  | show ip eigrp |  |
| --- | --- | --- | --- |
|  | neighbors |  |  |

| Tabla | Descripción | Comando |
| --- | --- | --- |
| Topology Table | Todas las rutas conocidas (Successor + Feasible Successor) | show ip eigrp topology |
| Routing Table | Solo las mejores rutas (Successors) instaladas | show ip route eigrp |

|  |  | show ip eigrp |  |
| --- | --- | --- | --- |
|  | topology |  |  |

#### Conceptos DUAL

- **Successor:**Mejor ruta hacia un destino (la que se instala en la tabla de rutas). Tiene el menor **Feasible Distance (FD)**.
- **Feasible Successor (FS):**Ruta de respaldo ya calculada. Se activa**inmediatamente**si el Successor falla (sin recalcular). Condición: su**Reported Distance (RD)**debe ser menor que el FD del Successor.
- **Feasible Distance (FD):**Coste total desde el router local hasta el destino.
- **Reported Distance (RD) / Advertised Distance (AD):**Coste que el vecino anuncia para llegar al destino (desde el vecino, no desde el router local).
Si no hay Feasible Successor, EIGRP entra en modo**Active**y hace una consulta a todos los vecinos (proceso más lento, similar a OSPF SPF).

#### Configuración EIGRP

```
router eigrp 100 ! 100 = AS Number (debe coincidir entre
vecinos)
 eigrp router-id 1.1.1.1 ! Manual (recomendado). Si no, mayor IP
loopback o interfaz
 no auto-summary ! Desactivar sumarización classful (importante
con VLSM)
 network 192.168.1.0 0.0.0.255 ! Wildcard (a diferencia de RIP, aquí sí
se puede usar wildcard)
 network 10.0.0.0 0.255.255.255
 passive-interface Gi0/1 ! No envía Hellos ni actualizaciones por esta
interfaz
 default-information originate ! Redistribuye la ruta por defecto
! Verificación
show ip eigrp neighbors
show ip eigrp topology
show ip eigrp topology all-links ! Muestra rutas que no cumplen la
condición de FS
show ip route eigrp
show ip protocols
```

### FHRP — First Hop Redundancy Protocols

El objetivo es proporcionar una puerta de enlace predeterminada redundante en una subred. Si el router principal falla, otro router toma su lugar de forma rápida.

#### 1. Cómo Funciona

- **Virtual IP (VIP) y Virtual MAC:**Los routers del grupo comparten la dirección IP virtual y dirección MAC virtual. Los hosts de esta red configuran este VIP como default gateway.
- **Elección de Roles:**Los routers se envían mensajes Hello (multicast) para negociar roles. Uno será activo y el otro de respaldo.
- **Respuesta ARP:**Cuando un host envía un ARP Request preguntando por la MAC del gateway, solo el router Activo responde, devolviendo la Virtual MAC.
- **Fallo y Recuperación:**Si el router Activo falla, el router en espera (Standby/Backup) asume la VIP y la Virtual MAC. Esto obliga a los switches a actualizar sus tablas MAC y enviar el tráfico al nuevo router.
- **Preemption:**Por defecto, si el router Activo original se recupera, NO recupera su rol automáticamente (se queda en Standby). Para que lo recupere, se le configura el comando
```
    preempt .
```

#### 2. Comparativa de los 3 Protocolos FHRP

| Característica | HSRP (Hot Standby Router
Protocol) |  | VRRP (Virtual
Router
Redundancy
Protocol) |  | GLBP (Gateway Load
Balancing Protocol) |
| --- | --- | --- | --- | --- | --- |
| Estándar | Cisco propietario |  | Estándar abierto |  | Cisco propietario |
| Roles | Active / Standby |  | Master / Backup |  | AVG / AVF |
| Balance de Carga | Solo entre diferentes subnets (R1→VLAN10; R2→VLAN20) |  | Igual que HSRP entre diferentes subnets |  | Sí, dentro de una misma subnet (múltiples routers al mismo tiempo) |
| Multicast IPv4 | v1: 224.0.0.2; v2: 224.0.0.102 |  | 224.0.0.18 |  | 224.0.0.102 |
| Virtual MAC | v1: 0000.0c07.acXX (XX=grupo en hex); v2: 0000.0c9f.fXXX |  | 0000.5e00.01 |  | 0007.b400.XXYY (XX=grupo; YY=nº AVF) |
|  |  |  |  | 0000.5e00.01 |  |
|  |  | ex); v2: | XX |  |  |

#### Roles Específicos GLBP

GLBP es el único que permite que varios routers forwarden tráfico en la misma subnet.

- **AVG (Active Virtual Gateway):**Hay solo 1 por grupo. Su trabajo es responder a las peticiones ARP de los hosts y asignar una virtual MAC diferente (para balancear).
- **AVF (Active Virtual Forwarder):**Puede haber hasta 4 por grupo. Cada uno tiene su propia virtual MAC y es responsable de forwardear el tráfico de los hosts a los que AVG les asignó esa MAC.

### IPv6

- 128 bits, en hexadecimal 340 undecillones de direcciones
```
    8 grupos de 4 caracteres hex (cuartetos) separados por :
```

#### 2 Reglas para Acortarlos

**Eliminar ceros a la izquierda**(de cada cuarteto)

```
    0db8 → db8
  Reemplazar grupos consecutivos de ceros con :: , solo se puede hacer una vez. Si hay dos
```

- grupos iguales, el más largo o el primero si empatan.
```
    2001:0db8:0000:0000:0000:0000:1428:57ab → 2001:db8::1428:57ab
```

#### Calcular Prefijo de Red

- Si es múltiplo de 4 (/64, /48): simplemente pon 0 a los hosts (derecha)
- Si no es múltiplo de 4 (/43, /50): el límite cae en medio del cuarteto. Hay que pasar el cuarteto a binario, poner a 0 los bits host y pasarlo a hex.
Ejemplos:

```
2001:0db8:abcd:0012::0/64 → Red: 2001:0db8:abcd:0012:0000:0000:0000:0000
2001:0db8:abcd:A000::/50
  A = 10 = 1010 0000 → 1010 0000 = A000::/50
2001:0db8:abcd:5000::/50
  5 = 0101 → 0100 = 4000::/50
2001:0db8:abcd:7000::/51
  7 = 0111 → 0110 = 6000::/51
2001:0db8:abcd:D000::/49
  D = 13 = 1101 → 1000 = 8000::/49
2001:0db8:abcd:3000::/52
  3 = 0011 → 0000 = 0000::/52
```

#### Configuración Básica Cisco

```
ipv6 unicast-routing ! Obligar al router a enrutar paquetes IPv6
ipv6 address <dirección/prefijo> ! En la interfaz
show ipv6 interface brief ! Verificar / Cisco añade Link-Local
(FE80::)
ipv6 route <red destino/prefijo> <siguiente-salto> ! Rutas estáticas
```

#### EUI-64

Método para convertir una dirección MAC de 48 bits en un identificador de interfaz de 64 bits (la parte host de una IPv6).

##### Ejemplo:

```
MAC ID: 00:11:22:33:44:55
```

- **Paso 1:**Dividir la MAC en dos mitades:
```
        Primera mitad OUI: 00:11:22
        Segunda mitad NIC: 33:44:55
    Paso 2: Insertar FF:FE en medio → 00:11:22:FF:FE:33:44:55
```

- **Paso 3:**Invertir el 7º bit del primer byte:
```
        Primer byte: 00 → binario 0000 0000 → invertir 7º bit → 0000 0010 → hex 02
    Paso 4: Resultado final EUI-64: 02:11:22:FF:FE:33:44:55
Convertir IPv6 host: 0211:22FF:FE33:4455
```

#### NDP (Neighbor Discovery Protocol)

Sustituye a ARP en IPv6 (IPv6 no usa ARP). Usa ICMPv6 y direcciones multicast solicited-node (no usa broadcast).

##### Función "tipo ARP" — resolver MAC de un vecino:

- **Neighbor Solicitation (NS)**— ICMPv6 Type 135. "¿Quién tiene esta IP? Dime tu MAC." Se envía a la
```
    solicited-node multicast address del destino ( FF02::1:FFxx:xxxx , calculada a partir de los
```

- últimos 24 bits de la IP destino).
- **Neighbor Advertisement (NA)**— ICMPv6 Type 136. Respuesta unicast con la MAC.
```
show ipv6 neighbors ! Tabla de vecinos IPv6, equivalente a 'show ip arp'
```

##### Función de descubrimiento de routers (necesaria para SLAAC):

- **Router Solicitation (RS)**— ICMPv6 Type 133. Lo envía cualquier host IPv6 al activarse una interfaz
```
    ( no shutdown ) o conectarse a la red. Va al multicast FF02::2 (all routers).
```

- **Router Advertisement (RA)**— ICMPv6 Type 134. Solo lo envían los routers, en respuesta a un RS o
```
    periódicamente. Va al multicast FF02::1 (all nodes). Anuncia el prefijo de red y otra información
```

- del enlace (ej. el default gateway).
**DAD (Duplicate Address Detection):**otra función de NDP. Cada vez que se activa una interfaz IPv6 o se configura una IP (manual o por SLAAC), el host se envía a sí mismo un NS a su propia solicited-node multicast address. Si no hay respuesta, la dirección es única. Si llega un NA, esa IP ya la usa otro host.

#### SLAAC (Stateless Address Autoconfiguration)

Permite a un host autoconfigurarse una IPv6 Global Unicast (GUA) sin servidor DHCP, usando los

```
mensajes RS/RA de NDP para aprender el prefijo de red del enlace (ej. 2001:db8::/64 ). Con el
```

prefijo aprendido, el host genera el Interface ID por EUI-64 (o de forma aleatoria, según el fabricante).

```
ipv6 address autoconfig ! En la interfaz. No hace falta indicar el
prefijo: se aprende vía RS/RA
  A diferencia de ipv6 address <prefijo>/64 eui-64 (donde el prefijo se escribe a
  mano), con autoconfig el prefijo se obtiene dinámicamente por NDP.
```

#### DHCPv6

Asigna IPv6 y otros parámetros (como DNS). Usa UDP.

- **Puertos:**546 (Cliente) / 547 (Servidor)
El router indica a los hosts qué método usar mediante fiags en el Router Advertisement (RA) de NDP:

##### Tipos:

```
    Stateful: El host obtiene IP y DNS del servidor DHCPv6. Requiere el fiag M (Managed) en el RA →
    comando ipv6 nd managed-config-flag .
```

- **Stateless:**El host obtiene la IP por SLAAC, pero pide el DNS al servidor DHCPv6. Requiere el fiag
```
    O (Other) en el RA → comando ipv6 nd other-config-flag .
```

##### Config Router como Servidor DHCPv6:

```
ipv6 dhcp pool MI_POOL
 address prefix 2001:DB8:ACAD::/48
 dns-server 2001:DB8::8
!
interface g0/0
 ipv6 dhcp server MI_POOL
 ipv6 nd other-config-flag ! Opcional, si quieres SLAAC + DNS
(Stateless)
```

#### OSPFv3 (Routing para IPv6)

Mismo protocolo OSPF, adaptado a IPv6.

##### Diferencias clave con OSPFv2:

```
    Usa direcciones Link-Local ( FE80:: ) para formar adyacencias e intercambiar LSAs
    No usa broadcast, usa Multicast: FF02::5 (Routers OSPF) y FF02::6 (DR/BDR)
```

- El Router ID (RID) sigue siendo de 32 bits (formato IPv4). Si el router no tiene ninguna IPv4 configurada,**hay que configurar el RID manualmente**

##### Config:

```
ipv6 unicast-routing ! Habilitar routing IPv6 globalmente
!
ipv6 router ospf 1
 router-id 1.1.1.1 ! Obligatorio si no hay interfaces IPv4
!
interface g0/0
 ipv6 ospf 1 area 0 ! Asignar interfaz al proceso y área
```

##### Comandos Show:

```
show ipv6 ospf neighbor
show ipv6 ospf database
show ipv6 route ospf
```

### Tipos de Direcciones IPv6

#### Global Unicast Address (GUA)

- **Uso:**Direcciones públicas, enrutables en Internet (equivalente a las públicas IPv4)
```
    Rango: Originalmente 2000::/3 (cualquier cosa que empiece por 2 o 3)
```

- **Estructura (128 bits):**
    - Global Routing Prefix (48 bits): Asignado por ISP (red principal)
    - Subnet ID (16 bits): Para crear subredes internas (permite 65536 subredes)
    - Interface ID (64 bits): Host (creado manual o por EUI-64)
```
2001:0db8:acad:0001:4000:0000:0000:0001
|___48___|___16___|__________64________|
 Global SubnetID Interface ID (host)
 Routing Prefix (red)
```

#### Unique Local Address (ULA)

| 10.x.x.x / |  |
| --- | --- |

- **Uso:**Redes internas. No enrutables en Internet (ISP las descarta). Equivalente a

|  | 192.168.x.x |
| --- | --- |

```
    Rango: FC00::/7 . Siempre empiezan por FD en la práctica
```

- **Estructura:**
    - FD (indica que es ULA)
    - Global ID (40 bits): Se recomienda aleatorio para evitar colisiones entre empresas
    - Subnet ID (16 bits): Subredes internas
    - Interface ID (64 bits): Host (manual o EUI-64)
```
FD 0a:1234:5678:0005:0000:0000:0000:0100
|8b||___40b___|___16b___|_______64b_____|
ULA Global ID SubnetID Interface ID (host)
```

#### Link-Local Address (LLA)

- **Uso:**Comunicación exclusiva dentro del mismo broadcast domain (subred). Los routers NUNCA reenvían paquetes con LLA destino.
- **Importancia:**Son obligatorias. Se generan automáticamente al activar IPv6. Usadas por protocolos de vecindad (OSPFv3), NDP (sustituto ARP) en rutas estáticas.
```
    Rango: FE80::/10 (en la práctica empiezan por FE80 )
    Comando Cisco: ipv6 enable (activa IPv6 en interfaz y genera 1 Link-Local)
FE80:0000:0000:0000:0a7d:12b8:93c3:4d00
|___16b___| toda 0 |_______54b___|______64b______|
Índice todo 0 Interface ID (host)
(10 bits)
```

#### Multicast

- **Uso:**Enviar a un grupo de dispositivos. En IPv6 no existe broadcast; se usa multicast.
```
    Rango: FF00::/8 (empiezan por FF )
```

##### Scopes (se identifican por el 4º dígito hexadecimal):

```
    FF01::/16 → Interface-local (dentro del dispositivo)
    FF02::/16 → Link-local (solo en la subred local, no sale del router)
    FF05::/16 → Site-local (dentro del edificio/empresa)
    FF08::/16 → Organization-local (toda la organización/varios sitios)
    FF0E::/16 → Global (por todo Internet)
Direcciones Multicast Clave (Scope Link-Local FF02 ):
    FF02::1 → Todos los nodos/hosts (equivale al broadcast)
    FF02::2 → Todos los routers
    FF02::5 → Routers OSPF
    FF02::A → Routers EIGRP
FF02:0000:0000:0000:0000:0000:0000:0001
|__| |____________104 bits_____________|
8b Link-Local Todos los nodos
(Multicast) (14 bits)
```

#### Anycast

- **Uso:**Varios routers configuran la misma IP. El tráfico va al router "más cercano". Muy usado en CDNs y DNS raíz.
```
    Comando Cisco: ipv6 address <ip>/<prefijo> anycast
```

#### Direcciones Especiales

```
    ::/0 → Dirección no especificada (equivale a 0.0.0.0 ). Usada en la ruta por defecto.
    ::1 → Loopback (equivale a 127.0.0.1 )
```

---

## 4.0 IP Services

### TCP vs UDP

#### Conceptos Básicos de Capa 4 (Transporte)

**Función:**Transferencia de datos entre hosts, segmentación y direccionamiento de capa 4 (Puertos).

**Multiplexión de sesiones:**Permite que tu PC tenga abiertas varias pestañas de Chrome y una descarga a la vez. Los puertos identifican a qué aplicación corresponde cada tráfico.

#### Rangos de Puertos (IANA)

- **Well-Known:**0 – 1023
- **Registered:**1024 – 49151
- **Ephemeral/Dinámicos:**49152 – 65535 (el puerto origen siempre se elige aleatoriamente; el puerto destino es el del servicio)

#### Comparación TCP – UDP

| Característica | TCP | UDP |
| --- | --- | --- |
| Conexión | Orientada a conexión | Sin conexión (fuego y olvida) |
| Fiabilidad | Alta | Nula |
| Secuenciación | Sí (ordena paquetes) | No (no ordena) |
| Control de Flujo | Sí (window size, pero no sobre destino) | No (envía a la velocidad que puede) |
| Overhead | Alto (Cabecera 20 bytes + tráfico) | Bajo (Cabecera 8 bytes) |
| Casos de uso | Web (HTTPS), Emails, SSH, FTP | VoIP, Streaming, DNS, DHCP |

#### Handshake TCP (3-way)

```
SYN → Cliente pide sincronizar
SYN-ACK → Servidor acepta y sincroniza } Establece conexión
ACK → Cliente confirma
```

#### Cierre de Conexión (4-way)

```
FIN → ACK → FIN → ACK } Cierra conexión
```

#### Tabla de Puertos Obligatorios

##### TCP:

| Servicio | Puerto |
| --- | --- |
| FTP | 20, 21 |
| SSH | 22 |
| Telnet | 23 |
| SMTP | 25 |
| HTTP | 80 |
| POP3 | 110 |
| HTTPS | 443 |

##### UDP:

| Servicio | Puerto |
| --- | --- |
| DNS | 53 (si respuesta > 512 bytes, usa TCP) |
| DHCP | 67, 68 |
| TFTP | 69 |
| NTP | 123 |
| SNMP | 161, 162 |
| Syslog | 514 |

### SSH / Telnet

#### Métodos de Acceso a la Gestión de un Dispositivo

Además de la CLI (consola, Telnet, SSH), un dispositivo se puede gestionar por:

| Método | Puerto | Uso |
| --- | --- | --- |
| HTTP | TCP 80 | Acceso a la GUI web del dispositivo (ej. router doméstico). Texto plano — evitar en producción |
| HTTPS | TCP 443 | Igual que HTTP pero cifrado (TLS) — recomendado si se necesita GUI |
| Cloud managed | HTTPS hacia el controlador | El dispositivo se gestiona desde un dashboard en la nube en vez de conectarse directamente a él. Ejemplos Cisco: **Meraki Dashboard**, **Cisco Catalyst Center** (antes DNA Center) |

```
ip http server      ! Habilita gestión vía HTTP (texto plano)
ip http secure-server ! Habilita gestión vía HTTPS (cifrado)
```

> ℹ️ En redes gestionadas por la nube (Meraki, SD-WAN), el dispositivo no expone su propia GUI/CLI de gestión al administrador — todo pasa por el dashboard del controlador, que se comunica con el dispositivo por HTTPS.

#### Comparativa

| Característica | Telnet | SSH |
| --- | --- | --- |
| Puerto | TCP 23 | TCP 22 |
| Seguridad | Nula. Texto plano | Cifrado fuerte (RSA) |
| Autenticación | Contraseña local | Usuario/contraseña + claves RSA |
| Uso actual | Obsoleto | Estándar de industria |

#### Config SSH Routers

```
Para generar claves RSA ( crypto key generate rsa ), el router exige:
```

Hostname personalizado (no puede ser "Router")

```
  IP domain-name (ej. domain-name midominio.com )
! Config vty (acceso remoto)
username Dani secret <password>
line vty 0 15
 transport input ssh ! Bloquear Telnet
 login local ! Usar base datos local (usuarios)
 exec-timeout 5 0 ! Cierre sesión SSH inactiva
 access-class 10 in ! (Opcional) Aplica ACL para filtrar IPs
! Para switches L2
! Necesitan IP para gestionarlos por SSH
! Se configura en la SVI (Switch Virtual Interface):
interface vlan 1
 ip address <ip> <máscara>
! No tiene tabla de rutas, necesita comando:
ip default-gateway <IP router>
```

### DNS (Domain Name System)

Traduce nombres a IP.

- **Puertos:**UDP(53) / TCP(53) consultas > 512 bytes
```
    Registros: A mapea IPv4 | AAAA mapea IPv6
```

#### Config Router (Cliente DNS)

```
ip name-server 8.8.8.8
ip domain-lookup ! Habilitado por defecto. Si escribes mal un
comando, el router
                      ! intentará resolverlo como dominio y se quedará
colgado.
                      ! Para desactivarlo: no ip domain-lookup
ip domain-name <nombre> ! Dominio por defecto
```

### DHCP — Dynamic Host Configuration Protocol

Asigna IP, máscara, gateway y DNS automáticamente.

- **Puertos:**UDP 67 (Servidor) / UDP 68 (Cliente)

#### Proceso DORA

**Discover**— Cliente envía broadcast pidiendo IP

**Offer**— Servidor responde Unicast/Broadcast ofreciendo IP

**Request**— Cliente envía Broadcast aceptando IP

**Ack**— Servidor confirma Unicast/Broadcast y asigna IP (lease time)

#### Config Router

```
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp pool LAN
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
 domain-name cisco
```

#### Relay Agent Config

Los broadcasts de DHCP en general no cruzan routers (descartan los paquetes). Para evitarlo se indica la interfaz, ya sea en una VLAN o en un cable:

```
interface <int>
 ip helper-address <IP_SERVIDOR_DHCP> ! Router intercepta paquete y lo
hace unicast y va al servidor
```

#### Router como Cliente

```
interface <int>
 ip address dhcp ! Router pide IP a otro servidor DHCP
```

### CDP y LLDP (Protocolos de Descubrimiento Capa 2)

Sirve para que los dispositivos conectados físicamente entre sí compartan información (Hostname, IP, modelo, versión IOS, VLAN nativa).

- **CDP (Cisco Discovery Protocol)**→ Propietario Cisco
- **LLDP (Link Layer Discovery Protocol)**→ Estándar abierto (IEEE 802.1AB)

#### Comparativa

|  |  | Característica | CDP |  | LLDP |  |
| --- | --- | --- | --- | --- | --- | --- |
|  |  | Estado por defecto | Activo |  | Desactivado en Cisco |  |
|  |  | MAC Destino | 0100.0ccc.cccc |  | 0180.c200.000E |  |
|  |  | Timer Envío | 60s |  | 30s |  |
|  |  | Holdtime (borrado) | 180s |  | 120s |  |
|  |  | Configuración | cdp run (global) / cdp enable (interfaz) |  | lldp run (global) / lldp transmit y lldp receive (interfaz) |  |
|  |  |  | show cdp neighbors detail |  | show lldp neighbors detail |  |
|  |  |  |  | show cdp neighbors | s |  |
|  |  |  |  |  |  | s |
|  |  | Show detalles | detail |  |  |  |
|  |  |  |  |  |  |  |

| cdp |  |  | l | ldp run |
| --- | --- | --- | --- | --- |
|  |  | receive |  |  |

| lldp |  |  |
| --- | --- | --- |

|  | enable |
| --- | --- |

### Syslog (Gestión Centralizada de Logs)

Protocolo estándar para enviar logs de eventos a un servidor central.

- **Puerto:**UDP 514
- **Formato mensaje:**timestamp → Facility → Severidad → Mnemónico → Descripción

#### Niveles de Severidad

Memorizar números y palabras clave. Si configuras nivel 5 se guardan del 0 al 5.

| Nivel | Nombre | Descripción |
| --- | --- | --- |
| 0 | Emergency | Sistema inutilizable |
| 1 | Alert | Acción inmediata requerida |
| 2 | Critical | Condiciones críticas |
| 3 | Error | Condiciones de error |
| 4 | Warning | Advertencias |
| 5 | Notification | Condición normal pero significativa |
| 6 | Informational | Mensajes informativos |
| 7 | Debugging | Depuración / Máximo detalle |

#### Configuración

```
service timestamps log datetime msec ! Habilitar marcas tiempo
logging console 5 ! Alertas 0-5 en consola
logging buffered 6 ! Guarda en RAM hasta nivel 6
logging monitor 6 ! Permite verlo por SSH/telnet
logging host 192.168.1.50 ! Envía al servidor syslog externo
logging trap 6 ! Define qué nivel enviar al servidor externo
  Si entras por SSH y no se ven los logs en tiempo real, necesitas ejecutar terminal
```

|  |  |
| --- | --- |

```
  monitor en la sesión.
```

### NTP (Network Time Protocol)

- **Puerto:**UDP 123
- **Concepto Stratum (Estrato):**Mide la distancia al reloj de referencia.
    - Stratum 0: Relojes atómicos o GPS
    - Stratum 1: Servidores conectados a Stratum 0
    - Stratum 2-15: Servidores sincronizados con los anteriores. Stratum 16+ no fiable.
- **Modos de operación:**Cliente, Servidor, Symmetric Active (Peer)

#### Comandos

```
ntp server <IP> ! Cliente
ntp master ! Servidor propio si no hay Internet
show ntp associations ! (* = con quién se sincroniza actualmente)
show ntp status
```

### SNMP — Simple Network Management Protocol

Framework para monitorizar el estado de dispositivos en red (CPU, tráfico...).

- **Componentes:**Manager (Servidor NMS) | Agent (Router/Switch/PC)
- **MIB y OID:**
    - MIB: Base de datos de variables del dispositivo
    - OID: Variable única en la MIB; object ID (OID)
- **Puertos:**
    - UDP 161 → Agente escucha peticiones (Get/Set)
    - UDP 162 → Manager escucha notificaciones (Traps/Inform)

#### Versiones

| Versión | Seguridad | Características |
| --- | --- | --- |
| SNMPv1 | Nula | Original, insuficiente |
| SNMPv2c | Nula | Usa contraseña texto plano |
| SNMPv3 | Alta | Soporta cifrado y Autenticación |

#### Tipos de Mensaje

- **Get (GetNext/GetBulk)**→ Manager pide datos al Agente
- **Set**→ El manager cambia configuración en el Agente
- **Trap**→ Notificación del Agente al Manager. No es fiable.
- **Inform**→ Igual que Trap pero sí es fiable.

### NAT — Network Address Translation

Las IP públicas se agotaron. Se crearon las IP Privadas para usarse en LANs. NAT traduce estas IP

Privadas a públicas con sus diferentes metodologías/tipos.

#### Rangos Privados

| Clase | Rango | Máscara |
| --- | --- | --- |
| A | 10.0.0.0 – 10.255.255.255 | /8 |
| B | 172.16.0.0 – 172.31.255.255 | /12 |
| C | 192.168.0.0 – 192.168.255.255 | /16 |

#### Terminología

| Término | ¿Qué es? | Ejemplo |
| --- | --- | --- |
| Inside Local | IP real privada del PC | 192.168.1.50 |
| Inside Global | IP traducida pública que sale a Internet | 203.0.113.10 |
| Outside Global | IP real del servidor al que conectas | 8.8.8.8 |
| Outside Local | Como ve tu red interna al servidor externo (mismo que Outside Global) | 8.8.8.8 |

#### Tipos de NAT

##### 1. Static NAT

- Lógica: IP Privada = IP Pública 1-1
- Uso: Servidores
- Desventajas: No ahorra IPs Públicas

##### 2. Dynamic NAT

- Lógica: Muchas IPs públicas (pool) y asigna ese pool al PC que quiere salir
- Uso: Más IPs públicas que empleados
- Pool exhaustion: Si el pool de IPs Públicas se llena y otro PC quiere salir, puede que drope paquetes.
- Caducidad: 24h de inactividad se borra la traducción dinámica.

##### 3. PAT / NAT Overload (Port Address Translation)

- Lógica: Miles de IPs privadas comparten 1 IP pública
- Secreto: Traduce IP y modifica el puerto origen (L4)
- Uso: El más común actual. Ahorra IPs públicas al máximo.

#### Comandos Config

```
! Definir interfaces
interface g0/0
 ip nat inside ! Hace LAN
interface g0/0
 ip nat outside ! Hace Internet
! A) Static NAT
ip nat inside source static 192.168.1.50 203.0.113.10
! B) Dynamic NAT (requiere ACL y pool)
access-list 1 permit 192.168.1.0 0.0.0.255 ! ACL para identificar
tráfico
ip nat pool MI_Pool 203.0.113.10 203.0.113.20 netmask 255.255.255.0
ip nat inside source list 1 pool MI_Pool
! C) PAT/NAT Overload (más usado)
ip nat inside source list 1 interface g0/0 overload
show ip nat translations
show ip nat statistics
```

### QoS — Quality of Service

Conjunto de herramientas que permiten dar prioridad a ciertos tipos de tráfico sobre otros cuando la red está congestionada.

#### ¿Por qué es necesario?

- Voz, video y datos comparten la misma red (convergente)
- Voz y video son sensibles al retardo y la pérdida
- QoS garantiza que el tráfico importante (ej. llamadas VoIP) no se vea afectado por tráfico menos importante (correo, descargas)

#### Problemas que QoS Soluciona

| Problema | Explicación | Límite recomendado |
| --- | --- | --- |
| Retardo (Delay) | Tiempo que tarda un paquete en llegar | < 150 ms (ideal) |
| Jitter | Variación en el retardo entre paquetes | < 30 ms |
| Pérdida (Loss) | Paquetes que no llegan a su destino | < 1 % |

#### Mecanismos de QoS

##### Clasificación y Marcado (Classification & Marking)

- **Clasificación:**Identificar el tráfico (ej. voz, video, datos)
- **Marcado:**Escribir un valor en el paquete para que otros dispositivos lo identifiquen

##### CAPA 2 – CoS (Class of Service) / PCP

- Campo de 3 bits en la etiqueta 802.1Q (VLAN)
- Valores: 0 a 7
```
    CoS 5 = Voz / CoS 4 = Video / CoS 0 = Best Effort (por defecto)
```

##### CAPA 3 – DSCP (Differentiated Services Code Point)

- Campo de 6 bits en el encabezado IPv4 (ToS byte)
- Valores: 0 a 63
- Más fiexible que CoS (64 valores posibles)

##### Marcas DSCP Estándar:

| Nombre | Valor DSCP | Uso |
| --- | --- | --- |
| EF | 46 | Voz (bajo retardo, jitter y pérdida) |
| AF4x | 32-38 | Video interactivo |
| AF3x | 24-30 | Streaming Video |
| AF2x | 16-22 | Datos alta prioridad |
| AF1x | 8-14 | Datos baja prioridad |
| DF | 0 | Best Effort |
| CSx | 0-56 | Compatibilidad con IP Precedence (CS0=0, CS1=8...) |

AF = Assured Forwarding. Formato: AFxy. x = clase 1-4 (mayor num = mayor prioridad). y = Drop

Precedence 1-3 → probabilidad de descarte.

#### Trust Boundaries (Límites de Confianza)

Define dónde se confían las marcas QoS.

- **IP Phone:**Se confía (marca voz como EF)
- **PC:**No se confía (puede marcar tráfico falso para obtener prioridad)
- Mejor práctica: Confiar solo en dispositivos que sabemos que marcan correctamente (IP Phone)
```
PC → Switch (no confía) → IP Phone (confía) → Switch (confía) → Router
```

#### Colas (Queuing y gestión de Congestión)

Cuando el tráfico llega más rápido de lo que puede salir por una interfaz, se encola.

##### Métodos de queuing:

- **FIFO (First in First Out):**Primero en llegar, primero en salir. Sin prioridad.
- **RED (Random Early Detection):**Descarta paquetes aleatoriamente cuando la cola está llena. Útil para evitar la sincronización global de TCP.
- **WRED (Weighted RED):**RED con peso; descarta paquetes según su prioridad (DSCP).
- **CBWFQ (Class-based Weighted Fair Queuing):**Garantiza mínimo ancho de banda a cada clase de tráfico.
- **LLQ (Low Latency Queuing):**Crea cola de prioridad estricta para tráfico sensible (voz/video).
    - Ventaja: Bajo retardo y jitter.
    - Riesgo: Puede ahogar a las otras colas si hay demasiado tráfico prioritario.
    - Solución: Usar policying para limitar el tráfico en la cola prioritaria.

#### Policing vs Shaping

| Mecanismo | Qué hace | Explicación |
| --- | --- | --- |
| Policing | Descarta o remarca el tráfico que excede el límite | Agresivo. Se usa en el borde de la red (ISP) |
| Shaping | Bufferiza (encola) el tráfico que excede el límite | Suave. Se usa en el cliente para adaptarse al límite de la ISP |

#### PoE (Power over Ethernet)

Permite suministrar alimentación eléctrica a través del cable Ethernet.

- **PSE (Power Sourcing Equipment)**= Switch que da energía
- **PD (Powered Device)**= Dispositivo que recibe energía (IP Phone, AP, Cámara)

| Estándar | Nombre | Potencia máx. |
| --- | --- | --- |
| 802.3af | PoE (type 1) | 15,4 W |
| 802.3at | PoE+ (type 2) | 30 W |
| 802.3bt | UPoE (type 3/4) | 60-100 W |

### NetFlow & IP SLA

#### NetFlow

Monitorización y análisis de tráfico de red. Permite ver "quién habla con quién", cuánto tráfico generan y qué aplicaciones usan.

**Concepto de "Flow":**conjunto de paquetes que comparten las mismas 5 tuplas (IP Origen, IP Destino,

Puerto Origen, Puerto Destino, Protocolo L4).

##### Componentes:

- **Exporter:**Router o Switch que captura el tráfico y genera los reportes
- **Collector:**Servidor que recibe los datos de NetFlow
- **Analyzer:**Software que procesa los datos y muestra gráficos/informes

##### Versiones:

- **v5:**Formato fijo, solo soporta IPv4**v9:**Formato fiexible (usa plantillas), soporta IPv6, MPLS, etc. (la más usada)

##### Config:

```
! 1. Habilitar en las interfaces (dirección del tráfico a monitorizar)
interface g0/0
 ip flow ingress ! Monitoriza tráfico que ENTRA a la interfaz
 ip flow egress ! (Opcional) Monitoriza tráfico que SALE
!
! 2. Configurar el Exporter globalmente
ip flow-export destination 192.168.1.100 2055 ! IP del Collector y
puerto UDP
ip flow-export version 9 ! Versión de NetFlow
ip flow-export template refresh-rate 1 ! Refrescar plantillas
cada minuto
```

#### IP SLA (Service Level Agreement)

Monitorización**activa**de la red. El router genera tráfico sintético (pings, peticiones UDP, HTTP) hacia un destino para medir rendimiento (latencia, jitter, pérdida) y verificar si un enlace está vivo.

**Uso principal: Tracking.**Se usa para instalar una ruta estática (ej. una ruta fiotante de backup) SOLO si el IP SLA tiene éxito (el enlace está operativo).

##### Componentes:

- **Source (Origen):**Router Cisco que genera el tráfico
- **Responder (Destino):**Dispositivo que responde. Para ICMP Echo no necesita configuración extra.
```
    Para UDP/Jitter/HTTP requiere ip sla responder en el destino.
```

**Operaciones comunes:**ICMP Echo, UDP Echo, UDP Jitter, HTTP, TCP Connect.

##### Config:

```
! 1. Definir la operación de IP SLA
ip sla 1
 type icmp-echo 8.8.8.8 source-interface g0/0
 frequency 10 ! Ejecuta la prueba cada 10 segundos
 threshold 500 ! Timeout de 500ms (si tarda más, falla)
 timeout 1000 ! Tiempo máximo de espera
ip sla schedule 1 life forever start-time now ! Activar el SLA
indefinidamente
!
! 2. Configurar el Tracking (vincular el estado del SLA a un objeto)
track 1 ipsla 1 reachability
!
! 3. Aplicar el Tracking a una ruta estática
ip route 0.0.0.0 0.0.0.0 192.168.1.1 track 1 ! Ruta principal (solo
existe si track 1 = UP)
ip route 0.0.0.0 0.0.0.0 10.0.0.1 250 ! Ruta flotante (backup,
AD 250)
```

##### Comandos Show:

```
show ip sla configuration ! Ver la configuración del SLA
show ip sla statistics ! Ver resultados (éxitos, fallos, latencia)
show track ! Ver el estado del tracking (Up/Down)
```

### FTP y TFTP (Transferencia de archivos)

Se utiliza para subir/bajar/gestionar archivos.

| Característica | TFTP | FTP |
| --- | --- | --- |
| Puerto | UDP 69 | TCP 20 (datos) / TCP 21 (control) |
| Autenticación | Ninguna | Usuario/Contraseña (texto plano) |
| Funcionalidad | Solo copiar archivos | Navegar directorios, crear carpetas, listar... |
| Modos | N/A | Activo (servidor inicia conexión datos) / Pasivo (cliente inicia conexión datos) |

#### Comandos Cisco IOS

```
copy tftp: flash: ! Bajar IOS desde servidor
copy flash: tftp: ! Subir backup al servidor
copy running-config tftp: ! Backup de la config actual
```

### Arquitecturas WAN

Las WAN (Wide Area Networks) conectan sitios remotos o sucursales entre sí y con Internet. A diferencia de las LAN, generalmente el equipo de transmisión es del ISP, no de la empresa.

#### Topologías WAN Comunes

- **Hub-and-Spoke (Star):**Un sitio central (Hub) conectado a todos los demás (Spokes). Los Spokes se comunican entre sí a través del Hub. Económico pero con un único punto de fallo.
- **Partial Mesh:**Algunos sitios conectados directamente entre sí. Equilibrio entre coste y redundancia.
- **Full Mesh:**Todos los sitios conectados con todos. Máxima redundancia pero muy caro.
- **Dual-Homed:**Una empresa conectada a dos ISPs distintos para redundancia.

#### Tecnologías WAN Tradicionales

##### Leased Lines (Líneas Dedicadas)

Conexión punto a punto dedicada entre dos sitios. El ancho de banda está garantizado y no se comparte.

- **Protocolos de capa 2:**HDLC (por defecto en Cisco) o PPP.
- **Ventajas:**Fiable, latencia predecible, alta seguridad.
- **Desventajas:**Muy cara, especialmente para distancias largas.

##### HDLC (High-Level Data Link Control):

- Encapsulación por defecto en interfaces seriales Cisco.
- Propietario de Cisco (la versión estándar no tiene campo Type para multiprotocolo; Cisco añadió un campo propio).

##### PPP (Point-to-Point Protocol):

- Estándar abierto (RFC 1661). Funciona sobre cualquier medio serial.
- Incluye**NCP (Network Control Protocol):**negocia protocolos de capa 3 (IPCP para IP).
- Incluye**LCP (Link Control Protocol):**establece, configura y prueba la conexión.
- Autenticación:**PAP**(usuario/contraseña en texto plano) y**CHAP**(challenge-response, más seguro).

##### MPLS (Multiprotocol Label Switching)

Tecnología WAN muy usada por ISPs y empresas para conectar sedes. En lugar de enrutar paquetes por

IP, MPLS los reenvía mediante**etiquetas (labels)**de 32 bits.

- **Ventaja:**Más rápido que el routing IP tradicional; soporta QoS y permite crear VPNs (MPLS L3VPN) para distintos clientes sobre la misma infraestructura.
- **LSR (Label Switch Router):**Router dentro de la red MPLS que reenvía tráfico basándose en etiquetas.
- **PE (Provider Edge):**Router del ISP en el borde que conecta con la empresa.
- **CE (Customer Edge):**Router de la empresa que conecta con el ISP.

##### Metro Ethernet

Extiende la tecnología Ethernet a escala metropolitana o regional. La empresa ve la conexión como si fuera un enlace Ethernet, aunque por debajo el ISP use fibra óptica y equipos propios.

##### DSL y Cable (Acceso de Banda Ancha)

Para sedes pequeñas o SOHO:

| Tecnología | Descripción | Uso |
| --- | --- | --- |
| DSL (Digital Subscriber Line) | Usa el par de cobre telefónico. ADSL (asimétrico: más bajada que subida). | Doméstico / SOHO |
| Cable | Usa la infraestructura de cable coaxial de TV. Comparte ancho de banda con vecinos. | Doméstico / SOHO |
| Fibra (FTTH/FTTP) | Fibra óptica hasta el hogar. Simétrica y alta velocidad. | Doméstico / Empresarial |

#### VPN sobre Internet

Para conectar sedes de forma segura sin pagar una línea dedicada o MPLS.

##### IPsec VPN (Site-to-Site)

Túnel cifrado entre dos routers (un router en cada sede).

- **Protocolos:**
    - **AH (Authentication Header):**Solo autenticación e integridad, sin cifrado.
    - **ESP (Encapsulating Security Payload):**Autenticación, integridad**y cifrado**. El más usado.
- **Modos:**
    - **Transport Mode:**Cifra solo el payload (datos). Cabecera IP original visible.
    - **Tunnel Mode:**Cifra el paquete IP completo y añade una nueva cabecera IP. El más común en site-to-site.
- **IKE (Internet Key Exchange):**Protocolo para negociar la clave y establecer el túnel. UDP 500.
- Ventaja: Económico (usa Internet). Desventaja: El tráfico pasa por Internet (latencia variable).

##### GRE (Generic Routing Encapsulation)

Protocolo de túnel (Cisco, IP protocolo 47). Encapsula paquetes IP dentro de otros paquetes IP para crear un túnel. Solo crea el túnel,**no cifra**. Se suele combinar con IPsec para añadir cifrado (GRE over

IPsec).

- **Ventaja:**Permite pasar tráfico multicast y protocolos de routing (OSPF, EIGRP) dentro del túnel, cosa que IPsec solo no puede hacer.

---

## 5.0 Security Fundamentals

### Fundamentos Seguridad

#### CIA

- **Confidencialidad**→ Solo usuarios autorizados pueden acceder a los datos
- **Integridad**→ Los datos no deben ser alterados o modificados por usuarios no autorizados
- **Disponibilidad**→ Los sistemas y la red deben estar operativos y accesibles para usuarios legítimos

#### Terminología Clave

- **Vulnerabilidad:**Debilidad en un sistema
- **Exploit:**Herramienta o método que aprovecha una vulnerabilidad
- **Amenaza:**Potencial real de que la vulnerabilidad sea explotada
- **Mitigación:**Técnicas para proteger contra amenazas

#### Tipos de Ataque

##### Ataques a la Disponibilidad (DoS/DDoS)

- **TCP SYN Flood:**Explota el 3-way handshake. El ataque envía miles de SYN; la víctima responde con SYN-ACK pero el atacante nunca manda el ACK final. La tabla de conexiones TCP se llena y el sistema colapsa.
- **DDoS**→ Usa una botnet para lanzar el ataque DoS desde múltiples fuentes.

##### Spoofing y Amplificación

- **Spoofing**→ Falsificar la dirección de origen (IP o MAC). Ejemplo: DHCP Starvation: atacante envía DHCP Discover con MAC falsas hasta agotar el pool de IPs, denegando servicio a usuarios legítimos.
- **Refiection & Amplification**→ Atacante envía al router un "refiector" falsificando la IP de origen para que sea la IP de la víctima. El refiector envía una respuesta masiva a la víctima causando un DoS.

##### Man-in-the-Middle (MitM)

- **ARP Spoofing/Poisoning:**El atacante envía respuestas ARP falsas a la víctima, asociando la IP del gateway (o servidor) con la MAC del atacante. Rompe la Confidencialidad y la Integridad.

##### Reconocimiento

No es un ataque en sí, sino una recopilación de información (WHOIS, Nscannp, nmap...)

#### Malware

- **Virus:**Necesita un "programa huésped" para infectar y propagarse (requiere interacción humana)
- **Gusano:**Independiente, no necesita huésped y se replica/propaga solo por la red
- **Troyano:**Software malicioso disfrazado de software legítimo

#### Ingeniería Social

- **Phishing:**Correos masivos fraudulentos
- **Spear phishing:**Phishing dirigido a un grupo/empresa específica
- **Whaling:**Ataque a CEO/directivos
- **Vishing:**Phishing por voz
- **Smishing:**Phishing por SMS
- **Watering hole:**Infectar sitios web legítimos que la víctima suele visitar
- **Tailgating:**Colarse en áreas de acceso físico restringido

#### Ataques a Contraseñas

- **Diccionario:**Prueba palabras comunes
- **Fuerza bruta:**Prueba todas las combinaciones posibles

#### Política de Contraseñas

Elementos que debe definir una política de contraseñas seria (más allá de `enable secret`):

- **Complejidad:**longitud mínima (8-12+ caracteres), mezcla de mayúsculas/minúsculas/números/símbolos.
- **Expiración (aging):**forzar cambio de contraseña cada X días.
- **Historial:**no permitir reutilizar las últimas N contraseñas.
- **Bloqueo por intentos:**bloquear la cuenta tras varios intentos fallidos (mitiga fuerza bruta).
- **Gestor de contraseñas:**recomendado para evitar reutilización entre servicios distintos.

#### Autenticación y MFA

2 factores mínimo de categorías diferentes:

- **Algo que saben**→ Contraseña
- **Algo que tienen**→ Token físico, app autenticadora...
- **Algo que son**→ Huella, retina, facial

#### Certificados Digitales

Se usan para verificar la autenticidad (HTTPS). La entidad solicita un CSR (Certificate Signing Request)

a una CA (Certificate Authority) quien emite y firma el certificado.

#### Framework AAA

| Concepto | Definición | Ejemplo |
| --- | --- | --- |
| Authentication | Verificar identidad usuario | Login con usuario/contraseña o MFA |
| Authorization | Definir qué permisos tiene usuario | Permitir acceso a VLAN 10 pero no a otra |
| Accounting | Registrar las acciones del usuario | Logs de inicio de sesión, comandos en conf |

#### Protocolos AAA

| Protocolo | Estándar | Transporte | Puerto | Notas |
| --- | --- | --- | --- | --- |
| RADIUS | Abierto | UDP | 1812 (Auth) 1813 (Accounting) | Combina Auth y AuthZ. Encripta solo contraseña. |
| TACACS+ | Cisco | TCP | 49 | Separa Auth, AuthZ y Accounting. Encripta todo el paquete. |

#### Elementos del Programa de Seguridad

- **User awareness:**Informar al usuario. Enviar un phishing falso para que aprendan los empleados.
- **User training:**Formal. Sesiones dedicadas, cursos corporativos...
- **Physical:**Acceso físico. Protocolos de acceso, alarmas, cámaras (IDP). Usar MFA físico.

### ACL — Access Control Lists

Son listas de instrucciones (ACEs - Access Control Entries) que actúan como filtros de paquetes. Le dicen al router si debe permitir o denegar el paso de un paquete.

- **Lógica de procesamiento:**Se leen de arriba a abajo (secuencialmente)
- **Regla del "primer match":**En el momento que un paquete coincide con la regla, se ejecuta la acción (permit o deny) y se deja de evaluar el resto de la ACL.
- **Implicit Deny:**Al final de toda ACL existe una regla invisible "deny any". Si quieres permitir el resto
```
    del tráfico debes poner permit any .
```

#### Tipos ACL y Rangos

| Tipo | Rango Numérico | En qué se fija | Complejidad | Ubicación
recomendada |
| --- | --- | --- | --- | --- |
| Estándar | 1-99 / 1300-1999 | Solo IP origen | Baja | Cerca Destino |
| Extendida | 100-199 / 2000- 2699 | Origen, Destino, Protocolo, Puertos | Alta | Cerca Origen |

#### Uso de Wildcard

```
    0 en la wildcard = debe coincidir (Network)
    255 en la wildcard = no importa/cualquiera (Host)
```

##### Palabras clave útiles:

```
host 192.168.1.5 → equivale wildcard 0.0.0.0 (exactamente esa IP)
any → equivale a wildcard 255.255.255.255 (cualquier IP)
```

#### Comandos

##### Creación General:

```
! Estándar (numérica)
access-list 10 permit 192.168.1.0 0.0.0.255
access-list 10 deny host 192.168.1.50
access-list 10 permit any
! Estándar nombrada
ip access-list standard BLOQUEO
 10 permit 192.168.1.0 9.0.0.255
 20 deny host 192.168.1.50
 30 permit any
! Extendida (bloquear HTTP de un host a una red)
access-list 100 deny tcp host 192.168.1.50 10 0.0.0.255 eq 80
access-list 100 permit ip any any
```

##### Aplicación a Interfaz:

```
ip access-group 10 out
ip access-group BLOQUEO-WEB in
```

##### Comandos Show:

```
show access-lists
show ip interface
show running-config | section access-list
```

### Wireless Security

- **Autenticación:**Verificar identidad usuario/dispositivo
- **Cifrado:**Encriptar datos para que emisor y receptor puedan leerlos solamente
- **Integridad:**Asegurar que el mensaje no ha sido modificado en tránsito

#### Métodos de Autenticación

**Open Authentication:**No pide credenciales; cualquiera se asocia. →**Obsoleto**

**WEP:**Usa algoritmo RC4. Claves 64 o 128 bits. Totalmente inseguro y obsoleto. →**Obsoleto**

#### B) El Estándar Moderno: 802.1X y EAP

Para redes seguras se usa el framework EAP (Extensible Authentication Protocol) combinado con

802.1X.

##### 802.1X actores:

**Supplicant:**El cliente que quiere autenticarse

**Authenticator:**Dispositivo que controla el acceso físico (AP o WLC). Intermediario.

**Authentication Server:**Servidor que valida las credenciales (RADIUS)

##### Tipos de EAP (de menor a mayor seguridad):

| MMééttooddoo
EEAAPP | CCóómmoo ssee aauutteennttiiccaa | CCaarraacctteerrííssttiiccaass ccllaavvee |
| --- | --- | --- |
| LEAP | Usuario/contraseña | Propietario Cisco, usa WEP. Obsoleto. |
| EAP- FAST | PPC (Protected Access Credentials) | Propietario Cisco. Crea túnel TLS usando PAC. |
| PEAP | Certificado del servidor | Crea túnel TLS usando servidor RADIUS. |
| EAP- TLS | Certificado (servidor- cliente) | Requiere certificados digitales (servidor y cliente). Más seguro, más difícil de desplegar. |

#### Cifrado e Integridad

| Protocolo | Algoritmo cifrado | Algoritmo integridad | Cert WPA | Estado |
| --- | --- | --- | --- | --- |
| TKIP | Basado en RC4 (WEP) | MIC + Secuencia + Timestamp | WPA | Obsoleto |
| CCMP | AES | CBC-MAC | WPA2 | Estándar actual |
| GCMP | AES | GMAC | WPA3 | Más seguro, Wi-Fi 6 |

#### Certificaciones WPA (Wi-Fi Alliance)

- **Personal (PSK/pre-shared key):**Una sola clave para todos (redes domésticas)
- **Enterprise (802.1X):**Usa servidor RADIUS con credenciales individuales (redes corporativas)

| Certificación | Protocolo Cifrado/Integridad | Autenticación |
| --- | --- | --- |
| WPA | TKIP / 802.1X | PSK / Enterprise |
| WPA2 | CCMP / 802.1X | PSK / Enterprise |
| WPA3 | GCMP / 802.1X | PSK / Enterprise |

##### WPA3 adicionales:

- **PMF (Protected Management Frames):**Protege de ataques (Deauth) de sus aspectos. Entre Access Points.
- **SAE (Simultaneous Auth of Equals):**Protege contra ataques de diccionario cuando se usa modo PSK. Es más seguro.

---

## 6.0 Automation and Programmability

### Automatización y Programabilidad de Red

#### ¿Por qué Automatizar?

Las redes tradicionales se configuran**manualmente**switch a switch, router a router, con CLI. En redes grandes esto genera:

- **Escala:**Cientos de dispositivos que configurar manualmente.
- **Error humano:**Inconsistencias de configuración entre dispositivos.
- **Tiempo:**Cambios que deberían tardar minutos tardan horas o días.
La automatización permite hacer cambios de forma programática, consistente y rápida.

#### Planes de Red

| Plano | Función | Ejemplo |
| --- | --- | --- |
| Data Plane | Reenvía los paquetes (acción) | Switching L2, routing L3, NAT, ACL |
| Control Plane | Decide cómo reenviar (inteligencia) | OSPF, STP, ARP, tabla de rutas |
| Management Plane | Gestión del dispositivo | SSH, Telnet, SNMP, Syslog |

### Arquitecturas de Red Modernas (SDN y Diseño)

#### Underlay vs Overlay

- **Underlay (Infraestructura):**la red física real (cables, routers, switches, IGP como OSPF).
- Proporciona conectividad IP básica.
- **Overlay (Superposición):**red virtual construida sobre la Underlay mediante túneles. Proporciona conectividad lógica independiente de la topología física.
**VXLAN (Virtual Extensible LAN):**protocolo de Overlay (usa UDP puerto 4789).

- **Función:**extender redes de Capa 2 (VLANs) a través de una red de Capa 3 (Underlay).
- **Ventaja:**permite hasta 16 millones de segmentos lógicos (VNI de 24 bits), superando el límite de 4094 de las VLANs tradicionales.

#### Cisco SD-Access (Software-Defined Access)

**Enfoque:**Campus / Enterprise (LAN).

**Concepto clave:**"Fabric" — una red unificada y automatizada.

##### Componentes:

- **Edge Nodes:**switches donde se conectan los usuarios finales (PCs, APs, IoT)
- **Border Nodes:**conectan la Fabric con redes externas (Internet, WAN, Data Center)
- **Control Plane:**usa el protocolo LISP. Separa la identidad del usuario (quién es) de su ubicación (dónde está)
- **Data Plane:**usa VXLAN para tunelizar el tráfico de los usuarios a través de la red física (Underlay)

#### Cisco SD-WAN

**Enfoque:**WAN, conexión entre sucursales.

**Concepto clave:**desacoplar el hardware del control para usar múltiples transportes (MPLS, Internet,

4G/5G) simultáneamente.

- **Ventaja:**en lugar de tener un enlace MPLS caro y uno de Internet en standby, SD-WAN usa ambos a la vez y enruta el tráfico dinámicamente según la aplicación (ej. VoIP por MPLS, tráfico web por Internet).

##### Componentes:

- **vManage:**GUI centralizada (Dashboard)
- **vSmart:**Controlador (distribuye políticas y rutas)
- **vBond:**Orquestador (autentica y conecta los routers)
- **WAN Edge:**routers físicos o virtuales en las sucursales

#### Cisco ACI (Application Centric Infrastructure)

**Enfoque:**Data Center.

**Topología:**Spine-Leaf estricta.

**Controlador:**APIC (Application Policy Infrastructure Controller).

**Concepto clave:**basado en políticas (Policy-based).

- En lugar de configurar CLI switch por switch, el administrador define "Contratos" (quién puede hablar con quién a nivel de aplicación) y el APIC despliega automáticamente la configuración en toda la red.

#### Resumen — ¿Dónde se usa cada tecnología?

| Tecnología | Enfoque / Escenario | Controlador Principal |
| --- | --- | --- |
| SD-Access | Campus / LAN Empresarial | DNA Center (LISP/VXLAN) |
| SD-WAN | WAN / Conexión de Sucursales | vManage |
| ACI | Data Center (Spine-Leaf) | APIC |

#### Gestión de Red: DNA Center vs Meraki

##### Cisco DNA Center (on-premises / privado):

- Controlador local (se instala en un servidor o VM en tus instalaciones)
- Gestiona redes empresariales tradicionales (Catalyst, etc.) mediante APIs y CLI
- Enfoque**IBN (Intent-Based Networking):**traduce la intención del negocio a configuración de red y verifica continuamente que se cumpla

##### Cisco Meraki (100% Cloud):

- Gestión 100% a través de un Dashboard en la nube de Cisco
- No requiere controlador local (no hay hardware dedicado a gestionar)
- El plano de datos (tráfico de usuarios) va directo a su destino; solo el plano de gestión (configuración, logs) viaja a la nube de Meraki

### AI y Machine Learning en Redes

Incorporación reciente al CCNA 200-301. No requiere matemáticas ni programación — el examen pide entender los CONCEPTOS y diferenciar los tipos de aprendizaje, no implementarlos.

#### ¿Qué es la Inteligencia Artificial (AI)?

Uso de computadoras para simular inteligencia, permitiéndoles reconocer patrones, aprender, tomar decisiones y resolver problemas. Ejemplos cotidianos: asistentes virtuales (Siri, Alexa), sistemas de recomendación (Netflix, YouTube), coches autónomos, chatbots (ChatGPT), juegos avanzados (AlphaGo, Stockfish).

#### ¿Qué es Machine Learning (ML)?

Subconjunto de la AI centrado en permitir que las computadoras aprendan de los datos y mejoren con el tiempo, SIN programación explícita: los algoritmos identifican patrones en los datos y los usan para predecir o decidir.

**Jerarquía:** AI ⊃ Machine Learning ⊃ Deep Learning (cada uno es subconjunto del anterior). No toda AI usa ML, pero ML es el motor de la mayoría de la AI moderna.

**Ciclo básico de ML:** Datos de entrada → Entrenamiento del modelo (identifica patrones) → El modelo entrenado predice/decide sobre datos NUEVOS.

#### Los 4 Tipos Principales de Machine Learning

No son excluyentes — se pueden combinar (ej. deep learning puede entrenarse con cualquiera de los otros tres métodos).

#### 1. Supervised Learning (Aprendizaje Supervisado)

Se entrena con datos ETIQUETADOS — cada entrada tiene su respuesta correcta ya asignada; el modelo aprende la relación entre datos y etiquetas.

*Ejemplo:* entrenar con fotos etiquetadas "gato"/"perro" para clasificar fotos nuevas.

| ✅ Ventajas | ❌ Desventajas |
| --- | --- |
| Alta precisión si hay datos etiquetados; sencillo de entender e implementar | Requiere datasets grandes y etiquetados (caro/lento); limitado a las etiquetas usadas en entrenamiento |

#### 2. Unsupervised Learning (Aprendizaje No Supervisado)

Se entrena con datos SIN ETIQUETAR — el modelo descubre patrones, estructuras o clusters por sí mismo.

*Ejemplo:* fotos de gatos y perros sin etiquetar; el modelo las agrupa en dos clusters por características compartidas, sin saber qué representa cada uno.

| ✅ Ventajas | ❌ Desventajas |
| --- | --- |
| No necesita datos etiquetados; puede revelar patrones ocultos | Requiere interpretación humana de los resultados; precisión menor que supervised para tareas específicas |

#### 3. Reinforcement Learning (Aprendizaje por Refuerzo)

El modelo ("agente") aprende interactuando con un ENTORNO, recibiendo recompensas o penalizaciones según sus acciones, mejorando para maximizar su rendimiento.

*Ejemplos:* coches autónomos, IA de juegos (AlphaGo, ajedrez), robótica.

| ✅ Ventajas | ❌ Desventajas |
| --- | --- |
| Aprende comportamientos complejos difíciles de programar; se adapta a entornos dinámicos | Requiere mucho tiempo/cómputo; con recompensas mal diseñadas puede optimizar resultados a corto plazo |

#### 4. Deep Learning (Aprendizaje Profundo)

Subconjunto especializado de ML con redes neuronales artificiales, inspirado en el cerebro: los datos pasan por múltiples capas ocultas ("hidden layers") y cada una extrae características cada vez más abstractas. Estructura: capa de entrada → capas ocultas → capa de salida. Puede entrenarse con cualquiera de los otros 3 métodos.

| ✅ Ventajas | ❌ Desventajas |
| --- | --- |
| Excelente con datos grandes y no estructurados (imágenes, audio, texto); estado del arte en visión, NLP y conducción autónoma | Muy exigente en cómputo y datos; "caja negra" — difícil interpretar cómo decide |

#### Predictive AI vs Generative AI

Son dos APLICACIONES que aprovechan el machine learning (especialmente deep learning), no tipos de aprendizaje en sí.

| Tipo | Qué hace | Aplicación en Networking |
| --- | --- | --- |
| Predictive AI | Analiza datos HISTÓRICOS para predecir resultados/tendencias | Predicción de congestión (QoS/EtherChannel), detección de amenazas, mantenimiento predictivo |
| Generative AI | Aprende patrones para CREAR contenido nuevo (texto, imágenes, audio) | Generación de documentación, configuraciones desde un diagrama, ayuda en troubleshooting, scripts de automatización |

> ⚠️ Generative AI conlleva riesgos: mal uso (deepfakes, plagio), calidad limitada por los datos de entrenamiento, copyright, y "alucinaciones". Por eso NO se recomienda usar LLMs como fuente principal de estudio para el CCNA — no son suficientemente fiables. ⚠️ Siempre verificar manualmente cualquier configuración o script generado por AI antes de aplicarlo a una red real.

#### Funciones de AI en Cisco Catalyst Center (antes DNA Center)

| Función | Qué hace |
| --- | --- |
| AI Network Analytics | Establece el baseline "normal" de la red con ML y detecta anomalías fuera de ese baseline; da recomendaciones de optimización |
| MRE (Machine Reasoning Engine) | Análisis de causa raíz automático ante un problema, sugiere o aplica correcciones — reduce el tiempo de resolución |
| AI Endpoint Analytics | Identifica y clasifica endpoints, detecta dispositivos no autorizados, simplifica el onboarding |
| AI-Enhanced RRM | Optimiza Wi-Fi ajustando canal/potencia de los APs, balancea carga y reduce interferencias |

**Mini-Quiz de Repaso**

**1. ¿Qué tipo de ML imita la estructura del cerebro humano?**
→ Deep Learning (redes neuronales artificiales).

**2. Das fotos de gatos y perros SIN decir cuál es cuál, y el modelo las agrupa solo. ¿Tipo?**
→ Unsupervised Learning.

**3. Un coche autónomo aprende con "recompensas" por quedarse en su carril y "penalizaciones" por chocar. ¿Tipo?**
→ Reinforcement Learning.

**4. ¿Qué función de Catalyst Center hace análisis de causa raíz automático?**
→ MRE (Machine Reasoning Engine).

**5. ¿Por qué NO depender de ChatGPT para estudiar el CCNA?**
→ Riesgo de "alucinaciones" — puede generar información incorrecta con total confianza.

### Virtualización y Cloud

#### Servidor sin Virtualización

Tradicionalmente hay relación 1 a 1: un sistema operativo por servidor físico (ej. uno para web, otro para email, otro para base de datos). Meter todos los servicios en un único OS es mala idea (sin aislamiento, un fallo afecta a todos), pero un servidor físico por app es caro e ineficiente (CPU/RAM/Storage/NIC infrautilizados).

#### Virtualización: Hipervisores

La virtualización rompe esa relación 1 a 1: permite correr varios sistemas operativos (VMs) en un mismo servidor físico. El**hipervisor**(o VMM, Virtual Machine Monitor) gestiona y asigna los recursos de hardware (CPU, RAM) a cada VM.

##### Type 1 (Bare-metal / Nativo):

- Corre directamente sobre el hardware
- Ejemplos: VMware ESXi, Microsoft Hyper-V
- Eficiente: pocos recursos para sí mismo, más para las VMs
- Estándar en Data Centers

##### Type 2 (Hosted / Alojado):

- Corre como un programa más, encima de un Host OS (Windows, macOS, Linux)
- Ejemplos: VMware Workstation, Oracle VirtualBox
- Raro en Data Centers; común en uso personal (ej. CML corriendo dentro de VMware Workstation en tu PC)
El OS que corre directamente en el hardware se llama**Host OS**. El OS que corre dentro de una

VM se llama**Guest OS**.

**Beneficios de la virtualización (VMware):**partición de recursos, aislamiento de fallos, encapsulación (mover/copiar una VM como un archivo), independencia de hardware, reducción de costes (CapEx y

OpEx).

#### Redes Virtuales

Las VMs se conectan entre sí y a la red externa mediante un**virtual switch (vSwitch)**que corre en el hipervisor. Igual que un switch físico, sus puertos pueden ser access o trunk y usar VLANs para separar

VMs a nivel 2.

#### Cloud Computing (NIST SP 800-145)

##### 5 características esenciales:

| Característica | Resumen |
| --- | --- |
| On-demand self- service | El cliente aprovisiona recursos él mismo, sin tratar con el proveedor |
| Broad network access | Acceso estándar desde cualquier dispositivo (móvil, laptop...) |
| Resource pooling | Recursos compartidos entre clientes (multi-tenant), asignados dinámicamente |
| Rapid elasticity | Se puede escalar arriba/abajo rápido; parece un pool infinito |
| Measured service | Uso medido y facturado (pay-per-use), visible para cliente y proveedor |

##### 3 modelos de servicio:

| Modelo | Qué controla el
proveedor | Qué controla el cliente |
| --- | --- | --- |
| SaaS (Software as a Service) | Todo: infraestructura, OS, app | Solo usa la app (ej. Office 365, Gmail) |
| PaaS (Platform as a Service) | Infraestructura, OS, herramientas | Despliega sus propias apps (ej. AWS Lambda, Google App Engine) |
| IaaS (Infrastructure as a Service) | Solo infraestructura física | OS, storage, apps (ej. AWS EC2, Google Compute Engine) |

##### 4 modelos de despliegue:

- **Private:**uso exclusivo de una organización. Puede ser on-premises u off-premises, y puede estar gestionada por un tercero.
- **Community:**uso exclusivo de un grupo de organizaciones con intereses comunes (el menos común).
- **Public:**uso abierto al público en general. El más común (AWS, Azure, GCP...).
- **Hybrid:**combinación de dos o más de los anteriores.
**Conexión a la nube:**por Internet (barato, fiexible, menos seguro — se recomienda VPN) o por WAN privada (ej. MPLS, más seguro y caro).

#### Contenedores

Paquetes de software que incluyen una app y sus dependencias (binarios y librerías), pero**sin sistema operativo propio**. Corren sobre un**Container Engine**(ej. Docker Engine), que a su vez corre sobre un único Host OS compartido (normalmente Linux).

**Diferencia clave con las VMs:**cada VM incluye su propio OS; los contenedores comparten un único OS con el host.

**Container Orchestrator:**gestiona el despliegue, escalado y ciclo de vida de muchos contenedores (imprescindible en arquitecturas de microservicios, donde puede haber miles). Ejemplos:**Kubernetes**(el más usado) y**Docker Swarm**.

##### VMs vs Contenedores:

|  | VMs | Contenedores |
| --- | --- | --- |
| Arranque | Minutos | Milisegundos |
| Tamaño en disco | Decenas de GB | Decenas de MB |
| Uso CPU/RAM | Mayor | Menor |
| Aislamiento | Alto (cada una con su OS; un fallo no afecta a las demás) | Menor (si el OS compartido cae, afecta a todos) |
| Portabilidad | Buena (entre hosts con el mismo hipervisor) | Mejor (más ligeros, casi cualquier servicio de contenedores) |

#### VRF (Virtual Routing and Forwarding)

Permite dividir**un router físico en varios routers virtuales**, cada uno con su propia tabla de enrutamiento. Es el equivalente, a nivel de router, de lo que las VLANs son para un switch (separar dominios). VRF es un concepto de**Capa 3**: no afecta a interfaces L2 del switch, solo a interfaces de router, SVIs y routed ports.

- El tráfico de una VRF**no**se reenvía a otra VRF (salvo VRF Leaking, fuera del temario CCNA).
- Lo que aquí se ve es en realidad**VRF-lite**(VRF sin MPLS). El uso típico de VRF "completo" es junto a MPLS, pero eso no entra en el CCNA.
**Caso de uso típico:**un ISP que da servicio a varios clientes desde el mismo router físico. Ventajas:

Aísla el tráfico de cada cliente (cada uno en su propia VRF).

```
  Permite que los clientes usen rangos de IP solapados (ej. dos clientes con 192.168.1.0/24 )
```

- sin confiicto — sin VRF esto daría error en el router.

##### Config:

```
! 1. Crear las VRFs (modo global)
ip vrf CUSTOMER1
ip vrf CUSTOMER2
!
! 2. Asignar interfaces a cada VRF
interface g0/0
 ip vrf forwarding CUSTOMER1 ! OJO: esto borra la IP configurada en la
interfaz
 ip address 192.168.1.1 255.255.255.252 ! Hay que volver a configurarla
después
!
interface g0/2
 ip vrf forwarding CUSTOMER2
 ip address 192.168.1.1 255.255.255.252 ! Misma IP que G0/0, sin
conflicto: VRF distinta
```

##### Comandos Show:

```
show ip vrf ! Ver VRFs creadas e interfaces asignadas
show ip route ! Tabla de rutas GLOBAL (vacía si todas
las interfaces están en VRFs)
show ip route vrf CUSTOMER1 ! Tabla de rutas de esa VRF concreta
ping vrf CUSTOMER1 192.168.1.2 ! Hacer ping especificando la VRF (si no,
usa la tabla global)
```

Si una interfaz no está en ninguna VRF, sus rutas aparecen en la tabla global y queda aislada de las interfaces que sí están en VRFs.

### JSON, XML y YAML

Formatos de datos usados para intercambiar información entre sistemas y APIs.

#### JSON (JavaScript Object Notation)

Formato ligero y muy usado en REST APIs. Legible por humanos y máquinas.

##### Tipos de datos:

```
    String: texto entre comillas dobles "valor"
    Number: numérico 42 o 3.14
    Boolean: true / false
    null: ausencia de valor null
    Object: pares clave-valor entre llaves { }
    Array: lista de valores entre corchetes [ ]
```

##### Ejemplo:

```
  {
    "hostname": "R1",
    "interfaces": [
     {
       "name": "GigabitEthernet0/0",
       "ip": "192.168.1.1",
       "mask": "255.255.255.0",
       "status": "up"
     },
     {
       "name": "GigabitEthernet0/1",
       "ip": "10.0.0.1",
       "mask": "255.255.255.252",
       "status": "up"
     }
    ],
    "ospf_enabled": true
  }
```

#### XML (eXtensible Markup Language)

Formato basado en etiquetas (similar a HTML). Más verboso que JSON. Usado por NETCONF y algunas

APIs antiguas.

##### Reglas:

```
    Todo el contenido va entre una etiqueta de apertura <tag> y una de cierre </tag> .
```

- Debe haber un único elemento raíz.
```
    Los atributos van dentro de la etiqueta de apertura: <interface name="Gi0/0"> .
```

##### Ejemplo:

```
  <device>
    <hostname>R1</hostname>
    <interfaces>
     <interface>
       <name>GigabitEthernet0/0</name>
       <ip>192.168.1.1</ip>
       <mask>255.255.255.0</mask>
     </interface>
    </interfaces>
  </device>
```

#### YAML (YAML Ain't Markup Language)

Formato muy legible por humanos. Usado frecuentemente en Ansible (playbooks). Sensible a la**indentación**(usa espacios, nunca tabuladores).

##### Reglas:

```
    Clave-valor: clave: valor
    Lista: con guión - item
```

- Indentación: espacios (2 o 4), nunca tabs.
```
    Comentarios: con #
```

##### Ejemplo:

```
  ---
  hostname: R1
  interfaces:
    - name: GigabitEthernet0/0
     ip: 192.168.1.1
     mask: 255.255.255.0
     status: up
    - name: GigabitEthernet0/1
     ip: 10.0.0.1
     mask: 255.255.255.252
     status: up
  ospf_enabled: true
```

#### Comparativa

| Característica | JSON | XML | YAML |
| --- | --- | --- | --- |
| Legibilidad | Buena | Regular (verboso) | Excelente |
| Verbosidad | Media | Alta | Baja |
| Uso principal | REST APIs | NETCONF, APIs legacy | Ansible playbooks, config |
| Comentarios | No soporta | Sí (<!-- --> ) | Sí (#) |

### REST APIs

#### ¿Qué es una API?

Una**API (Application Programming Interface)**es una interfaz que permite que dos programas se comuniquen entre sí. Define las reglas de cómo se pueden hacer peticiones y qué respuestas se dan.

#### Northbound vs Southbound APIs (en arquitecturas SDN/Controller-based)

En una arquitectura basada en controlador (SDN), las APIs se clasifican según la dirección en la que "miran", tomando al controlador como referencia central:

| Tipo | Dirección | Qué conecta | Ejemplos |
| --- | --- | --- | --- |
| **Northbound API** | Controlador → arriba (aplicaciones) | El controlador expone datos/funciones a apps, orquestadores y el equipo de red (automatización, dashboards) | REST API, RESTCONF |
| **Southbound API** | Controlador → abajo (dispositivos) | El controlador configura y recoge datos de los switches/routers físicos o virtuales | OpenFlow, NETCONF, CLI/SNMP |

Truco para el examen: "North" (arriba) = hacia el software/usuario; "South" (abajo) = hacia el hardware de red. El controlador SDN es el punto intermedio entre ambas.

#### REST (Representational State Transfer)

**Arquitectura**(no protocolo) para diseñar APIs que usan HTTP. Es el estándar dominante en la gestión moderna de redes.

##### Características REST:

- **Stateless (sin estado):**Cada petición es independiente. El servidor no recuerda peticiones anteriores.
- **Client-Server:**El cliente y el servidor están separados.
- **Uniform Interface:**Interfaz uniforme para todos los recursos.
- **Cacheable:**Las respuestas pueden cachearse.

#### Métodos HTTP (CRUD)

| Método HTTP | Operación CRUD | Acción |
| --- | --- | --- |
| GET | Read | Obtener/leer un recurso |
| POST | Create | Crear un nuevo recurso |
| PUT | Update/Replace | Reemplazar completamente un recurso |
| PATCH | Update/Modify | Modificar parcialmente un recurso |
| DELETE | Delete | Borrar un recurso |

#### Códigos de Respuesta HTTP

| Código | Categoría | Significado |
| --- | --- | --- |
| 2xx | Éxito | 200 OK , 201 Created, 204 No Content |
| 4xx | Error del cliente | 400 Bad Request, 401 Unauthorized , 403 Forbidden, 404 Not Found |
| 5xx | Error del servidor | 500 Internal Server Error |

|  |  | 400 Bad Request |
| --- | --- | --- |
|  | Not Found |  |

| 404 |  |  |
| --- | --- | --- |

#### URIs y Recursos

Los recursos en una API REST se identifican por su**URI (Uniform Resource Identifier)**:

```
https://dna-center.empresa.com/dna/intent/api/v1/network-device
                              |____________ Recurso ____________|
```

#### APIs de Cisco

- **Cisco DNA Center API:**Gestión de dispositivos y automatización de red. Usa REST con JSON.
- **Cisco Meraki Dashboard API:**Gestión de la nube de Meraki. REST + JSON.
- **RESTCONF:**Protocolo estándar (RFC 8040) que usa HTTP/REST para gestionar dispositivos de red. Los datos se codifican en JSON o XML. Es la versión "moderna" de NETCONF.
- **NETCONF:**Protocolo estándar (RFC 6241) que usa XML sobre SSH (puerto 830) para configurar dispositivos de red. Más antiguo que RESTCONF.

### REST API Authentication

Añadido reciente al blueprint (junto a OAuth 2.0). Se apoya en los conceptos ya vistos de AAA y REST APIs.

#### ¿Por qué es Necesaria la Autenticación en una API?

Una API da acceso a una aplicación y sus datos. Sin autenticación, cualquier usuario malicioso podría enviar una llamada y recibir los datos sin verificar quién los pide. No todas las APIs la requieren — algunas son intencionalmente abiertas (datos públicos) — pero la mayoría de uso empresarial sí. Además, permite rastrear el uso con fines de analítica y facturación.

#### Repaso: Estructura de un Mensaje HTTP

- **Start line:** método HTTP + URL + versión
- **Headers:** metadatos — aquí vive la autenticación, en el header "Authorization"
- Línea en blanco
- **Body:** el contenido real del mensaje
> ⚠️ Todos los métodos de esta sección DEBEN usarse sobre HTTPS (HTTP+TLS), nunca sobre HTTP plano — sin cifrado TLS, credenciales o tokens viajan expuestos.

#### 1. Basic Authentication

El método más simple: envía usuario y contraseña en CADA petición, en el header Authorization, codificados en Base64 (usuario:contraseña).

> ⚠️ Codificación (encoding) ≠ Cifrado (encryption). Base64 NO es seguro — trivialmente reversible (decodificable en cualquier web tipo base64decode.org). Por eso Basic Auth SIEMPRE debe ir sobre HTTPS.

| ✅ Ventaja | ❌ Desventaja |
| --- | --- |
| Simple y fácil de implementar | Credenciales viajan en CADA petición — si son robadas, acceso total e indefinido hasta cambiar la contraseña |

#### 2. Bearer Authentication

Basado en TOKEN. El cliente se autentica ante un servidor de autorización (Auth Server, que puede ser distinto del Resource Server) y obtiene un **bearer token**. Luego lo incluye en cada petición: `Authorization: Bearer <token>`. "Bearer" = "portador": quien posea el token puede usarlo sin volver a demostrar identidad.

- Cliente solicita un token al Auth Server (ej. autenticándose con Basic Auth)
- Auth Server concede el token
- Cliente incluye el token en cada llamada al Resource Server
- Resource Server responde con el recurso solicitado
Mitigación de riesgo: los tokens EXPIRAN (desde 15 minutos hasta semanas/meses).

| ✅ Ventajas | ❌ Desventajas |
| --- | --- |
| Más seguro que Basic Auth (no reenvía credenciales reales); el token expira | Si es robado antes de expirar, el atacante lo usa igual; añade complejidad (refrescar tokens) |

#### 3. API Key Authentication

Usa una clave ESTÁTICA emitida por el proveedor. A diferencia del bearer token, NO expira automáticamente — válida hasta revocación manual.

**Formas de enviarla (de más a menos recomendada):**

- Header Authorization (recomendado)
- Como parámetro en la URL (NO recomendado — queda registrada en logs de servidores/proxies/navegadores)
- Como cookie (a veces en APIs basadas en navegador)

| ✅ Ventajas | ❌ Desventajas |
| --- | --- |
| Más fácil de implementar que Bearer; ideal para RASTREAR uso por cliente/empresa | Si es robada, acceso COMPLETO e indefinido hasta revocarla manualmente |

**Third-party API:** si una app de chatbot (2ª parte) usa la API de ChatGPT (3ª parte, ajena al usuario final y al desarrollador), OpenAI es el "tercero" de esa relación.

#### 4. OAuth 2.0

El framework más avanzado y seguro, orientado a **access delegation**: permite que una app de terceros tenga acceso LIMITADO a los recursos de un usuario SIN compartir sus credenciales reales. Es el mecanismo detrás de "Iniciar sesión con Google".

| Parte | Rol |
| --- | --- |
| Resource Owner | El dueño de la cuenta/datos |
| Client App | La app de terceros que solicita acceso |
| Authorization Server | Emite los access tokens tras la aprobación del usuario |
| Resource Server | El servidor que aloja el recurso protegido |

**Flujo (6 pasos):**

- La Client App solicita autorización al Resource Owner
- El Resource Owner concede autorización (inicia sesión y aprueba)
- La Client App intercambia esa autorización por un access token con el Auth Server
- El Auth Server emite el access token
- La Client App incluye el token en su petición al Resource Server
- El Resource Server valida el token y devuelve el recurso
Igual que en Bearer Auth, el access token expira pronto. Para no reautenticar cada vez, OAuth 2.0 usa un **refresh token**: permite pedir un access token nuevo SIN intervención del usuario.

#### Comparativa Final

| Método | ¿Auth Server? | ¿Expira solo? | Seguridad | Caso de uso típico |
| --- | --- | --- | --- | --- |
| Basic Auth | No | No | Bajo | APIs internas simples, pruebas |
| Bearer Auth | Sí | Sí (TTL corto/medio) | Medio-Alto | APIs modernas en general |
| API Key | No | No (hasta revocación) | Medio | Tracking de uso, APIs cloud/terceros |
| OAuth 2.0 | Sí | Sí (renovable con refresh token) | Alto | Acceso delegado, "login with X" |

**Mini-Quiz de Repaso**

**1. ¿Qué dos métodos involucran un Auth Server que emite tokens?**
→ Bearer Authentication y OAuth 2.0.

**2. ¿Por qué Base64 no es cifrado seguro?**
→ Es solo codificación, fácilmente reversible — no encriptación. Por eso Basic Auth necesita HTTPS.

**3. ¿Diferencia clave entre Bearer Token y API Key?**
→ El Bearer Token expira automáticamente; la API Key es estática hasta revocación manual.

**4. ¿Cómo mejora OAuth 2.0 la seguridad frente a compartir credenciales?**
→ Una app de terceros accede a recursos SIN que el usuario comparta su contraseña real — usa tokens tras aprobación.

**5. ¿Qué evita reautenticarse cada vez que expira el access token en OAuth 2.0?**
→ El refresh token.

**6. ¿Dónde se recomienda incluir una API key, y dónde no?**
→ Recomendado: header Authorization. No recomendado: parámetro en la URL (queda expuesta en logs).

### Ansible, Puppet y Chef (Herramientas de Automatización)

Herramientas de**Configuration Management**que permiten automatizar la configuración y el despliegue de sistemas y dispositivos de red.

#### Comparativa General

| Característica | Ansible | Puppet | Chef |
| --- | --- | --- | --- |
| Lenguaje config | YAML (Playbooks) | Puppet DSL / Ruby | Ruby (Recipes/Cookbooks) |
| Arquitectura | Agentless (sin agente) | Agent-based | Agent-based |
| Protocolo | SSH / NETCONF | HTTPS (port 8140) | HTTPS |
| Protocolo control | Push (el servidor envía) | Pull (el agente descarga) | Pull (el agente descarga) |
| Curva aprendizaje | Baja | Alta | Alta |
| Popularidad en redes | Muy alta | Media | Media |

#### Ansible (el más importante para CCNA)

**Sin agente (agentless):**No requiere instalar nada en los dispositivos gestionados. Conecta por SSH o

NETCONF.

##### Arquitectura:

- **Control Node:**El servidor donde se ejecuta Ansible. Necesita Linux.
- **Managed Nodes:**Los dispositivos que se configuran (routers, switches, servidores). No necesitan Ansible instalado.
- **Inventory:**Archivo que lista los dispositivos gestionados (IPs, grupos).
- **Playbook:**Archivo YAML que define las tareas a ejecutar.
- **Play:**Conjunto de tareas para un grupo de dispositivos.
- **Task:**Una acción individual (ej. "configurar OSPF en el router").
```
    Module: Plugin que ejecuta una tarea concreta (ej. cisco.ios.ios_config ,
    ios_command ).
```

- **Template:**Archivo de configuración con variables (Jinja2).

##### Ejemplo de Playbook Ansible:

```
  ---
  - name: Configurar hostname en routers
    hosts: routers # Grupo del inventory
    gather_facts: no
    tasks:
     - name: Establecer hostname
       cisco.ios.ios_config:
         lines:
           - hostname
```

#### Puppet

**Con agente:**Requiere instalar el agente de Puppet en cada dispositivo gestionado.

- **Puppet Master:**Servidor central donde se almacenan las políticas.
- **Puppet Agent:**Corre en cada dispositivo. Descarga periódicamente (cada 30 min por defecto) las políticas del Master (**modelo Pull**) y aplica los cambios.
- Los agentes Puppet para dispositivos de red (routers/switches) son menos comunes que para servidores Linux/Windows.

#### Chef

**Con agente:**También basado en agentes.

- **Chef Server:**Servidor central.
- **Chef Workstation:**Donde el administrador escribe las recetas (Recipes) y libros de cocina (Cookbooks).
- **Chef Client (Agent):**Instalado en los nodos. Descarga y aplica la configuración del Chef Server (**modelo Pull**).
- La configuración se escribe en**Ruby DSL**.

### Terraform e Infrastructure as Code (IaC)

Cisco actualizó el blueprint del CCNA 200-301, sustituyendo "Ansible, Puppet y Chef" por "Ansible y Terraform" (la redacción usa "tales como", por lo que Puppet y Chef siguen siendo relevantes conceptualmente). Terraform es la incorporación más reciente — es examinable.

#### IaC — Repaso del Concepto

Práctica de aprovisionar y gestionar infraestructura mediante archivos de configuración legibles por máquina (código), en lugar de configuración manual vía CLI o GUI. Ansible, Puppet, Chef y Terraform son ejemplos de herramientas IaC, pero no todas sirven para el mismo propósito exacto. Beneficios: consistencia, escalabilidad y repetibilidad.

#### Configuration Management vs Infrastructure Provisioning

|  | Configuration Management | Infrastructure Provisioning |
| --- | --- | --- |
| Herramientas | Ansible, Puppet, Chef | Terraform |
| Qué hace | Gestiona infraestructura YA EXISTENTE: instala software, configura, mantiene el estado | Crea, modifica y elimina recursos desde cero (VMs, redes, storage...) |
| Enfoque | Configuración continua / mantenimiento | Aprovisionamiento inicial |
| Ejemplo típico | Aplicar OSPF en 50 routers ya desplegados | Crear 50 instancias de servidor virtual en AWS |

En la práctica se usan JUNTAS: Terraform aprovisiona (crea VMs, redes) y Ansible gestiona esos sistemas una vez creados. No son mutuamente excluyentes.

#### Infraestructura Mutable vs Inmutable

|  | Mutable | Inmutable |
| --- | --- | --- |
| Herramientas | Ansible, Puppet, Chef | Terraform |
| Cómo aplica cambios | Modifica el recurso EN SU SITIO | Nunca modifica: crea una versión NUEVA y destruye la antigua |
| Configuration drift | Puede ocurrir si no se gestiona bien | Prácticamente eliminado |

#### Enfoque Procedural (Imperativo) vs Declarativo

|  | Procedural / Imperativo | Declarativo |
| --- | --- | --- |
| Herramientas | Ansible, Chef | Terraform, Puppet |
| Qué define el usuario | Los PASOS EXACTOS, en orden | El ESTADO FINAL deseado — la herramienta calcula los pasos |
| Control vs Esfuerzo | Más control, más exigente | Más fácil de mantener, más consistente |

#### Terraform — Fundamentos

Herramienta IaC de código abierto de HashiCorp (adquirida por IBM en 2025). Es principalmente una herramienta de PROVISIONING, no de gestión continua — aunque puede hacer ambas cosas parcialmente. Como Ansible: modelo push y agentless. **Providers:** plataformas donde se despliega infraestructura — AWS, Azure, GCP, Kubernetes, y más de 1000 en total. Para el CCNA: existen integraciones con Cisco Catalyst Center, ACI e IOS XE.

| Componente | Función |
| --- | --- |
| Terraform Core | Software principal (en Go); procesa configuraciones e interactúa con providers vía sus APIs |
| Configuration Files | Definen el estado final deseado, en formato declarativo |
| State File | Rastrea el estado ACTUAL de la infraestructura desplegada |
| Providers | Plataformas sobre las que se despliega (AWS, Azure, Cisco ACI...) |

#### Workflow de Terraform (3 pasos)

- **Write:** se definen los recursos deseados (declarativo — "qué", no "cómo")
- **Plan:** analiza configuración + State File actual y muestra QUÉ CAMBIOS se van a realizar
- **Apply:** ejecuta el plan y aprovisiona/modifica/elimina los recursos
Existe un 4º paso opcional, Destroy, pero los tres principales del examen son Write, Plan, Apply.

#### Lenguaje de Terraform: HCL

Terraform Core está en Go. Los archivos de configuración se escriben en **HCL** (HashiCorp Configuration Language) — un DSL (Domain-Specific Language), especializado para una tarea concreta, que simplifica operaciones complejas frente a Python o Go, a costa de aprender su sintaxis propia.

#### Comparativa Final — Las 4 Herramientas de Automatización

| Herramienta | Tipo | Arquitectura | Enfoque | Lenguaje config |
| --- | --- | --- | --- | --- |
| Ansible | Configuration Management | Agentless (push) | Procedural (con algo declarativo) | YAML (Playbooks) |
| Puppet | Configuration Management | Agent-based (pull) | Declarativo | Puppet DSL / Ruby |
| Chef | Configuration Management | Agent-based (pull) | Procedural | Ruby (Recipes/Cookbooks) |
| Terraform | Infrastructure Provisioning | Agentless (push) | Declarativo | HCL |

**Mini-Quiz de Repaso**

**1. ¿Terraform es principalmente configuration management o provisioning?**
→ Provisioning (crear/modificar/eliminar infraestructura desde cero).

**2. ¿Qué enfoque usa Terraform: mutable o inmutable?**
→ Inmutable — para cambiar un recurso, crea uno nuevo y destruye el antiguo.

**3. ¿3 pasos principales del flujo de Terraform?**
→ Write, Plan, Apply.

**4. ¿En qué lenguaje está escrito Terraform Core, y en qué se escriben sus archivos de configuración?**
→ Core: Go. Configuración: HCL (DSL de HashiCorp).

**5. ¿Cómo llama Terraform a las plataformas (AWS, Azure, Cisco ACI...) donde despliega?**
→ Providers.

**6. ¿Terraform es agent-based o agentless? ¿Push o pull?**
→ Agentless, modelo push (igual que Ansible).
