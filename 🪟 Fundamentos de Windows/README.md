# 🪟 Fundamentos de Windows

Apuntes de los **fundamentos de Windows** orientados a ciberseguridad (HTB / CPTS): cómo moverte por la consola, gestionar ficheros, usuarios, procesos, servicios, tareas programadas y red. Separados en **dos carpetas** según el intérprete, igual que los apuntes de *Windows Scripting*.

> ⚠️ Todo el material ofensivo (enumeración, privesc, persistencia) es para **entornos autorizados**: laboratorios, CTF y engagements con permiso explícito.

---

## 📂 Estructura

```
Fundamentos de Windows/
├── 0. El sistema operativo por dentro…   → lección común (SO, rutas, hives, credenciales)
├── PowerShell/                           → el intérprete moderno (objetos .NET)
└── CMD/                                  → la consola heredada (texto plano)
```

### 🧩 Común (sistema operativo)

| # | Lección |
|---|---|
| 0 | El sistema operativo por dentro (rutas, hives y credenciales) |

Explica el propio Windows —kernel/`lsass`, `System32` vs `SysWOW64`, el Registro y sus hives (**SAM**, **SYSTEM**, **SECURITY**, **SOFTWARE**) y los almacenes de credenciales (**DPAPI**, **Vault**, NTDS.dit)— con comandos válidos desde ambos intérpretes.

### 💠 PowerShell

| # | Lección |
|---|---|
| 1 | Introducción a Windows desde PowerShell |
| 2 | Navegación por el sistema de ficheros |
| 3 | Gestión de ficheros y directorios |
| 4 | Procesos y servicios |
| 5 | Tareas programadas |
| 6 | Usuarios, grupos y permisos |
| 7 | Red y sistema |

### ⬛ CMD

| # | Lección |
|---|---|
| 1 | Introducción a la consola de Windows (CMD) |
| 2 | Navegación por el sistema de ficheros |
| 3 | Gestión de ficheros y directorios |
| 4 | Procesos y servicios |
| 5 | Tareas programadas (schtasks) |
| 6 | Usuarios, red y enumeración del sistema |

---

## 🎯 Enfoque

Cada lección: concepto → sintaxis → tabla de referencia → ejemplos probados → nota de **aplicación en pentesting** → resumen. El objetivo es operar con soltura en un Windows ajeno, tanto si caes en una shell `cmd.exe` como si tienes PowerShell.

## 🔀 PowerShell vs CMD: ¿cuál uso?

| Situación | Mejor opción |
|---|---|
| Enumeración rica, filtrado, scripting | **PowerShell** (objetos). |
| Reverse shell / RCE básico | Muchas veces solo tienes **CMD**. |
| Binarios LOLBAS (`net`, `sc`, `schtasks`, `reg`) | Iguales desde ambos. |

Desde una shell `cmd` limitada puedes saltar a PowerShell: `powershell -nop -ep bypass`.

## 🔗 Relación con otros apuntes

- **Fundamentos de Linux** → el equivalente en el otro sistema operativo.
- **Windows Scripting** (PowerShell / CMD) → automatizar y programar lo que aquí haces a mano.
