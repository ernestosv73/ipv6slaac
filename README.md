# 🌐 Fundamentos del Protocolo IPv6

> Práctica de Laboratorio: Autoconfiguración de Direcciones IPv6 sin Estado (SLAAC) con **Containerlab** y **GitHub Codespaces**. 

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

      <img src="images/01-fork.png" alt="Parte superior de un repositorio de GitHub con el botón Fork encerrado en un círculo rojo" width="650">

   3. En **Owner**, seleccione su usuario. Puede dejar el nombre propuesto en **Repository name**.
   4. Haga clic en **Create fork** y espere unos segundos.

   ✅ **Comprobación:** arriba a la izquierda debe figurar `su-usuario/nombre-del-repositorio` y, debajo, el texto *forked from*.

2. **Crear un Codespace desde su repositorio**

   Un *Codespace* es un entorno de desarrollo en la nube que se utiliza desde el navegador, con el editor VS Code y una terminal Linux. No es necesario instalar nada en su computadora.

   1. Verifique que se encuentra en **su fork** y no en el repositorio original.
   2. Siga la secuencia numerada en la imagen:

      - **(1)** Haga clic en el botón verde **Code**.
      - **(2)** Seleccione la pestaña **Codespaces**.
      - **(3)** Haga clic en **Create codespace on main**.

      <img src="images/02-crear-codespace.png" alt="Secuencia para crear un Codespace: 1, botón Code; 2, pestaña Codespaces; 3, botón Create codespace on main" width="450">

   3. Se abrirá una nueva pestaña del navegador. La primera vez, la preparación del entorno puede demorar varios minutos: no cierre la pestaña.
   4. Cuando finalice, verá una interfaz como la siguiente. Los números indican el orden en que usará cada elemento:

      <img src="images/03-entorno-codespace.png" alt="Entorno de Codespaces con cuatro elementos numerados: 1, archivo ipv6slaac.yml; 2, pestaña Terminal; 3, comando clab deploy; 4, icono de la extensión Containerlab" width="850">

      | N.º | Elemento | Uso en la práctica |
      |:---:|---|---|
      | 1 | Archivo `ipv6slaac.yml` | Contiene la definición de la topología. Haga clic para verlo en el editor |
      | 2 | Pestaña **Terminal** | Permite ejecutar los comandos de la práctica |
      | 3 | Línea de comandos | Aquí se escribe el comando para desplegar la topología (paso 3) |
      | 4 | Extensión **Containerlab** | Muestra la topología en forma gráfica y permite acceder a los hosts (paso 5) |

   ✅ **Comprobación:** en la terminal, ejecute `ls`. El archivo `ipv6slaac.yml` debe aparecer en la lista. Si no ve la terminal, ábrala desde el menú ☰ → **Terminal** → **New Terminal** (*Nuevo terminal*).

   > 📝 **Nota:** el uso de Codespaces consume la cuota gratuita mensual de su cuenta personal de GitHub. Para volver a un Codespace ya creado, ingrese a [github.com/codespaces](https://github.com/codespaces) en lugar de crear uno nuevo.

3. Desde el workspaces ejecutar la topología con el comando clab deploy -t ipv6slaac.yml
4. Para acceder a la configuración de los dispositivos Nokia, consultar la documentación en https://containerlab.dev/manual/kinds/srl/
5. Para acceder a los hosts, se recomienda usar la extensión de Containerlab que integra VS Code el cual provee una interfaz gráfica para la visualización de la topología, captura de tráfico de red con Wireshark y simular eventos en los enlaces de comunicación.

   Con la topología en ejecución, siga la secuencia numerada en la imagen:

   - **(1)** Haga clic en el icono de **Containerlab**, en la barra lateral izquierda.

   *Acceso a los hosts*

   - **(2)** En **Running Labs**, despliegue **slaac-lab (vscode)** y haga clic derecho sobre **PC1**.
   - **(3)** En el menú, seleccione **Access** y luego **Attach shell**. Se abrirá una terminal dentro de PC1. Repita el procedimiento para acceder a PC2, PC3 y PC4.

   *Topología y captura de tráfico*

   - **(4)** Haga clic en **slaac-lab (vscode)** para ver la topología.
   - **(5)** Haga clic derecho sobre el enlace que conecta **PC2** con **switch-nokia**. El menú permite capturar el tráfico con Wireshark (**Capture**) o simular eventos en el enlace (**Link Impairments**).

   <img src="images/04-entorno-vscode.png" alt="Extensión Containerlab en VS Code: 1, icono de Containerlab; 2, nodo PC1; 3, opción Access del menú; 4, laboratorio slaac-lab; 5, enlace entre PC2 y switch-nokia" width="850">

6. Al final la práctica, ejecutar el comando clab destroy -t ipv6slaac.yml
