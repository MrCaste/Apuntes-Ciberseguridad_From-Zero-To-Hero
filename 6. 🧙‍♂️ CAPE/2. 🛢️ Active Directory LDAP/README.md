# 🛢️ Active Directory LDAP

Apuntes del módulo **Active Directory LDAP** (ruta **CAPE** de HTB), orientados a la enumeración de AD mediante el protocolo **LDAP** y filtros de búsqueda, con un enfoque **"Living off the Land"**.

Las carpetas siguen **1:1 las secciones del módulo** de HTB Academy (4 grupos, 12 secciones).

> ⚙️ **Restricción de herramientas (a propósito):** solo se usan **herramientas nativas de Windows** (PowerShell, `[adsisearcher]`, `dsquery`, `net`, `nltest`, `ldifde`/`csvde`, `ldp.exe`) y **`nxc` (netexec) desde Linux**. Se dejan fuera `ldapsearch`, `windapsearch` y otras utilidades obsoletas o redundantes.

> ⚠️ Material para **entornos autorizados**: laboratorios, CTF y engagements con permiso expreso.

---

## 📚 Estructura del módulo

### 📂 Getting Started in Active Directory
1. **Active Directory Overview** — qué es AD, estructura (bosque/dominio/OU), objetos e identificadores.
2. **Why Enumerate AD?** — qué se puede leer con una cuenta básica, atributos clave, `userAccountControl`, naming contexts.
3. **Rights and Privileges in AD** — grupos de alto valor, `adminCount`, ACLs/ACEs, política de contraseñas.
4. **Microsoft Remote Server Administration Tools (RSAT)** — qué es, el módulo `ActiveDirectory`, por qué no instalarlo en el objetivo.
5. **The Power of NT AUTHORITY\SYSTEM** — enumerar como la cuenta de equipo (`HOST$`) sin credenciales de usuario.

### 📂 Leveraging Search Filters
1. **LDAP Overview** — qué es LDAP, puertos (389/636/3268/3269), bind, Base DN/scope/filtro.
2. **Active Directory Search Filters** — reglas de bits (OIDs 803/804/1941) y filtros "de combate".
3. **LDAP Search Filters** — sintaxis prefija, operadores, comodines, escapado.
4. **Enumerating Active Directory with Built-in Tools** — módulo `ActiveDirectory`, `[adsisearcher]`/.NET y utilidades de CMD.

### 📂 LDAP Enumeration
1. **LDAP Anonymous Bind** — probar el bind anónimo con `nxc` y qué filtra.
2. **Credentialed LDAP Enumeration** — `nxc ldap`: banderas, `--query`, módulos, BloodHound.

### 📂 Putting it All Together
1. **Active Directory LDAP - Skills Assessment** — metodología/checklist LotL (Windows + Linux).

---

## 🎯 Enfoque

Cada nota: concepto → sintaxis → tabla de referencia → ejemplos probados → nota de **aplicación en pentesting** → resumen. El hilo conductor es que **todo es LDAP por debajo**: aprendes el **filtro** una vez y lo reutilizas en PowerShell, ADSI, `dsquery` y `nxc`.

## 🔗 Relación con otros apuntes

- **Fundamentos de Windows** → el SO sobre el que corre AD (hives, credenciales, `lsass`).
- **⚔️ CPTS → Active Directory Enumeration & Attacks** → enumeración y ataque de AD con más herramientas.
