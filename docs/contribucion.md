# Guía de contribución

Gracias por querer aportar al material del **Campamento de Invierno ICPC 2026**. Este repositorio reúne apuntes, ejercicios y soluciones en un formato claro, revisable y útil para estudiar programación competitiva.

La guía está organizada como un flujo de trabajo: primero identifica qué quieres aportar, luego ubica los archivos correctos, aplica el estándar del repositorio y finalmente valida el sitio antes de abrir un pull request.

## 1. Elige el tipo de aporte

Puedes contribuir de varias formas. Usa esta tabla para decidir por dónde empezar:

| Tipo de aporte | Ejemplos | Archivos habituales |
| --- | --- | --- |
| Corrección menor | Tipeos, enlaces rotos, redacción confusa | `docs/`, `snippets/` |
| Apuntes o material de clase | Explicaciones, observaciones, ejemplos | `docs/<nivel>/dia-XX/` |
| Ejercicios | Ideas de solución, pasos, algoritmo, código | `snippets/<nivel>/dia-XX/ejercicios/` |
| Recursos | Jueces, libros, guías, referencias | `docs/recursos.md` |
| Reporte de problema | Solución incorrecta, archivo incompleto, formato roto | Issues o pull requests |

Si no sabes si un aporte calza con el repositorio, abre un issue describiendo la idea antes de trabajar en ella.

## 2. Prepara tu cambio

Flujo recomendado:

1. Haz un fork del repositorio.
2. Crea una rama con nombre descriptivo.
3. Haz cambios pequeños y enfocados.
4. Verifica que el sitio compile.
5. Abre un pull request explicando qué agregaste o corregiste.

Ejemplos de nombres de rama:

```text
solucion-dia-03-inicial
fix-link-cronograma
apuntes-grafos-i
recurso-dp
```

## 3. Ubica los archivos correctos

Antes de agregar contenido, revisa si ya existe una página para el nivel y día correspondiente:

```text
docs/inicial/dia-XX/
docs/avanzado/dia-XX/
```

Cada jornada se organiza así:

```text
docs/<nivel>/dia-XX/index.md
docs/<nivel>/dia-XX/ejercicios/index.md
```

Para ejercicios, el contenido principal vive en `snippets/`:

```text
snippets/<nivel>/dia-XX/ejercicios/
```

Cada problema debe tener su explicación en Markdown y, si corresponde, su código en C++:

```text
snippets/<nivel>/dia-XX/ejercicios/a_nombre_del_problema.md
snippets/<nivel>/dia-XX/ejercicios/a_nombre_del_problema.cpp
```

Ejemplo:

```text
snippets/inicial/dia-03/ejercicios/a_nombre_del_problema.md
snippets/inicial/dia-03/ejercicios/a_nombre_del_problema.cpp
```

## 4. Revisa ejemplos antes de agregar ejercicios

Antes de agregar un ejercicio nuevo, revisa estos ejemplos mínimos:

