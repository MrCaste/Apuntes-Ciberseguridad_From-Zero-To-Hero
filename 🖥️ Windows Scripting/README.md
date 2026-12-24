<div align="center">

# 🪟 Apuntes de Windows Scripting

**PowerShell y CMD / Batch orientados a ciberseguridad y pentesting**

![PowerShell](https://img.shields.io/badge/PowerShell-5.1%20%2F%207-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![CMD](https://img.shields.io/badge/CMD-Batch-4D4D4D?style=for-the-badge&logo=windowsterminal&logoColor=white)
![Obsidian](https://img.shields.io/badge/Notas-Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white)
![Idioma](https://img.shields.io/badge/Idioma-Espa%C3%B1ol-00B8D4?style=for-the-badge)

</div>

---

## 📖 Sobre estos apuntes

Apuntes de scripting en Windows con el mismo enfoque que los de **Bash Scripting**: entender el porqué de cada construcción antes de automatizarla, con comandos probados y aplicaciones reales de **pentesting** (recon, post-explotación, privesc, transferencia de ficheros y Active Directory).

Se separan en dos lenguajes:

- **PowerShell** — el shell moderno de Windows, basado en objetos. Es la herramienta principal en entornos Windows y Active Directory.
- **CMD / Batch** — el intérprete clásico, limitado pero **universal**, imprescindible para shells restringidas, RCE y *living off the land*.

> ⚠️ **Aviso legal:** todo el contenido tiene **fines exclusivamente educativos**. Las técnicas ofensivas deben aplicarse únicamente en **entornos propios, laboratorios o sistemas con autorización expresa por escrito**.

---

## 🗂️ Estructura

```text
Windows Scripting/
├── PowerShell/
│   ├── 1. Fundamentos de PowerShell
│   ├── 2. Estructuras de Control
│   ├── 3. Objetos, Cadenas y Datos
│   ├── 4. Funciones y Modularidad
│   ├── 5. Ficheros y Sistema
│   ├── 6. Scripting Avanzado
│   └── 7. Networking y Ciberseguridad
└── CMD/
    ├── 1. Fundamentos de CMD
    ├── 2. Estructuras de Control
    ├── 3. Cadenas y Datos
    ├── 4. Ficheros y Sistema
    └── 5. Networking y Ciberseguridad
```

---

## 🧭 Contenido

### 🔵 PowerShell

**1. Fundamentos**
- ¿Qué es PowerShell y por qué en ciberseguridad
- Ejecución de scripts, Execution Policy y perfiles
- Cmdlets, Get-Help, Get-Command y descubrimiento
- El pipeline de objetos
- Variables, tipos de datos y operadores
- Comillas, here-strings y expansión

**2. Estructuras de Control** — condicionales · switch · bucles · break/continue
**3. Objetos, Cadenas y Datos** — arrays · hashtables y PSCustomObject · strings y regex · JSON/CSV/XML
**4. Funciones y Modularidad** — funciones y parámetros · validación y pipeline · return y scope · módulos y dot-sourcing
**5. Ficheros y Sistema** — ficheros · providers · procesos/servicios/tareas · WMI/CIM y registro
**6. Scripting Avanzado** — manejo de errores · debugging · parámetros de script · color y progreso
**7. Networking y Ciberseguridad** — peticiones web · enumeración de red y DNS · transferencia y download cradles · reverse/bind shells · enumeración privesc · exfiltración, AMSI y evasión

### ⚫ CMD / Batch

**1. Fundamentos** — qué es CMD · scripts batch · variables (`%%` vs `!!`) · argumentos y `%~` · redirecciones y errorlevel
**2. Estructuras de Control** — if/else · bucles for · goto/call/subrutinas
**3. Cadenas y Datos** — manipulación de cadenas · findstr y herramientas de texto
**4. Ficheros y Sistema** — gestión de ficheros · enumeración del sistema · registro con `reg`
**5. Networking y Ciberseguridad** — enumeración de red · transferencia (certutil/bitsadmin) · privesc y LOLBAS

---

## 🔗 PowerShell vs CMD vs Bash (chuleta rápida)

| Tarea | Bash | PowerShell | CMD |
|---|---|---|---|
| Variable | `x=5` | `$x = 5` | `set x=5` |
| Leer variable | `$x` | `$x` | `%x%` |
| Comentario | `#` | `#` | `REM` / `::` |
| Condición | `if [ ]` | `if ( )` | `if ` |
| Igualdad | `-eq` / `==` | `-eq` | `==` / `equ` |
| Bucle rango | `for i in {1..10}` | `1..10 \| %{ }` | `for /l %%i in (1,1,10)` |
| Salida de comando | `$(cmd)` | `$(cmd)` | `for /f ... in ('cmd')` |
| grep | `grep` | `Select-String` | `findstr` |
| Descargar | `wget`/`curl` | `iwr -OutFile` | `certutil` / `curl` |
| null | `/dev/null` | `$null` / `Out-Null` | `nul` |

---

## 📚 Recursos recomendados

- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)
- [LOLBAS](https://lolbas-project.github.io/) · [GTFOBins](https://gtfobins.github.io/)
- [RevShells](https://www.revshells.com/)
- [PowerSploit](https://github.com/PowerShellMafia/PowerSploit) · [Nishang](https://github.com/samratashok/nishang)
- [HackTricks — Windows](https://book.hacktricks.xyz/windows-hardening/windows-local-privilege-escalation)

---

<div align="center">

_"Living off the land — ethically."_

</div>
