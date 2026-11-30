# Instrucciones del agente

Este repositorio automatiza evaluaciones web autorizadas. Antes de cualquier ejecución:

1. Lee `README.md` y `scope.json`.
2. Confirma que la URL y el host están dentro del alcance autorizado y que la autorización no ha vencido.
3. Presenta al usuario el plan con `python3 pentest.py plan`.
4. Ejecuta únicamente el perfil registrado. El perfil `active` requiere que el usuario lo haya solicitado explícitamente, que el alcance sea `dev` o `staging`, y que confirme la cadena `ACTIVE <host>`.
5. Resume resultados citando evidencia de `artifacts/`; separa alertas de herramientas de vulnerabilidades confirmadas.
6. No afirmes que se obtuvo acceso por una alerta automatizada. Para confirmar impacto, pide validación manual con cuenta y datos de prueba, y documenta petición/respuesta redactadas en `templates/hallazgo.md`.

No amplíes el alcance, no pruebes otros hosts descubiertos, no realices persistencia, fuerza bruta, pruebas de carga, extracción de datos ni acciones destructivas. Las pruebas activas solo se ejecutan en entornos `dev` o `staging` autorizados. No incluyas secretos ni datos personales en informes. Para un nuevo cliente o dominio, crea un nuevo alcance y registra la autorización correspondiente.
