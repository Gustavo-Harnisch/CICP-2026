# Campamento de Invierno ICPC 2026

![Banner del Campamento de Invierno ICPC 2026](docs/assets/banner-cicp-2026.png)

Repositorio público de material para la comunidad del **Campamento de Invierno ICPC 2026**. Este sitio reúne apuntes, clases, ejercicios, ideas de solución y código de programación competitiva para que quienes participaron, quienes quieran repasar y quienes lleguen después puedan seguir aprendiendo a su ritmo.

Sitio publicado: <https://gustavo-harnisch.github.io/CICP-2026/>

## Objetivo

Este repositorio busca que el aprendizaje del campamento siga disponible para toda la comunidad en un formato ordenado, fácil de navegar y útil para estudiar después de las clases. La documentación está construida con MkDocs y organizada por nivel, día y ejercicios.

## Estructura

```text
docs/
  inicial/
    dia-01/
      index.md
      ejercicios/
        index.md
  avanzado/
    dia-01/
      index.md
      ejercicios/
        index.md
plantillas/
snippets/
  inicial/
    dia-01/
      ejercicios.md
      ejercicios/
        _listado.md
        a_nombre_del_problema.md
        a_nombre_del_problema.cpp
```

Cada día mantiene una página principal con objetivos y apuntes. Cuando hubo contest publicado en el sitio, la página de ejercicios vive en `docs/` como wrapper y el contenido real vive en `snippets/`.

## Contribuir

Las contribuciones son bienvenidas. Puedes apoyar agregando:

- Explicaciones de ejercicios.
- Soluciones en C++.
- Correcciones a apuntes existentes.
- Nuevos enlaces o recursos útiles.
- Mejoras de redacción, formato o navegación.

Para contribuir, puedes abrir un pull request desde un fork del repositorio o subir tus archivos a una rama y pedir revisión. Revisa [CONTRIBUTING.md](CONTRIBUTING.md) antes de enviar cambios.

## Formato de ejercicios

Los ejercicios de cada día deben seguir la estructura definida en la plantilla:

```text
plantillas/ejercicio.md
```

Si agregas código, preferimos mantenerlo como archivo `.cpp` dentro de `snippets/` e incluirlo desde Markdown usando snippets de MkDocs:

````md
```cpp
--8<-- "snippets/inicial/dia-01/ejercicios/a_nombre_del_problema.cpp"
```
````

Esto evita duplicar código y hace más fácil corregir soluciones.

Casos especiales:

- Día 4: concurso del sponsor Outliers en plataforma externa, sin ejercicios en el sitio.
- Día 5: contest compartido entre niveles en `snippets/compartidos/dia-05-topsort/`.
- Día 12: cierre de la actividad, sin clases regulares ni ejercicios.

## Desarrollo local

La guía rápida para levantar el sitio localmente está en [stupid.md](stupid.md).

## Licencia

Este proyecto se publica bajo licencia MIT. Ver [LICENSE](LICENSE).
