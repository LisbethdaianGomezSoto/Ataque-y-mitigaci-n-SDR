<img src="imagenes/banner.svg" alt="Examen Final: Ataque y Mitigación" width="100%">

<p align="center">
  <a href="https://youtu.be/YpOuUZOspaU">
    <img src="https://img.shields.io/badge/▶_Ver_video_del_examen-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Ver video">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lisbeth_Gómez-2025--0701-0ea5e9?style=flat-square">
  <img src="https://img.shields.io/badge/GNS3-Lab-22c55e?style=flat-square">
  <img src="https://img.shields.io/badge/Telnet-vulnerable-ef4444?style=flat-square">
  <img src="https://img.shields.io/badge/SSHv2-mitigado-22c55e?style=flat-square">
</p>

---

## 🎯 Propósito del laboratorio

Esta práctica demuestra, dentro de un laboratorio aislado en GNS3, el riesgo de administrar equipos de red mediante **Telnet** (protocolo sin cifrado) y la mitigación correcta migrando a **SSH versión 2**, deshabilitando Telnet y restringiendo el origen de la administración mediante una ACL.

Todo el ataque se ejecutó únicamente contra equipos y cuentas de prueba creadas para este examen, dentro de una red interna sin conexión a producción.

---

## 🗺️ Topología

<p align="center">
  <img src="imagenes/01_topologia.png" alt="Topología del laboratorio" width="80%">
</p>


| Rol | Hostname | Interfaz | IP |
|---|---|---|---|
| Router | `R1-LGomez0701` | FastEthernet0/0 | 10.7.1.1/24 |
| Switch (gestión) | `SW1-LGomez0701` | VLAN 1 (SVI) | 10.7.1.2/24 |
| PC administradora | `Windows10-1` (Lisbeth) | Ethernet0 2 | 10.7.1.10/24 · gw 10.7.1.1 |
| Equipo atacante | `kaliii-1` | eth0 | 10.7.1.20/24 · gw 10.7.1.1 |

**Puerto espejo (SPAN) en SW1:** origen `Gi0/0` (enlace al router) → destino `Gi0/2` (enlace a Kali). Todo el tráfico de administración hacia R1 se copia hacia el atacante.

---

## ✅ Direccionamiento y conectividad base

Antes de iniciar el ataque se verificó el direccionamiento y la conectividad en cada equipo.

**Router `R1-LGomez0701`** con su IP configurada en FastEthernet0/0:

<p align="center">
  <img src="imagenes/02_verificacion_ip_r1.png" alt="Verificación de IP en R1" width="70%">
</p>

**Switch `SW1-LGomez0701`** con el puerto espejo (SPAN) activo — origen `Gi0/0`, destino `Gi0/2`:

<p align="center">
  <img src="imagenes/03_span_sw1.png" alt="Puerto espejo configurado en SW1" width="70%">
</p>

Estado de los puertos del switch: `Gi0/0` (router) y `Gi0/1` (PC) conectados normalmente, mientras que `Gi0/2` (Kali) queda en estado **`monitoring`**, confirmando que es destino de SPAN y no un puerto de switching normal:

<p align="center">
  <img src="imagenes/04_interfaces_sw1.png" alt="Estado de interfaces en SW1" width="80%">
</p>

**Conectividad PC administradora → router**, con la IP `10.7.1.10/24` y el ping exitoso hacia `10.7.1.1`:

<p align="center">
  <img src="imagenes/05_ping_conectividad_pc.png" alt="Ping de conectividad desde la PC administradora" width="55%">
</p>

**Conectividad desde el switch** hacia el router y hacia la PC administradora:

<p align="center">
  <img src="imagenes/06_ping_sw1.png" alt="Ping de conectividad desde SW1" width="55%">
</p>

> El puerto de Kali (`Gi0/2`) queda configurado como **destino de SPAN**, por lo que intencionalmente no participa del switching normal — solo recibe tráfico espejado, tal como se confirma arriba en `show interface status`.

---

<img src="imagenes/divisor-ataque.svg" alt="Fase de ataque" width="100%">

## 💻 Ataque: captura de sesión Telnet

![Diagrama de ataque](imagenes/02_ataque_telnet.svg)

