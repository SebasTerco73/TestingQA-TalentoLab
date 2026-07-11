# 🧪 QA Testing — Talento Lab Consultora

**Proyecto:** PR-01 · Sistema Talento Lab Consultora  
**Tester:** Sebastián Matías Puche  
**Fecha de inicio:** 10/05/2026

---

## 📋 Descripción

Desarrollo y validación de funcionalidades del sistema **Talento Lab Consultora** mediante historias de usuario y casos de prueba. El proyecto cubre el flujo completo desde el registro de candidatos hasta la postulación a ofertas laborales. Uso de Jira para los sprint y zephyr para los casos de prueba.

---

## 📊 Resumen del proyecto

| Artefacto | Cantidad |
|---|---|
| Épicas | 3 |
| Features | 7 |
| Historias de usuario | 8 |
| Sets de pruebas | 5 |
| Casos de prueba | 10 |
| Bug reports | 6 |

---

## 🏗️ Épicas y Features

### EP-01 · Onboarding y Gestión de perfil de candidatos
- **FEAT-01** — Registro integrado con carga de CV
- **FEAT-02** — Navegación en la página de registro

### EP-02 · Búsqueda y postulación laboral
- **FEAT-03** — Búsqueda de ofertas laborales
- **FEAT-04** — Postulación a ofertas laborales

### EP-03 · Onboarding página principal
- **FEAT-05** — Navegar por la pantalla principal
- **FEAT-06** — Direccionar a la página de registro
- **FEAT-07** — Direccionar a la página de cargar CV

---

## 📝 Casos de prueba

| TC-ID | Título | Set | Estado |
|---|---|---|---|
| TC-01 | Registro de usuario válido | TS-01 | ✅ Pasó |
| TC-02 | Registro con email inválido | TS-01 | ❌ Falló |
| TC-03 | Registro con contraseña vacía | TS-01 | ❌ Falló |
| TC-04 | Registro con CV en formato inválido | TS-01 | ❌ Falló |
| TC-05 | Búsqueda válida de ofertas | TS-02 | ✅ Pasó |
| TC-06 | Búsqueda sin valores | TS-02 | ✅ Pasó |
| TC-07 | Búsqueda inválida / SQL Injection | TS-02 | ✅ Pasó |
| TC-08 | Postulación sin sesión iniciada | TS-03 | ✅ Pasó |
| TC-09 | Navegación en pantalla principal | TS-04 | 🔶 Bloqueado |
| TC-10 | Navegación en página de registro | TS-05 | ❌ Falló |

---

## 🐛 Bug Reports

| BR-ID | Título | Tipo | Severidad | Prioridad |
|---|---|---|---|---|
| BR-01 | Registro sin contraseña no muestra error | Fallo | Media | Media |
| BR-02 | Registro con email inválido es permitido | Defecto | **Alta** | **Alta** |
| BR-03 | Hero se superpone a links de navegación en ciertas resoluciones | Fallo | Media | Media |
| BR-04 | Botón "Volver" sin funcionalidad en pantalla de registro | Error | Media | Media |
| BR-05 | Sistema acepta archivos de CV mayores a 10MB | Error | **Alta** | **Alta** |
| BR-06 | Sistema acepta archivos en formato inválido (.jpeg) | Error | Media | Media |

---

## 📈 Cobertura de pruebas

| Funcionalidad | Casos totales | Ejecutados | Cobertura |
|---|---|---|---|
| Registro de usuario | 10 | 4 | 40% |
| Búsqueda de empleo | 8 | 7 | 100% |
| Postulación a empleo | 3 | 1 | 33% |
| Navegación página principal | 6 | 4 | 66% |
| Navegación página registro | 1 | 1 | 100% |

---

## 🖥️ Entorno de ejecución

| Parámetro | Valor |
|---|---|
| Ambiente | QA |
| Sistema Operativo | Linux Mint |
| Navegador | Brave 1.89.145 |
| Idioma | Español |
| Resolución | 1366x768 |

---

## 👤 Equipo

| Rol | Nombre |
|---|---|
| Tester | Sebastián Matías Puche |
| Revisor | Victoria María López |
