# Guía de contribución

Gracias por querer aportar al material del **Campamento de Invierno ICPC 2026**. La idea de este repositorio es mantener apuntes, ejercicios y soluciones en un formato claro, revisable y útil para quienes estudian programación competitiva.

## Formas de contribuir

Puedes ayudar con:

- Explicaciones de ejercicios.
- Soluciones en C++.
- Correcciones de apuntes, enlaces o errores de tipeo.
- Mejoras de redacción y formato.
- Recursos útiles para practicar.
- Reportes de soluciones incorrectas o incompletas.

Si no sabes si un aporte calza con el repositorio, abre un issue describiendo la idea antes de trabajar en ella.

## Antes de empezar

Revisa si ya existe una página para el nivel y día correspondiente:

```text
docs/inicial/dia-XX/
docs/avanzado/dia-XX/
```

Cada jornada se organiza así:

```text
docs/<nivel>/dia-XX/index.md
docs/<nivel>/dia-XX/ejercicios/index.md
```

Los archivos `.cpp` deben ir preferentemente en:

```text
snippets/<nivel>/dia-XX/ejercicios/
```

Ejemplo:

```text
snippets/inicial/dia-03/ejercicios/a_nombre_del_problema.cpp
```

El Markdown de cada problema vive junto al `.cpp`:

```text
snippets/<nivel>/dia-XX/ejercicios/a_nombre_del_problema.md
snippets/<nivel>/dia-XX/ejercicios/a_nombre_del_problema.cpp
```

## Ejemplos de referencia

Antes de agregar un ejercicio nuevo, revisa estos ejemplos mínimos:

- [Plantilla de ejercicio](plantillas/ejercicio.md)
- [Snippets de inicial día 1](snippets/inicial/dia-01/ejercicios.md)
- [Tabla de contenidos de inicial día 1](snippets/inicial/dia-01/ejercicios/_listado.md)
- [Ejercicio A de inicial día 1](snippets/inicial/dia-01/ejercicios/a_is_it_a_cat.md)
- [Código del ejercicio A de inicial día 1](snippets/inicial/dia-01/ejercicios/a_is_it_a_cat.cpp)

Estos ejemplos muestran la relación esperada entre el wrapper de `docs/`, el compositor `ejercicios.md`, el listado `_listado.md`, el Markdown del problema y el archivo `.cpp` incluido mediante snippets.

## Flujo recomendado

1. Haz un fork del repositorio.
2. Crea una rama con nombre descriptivo.
3. Realiza cambios pequeños y enfocados.
4. Verifica que el sitio compile.
5. Abre un pull request explicando qué agregaste o corregiste.

Ejemplos de nombres de rama:

```text
solucion-dia-03-inicial
fix-link-cronograma
apuntes-grafos-i
```

## Estándar obligatorio para ejercicios

Cada archivo `docs/<nivel>/dia-XX/ejercicios/index.md` debe actuar como wrapper y contener solo el título del día más la transclusión al snippet principal:

```md
# Ejercicios — Día N

--8<-- "snippets/<nivel>/dia-XX/ejercicios.md"
```

Cada archivo `snippets/<nivel>/dia-XX/ejercicios.md` debe actuar como compositor. No agregues otro `# Ejercicios`; ese título ya vive en el wrapper de `docs/`.

```md
--8<-- "snippets/<nivel>/dia-XX/ejercicios/_listado.md"

--8<-- "snippets/<nivel>/dia-XX/ejercicios/a_nombre_del_problema.md"
```

Cada problema debe seguir exactamente este orden de secciones:

1. `## Identificador — Nombre del problema`
2. `### Idea`
3. `### Pasos`
4. `### Algoritmo`
5. `### Código`
6. `**Idea contribuida por:** Nombre de persona o anónimo`

El identificador debe ser la letra del contest (`A`, `B`, `C`, etc.). Si el contest salta una letra, respeta el listado original y no inventes un problema intermedio.

Plantilla base:

````md
## A — Nombre del problema

### Idea

