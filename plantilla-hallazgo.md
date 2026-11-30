# [ID] Título conciso del hallazgo

- **Estado:** candidato automatizado / validado manualmente / no reproducible
- **Severidad y justificación:**
- **Confianza:**
- **Activo y endpoint afectado:**
- **Entorno y fecha de prueba:**
- **Requisito de autorización / referencia de alcance:**

## Resumen

Describe el fallo observado en términos concretos. Distingue el comportamiento probado de la causa raíz inferida.

## Condiciones previas

- Rol/cuenta de prueba necesario (nunca incluyas contraseñas o tokens).
- Estado de la aplicación o configuración necesaria.

## Reproducción segura

1. Usa una cuenta y datos sintéticos autorizados.
2. Indica la ruta y acción necesarias, sin afectar datos reales.
3. Registra la respuesta observable que confirma el comportamiento.

## Evidencia

Incluye método, URL, parámetros relevantes y fragmentos de solicitud/respuesta con cookies, tokens, datos personales y secretos redactados. Enlaza el artefacto del escáner que originó el candidato.

```http
GET /ruta-de-prueba HTTP/1.1
Host: staging.example.com
Authorization: [REDACTADO]
```

## Impacto demostrado

Explica qué pudo hacer la cuenta de prueba y qué evidencia lo demuestra. No afirmes acceso, lectura o modificación que no hayas verificado.

## Causa probable

Describe la causa técnica y marca explícitamente qué parte es inferencia.

## Corrección recomendada

Propón el control o cambio específico y cómo comprobarlo.

## Retest

- **Resultado después de corregir:** pendiente
- **Evidencia del retest:**
