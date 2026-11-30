# Web Security Agent Kit

Kit local para ayudar a un profesional de seguridad a ejecutar una revisión web autorizada y repetible. La IA coordina el flujo y analiza los artefactos; ZAP realiza el escaneo de línea base. El perfil inicial es pasivo y de bajo impacto.

## Requisitos

- Python 3.10 o posterior (sin dependencias Python externas)
- En Kali, `zap-baseline.py` instalado con ZAP; si no está disponible, Docker Engine instalado y en ejecución
- Autorización escrita del propietario del sistema

## Inicio rápido

```bash
python3 pentest.py init https://staging.example.com --authorized --expires 2026-12-31
python3 pentest.py plan
python3 pentest.py run
```

`init` crea `scope.json` local, ignorado por Git. Marca `--authorized` solo después de recibir autorización para probar ese host. Usa un archivo por evaluación/cliente y revisa siempre `scope.json` antes de ejecutar. `run` solicita confirmación interactiva; en Kali usa `zap-baseline.py` instalado localmente y, si no lo encuentra, intenta usar la imagen oficial de ZAP en Docker. Guarda los resultados en `artifacts/<fecha-hora>/`.

## Comandos

- `doctor`: muestra sistema operativo y herramientas disponibles en el equipo actual.
- `init URL --authorized --expires YYYY-MM-DD`: registra un host exacto y autorización declarada.
- `plan`: valida autorización, vencimiento, URL y resolución DNS; muestra el plan, no escanea.
- `run`: repite las validaciones, pide confirmación y lanza ZAP Baseline.

El alcance permite únicamente el host indicado. No se siguen objetivos adicionales ni se permiten IP privadas, loopback, link-local o nombres locales. El escaneo de línea base no es una prueba de penetración completa; revisa manualmente las alertas y valida su impacto antes de reportarlas como vulnerabilidades.

## Seguridad operativa

- Ejecuta el proyecto desde un equipo y una red controlados.
- Usa credenciales de prueba de mínimo privilegio; el perfil actual no configura autenticación.
- La confirmación interactiva es una barrera operativa, no sustituye el contrato ni el permiso del cliente.
- Los resultados pueden contener información sensible. `artifacts/` y `scope.json` no se versionan; almacénalos y elimínalos según el acuerdo del cliente.
- Antes de publicar este repositorio, revisa historial Git, alcance local y artefactos.

## Uso desde Kali Linux

Abre una terminal en el repositorio y ejecuta primero `python3 pentest.py doctor`. Si tu instalación de ZAP incluye `zap-baseline.py`, no hace falta Docker. Si solo tienes Docker instalado, el kit usa la imagen estable oficial. Si ambos están disponibles, prioriza el ZAP local.

Si Kali encuentra un comando `docker` pero `doctor` indica que el Engine no está disponible, instala el paquete correcto y levanta el servicio:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker info --format '{{.ServerVersion}}'
```

El ejecutor usa `sudo docker` cuando el Engine no es accesible directamente. No es necesario añadir tu usuario al grupo `docker` (ese grupo concede privilegios equivalentes a root).

## Uso con una IA de programación

Abre el repositorio en Codex u otra IA que lea `AGENTS.md` y solicita: “Prepara una evaluación de línea base para la URL autorizada de `scope.json`; primero muéstrame el plan”. La IA debe mostrar el plan antes de ejecutar. Para iniciar el escaneo, solicita explícitamente que ejecute `python3 pentest.py run`.

## Alcance del MVP

Solo ZAP Baseline: rastreo acotado y análisis pasivo de respuestas. No incluye explotación, escaneo autenticado, pruebas de lógica de negocio, fuzzing, fuerza bruta, denegación de servicio ni validación automática de vulnerabilidades. Nuclei queda fuera del perfil de ejecución inicial para evitar disparar plantillas activas sin selección y revisión explícitas.
