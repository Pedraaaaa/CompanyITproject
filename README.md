# CompanyITproject

**Infraestructura IT empresarial virtualizada, segura y administrada centralmente.**

## Descripción

CompanyITproject es un proyecto académico de administración de sistemas que consiste en diseñar y configurar una red empresarial simulada mediante VMware, utilizando Windows Server 2025 y Windows 11.

El objetivo es crear un entorno corporativo realista, con administración centralizada de usuarios, equipos, permisos y servicios de red.

## Objetivos

- Diseñar una red empresarial virtualizada.
- Instalar y configurar Windows Server 2025.
- Implementar Active Directory y administrar usuarios y grupos.
- Configurar DNS y DHCP.
- Integrar equipos Windows 11 en el dominio.
- Aplicar políticas de seguridad mediante GPO.
- Configurar carpetas compartidas y permisos.
- Realizar pruebas de conectividad y funcionamiento.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| VMware | Virtualización de equipos |
| Windows Server 2025 | Servidor principal |
| Windows 11 | Equipos cliente |
| Active Directory | Gestión centralizada |
| DNS | Resolución de nombres |
| DHCP | Asignación de direcciones IP |
| GPO | Políticas de seguridad y administración |
| SMB / NTFS | Carpetas compartidas y permisos |

## Arquitectura

La infraestructura estará formada inicialmente por dos máquinas virtuales:

- **SERVER-01:** Windows Server 2025, encargado de gestionar el dominio y los servicios de red.
- **CLIENT-01:** Windows 11, conectado al dominio empresarial y administrado desde el servidor.

Ambas máquinas estarán conectadas mediante una red virtual configurada en VMware.

## Desarrollo del proyecto

El proyecto se desarrollará mediante sprints, documentando las tareas, configuraciones, pruebas y resultados obtenidos en cada fase.

## Autor

**Aleix**  
Proyecto académico ASIX1.

## Estado

En desarrollo.
