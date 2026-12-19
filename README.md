# 🌐 Fundamentos del Protocolo IPv6

> Práctica de Laboratorio: Autoconfiguración de direcciones IPv6 SLAAC con **Containerlab** y **GitHub Codespaces**. 

[![Containerlab](https://img.shields.io/badge/Containerlab-topology-blue?logo=docker)](https://containerlab.dev/)
[![GitHub Codespaces](https://img.shields.io/badge/GitHub-Codespaces-181717?logo=github)](https://github.com/features/codespaces)
[![Guía de estudio](https://img.shields.io/badge/Gu%C3%ADa_de_estudio-Fundamentos_del_Protocolo_IPv6-3f51b5?logo=materialformkdocs&logoColor=white)](https://github.com/ernestosv73/Fundamentos-del-Protocolo-IPv6)

## Autoconfiguración de direcciones IPv6 con SLAAC
### Topología de red IPv6 LAN con Nokia SR Linux
La topología de red fue configurada para su ejecución en una instancia de **GitHub Codespaces**. Para ejecutar la misma, siga los siguientes pasos:

1. **Crear un fork del repositorio**

   Un *fork* es una copia del repositorio en su propia cuenta de GitHub. Le permite ejecutar y modificar la práctica sin afectar al repositorio original.

   1. Inicie sesión en [GitHub](https://github.com/login). Si no tiene una cuenta, puede [crearla gratis](https://github.com/signup).
   2. En la página principal de este repositorio, haga clic en el botón **Fork**, ubicado arriba a la derecha.

      <img src="images/01-fork.png" alt="Parte superior de un repositorio de GitHub con el botón Fork recuadrado en naranja" width="650">

   3. En **Owner**, seleccione su usuario. Puede dejar el nombre propuesto en **Repository name**.
   4. Haga clic en **Create fork** y espere unos segundos.

   ✅ **Comprobación:** arriba a la izquierda debe figurar `su-usuario/nombre-del-repositorio` y, debajo, el texto *forked from*.

2. **Crear un Codespace desde su repositorio**

   Un *Codespace* es un entorno de desarrollo en la nube que se utiliza desde el navegador, con el editor VS Code y una terminal Linux. No es necesario instalar nada en su computadora.

   1. Verifique que se encuentra en **su fork** y no en el repositorio original.
   2. Haga clic en el botón verde **Code** y seleccione la pestaña **Codespaces**.
   3. Haga clic en **Create codespace on main**.

      <img src="images/02-crear-codespace.png" alt="Menú Code de GitHub con la pestaña Codespaces abierta y el botón Create codespace on main" width="380">

   4. Se abrirá una nueva pestaña del navegador. La primera vez, la preparación del entorno puede demorar varios minutos: no cierre la pestaña.
   5. Cuando finalice, verá una interfaz como la siguiente:

      <img src="images/03-entorno-codespace.png" alt="Entorno de GitHub Codespaces con cinco zonas numeradas: barra lateral, barra de actividades, editor, terminal y barra de estado" width="750">

      | N.º | Zona | Uso en la práctica |
      |:---:|---|---|
      | 1 | Barra lateral | Explorar los archivos del repositorio, entre ellos `ipv6slaac.yml` |
      | 2 | Barra de actividades | Cambiar de vista y acceder a las extensiones |
      | 3 | Editor | Ver y editar archivos |
      | 4 | Panel de terminal | Ejecutar los comandos de los siguientes pasos |
      | 5 | Barra de estado | Ver información del entorno, como la rama actual |

   ✅ **Comprobación:** en la terminal, ejecute `ls`. El archivo `ipv6slaac.yml` debe aparecer en la lista. Si no ve la terminal, ábrala desde el menú ☰ → **Terminal** → **New Terminal**.

   > 📝 **Nota:** el uso de Codespaces consume la cuota gratuita mensual de su cuenta personal de GitHub. Para volver a un Codespace ya creado, ingrese a [github.com/codespaces](https://github.com/codespaces) en lugar de crear uno nuevo.

3. Desde el workspaces ejecutar la topología con el comando clab deploy -t ipv6slaac.yml
4. Para acceder a la configuración de los dispositivos Nokia, consultar la documentación en https://containerlab.dev/manual/kinds/srl/
5. Para acceder a los hosts, se recomienda usar la extensión de Containerlab que integra VS Code el cual provee una interfaz gráfica para la visualización de la topología, captura de tráfico de red con Wireshark y simular eventos en los enlaces de comunicación.
6. Al final la práctica, ejecutar el comando clab destroy -t ipv6slaac.yml

---

<sub>Capturas de pantalla: [GitHub Docs](https://github.com/github/docs), © GitHub, Inc., bajo licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Sin modificaciones.</sub>
