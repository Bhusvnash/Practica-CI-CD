# TaskFlow

Aplicación web sencilla para gestionar tareas mediante operaciones CRUD.

Proyecto educativo desarrollado con JavaScript, HTML, CSS y Bootstrap. Su propósito adicional es aprender Git, GitHub Flow y automatización CI/CD con GitHub Actions y Netlify.

## Tecnologías

- HTML5
- CSS3
- JavaScript Vanilla
- Bootstrap 5 (CDN)
- localStorage
- Node.js (pruebas)
- GitHub Actions
- Netlify

## Modelo de datos

```js
{
    id: Date.now(),
    descripcion: "Estudiar GitHub Actions",
    estado: "pendiente"
}
```

Estados permitidos:
- `pendiente`
- `completada`

## Roadmap

### Sprint 1 — CRUD

- [ ] Crear modelo y validaciones de tareas.
- [ ] Implementar creación de tareas.
- [ ] Implementar listado de tareas.
- [ ] Implementar actualización de tareas.
- [ ] Implementar eliminación de tareas.
- [ ] Implementar persistencia con localStorage.
- [ ] Construir interfaz con Bootstrap.
- [ ] Integrar funcionalidades y comprobar el CRUD.

### Sprint 2 — Continuous Integration (CI)

- [ ] Preparar entorno de pruebas con Node.js.
- [ ] Implementar pruebas unitarias.
- [ ] Configurar GitHub Actions.
- [ ] Ejecutar pruebas automáticamente en Pull Requests.
- [ ] Validar cambios antes de integrarlos en main.

### Sprint 3 — Continuous Deployment (CD)

- [ ] Conectar repositorio con Netlify.
- [ ] Configurar despliegue automático desde main.
- [ ] Configurar previews para Pull Requests.
- [ ] Verificar actualizaciones automáticas en producción.

## Estrategia de ramas

- `main`: versión estable.
- `feature/*`: nuevas funcionalidades.
- `ci/*`: integración continua.
- `cd/*`: despliegue continuo.

Las funcionalidades se desarrollarán mediante ramas independientes y se integrarán a través de Pull Requests.

## Objetivo educativo

Aprender a gestionar un proyecto utilizando Git y GitHub, automatizar pruebas con GitHub Actions y publicar cambios mediante un flujo de despliegue continuo.