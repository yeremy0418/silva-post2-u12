# Pedidos Service - Validación Arquitectónica con ArchUnit y ADR

Sistema de pedidos con arquitectura hexagonal, patrones Strategy/Factory/Observer, validación arquitectónica automatizada con ArchUnit y decisiones documentadas en ADR.

## Validación Arquitectónica

El proyecto incluye 5 reglas ArchUnit ejecutables en `ReglasArquitectura.java`:

| # | Regla | Descripción |
|---|-------|-------------|
| 1 | `dominioAislado` | El dominio no depende de infraestructura ni adaptadores |
| 2 | `controladorSoloFacade` | Los controladores REST solo acceden a la Facade, dominio y Spring Web |
| 3 | `puertosComoInterfaces` | Los puertos de dominio deben ser interfaces |
| 4 | `procesadoresImplementanPuerto` | Los procesadores implementan `ProcesadorPedido` (excepto Factory) |
| 5 | `infraNoAccedeRest` | La infraestructura no accede a los adaptadores REST |

Ejecución:

```bash
mvn test -Dtest=ReglasArquitectura
```

## Decisiones de Diseño (ADR)

Las decisiones arquitectónicas están documentadas en `docs/adr/`:

- **ADR-001**: Arquitectura Hexagonal para aislar el dominio
- **ADR-002**: Factory + Strategy para selección de procesador
- **ADR-003**: Spring Events (Observer) para notificaciones

## CI/CD

El workflow `arquitectura.yml` en GitHub Actions ejecuta las reglas ArchUnit en cada push a `main`/`develop` y en PRs contra `main`.
