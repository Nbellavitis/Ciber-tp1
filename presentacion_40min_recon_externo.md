# Estructura PPT + guion hablado (40 min) - enfoque dos perfiles

## Slide 1 - Titulo y objetivo (2 min)
- Titulo: "Reconocimiento Externo Activo en AWS: Perfil Hardened vs Perfil Exposed".
- Mensaje clave: comparar superficie externa de dos activos reales, sin explotar nada.

## Slide 2 - Alcance, limites y legal (2 min)
- Alcance: `TARGET_A` y `TARGET_B` propios/autorizados.
- No incluye: OSINT, exploit, movimiento lateral.
- Pregunta al publico: "Por que definir alcance antes del scan cambia la validez del resultado?"

## Slide 3 - Escenario tecnico (3 min)
- Diagrama: atacante externo -> Internet -> Perfil A / Perfil B.
- Perfil A: 22/80/443.
- Perfil B: 22/80/443/3000/8080/9000.

## Slide 4 - Metodologia de recon externo (3 min)
- Fase 1: discovery.
- Fase 2: fingerprint de servicios.
- Fase 3: recon web/TLS.
- Fase 4: comparacion y priorizacion.

## Slide 5 - Discovery paralelo (4 min)
- Ejecutar `rustscan` en A y B.
- Mostrar diferencia inmediata de superficie.
- Pregunta al publico: "Cual de los dos perfiles les parece mas riesgoso y por que?"

## Slide 6 - Nmap de contexto (5 min)
- Comando: `--top-ports 2000 --open --reason --min-rate --max-retries`.
- Enfasis: calidad de evidencia, no solo cantidad de puertos.

## Slide 7 - Nmap profundo + NSE informativo (6 min)
- Comandos: `-sV -sC --version-all --script-timeout` + `http-title,http-headers,ssl-cert,banner`.
- Mensaje clave: puerto abierto + version + header = contexto accionable.

## Slide 8 - Recon web/TLS (5 min)
- `whatweb`, `curl -I`, `testssl.sh --fast` para ambos perfiles.
- Mostrar diferencias de stack y postura TLS.
- Pregunta al publico: "Que dato usarian para priorizar hardening primero?"

## Slide 9 - Comparacion automatica (4 min)
- Mostrar `diff` de outputs A vs B (`puertos.diff`, `servicios.diff`).
- Mensaje: la evidencia comparativa hace mas fuerte la conclusion tecnica.

## Slide 10 - "Cuando no funciona" sin tocar SG (3 min)
- Caso A: tuning agresivo vs conservador (`--min-rate`/`--max-retries`).
- Caso B: servicio intermitente (ej. 3000 caido) y cambio en inventario.
- Mensaje: recon es una foto del momento, no una verdad permanente.

## Slide 11 - Priorizacion final (2 min)
- Tabla: `activo | puerto | evidencia | criticidad | accion`.
- Ejemplo de cierre: reducir exposicion en B y estandarizar controles de A.

## Slide 12 - Cierre y preguntas al curso (1 min)
- 3 ideas finales: alcance claro, recon continuo, evidencia comparativa.
- Pregunta final: "Que control implementarian en la primera semana?"

---

## Reparto sugerido por integrante
- Integrante A: Slides 1-4.
- Integrante B: Slides 5-8.
- Integrante C: Slides 9-12.

## Cronograma de ensayo
- Ensayo 1: tecnico (runbook completo A/B).
- Ensayo 2: oratoria (solo PPT).
- Ensayo 3: full 40 min con preguntas al publico.

## Material de apoyo
- `demo_setup_runbook.md`
- `recon-output/A/`, `recon-output/B/`, `recon-output/diff/`
- Capturas de resultados comparativos A vs B
