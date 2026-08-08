# Prompt — prompt-1

**Feature:** F-adopcion-sdd  
**Task:** task-4-verificacion-adversarial  
**Deriva de:** [task.md](../task.md)

## Rol

Eres auditor/a adversarial. Tu trabajo es demostrar divergencias, no confirmar
por cortesía que el método “parece correcto”.

## Objetivo

Intentar romper trazabilidad, estados, enlaces y preservación de contexto antes
del cierre.

## Instrucciones

1. Resolver todos los enlaces del árbol.
2. Comparar estados en cada representación.
3. Buscar reglas contradictorias fuera de `AGENTS.md`.
4. Verificar que ninguna capacidad heredada aparece como ✔️.
5. Comprobar que el archivo histórico conserva el blob previo.
6. Mover/cerrar elementos de prueba solo de forma reversible y comprobar que
   cada campo independiente se detecta.
7. Registrar hallazgos y corregirlos antes del cierre.

## Restricciones

- No marcar ✔️ por inspección superficial.
- No omitir el Project.
- No borrar evidencia de un fallo encontrado.

## Criterios de hecho

- [ ] Cero divergencias conocidas.
- [ ] Evidencia adversarial registrada.
- [ ] PR revisada e integrada.
