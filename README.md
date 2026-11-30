# Web Security Agent Kit

Kit local para ayudar a un profesional de seguridad a ejecutar revisiones web autorizadas y repetibles. La IA puede coordinar el flujo y analizar artefactos; ZAP ejecuta perfiles pasivos o activos con alcance acotado.

## Requisitos

- Python 3.10 o posterior (sin dependencias Python externas)
- En Kali, `zap-baseline.py`/`zap-full-scan.py` instalado con ZAP; si no está disponible, Docker Engine instalado y en ejecución
- Autorización escrita del propietario del sistema

## Inicio rápido

```bash
python3 pentest.py init https://staging.example.com --authorized --expires 2026-12-31
python3 pentest.py plan
python3 pentest.py run
```

`init` crea `scope.json` local, ignorado por Git. Marca `--authorized` solo después de recibir autorización para probar ese host. Usa un archivo por evaluación/cliente y revisa siempre `scope.json` antes de ejecutar. `run` solicita confirmación interactiva; en Kali usa el script ZAP local si está disponible y, si no, intenta la imagen oficial de ZAP en Docker. Guarda los resultados en `artifacts/<fecha-hora>/`.

## Perfiles

- `baseline` (predeterminado): rastreo limitado y análisis pasivo. Detecta señales como cabeceras, cookies y contenido expuesto. No valida intrusivamente la explotabilidad.
- `active`: pruebas dinámicas con ZAP Full Scan que envían payloads de detección a entradas de la aplicación. Solo se admite para entornos declarados `dev` o `staging`; puede afectar el comportamiento de la aplicación. No lo uses en producción ni con datos reales.

Para un entorno de staging autorizado, crea el alcance activo de forma explícita:

```bash
python3 pentest.py init https://staging.example.com --authorized --expires 2026-12-31 --profile active --environment staging
python3 pentest.py plan
python3 pentest.py run
```

Antes de iniciar el perfil activo, `run` exige escribir `ACTIVE <host>`. Los reportes de ZAP (`report.html`, `report.json`, `report.md`) incluyen las alertas, ubicaciones y, cuando están disponibles, el payload (`attack`) y evidencia observada (`evidence`).

**Una alerta de escáner no demuestra por sí sola que se obtuvo acceso.** Confirma manualmente las alertas con cuentas y datos de prueba, y documenta petición/respuesta redactadas, precondiciones, impacto y corrección usando [`plantilla-hallazgo.md`](plantilla-hallazgo.md). No inventes una cadena de acceso si ZAP solo detectó una configuración o una versión. ZAP Full Scan envía ataques de prueba y puede tardar bastante; el límite `-m 5` del kit limita el tiempo de rastreo, no necesariamente la duración total del escaneo.

## Comandos

- `doctor`: muestra sistema operativo y herramientas disponibles en el equipo actual.
- `init URL --authorized --expires YYYY-MM-DD [--profile baseline|active] [--environment dev|staging]`: registra el host autorizado y el perfil.
- `plan`: valida autorización, vencimiento, URL y resolución DNS; muestra el plan, no escanea.
- `run`: repite las validaciones, pide confirmación y ejecuta el perfil registrado.

El alcance permite únicamente el host indicado. No se siguen objetivos adicionales ni se permiten IP privadas, loopback, link-local o nombres locales. Ningún perfil reemplaza la revisión manual de autorización, lógica de negocio ni validación del impacto.

## Seguridad operativa

- Ejecuta el proyecto desde un equipo y una red controlados.
- Usa cuentas y datos de prueba de mínimo privilegio; el MVP no configura autenticación.
- La confirmación interactiva es una barrera operativa, no sustituye el contrato ni el permiso del cliente.
- Los resultados pueden contener información sensible. `artifacts/` y `scope.json` no se versionan; almacénalos y elimínalos según el acuerdo del cliente.
- Antes de publicar este repositorio, revisa historial Git, alcance local y artefactos.

## Uso desde Kali Linux

Abre una terminal en el repositorio y ejecuta primero `python3 pentest.py doctor`. Si tu instalación de ZAP incluye el script del perfil, no hace falta Docker. Si solo tienes Docker instalado, el kit usa la imagen estable oficial. Si ambos están disponibles, prioriza ZAP local.

Si Kali encuentra un comando `docker` pero el Engine no está disponible, instala el paquete correcto:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker info --format '{{.ServerVersion}}'
```

El ejecutor usa `sudo docker` cuando el Engine no es accesible directamente. No es necesario añadir tu usuario al grupo `docker` (ese grupo concede privilegios equivalentes a root).

## Uso con una IA de programación

Abre el repositorio en Codex u otra IA que lea `AGENTS.md` y solicita primero que muestre el plan desde `scope.json`. Para iniciar el escaneo, solicita explícitamente que ejecute `python3 pentest.py run`. La IA debe citar los artefactos y distinguir candidatos automáticos de fallos confirmados manualmente.

## Alcance del MVP

ZAP Baseline y Full Scan están disponibles como perfiles distintos. No incluye escaneo autenticado, pruebas de lógica de negocio, fuerza bruta, denegación de servicio, persistencia, extracción de datos ni explotación post-compromiso. Nuclei se detecta, pero todavía no se ejecuta desde el kit para evitar lanzar plantillas fuera de una selección revisada.
