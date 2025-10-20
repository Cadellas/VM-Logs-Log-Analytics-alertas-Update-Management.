## Entorno del laboratorio

- `Suscripción:` Azure subscription 1
- `Región:` West Europe
- `VM principal:` vmwsrv-01 (Windows Server, Azure virtual machine)
- `Orquestación de revisiones:` Administración de Azure: implementación segura (Azure-orchestrated)
- `Portal:` Update Manager (experiencia nueva)
- `Política detectada:` RequestDisallowedByPolicy al crear Configuración de mantenimiento. Solución:      rogramar actualizaciones directamente desde Update Manager.

## Evidencias
Ver carpeta [`/evidencia`](./evidencia):

- `01-overview.png`   =====> `Comenzar de Update Manager.`
- `02-maquinas.png`   ====> `Lista de máquinas mostrando estado de evaluación.`
- `03-on-demand.png`  =====> `Asistente de Actualización única (VM seleccionada).`
- `04-job-succeeded.png`   =====> `Historial con job Succeeded.`
- `05-pendientes-uno-incompatible-uno.png`   =====> `VM con 1 actualización pendiente.`
- `06-evidencia/06-schedule.png`   =====> `Programar actualizaciones creado.`

