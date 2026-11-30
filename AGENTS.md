# Instrucciones del agente

Este repositorio automatiza evaluaciones web autorizadas. Antes de cualquier ejecución:

1. Lee `README.md` y `scope.json`.
2. Confirma que la URL y el host están dentro del alcance autorizado y que la autorización no ha vencido.
3. Presenta al usuario el plan con `python3 pentest.py plan`.
4. Ejecuta solo el perfil ZAP Baseline (`python3 pentest.py run`) cuando el usuario lo solicite expresamente.
5. Resume resultados citando evidencia de `artifacts/`; separa alertas de herramientas de vulnerabilidades confirmadas.

No amplíes el alcance, no pruebes otros hosts descubiertos, no realices explotación, fuerza bruta, pruebas de carga, cambios de datos ni acciones destructivas. No incluyas secretos ni datos personales en informes. Para un nuevo cliente o dominio, crea un nuevo alcance y registra la autorización correspondiente.
