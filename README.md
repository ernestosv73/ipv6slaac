# 📡 Fundamentos del Protocolo IPv6

> Práctica de Laboratorio: Autoconfiguración de direcciones IPv6 SLAAC con **Containerlab** y **GitHub Codespaces**. 

[![Containerlab](https://img.shields.io/badge/Containerlab-topology-blue?logo=docker)](https://containerlab.dev/)
[![GitHub Codespaces](https://img.shields.io/badge/GitHub-Codespaces-181717?logo=github)](https://github.com/features/codespaces)

## Autoconfiguración de direcciones IPv6 con SLAAC
### Topología de red IPv6 LAN con Nokia SR Linux
La topología de red fue configurada para su ejecución en una instancia de **GitHub Codespaces**. Para ejecutar la misma, siga los siguientes pasos:
1. Crear un fork del repositorio
2. Desde su repositorio, crear un Codespaces.
3. Desde el workspaces ejecutar la topología con el comando clab deploy -t ipv6slaac.yml
4. Para acceder a la configuración de los dispositivos Nokia, consultar la documentación en https://containerlab.dev/manual/kinds/srl/
5. Para acceder a los hosts, se recomienda usar la extensión de Containerlab que integra VS Code el cual provee una interfaz gráfica para la visualización de la topología, captura de tráfico de red con Wireshark y simular eventos en los enlaces de comunicación.
6. Al final la práctica, ejecutar el comando clab destroy -t ipv6slaac.yml






## Author

- [@esanchezv73](https://github.com/ernestosv73/ipv6slaac)
- esanchez@ucasal.edu.ar

