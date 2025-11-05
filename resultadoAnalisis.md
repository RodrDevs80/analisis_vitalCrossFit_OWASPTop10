# Ciberseguridad

# Profesor: Carlos Gonzalez

# Alumno: Carlos E. Rodriguez

# 🛡️ VitalCrossfit E-commerce - Seguridad OWASP Top 10

## 📋 Descripción General

Análisis de seguridad completo de la plataforma de e-commerce **VitalCrossfit** basado en el estándar OWASP Top 10 2021. Este documento identifica los puntos fuertes y áreas de mejora en la implementación de seguridad de la aplicación.

---

## 🔍 Resumen Ejecutivo

**Puntuación de Seguridad Estimada: 7/10**

La aplicación demuestra una base sólida en aspectos fundamentales de seguridad, con oportunidades de mejora en monitorización y controles de acceso granulares.

---

## 📊 Análisis OWASP Top 10 2021

### ✅ **Puntos Fuertes Implementados**

| Categoría OWASP                | Estado | Implementación                                                       |
| ------------------------------ | ------ | -------------------------------------------------------------------- |
| **A02: Fallos Criptográficos** | ✅     | Hashing con bcrypt, JWT firmados, validación de datos sensibles      |
| **A03: Inyección**             | ✅     | ORM Sequelize, express-validator, consultas parametrizadas           |
| **A07: Autenticación**         | ✅     | JWT con roles, validación de complejidad, middleware de autorización |
| **A05: Configuración**         | ✅     | Variables de entorno, estructura modular                             |

### ⚠️ **Áreas de Mejora Priorizadas**

| Categoría OWASP            | Prioridad  | Acciones Requeridas                                   |
| -------------------------- | ---------- | ----------------------------------------------------- |
| **A09: Monitorización**    | 🔴 CRÍTICA | Sistema de logging, alertas, retención de logs        |
| **A06: Dependencias**      | 🔴 CRÍTICA | Escáner vulnerabilidades, actualizaciones automáticas |
| **A01: Control de Acceso** | 🟡 ALTA    | Validación propiedad recursos, tests de penetración   |
| **A04: Diseño Seguro**     | 🟡 MEDIA   | Modelado de amenazas, principio mínimo privilegio     |
| **A08: Integridad**        | 🟡 MEDIA   | Verificación updates, checksum archivos               |

---

## 🛠️ Plan de Mejora de Seguridad

### **FASE 1: Crítico (2-4 semanas)**

```bash
# 1. Implementar sistema de logging de seguridad
npm install winston morgan

# 2. Configurar escáner de vulnerabilidades
npm audit --audit-level moderate
npx snyk test

# 3. Auditoría de controles de acceso
```

### **FASE 2: Alto (4-8 semanas)**

- Rate limiting global para APIs
- Validación de propiedad de recursos
- Headers de seguridad HTTP (Helmet.js)

### **FASE 3: Medio (8-12 semanas)**

- Modelado de amenazas formal
- Sistema de monitorización en tiempo real
- Verificación de integridad de archivos

---

## 🔧 Implementación Técnica

### **Sistema de Logging de Seguridad (A09)**

```javascript
// securityLogger.js
const securityLogger = {
  login: (userId, ip, success) => {
    logger.info(`[SECURITY] Login ${success ? "exitoso" : "fallido"}`, {
      userId,
      ip,
      timestamp: new Date().toISOString(),
    });
  },
  accessViolation: (userId, resource, action) => {
    logger.warn(`[SECURITY] Violación de acceso`, {
      userId,
      resource,
      action,
      timestamp: new Date().toISOString(),
    });
  },
};
```

### **Validación de Propiedad de Recursos (A01)**

```javascript
// middleware/ownershipValidation.js
const validarPropietarioRecurso = async (req, res, next) => {
  const userId = req.user.id;
  const resourceId = req.params.id;

  if (req.user.rol !== "administrador") {
    const recurso = await Recurso.findByPk(resourceId);
    if (recurso.usuarioId !== userId) {
      return res.status(403).json({ error: "Acceso denegado al recurso" });
    }
  }
  next();
};
```

### **Gestión de Dependencias (A06)**

```yaml
# .github/workflows/security-audit.yml
name: Security Audit
on: [push, pull_request]
jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run npm audit
        run: npm audit --audit-level moderate
      - name: Run Snyk test
        run: npx snyk test
```

---

## 📋 Checklist de Seguridad

### **Controles de Acceso (A01)**

- [ ] Validar propiedad en endpoints de usuario
- [ ] Tests de penetración para elevación de privilegios
- [ ] Revisión de permisos en rutas administrativas

### **Seguridad en Dependencias (A06)**

- [ ] Integrar `npm audit` en pipeline CI/CD
- [ ] Establecer política de actualizaciones mensuales
- [ ] Inventario de componentes de terceros

### **Monitorización (A09)**

- [ ] Logs de eventos de seguridad estructurados
- [ ] Dashboard de monitorización
- [ ] Alertas para actividades sospechosas
- [ ] Retención de logs por 90+ días

### **Configuración (A05)**

- [ ] Headers de seguridad (CSP, HSTS)
- [ ] Configuración segura de cookies
- [ ] Hardening de servidor y base de datos

---

## 🚀 Comandos de Verificación

```bash
# Auditoría de seguridad de dependencias
npm audit
npx snyk test

# Análisis de código estático
npm run lint:security

# Tests de seguridad
npm run test:security

# Generar reporte de dependencias
npx license-checker --summary
```

## 🔗 Recursos Adicionales

- [OWASP Top 10 2021](https://owasp.org/www-project-top-ten/)
- [Documentación de Seguridad Node.js](https://nodejs.org/en/docs/security/)
- [Guía de Seguridad Express.js](https://expressjs.com/en/advanced/best-practice-security.html)

---

## 📝 Notas de Versión

| Versión | Fecha      | Cambios                          |
| ------- | ---------- | -------------------------------- |
| 1.0     | 2024-01-20 | Análisis inicial OWASP Top 10    |
| 1.1     | 2024-01-25 | Implementación logging seguridad |

---

**Mantener la seguridad es un proceso continuo, no un destino final.**