Con el puerto espejo activo, se abrió Wireshark en `kali` (interfaz `eth0`, recibiendo el tráfico espejado desde `Gi0/2`) con el filtro `tcp.port == 23`, y desde `Windows10-1` se inició una sesión Telnet real hacia el router (`telnet 10.7.1.1`). El efecto se capturó en vivo: los paquetes `TELNET` aparecen en tiempo real en la lista de Wireshark mientras la sesión transcurre.

<p align="center">
  <img src="imagenes/07_ataque_wireshark_vivo.png" alt="Captura en vivo del ataque Telnet" width="85%">
</p>

### Evidencia: credenciales en texto claro

Sobre uno de los paquetes `TELNET` capturados se usó el menú contextual **Seguir → Flujo TCP (TCP Stream)**:

<p align="center">
  <img src="imagenes/08_seleccion_seguir_stream.png" alt="Selección de Seguir → Flujo TCP en Wireshark" width="80%">
</p>

Al reconstruir la conversación completa, se obtiene la sesión Telnet íntegra en texto plano:

<p align="center">
  <img src="imagenes/09_credenciales_texto_claro.png" alt="Usuario y contraseña en texto claro" width="55%">
</p>

Se observa claramente el prompt `Username:` seguido del usuario, y luego `Password: Cisco123!` — ambos sin ningún tipo de cifrado, carácter por carácter tal como se tecleó en la sesión.

### ⚠️ Explicación del riesgo

Telnet transmite **todo** el contenido de la sesión —usuario, contraseña y cada comando posterior— como texto plano dentro de los paquetes TCP. Cualquier persona con acceso al segmento de red, o como en este caso mediante un puerto espejo (SPAN), puede capturar el tráfico con una herramienta como Wireshark y leer las credenciales administrativas sin ningún esfuerzo de descifrado. Con esas credenciales, un atacante obtiene control total del equipo de red.

---

<img src="imagenes/divisor-mitigacion.svg" alt="Fase de mitigación" width="100%">

## 🔐 Mitigación: migración a SSHv2

<p align="center">
  <img src="imagenes/03_mitigacion_ssh.svg" alt="Mitigación SSHv2 y ACL" width="90%">
</p>

Se aplicó la misma lógica de mitigación en **ambos equipos de red** —`R1-LGomez0701` y `SW1-LGomez0701`— ya que los dos se administraban originalmente por Telnet (ver [`configs/R1-LGomez0701.cfg`](configs/R1-LGomez0701.cfg) y [`configs/SW1-LGomez0701.cfg`](configs/SW1-LGomez0701.cfg) completos):

```
ip domain-name lgomez.lab
service password-encryption

crypto key generate rsa modulus 2048
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3

access-list 10 permit host 10.7.1.10
access-list 10 deny any log

line vty 0 4
 login local
 transport input ssh
 access-class 10 in
```

| Control | Qué hace |
|---|---|
| `ip domain-name` | Requisito previo para poder generar las llaves RSA (el nombre de dominio forma parte de la identidad de la llave). |
| `service password-encryption` | Cifra (ofuscación tipo 7) cualquier contraseña en texto plano que quede almacenada en la configuración, además de los `secret` ya hasheados. |
| `crypto key generate rsa modulus 2048` | Genera el par de llaves RSA que SSH usa para cifrar toda la sesión; sin esto SSH no puede activarse. |
| `ip ssh version 2` | Fuerza la versión 2 del protocolo SSH, descartando la versión 1 (con vulnerabilidades conocidas). |
| `transport input ssh` | Elimina Telnet como opción de transporte en las líneas vty; solo SSH queda disponible (equivale a deshabilitar Telnet). |
| `access-list 10` + `access-class 10 in` | Restringe el origen de la administración: únicamente la IP 10.7.1.10 (`Windows10-1`) puede intentar abrir sesión en las vty; cualquier otra IP es rechazada y registrada (`log`). |

En `R1-LGomez0701` se verificó con `show ip ssh` que el protocolo quedó habilitado en **versión 2.0**, y con `show running-config | section line vty` que las líneas de administración solo aceptan SSH (`transport input ssh`), exigen `login local` y están restringidas por la ACL 10 (`access-class 10 in`):

<p align="center">
  <img src="imagenes/10_ssh_habilitado_r1.png" alt="SSH versión 2 habilitado y vty restringidas en R1" width="80%">
</p>

La misma mitigación se aplicó y se verificó en `SW1-LGomez0701`: tras generar su propio par de llaves RSA, `show ip ssh` confirma igualmente **SSH Enabled - version 2.0**, con su llave en formato SECSH:

