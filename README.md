
<div align="center">

# 🖥️ SYSTEMS ADMINISTRATION

### Linux · Windows Server · Enterprise Infrastructure

![Systems](https://img.shields.io/badge/SYSTEMS-ADMINISTRATION-8B5CF6?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-111827?style=for-the-badge&logo=linux&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge)

**Administración, configuración y mantenimiento de sistemas e infraestructuras informáticas.**

[🌐 Technical Portfolio](https://laurasalasarrabal.github.io/) · [📚 Knowledge Base](https://github.com/laurasalasarrabal/asir-knowledge-base)

</div>

---

## 01 · About this repository

Este repositorio reúne proyectos y conocimientos desarrollados durante mi formación en Administración de Sistemas Informáticos en Red (ASIR).

Está orientado a la administración de sistemas operativos Linux y Windows, gestión centralizada de usuarios, administración de servicios y acceso remoto a infraestructuras informáticas.

---

## 02 · Technical projects

### 🌐 P05 — Disfrutando con Apache Guacamole

Implementación de una plataforma de acceso remoto centralizado mediante Apache Guacamole sobre Rocky Linux.

El proyecto permite administrar sistemas remotos desde un navegador web, integrando diferentes servicios y protocolos de comunicación.

Se trabaja también con Cockpit para facilitar la administración y supervisión del servidor Linux.

**Competencias adquiridas:**

- Instalación y configuración de Apache Guacamole.
- Administración de Rocky Linux.
- Gestión de servicios mediante systemd.
- Configuración de Apache Tomcat.
- Integración de bases de datos MariaDB.
- Administración de SELinux y firewalld.
- Supervisión de sistemas mediante Cockpit.
- Acceso remoto mediante SSH.

**Tecnologías:** Rocky Linux · Apache Guacamole · Tomcat · MariaDB · Cockpit · SSH

---

### 🏢 ASO — Active Directory

Implementación y administración de servicios de directorio mediante Windows Server.

El laboratorio está orientado a comprender la administración centralizada de usuarios, equipos y recursos dentro de una infraestructura empresarial.

Se trabaja con instalaciones de Windows Server con interfaz gráfica y Server Core.

**Competencias adquiridas:**

- Administración de Windows Server.
- Fundamentos de Active Directory.
- Gestión de usuarios y grupos.
- Administración de controladores de dominio.
- Gestión centralizada de recursos.
- Administración mediante interfaz gráfica y consola.

**Tecnologías:** Windows Server 2019 · Active Directory · Server Core · PowerShell

---

## 03 · Systems architecture

```mermaid
flowchart TD
    A[Administrador de sistemas] --> B[Infraestructura Linux]
    A --> C[Infraestructura Windows]

    B --> D[Apache Guacamole]
    B --> E[Cockpit]
    B --> F[Servicios Linux]

    C --> G[Active Directory]
    C --> H[Windows Server Core]

    G --> I[Usuarios y grupos]
    G --> J[Equipos y recursos]

    style A fill:#312e81,color:#fff
    style B fill:#7c3aed,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#047857,color:#fff
    style E fill:#047857,color:#fff
    style F fill:#047857,color:#fff
    style G fill:#1d4ed8,color:#fff
    style H fill:#1d4ed8,color:#fff
    style I fill:#1e293b,color:#fff
    style J fill:#1e293b,color:#fff
```

Representación conceptual de las diferentes áreas de administración de sistemas trabajadas.

---

## 04 · Technology stack

<div align="center">

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Rocky Linux](https://img.shields.io/badge/Rocky_Linux-10B981?style=for-the-badge&logo=rockylinux&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)

![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge)
![Active Directory](https://img.shields.io/badge/Active_Directory-2563EB?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

![Guacamole](https://img.shields.io/badge/Apache_Guacamole-8B5CF6?style=for-the-badge)
![Tomcat](https://img.shields.io/badge/Apache_Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![Cockpit](https://img.shields.io/badge/Cockpit-0284C7?style=for-the-badge)

![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## 05 · Technical competencies

| Competencia | Área de aplicación |
| :--- | :--- |
| Linux Administration | Rocky Linux, Debian y Ubuntu |
| Windows Administration | Windows Server |
| Identity Management | Active Directory |
| Remote Administration | Apache Guacamole y SSH |
| Service Management | systemd |
| Database Integration | MariaDB |
| System Monitoring | Cockpit |
| Access Control | Usuarios, grupos y permisos |
| Troubleshooting | Diagnóstico de incidencias |
| Documentation | Markdown, Git y Mermaid |

---

## 06 · Administration methodology

```mermaid
flowchart LR
    A[Installation] --> B[Configuration]
    B --> C[Administration]
    C --> D[Security]
    D --> E[Verification]
    E --> F[Documentation]

    style A fill:#312e81,color:#fff
    style B fill:#4338ca,color:#fff
    style C fill:#6d28d9,color:#fff
    style D fill:#7c3aed,color:#fff
    style E fill:#2563eb,color:#fff
    style F fill:#047857,color:#fff
```

---

## 07 · Administration principles

- Administración segura de usuarios y permisos.
- Principio de mínimo privilegio.
- Supervisión del estado de los servicios.
- Protección de credenciales.
- Diagnóstico y resolución de incidencias.
- Documentación de configuraciones.
- Verificación del funcionamiento de los sistemas.

---

## 08 · Related repositories

- [Network Security](https://github.com/laurasalasarrabal/network-security)
- [Cloud Infrastructure](https://github.com/laurasalasarrabal/cloud-infrastructure)
- [ASIR Knowledge Base](https://github.com/laurasalasarrabal/asir-knowledge-base)
- [Technical Portfolio](https://laurasalasarrabal.github.io/)

---

<div align="center">

### SYSTEMS · ADMINISTRATION · INFRASTRUCTURE

**Managing systems. Building reliable infrastructure.**

![Projects](https://img.shields.io/badge/PROJECTS-02-8B5CF6?style=for-the-badge)
![Status](https://img.shields.io/badge/STATUS-ACTIVE-10B981?style=for-the-badge)

</div>
