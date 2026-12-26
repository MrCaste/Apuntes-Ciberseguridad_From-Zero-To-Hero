<div align="center">

# ⚔️ Apuntes de Ciberseguridad — From Zero To Hero

**Mis apuntes personales de ciberseguridad: fundamentos de sistemas, scripting y certificaciones ofensivas (HTB CPTS)**

![Ciberseguridad](https://img.shields.io/badge/Ciberseguridad-Ofensiva-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)
![CPTS](https://img.shields.io/badge/HTB-CPTS-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)
![CAPE](https://img.shields.io/badge/HTB-CAPE-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)
![Obsidian](https://img.shields.io/badge/Notas-Obsidian-00E5FF?style=for-the-badge&logo=obsidian&logoColor=black)
![Estado](https://img.shields.io/badge/Estado-En%20progreso-00FF9C?style=for-the-badge)
![Idioma](https://img.shields.io/badge/Idioma-Espa%C3%B1ol-00B8D4?style=for-the-badge)

</div>

---

## 📖 Sobre este repositorio

Este repositorio recoge mis notas de **ciberseguridad** en general: desde los **fundamentos de los sistemas operativos** (Linux y Windows) y el **scripting** (Bash, PowerShell y CMD), hasta la preparación de **certificaciones ofensivas** de Hack The Box: la **CPTS** (_Certified Penetration Tester Specialist_) y la **CAPE** (_Certified Active Directory Pentesting Expert_).

La idea es que sirva como **guía de consulta rápida** y como diario de aprendizaje: desde los conceptos básicos hasta la explotación de redes empresariales completas. Cada apunte está escrito con mis propias palabras, con comandos probados y la metodología que sigo en la práctica.

> 💡 **Filosofía:** entender el porqué de cada técnica antes de automatizarla. Prefiero la enumeración y la explotación manual para interiorizar lo que hace cada herramienta.

---

## 🗂️ Estructura

Las notas están pensadas para abrirse con **[Obsidian](https://obsidian.md/)**, de modo que los enlaces internos (`[[...]]`) y el grafo de conocimiento funcionen correctamente.

```text
.
├── .obsidian/                      # Configuración del vault
├── 1. 🐧 Fundamentos de Linux/     # Bases del sistema operativo Linux
├── 2. 🪟 Fundamentos de Windows/   # Bases de Windows (PowerShell + CMD)
├── 3. 📟 Bash Scripting/           # Scripting en Bash orientado a pentesting
├── 4. 🖥️ Windows Scripting/        # Scripting en PowerShell y CMD
├── 5. ⚔️ CPTS/                     # Certificación HTB CPTS (por módulos del path)
└── 6. 🧙‍♂️ CAPE/                    # Certificación HTB CAPE (Active Directory)
```

### Cómo usarlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/MrCaste/Apuntes-CPTS_From-Zero-To-Hero.git
   ```
2. Abre Obsidian → **Open folder as vault** → selecciona la carpeta clonada.
3. Navega por las carpetas `5. ⚔️ CPTS` / `6. 🧙‍♂️ CAPE` o usa el buscador (`Ctrl + Shift + F`) para encontrar comandos y técnicas.

También puedes leer los archivos `.md` directamente desde GitHub.

---

## 🎓 Certificaciones

### ⚔️ CPTS — Certified Penetration Tester Specialist

Apuntes organizados por módulos del _Penetration Tester Job Role Path_ de Hack The Box.

#### 🔰 Fundamentos
- [ ] Network Enumeration with Nmap
- [ ] Footprinting
- [ ] Information Gathering – Web Edition

#### 💥 Explotación y post-explotación
- [ ] File Transfers
- [ ] Shells & Payloads
- [ ] Using the Metasploit Framework
- [ ] Password Attacks
- [ ] Attacking Common Services
- [ ] Pivoting, Tunneling & Port Forwarding
- [ ] Active Directory Enumeration & Attacks

#### 🌐 Ataques web
- [ ] Attacking Web Applications with Ffuf
- [ ] Login Brute Forcing
- [ ] SQL Injection Fundamentals
- [ ] SQLMap Essentials
- [ ] Cross-Site Scripting (XSS)
- [ ] File Inclusion
- [ ] File Upload Attacks
- [ ] Command Injections
- [ ] Web Attacks
- [ ] Attacking Common Applications

#### 🔓 Escalada de privilegios
- [ ] Linux Privilege Escalation
- [ ] Windows Privilege Escalation

#### 📝 Cierre
- [ ] Documentation & Reporting
- [ ] Attacking Enterprise Networks

### 🧙‍♂️ CAPE — Certified Active Directory Pentesting Expert

Apuntes centrados en el ataque y la enumeración de **Active Directory**, organizados por módulos (y, dentro de cada uno, por secciones del propio módulo de HTB Academy).

- [ ] **Active Directory** _(Enumeration & Attacks)_ — Initial Enumeration · Sniffing out a Foothold · Hunting for a User · Spray Responsibly · Deeper Down the Rabbit Hole · Kerberoasting · ACLs · Stacking the Deck · Trusts & Forests · Attacking Forests.
- [x] **Active Directory LDAP** — enumeración "Living off the Land" con herramientas nativas de Windows (`Get-AD*`, `[adsisearcher]`, `dsquery`, `net`, `nltest`) y `nxc` desde Linux. Estructurado 1:1 con las secciones del módulo (Getting Started · Leveraging Search Filters · LDAP Enumeration · Putting it All Together).

---

## 🧱 Fundamentos del sistema operativo

Bases de cada SO orientadas a pentesting: moverte por la terminal, ficheros, usuarios y permisos, procesos, servicios, tareas programadas y red.

### 🐧 Fundamentos de Linux
Introducción y FHS · terminal, shell y prompt · navegación · ficheros y directorios · visualización y edición · usuarios, grupos y permisos · procesos y señales · paquetes y servicios · tareas programadas (cron) · red y conectividad.

### 🪟 Fundamentos de Windows
Dividido en dos intérpretes:

| Carpeta | Contenido |
|---|---|
| **PowerShell** | Introducción a Windows · navegación · ficheros · procesos y servicios · tareas programadas · usuarios, grupos y permisos · red y sistema. |
| **CMD** | Introducción a la consola · navegación · ficheros · procesos y servicios · tareas programadas (`schtasks`) · usuarios, red y enumeración. |

---

## 💻 Scripting

Automatización y programación orientada a seguridad ofensiva/defensiva.

### 📟 Bash Scripting
| # | Módulo |
|---|---|
| 1 | Fundamentos de Bash |
| 2 | Estructuras de Control |
| 3 | Manipulación de Cadenas y Datos |
| 4 | Funciones y Modularidad |
| 5 | Arsenal de Herramientas de Texto |
| 6 | Gestión de Ficheros y Sistema |
| 7 | Gestión de Procesos y Señales |
| 8 | Scripting Avanzado |
| 9 | Networking y Ciberseguridad con Bash |

### 🖥️ Windows Scripting
Dividido en dos intérpretes:

| Carpeta | Módulos |
|---|---|
| **PowerShell** | Fundamentos · Estructuras de Control · Objetos, Cadenas y Datos · Funciones y Modularidad · Ficheros y Sistema · Scripting Avanzado · Networking y Ciberseguridad. |
| **CMD** | Fundamentos · Estructuras de Control · Cadenas y Datos · Ficheros y Sistema · Networking y Ciberseguridad. |

---

## 🛠️ Herramientas habituales

| Categoría | Herramientas |
|-----------|--------------|
| Enumeración | `nmap`, `ffuf`, `gobuster`, `netexec` |
| Web | `Burp Suite`, `sqlmap`, `wfuzz` |
| Contraseñas | `hashcat`, `john`, `hydra` |
| Active Directory | `impacket`, `BloodHound`, `Evil-WinRM` |
| Pivoting | `chisel`, `proxychains`, `ligolo-ng` |

---

## 📚 Recursos recomendados

- [HTB Academy – Penetration Tester Path](https://academy.hackthebox.com/)
- [HackTricks](https://book.hacktricks.xyz/)
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)
- [GTFOBins](https://gtfobins.github.io/) · [LOLBAS](https://lolbas-project.github.io/)
- [RevShells](https://www.revshells.com/)

---

## ⚠️ Aviso legal

Todo el contenido de este repositorio tiene **fines exclusivamente educativos**. Las técnicas aquí descritas deben aplicarse únicamente en **entornos propios, laboratorios o sistemas sobre los que se tenga autorización expresa y por escrito**. No me hago responsable del uso indebido de esta información.

Estos apuntes son notas personales y no reproducen el material íntegro de HTB Academy.

---

## 🤝 Contribuciones

¿Has encontrado un error o quieres aportar algo? Abre un **issue** o un **pull request**, será bienvenido.

---

<div align="center">

**Hecho con 💚 por [MrCaste](https://github.com/MrCaste)**

_"Stay curious, keep hacking (ethically)."_

</div>