[Qué pide el problema en 1-2 líneas + la observación clave que lo resuelve]

### Pasos

1. [Primer paso concreto]
2. [Segundo paso]
3. [Agrega más pasos si los necesitas]

### Algoritmo

Ad hoc

### Código

```cpp
--8<-- "snippets/inicial/dia-XX/ejercicios/a_nombre_del_problema.cpp"
```

**Idea contribuida por:** Nombre de persona o anónimo
````

Si todavía no hay solución, usa:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    cout << "NOT CODE" << endl;
    return 0;
}
```

## Qué va en cada sección

`Idea` debe explicar la observación principal en lenguaje humano. No debe partir hablando de C++, estructuras de datos ni implementación. La meta es que alguien pueda entender el enfoque en una pizarra.

`Pasos` debe convertir la idea en acciones concretas y ordenadas. Escribe los pasos en imperativo: "Leer...", "Calcular...", "Ordenar...", "Responder...".

`Algoritmo` debe indicar la técnica principal. Si la solución no usa una técnica conocida, deja `Ad hoc`.

`Código` debe incluir el código desde un archivo `.cpp` ubicado en `snippets/`, usando `--8<--`. No copies el código completo directamente en el Markdown salvo que sea estrictamente necesario.

`Idea contribuida por` debe identificar a quien aportó la idea o dejar `anónimo`.

## Índice de algoritmos

El campo `### Algoritmo` alimenta el índice conceptual del repositorio. Usa nombres claros y consistentes:

- `Ad hoc`
- `Búsqueda binaria`
- `DFS`
- `BFS`
- `Programación dinámica`
- `Flujo máximo`
- `Aho-Corasick`

Si una solución combina técnicas, usa el nombre dominante o una lista corta separada por comas.

## Días especiales

No crees carpetas ni wrappers de ejercicios para jornadas sin contest publicado en el sitio.

- Día 4: concurso del sponsor Outliers en plataforma externa.
- Día 5: contest compartido entre niveles, gestionado por TopSort. Usa `snippets/compartidos/dia-05-topsort/`.
- Día 12: cierre de la actividad, sin clases regulares ni ejercicios.

## Código C++

Para mantener las soluciones consistentes:

- Usa C++17 o superior.
- Usa `#include <bits/stdc++.h>` y `using namespace std;`.
- Separa el código en funciones cuando sea razonable.
- Evita poner todo el algoritmo dentro de `main`.
- Usa nombres de variables claros cuando no afecte la brevedad.
- Comenta solo las partes que no sean obvias.
- Verifica que el código compile antes de enviarlo.

Estructura sugerida:

```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    // Implementación de la solución.
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    solve();
    return 0;
}
```

Si el problema tiene múltiples casos de prueba, déjalo explícito:

```cpp
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin >> t;
    while (t--) solve();
    return 0;
}
```

## Redacción

Escribe en español claro y directo. La explicación debe ayudar a entender la idea, no solo describir el código.

Buenas prácticas:

- Explica primero la intuición.
- Después formaliza con técnica y, si aporta claridad, complejidad.
- Evita copiar enunciados completos de plataformas externas.
- Usa nombres de algoritmos solo cuando aporten claridad.
- Incluye casos borde importantes cuando sean relevantes.
- Mantén un tono pedagógico, no competitivo contra quien está aprendiendo.

## Validación local

Antes de abrir un pull request, ejecuta:

```bash
python -m mkdocs build --strict
```

También puedes levantar el sitio localmente siguiendo [stupid.md](stupid.md).

## Checklist para pull requests

Antes de enviar, revisa:

- El contenido está en el nivel y día correcto.
- El problema está incluido en `_listado.md` y en el compositor `ejercicios.md`.
- La ruta del `--8<--` existe.
- No quedaron marcadores `[...]` en una solución terminada.
- El código compila.
- La solución no está duplicada en varios lugares.
- El Markdown se ve ordenado.
- `mkdocs build --strict` termina correctamente.

## Licencia

Al contribuir aceptas que tu aporte se publique bajo la licencia MIT de este repositorio.
