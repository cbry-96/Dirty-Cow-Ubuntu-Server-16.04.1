# Dirty COW — Escalada de privilegios en Ubuntu Server 16.04.1

![CVE](https://img.shields.io/badge/CVE-2016--5195-red)
![Severidad](https://img.shields.io/badge/Severidad-Cr%C3%ADtica%20(CVSS%207.8)-red)
![Plataforma](https://img.shields.io/badge/Plataforma-Ubuntu%20Server%2016.04.1-orange)
![Bootcamp](https://img.shields.io/badge/4Geeks-Cybersecurity%20Bootcamp-blue)
![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen)

Laboratorio de escalada de privilegios explotando la vulnerabilidad **Dirty COW** (CVE-2016-5195), una condición de carrera en el subsistema *copy-on-write* del kernel de Linux que permite a un usuario sin privilegios escribir en archivos de solo lectura del sistema, obteniendo así **acceso como root**.

---

## Aviso ético

> Este laboratorio se ejecutó sobre una máquina virtual **deliberadamente vulnerable** (Ubuntu Server 16.04.1 sin parches de seguridad), en un entorno aislado y sobre equipos de mi propiedad. No se atacó ningún sistema de terceros. Las técnicas documentadas tienen fines **exclusivamente educativos, defensivos y de portafolio profesional**. Su uso contra sistemas sin autorización expresa y por escrito es ilegal.

---

## Resumen

| Indicador | Valor |
|-----------|-------|
| Máquina objetivo | Ubuntu Server 16.04.1 (kernel vulnerable a Dirty COW) |
| Vector | CVE-2016-5195 — condición de carrera en `copy-on-write` |
| Exploit | `40847.cpp` (EDB-ID 40847, Gabriele Bonacini) |
| Resultado | Escalada de privilegios: acceso como **root** |
| Flag capturada | `4GEEKS{Y0u_G0t_R00t}` |
| Contexto | Práctica del Bootcamp de Ciberseguridad de 4Geeks Academy |

---

## Entorno del laboratorio

- **Sistema objetivo:** Ubuntu Server 16.04.1 sin parches, ejecutado como máquina virtual.
- **Aislamiento:** red interna sin salida a Internet.
- **Acceso inicial:** usuario estándar sin privilegios de administración.

---

## Metodología

1. **Reconocimiento** — identificación del sistema operativo y versión del kernel.
2. **Identificación del vector** — verificación de que el kernel es vulnerable a CVE-2016-5195.
3. **Compilación del exploit** — compilación del código fuente `40847.cpp` en el sistema objetivo.
4. **Explotación** — ejecución del exploit para modificar `/etc/passwd` y sobrescribir la contraseña de root.
5. **Validación** — confirmación de acceso como root y captura del flag.

---

## Fase 1 — Reconocimiento

Verificación de la versión del kernel para confirmar que es vulnerable:

```bash
uname -r
cat /etc/os-release
```

Los kernels de Linux anteriores a la versión 4.8.3 son vulnerables a Dirty COW. Ubuntu 16.04.1 con kernel sin parchear cumple esta condición.

---

## Fase 2 — Compilación del exploit

El exploit `40847.cpp` modifica el archivo `/etc/passwd` aprovechando la condición de carrera en el mecanismo copy-on-write del kernel. Antes de ejecutarlo, realiza una copia de seguridad del archivo original.

```bash
g++ -Wall -pedantic -O2 -std=c++11 -pthread -o dcow 40847.cpp -lutil
```

---

## Fase 3 — Explotación

Ejecución del exploit con la opción `-s` para desactivar el *dirty writeback* y abrir una shell con privilegios de root:

```bash
./dcow -s
```

El exploit sobrescribe la entrada de root en `/etc/passwd` con una contraseña conocida (`dirtyCowFun`), permitiendo acceder como root.

![Ejecución del exploit y acceso como root](dirtyrootpasswoord.png)
*Ejecución exitosa del exploit: se obtiene una shell con privilegios de root.*

---

## Fase 4 — Validación

Confirmación del acceso como root y captura del flag del ejercicio:

```bash
whoami
# root
cat FlagUserRoot.txt
# 4GEEKS{Y0u_G0t_R00t}
```

![Flag capturada](flagroot.png)
*Captura del flag que confirma el acceso como root en el sistema objetivo.*

---

## Hallazgos

| ID | Hallazgo | CVE | Severidad |
|----|----------|-----|-----------|
| F-01 | Kernel vulnerable a Dirty COW — permite escalada de privilegios a root | CVE-2016-5195 | 🔴 Crítica (CVSS 7.8) |
| F-02 | Sistema sin parches de seguridad aplicados | — | 🔴 Crítica |

---

## Remediación

| Plazo | Acción |
|-------|--------|
| Inmediato | Actualizar el kernel a una versión parcheada (≥ 4.8.3) |
| Corto (7–30 días) | Aplicar todas las actualizaciones de seguridad pendientes (`apt update && apt upgrade`) |
| Medio (30–90 días) | Implementar gestión de parches automatizada y monitorización de integridad de archivos críticos (`/etc/passwd`, `/etc/shadow`) |

**Causa raíz:** kernel de Linux sin parches en un sistema expuesto. La mitigación de fondo es un ciclo de actualización y gestión de vulnerabilidades, no solo el parcheo de este CVE.

---

## Lecciones aprendidas

- **La escalada de privilegios no siempre requiere servicios expuestos.** Dirty COW se explota localmente, lo que demuestra que un atacante con acceso limitado (incluso por una web shell o SSH con usuario débil) puede comprometer todo el sistema.
- **La copia de seguridad antes de explotar es fundamental.** El exploit modifica `/etc/passwd`; sin backup, el sistema podría quedar inutilizable.
- **Los parches de kernel son críticos.** Esta vulnerabilidad se publicó en 2016 y afectó a kernels de Linux utilizados durante casi una década. Un sistema sin parchear es un sistema comprometido.

---

## Estructura del repositorio

```
Dirty-Cow-Ubuntu-Server-16.04.1/
├── README.md
├── 40847.cpp                  # Exploit CVE-2016-5195 (EDB-ID 40847)
├── FlagUserRoot.txt           # Flag del ejercicio
├── dirtyrootpasswoord.png     # Evidencia: ejecución del exploit
├── flagroot.png               # Evidencia: captura del flag
└── .gitignore
```

---

## Herramientas utilizadas

- **g++** — compilación del exploit
- **Ubuntu Server 16.04.1** — sistema objetivo vulnerable
- **VirtualBox** — virtualización y aislamiento del laboratorio

---

## Referencias

- [NVD — CVE-2016-5195 (Dirty COW)](https://nvd.nist.gov/vuln/detail/CVE-2016-5195)
- [Exploit-DB — 40847](https://www.exploit-db.com/exploits/40847)
- [dirtycow.ninja — Página oficial de la vulnerabilidad](https://dirtycow.ninja/)

---

## Créditos

Práctica basada en un ejercicio del **Bootcamp de Ciberseguridad de 4Geeks Academy**. La ejecución, las evidencias y la documentación de este repositorio son de elaboración propia.

El exploit `40847.cpp` es obra de Gabriele Bonacini, publicado bajo licencia GPL v3.

## Autor

**Bryan Calderón Herrera** · Ciberseguridad | Redes y Telecomunicaciones
[GitHub: cbry-96](https://github.com/cbry-96)
