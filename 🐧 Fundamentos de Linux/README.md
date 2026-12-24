# 🐧 Fundamentos de Linux

Apuntes de los **fundamentos de Linux** orientados a ciberseguridad (HTB / CPTS): cómo moverte por la terminal, gestionar ficheros, usuarios, procesos, servicios, tareas programadas y red. La base que necesitas antes (o en paralelo) a los apuntes de **Bash Scripting**.

> ⚠️ Todo el material ofensivo (enumeración, privesc, shells) es para **entornos autorizados**: laboratorios, CTF y engagements con permiso explícito.

---

## 📚 Contenido

| # | Lección | Qué cubre |
|---|---|---|
| 1 | Introducción a Linux y su estructura | Kernel vs distro, familias, FHS, "todo es un fichero", rutas. |
| 2 | La terminal, la shell y el prompt | Terminal/shell/TTY, prompt, ayuda, historial, atajos, `$PATH`. |
| 3 | Navegación por el sistema de ficheros | `pwd`, `cd`, `ls`, `tree`, `find`/`locate`, comodines. |
| 4 | Gestión de ficheros y directorios | `touch`, `mkdir`, `cp`, `mv`, `rm`, enlaces, `tar`/`zip`. |
| 5 | Visualización y edición de ficheros | `cat`, `less`, `head`/`tail`, `wc`, `grep`, `nano`/`vim`. |
| 6 | Usuarios, grupos y permisos | UID/GID, `/etc/passwd`, `chmod`, `chown`, SUID, `sudo`. |
| 7 | Gestión de procesos y señales | `ps`, `top`, `kill`, jobs, `nohup`, `/proc`, `lsof`. |
| 8 | Paquetes y servicios | `apt`/`dpkg`, `systemctl`, `journalctl`, logs. |
| 9 | Tareas programadas | `cron`/`crontab`, `at`, systemd timers; privesc. |
| 10 | Red y conectividad básica | `ip`, DNS, `ss`/`netstat`, `curl`/`wget`, `nc`, `ssh`. |

---

## 🎯 Enfoque

Cada lección sigue el mismo patrón: concepto → sintaxis → tabla de referencia → ejemplos probados → nota de **aplicación en pentesting** → resumen. El objetivo es que sepas **operar en una shell de Linux ajena** con soltura: enumerar, moverte y entender el sistema.

## 🔗 Relación con otros apuntes

- **Bash Scripting** → automatizar lo que aquí haces a mano.
- **Fundamentos de Windows** → el equivalente en el otro sistema operativo.
