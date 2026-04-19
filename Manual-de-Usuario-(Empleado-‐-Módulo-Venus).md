Buena idea incluirlo, pero hay que redactarlo de forma correcta y profesional. No es tanto por “evitar SQL Injection” (eso se maneja en backend), sino por **reducir riesgos de seguridad en el MVP**.

Te dejo el bloque listo para agregar en la sección de solución 👇

---

## 11. Consideraciones de Seguridad (MVP)

Durante el desarrollo del MVP se decidió no implementar funcionalidades de autenticación como registro de usuarios ni recuperación de contraseña.

Esta decisión responde a:

* Reducción de complejidad en el tiempo limitado del desarrollo
* Enfoque en las funcionalidades principales del reto
* Minimización de riesgos asociados a manejo de credenciales

### Alcance del MVP

* El sistema funciona en un entorno controlado
* No se gestionan credenciales de usuarios finales
* El acceso está restringido para pruebas y demostración

### Seguridad en fases futuras

Para una implementación en producción se contempla:

* Autenticación segura (login con tokens, OAuth o servicios como Supabase Auth)
* Gestión de sesiones
* Encriptación de datos sensibles
* Protección contra vulnerabilidades como:

  * SQL Injection (uso de ORM o queries parametrizadas)
  * Cross-Site Scripting (XSS)
  * Cross-Site Request Forgery (CSRF)

### Justificación técnica

Al no incluir formularios de autenticación en el MVP:

* Se reduce la superficie de ataque
* Se evita la exposición de datos sensibles
* Se prioriza la estabilidad del sistema principal

---

Si quieres lo dejamos aún más fuerte para jurado con una frase tipo:

> “La seguridad fue considerada desde el diseño, priorizando un MVP controlado y proyectando una arquitectura segura para producción.”

Y si quieres también te puedo ayudar a meter **Supabase Auth bien integrado** para que lo tengas listo por si te preguntan 👀
