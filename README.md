# Mini-SOC con Wazuh

Laboratorio personal de detección y respuesta ante incidentes. Simulé un ataque de fuerza bruta SSH, analicé las alertas, configuré un bloqueo automático y habilité el monitoreo de integridad de archivos.

**Autor:** Javier González, Ingeniero en Informática y Ciberseguridad
**Fecha:** diciembre de 2026

> Todas las pruebas se hicieron en máquinas virtuales propias, dentro de una red privada.

## Resultados

| Prueba | Resultado |
|---|---|
| Fuerza bruta SSH | Detectada con la regla 5712, nivel 10 |
| Bloqueo automático | IP bloqueada unos 2 segundos después de la alerta |
| Desbloqueo | Automático a los 3 minutos |
| Integridad de archivos | Creación, modificación y eliminación detectadas |

## Arquitectura

| Equipo | Función | IP |
|---|---|---|
| `wazuh-lab` | Servidor Wazuh 4.x: manager, indexer y dashboard (Ubuntu 24.04 LTS) | 192.168.45.147 |
| `wazuh-agent-lab` | Equipo Linux monitoreado con el agente Wazuh | 192.168.45.148 |
| Equipo Windows | Origen del ataque simulado | 192.168.45.1 |

Virtualización: VMware Workstation, con red NAT.

## Ejercicio 1: detección de fuerza bruta SSH

Desde PowerShell hice varios intentos de acceso con un usuario inexistente:

```powershell
1..4 | ForEach-Object { ssh usuariofalso@192.168.45.148 }
```

### Análisis de la alerta

| Campo | Valor |
|---|---|
| Fecha y hora | 21-12-2026, 16:51:25 (hora de Chile) |
| Equipo atacado | `wazuh-agent-lab` |
| IP de origen | 192.168.45.1 |
| Usuario intentado | `usuariofalso` |
| Regla y nivel | 5712, nivel 10 |
| MITRE ATT&CK | T1110 (Brute Force), táctica Credential Access |

![Origen y destino del ataque](capturas/01-alerta-5712-origen.png)
![Regla, nivel y técnica MITRE](capturas/02-alerta-5712-mitre.png)

### Interpretación

- **Regla 5710:** un intento con un usuario inexistente. Por sí solo puede ser un error de escritura.
- **Regla 5712:** correlaciona varios intentos desde la misma IP en poco tiempo, un patrón compatible con fuerza bruta.

En un caso real verificaría si hubo un acceso exitoso desde esa IP, identificaría su origen y revisaría si SSH necesita estar expuesto. También descartaría un falso positivo, como un script mal configurado.

## Ejercicio 2: respuesta automática

Configuré el servidor para bloquear durante 180 segundos la IP que active la regla 5712:

```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5712</rules_id>
  <timeout>180</timeout>
</active-response>
```

Al repetir el ataque:

| Hora | Regla | Evento |
|---|---|---|
| 17:04:32 | 5712 | Fuerza bruta detectada |
| 17:04:34 | 651 | IP bloqueada |
| 17:07:34 | 652 | IP desbloqueada |

![Detección, bloqueo y desbloqueo](capturas/03-bloqueo-automatico.png)

**Riesgo a considerar:** un bloqueo automático puede afectar a usuarios legítimos, por ejemplo si una oficina completa comparte la misma IP pública. Se reduce con bloqueos temporales, listas de IP permitidas y umbrales ajustados.

## Ejercicio 3: monitoreo de integridad de archivos

Configuré el agente para vigilar una carpeta en tiempo real:

```xml
<syscheck>
  <directories realtime="yes" check_all="yes" report_changes="yes">/opt/datos</directories>
</syscheck>
```

Luego creé, modifiqué y eliminé un archivo de prueba:

| Hora | Regla | Nivel | Evento |
|---|---|---|---|
| 17:14:46 | 554 | 5 | Archivo creado |
| 17:14:56 | 550 | 7 | Archivo modificado |
| 17:15:06 | 553 | 7 | Archivo eliminado |

![Alertas de integridad de archivos](capturas/04-integridad-archivos.png)

Este control ayuda a detectar cambios no autorizados en archivos sensibles o de configuración.

## Problema resuelto: Wazuh manager no iniciaba

- **Síntoma:** `agent_control` no podía conectarse a la base de datos interna (`queue/db/wdb`).
- **Diagnóstico:** `systemctl status wazuh-manager` mostró que el servicio había superado el tiempo límite de inicio.
- **Solución:** cerré los procesos pendientes y amplié el límite con un override de systemd. Después, los cuatro servicios quedaron activos y el agente se reconectó.

```ini
[Service]
TimeoutStartSec=600
```

## Uso de IA

Me ayudé con IA (Claude) para aprender y avanzar en este proyecto:

- **Con ayuda de la IA:** la guía paso a paso, las explicaciones, el diagnóstico del servicio y el borrador de este README.
- **Lo que hice yo:** montar las máquinas virtuales, escribir el bloque de respuesta automática, simular los ataques, hacer las pruebas y revisar las alertas en el panel.

## Qué aprendí

- Diferenciar un evento aislado de un patrón correlacionado.
- Analizar una alerta y relacionarla con MITRE ATT&CK.
- Configurar una respuesta automática y evaluar sus riesgos.
- Revisar filtros y rango de tiempo antes de concluir que no hay alertas.
- Diagnosticar servicios en Linux con `systemctl`.

## Próximos pasos

- [ ] Agregar un equipo Windows con Active Directory.
- [ ] Crear una regla de detección personalizada.
- [ ] Reforzar SSH con autenticación por llaves.