- [Plantilla de ejercicio](https://github.com/Gustavo-Harnisch/CICP-2026/blob/main/plantillas/ejercicio.md)
- [Snippets de inicial día 1](https://github.com/Gustavo-Harnisch/CICP-2026/blob/main/snippets/inicial/dia-01/ejercicios.md)
- [Tabla de contenidos de inicial día 1](https://github.com/Gustavo-Harnisch/CICP-2026/blob/main/snippets/inicial/dia-01/ejercicios/_listado.md)
- [Ejercicio A de inicial día 1](https://github.com/Gustavo-Harnisch/CICP-2026/blob/main/snippets/inicial/dia-01/ejercicios/a_is_it_a_cat.md)
- [Código del ejercicio A de inicial día 1](https://github.com/Gustavo-Harnisch/CICP-2026/blob/main/snippets/inicial/dia-01/ejercicios/a_is_it_a_cat.cpp)

Estos ejemplos muestran la relación esperada entre:

- el wrapper de `docs/`,
- el compositor `ejercicios.md`,
- el listado `_listado.md`,
- el Markdown del problema,
- el archivo `.cpp` incluido mediante snippets.

## 5. Mantén la estructura de ejercicios

Cada archivo `docs/<nivel>/dia-XX/ejercicios/index.md` debe actuar como wrapper. Debe contener solo el título del día y la transclusión al snippet principal:

<pre><code class="language-md"># Ejercicios — Día N

--8&lt;-- "snippets/&lt;nivel&gt;/dia-XX/ejercicios.md"</code></pre>

Cada archivo `snippets/<nivel>/dia-XX/ejercicios.md` debe actuar como compositor. No agregues otro `# Ejercicios`; ese título ya vive en el wrapper de `docs/`.

<pre><code class="language-md">--8&lt;-- "snippets/&lt;nivel&gt;/dia-XX/ejercicios/_listado.md"

--8&lt;-- "snippets/&lt;nivel&gt;/dia-XX/ejercicios/a_nombre_del_problema.md"</code></pre>

El listado `_listado.md` debe incluir el problema nuevo para que aparezca en la tabla de contenidos del día.

## 6. Escribe cada problema con el estándar obligatorio

Cada problema debe seguir exactamente este orden de secciones:

1. `## Identificador — Nombre del problema`
2. `### Idea`
3. `### Pasos`
4. `### Algoritmo`
5. `### Código`
6. `**Idea contribuida por:** Nombre de persona o anónimo`

El identificador debe ser la letra del contest (`A`, `B`, `C`, etc.). Si el contest salta una letra, respeta el listado original y no inventes un problema intermedio.

Plantilla base:

<pre><code class="language-md">## A — Nombre del problema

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
--8&lt;-- "snippets/inicial/dia-XX/ejercicios/a_nombre_del_problema.cpp"
```

**Idea contribuida por:** Nombre de persona o anónimo</code></pre>

Si todavía no hay solución, usa este placeholder:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    cout << "NOT CODE" << endl;
    return 0;
}
```

## 7. Cuida qué va en cada sección

| Sección | Qué debe contener | Evita |
| --- | --- | --- |
| `Idea` | La observación principal en lenguaje humano | Partir hablando de C++ o implementación |
| `Pasos` | Acciones concretas y ordenadas | Párrafos largos o pasos ambiguos |
| `Algoritmo` | La técnica principal | Nombres inventados o demasiado específicos |
| `Código` | Inclusión del `.cpp` con `--8<--` | Copiar código largo directamente en Markdown |
| `Idea contribuida por` | Nombre de quien aportó la idea o `anónimo` | Dejar la sección vacía |

La sección `Idea` debe poder entenderse como explicación de pizarra. Después, los pasos convierten esa idea en una receta clara para implementarla.

## 8. Usa nombres consistentes de algoritmos

El campo `### Algoritmo` alimenta el índice conceptual del repositorio. Usa nombres claros y consistentes:

- `Ad hoc`
- `Búsqueda binaria`
- `DFS`
- `BFS`
- `Programación dinámica`
- `Flujo máximo`
- `Aho-Corasick`

Si una solución combina técnicas, usa el nombre dominante o una lista corta separada por comas.

## 9. Respeta los días especiales

No crees carpetas ni wrappers de ejercicios para jornadas sin contest publicado en el sitio.

| Día | Regla |
| --- | --- |
| Día 4 | Concurso del sponsor Outliers en plataforma externa; no hay ejercicios en el sitio. |
| Día 5 | Contest compartido entre niveles, gestionado por TopSort. Usa `snippets/compartidos/dia-05-topsort/`. |
| Día 12 | Cierre de la actividad; no hubo clases regulares ni ejercicios. |

## 10. Mantén el código C++ consistente

Para las soluciones:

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

Si el problema tiene múltiples casos de prueba:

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

## 11. Redacta para que otra persona aprenda

Escribe en español claro y directo. La explicación debe ayudar a entender la idea, no solo describir el código.

Buenas prácticas:

- Explica primero la intuición.
- Después formaliza con técnica y, si aporta claridad, complejidad.
- Evita copiar enunciados completos de plataformas externas.
- Usa nombres de algoritmos solo cuando aporten claridad.
- Incluye casos borde importantes cuando sean relevantes.
- Mantén un tono pedagógico.

## 12. Valida localmente

Antes de abrir un pull request, ejecuta:

```bash
python -m mkdocs build --strict
```

También puedes levantar el sitio localmente siguiendo [`stupid.md`](https://github.com/Gustavo-Harnisch/CICP-2026/blob/main/stupid.md).

## 13. Revisa el pull request antes de enviarlo

Checklist final:

- El contenido está en el nivel y día correcto.
- El problema está incluido en `_listado.md`.
- El problema está incluido en el compositor `ejercicios.md`.
- La ruta del `--8<--` existe.
- No quedaron marcadores `[...]` en una solución terminada.
- El código compila.
- La solución no está duplicada en varios lugares.
- El Markdown se ve ordenado.
- `mkdocs build --strict` termina correctamente.

## Licencia

Al contribuir aceptas que tu aporte se publique bajo la licencia MIT de este repositorio.
