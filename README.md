# Automatización de pruebas E2E · OrangeHRM con Cypress

Suite de pruebas automatizadas de extremo a extremo sobre la demo pública de [OrangeHRM](https://opensource-demo.orangehrmlive.com), un sistema de recursos humanos. Cubre login, gestión de empleados, reclutamiento y la red social interna, con reportes HTML generados automáticamente.

## Casos de prueba

| Módulo | Caso |
|---|---|
| Login | TC-001 Login exitoso con credenciales válidas |
| Login | TC-002 Login fallido con credenciales inválidas |
| PIM | TC-003 Añadir nuevo empleado con fotografía |
| PIM | TC-004 Editar empleado |
| Recruitment | Crear un nuevo candidato (con CV adjunto) |
| Recruitment | Crear una nueva vacante |
| Buzz | Crear una publicación de video |
| Buzz | Comentar en la publicación más popular |

## Buenas prácticas aplicadas
- **Page Object Model:** cada pantalla tiene su clase (`cypress/support/pages/`), separando selectores y acciones de las pruebas.
- **Validación de la API, no solo de la UI:** `cy.intercept` espera las llamadas `POST`/`PUT` y verifica el código de respuesta.
- **Datos de prueba en fixtures** (`testData.json`, imagen y CV de ejemplo).
- **Comandos personalizados** reutilizables (`cypress/support/commands.js`).
- **Reportes** con Mochawesome (HTML) y generación de un documento de pruebas en Word (`docs/generate_docs.js`, `generar_desde_reporte.js`).

## Stack
Cypress 13 · JavaScript · Mochawesome · Node.js

## Ejecutar
```bash
npm install
npm run cy:open     # modo interactivo
npm run cy:run      # modo headless
```
En Windows, `ejecutar.bat` corre todo, fusiona los reportes y genera el informe.

Desarrollado por **Anthony Proaño** · [LinkedIn](https://www.linkedin.com/in/anthony-proa%C3%B1o-271043244) · [GitHub](https://github.com/thonyjoel26)