<p align="center">
  <img src="imagenes/15_ssh_habilitado_sw1.png" alt="SSH versión 2 habilitado en SW1" width="80%">
</p>

---

## 🔁 Comprobación

**SSH conecta correctamente** desde la PC administradora, usando el usuario local `admin` y cifrado `aes256-cbc`; nótese que la llave RSA del router debe aceptarse la primera vez (fingerprint) y que el prompt final cambia a `R1-LGomez0701#`, confirmando la sesión administrativa:

<p align="center">
  <img src="imagenes/11_ssh_conexion_exitosa.png" alt="Conexión SSH exitosa" width="75%">
</p>

**Telnet ya no responde** — el mismo equipo que antes abría sesión por el puerto 23 ahora recibe un error de conexión, porque `transport input ssh` eliminó Telnet como transporte válido en las vty:

<p align="center">
  <img src="imagenes/12_telnet_rechazado.png" alt="Telnet rechazado" width="70%">
</p>

**El tráfico va cifrado** — se repitió exactamente el mismo procedimiento de captura en vivo con Wireshark en `kali`, ahora con el filtro `tcp.port == 22`. Todos los paquetes se etiquetan como protocolo `SSHv2` y contenido `Encrypted packet`:

<p align="center">
  <img src="imagenes/13_ssh_vivo_cifrado.png" alt="Captura en vivo del tráfico SSH cifrado" width="85%">
</p>

Al aplicar **Seguir → Flujo TCP** sobre esa misma conversación, lo único legible es el intercambio inicial de banners de versión (`SSH-2.0-Cisco-1.25` del router y `SSH-2.0-OpenSSH_for_Windows_8.1` del cliente) y la lista de algoritmos de cifrado que ambos soportan — información pública del protocolo, no de la sesión en sí. A partir de ahí, todo el contenido (usuario, contraseña y cualquier comando) aparece como bytes binarios ilegibles:

<p align="center">
  <img src="imagenes/14_ssh_stream_cifrado.png" alt="Flujo TCP de SSH mostrando contenido cifrado" width="80%">
</p>

A diferencia de la sesión Telnet, aquí no existe ningún punto del flujo donde se pueda leer un usuario o una contraseña: SSHv2 cifra la sesión completa de extremo a extremo.

---

## 📁 Configuraciones finales (Running-Config)

Para auditar el laboratorio, se adjuntan los archivos con las configuraciones finales extraídas directamente de los equipos mediante el comando `show running-config`:

*   🖧 **Router:** [`configs/R1-LGomez0701_running-config.txt`](configs/R1-LGomez0701_running-config.txt)
*   🔀 **Switch:** [`configs/SW1-LGomez0701_running-config.txt`](configs/SW1-LGomez0701_running-config.txt)

*(Nota: En estos archivos se puede verificar que `transport input ssh` está activo, que las llaves RSA fueron generadas y que la ACL 10 está aplicada).*

---


## 📂 Estructura del repositorio

```
examen-final-telnet-ssh/
├── README.md
├── configs/
│   ├── R1-LGomez0701.cfg
│   ├── SW1-LGomez0701.cfg
│   ├── R1-LGomez0701_running-config.txt
│   └── SW1-LGomez0701_running-config.txt
├── imagenes/
│   ├── banner.svg
│   ├── banner-final.svg
│   ├── divisor-ataque.svg
│   ├── divisor-mitigacion.svg
│   ├── 01_topologia.svg
│   ├── 02_ataque_telnet.svg
│   ├── 03_mitigacion_ssh.svg
│   ├── 02_verificacion_ip_r1.png
│   ├── 03_span_sw1.png
│   ├── 04_interfaces_sw1.png
│   ├── 05_ping_conectividad_pc.png
│   ├── 06_ping_sw1.png
│   ├── 07_ataque_wireshark_vivo.png
│   ├── 08_seleccion_seguir_stream.png
│   ├── 09_credenciales_texto_claro.png
│   ├── 10_ssh_habilitado_r1.png
│   ├── 11_ssh_conexion_exitosa.png
│   ├── 12_telnet_rechazado.png
│   ├── 13_ssh_vivo_cifrado.png
│   ├── 14_ssh_stream_cifrado.png
│   └── 15_ssh_habilitado_sw1.png
└── scripts/
    └── .gitkeep
```

---

<p align="center">
  <img src="imagenes/banner-final.svg" alt="Footer del repositorio" width="100%">
</p>

