# Auditoría Automatizada de Seguridad (CI)

El flujo `.github/workflows/ci-security-audit.yml` ejecuta controles de seguridad automáticos en cada integración hacia `dev` y `main`:

1. **Análisis de dependencias Frontend (`npm audit`):** Evalúa los paquetes declarados en `frontend/package.json` en busca de vulnerabilidades críticas conocidas (CVE).
2. **Reporte trazable:** Genera y almacena como artefacto descargable en GitHub Actions los archivos `npm-security-report.json` y `security-summary.txt`.
3. **Protección de endpoints:** Complementa la configuración de `SecurityConfig.java` (rutas públicas `/api/publico/**` y protección mediante tokens JWT para administración).