# Snippets de ejercicios

Este directorio guarda el contenido reutilizable de las páginas de ejercicios.
MkDocs lo incluye mediante `pymdownx.snippets` con rutas relativas a la raíz
del proyecto.

## Estructura recomendada

```text
snippets/
  compartidos/
    dia-05-topsort/
      ejercicios.md
      ejercicios/
        _listado.md
        a_the_second_price_auction.md
        a_the_second_price_auction.cpp
  inicial/
    dia-01/
      ejercicios.md
      ejercicios/
        _listado.md
        a_is_it_a_cat.md
        a_is_it_a_cat.cpp
  avanzado/
    dia-01/
      ejercicios.md
      ejercicios/
        _listado.md
        a_ghd.md
        a_ghd.cpp
```

Cada página `docs/{nivel}/dia-XX/ejercicios/index.md` debe conservar solo el
título del día y transcluir su módulo principal:

```markdown
# Ejercicios — Día 1

--8<-- "snippets/inicial/dia-01/ejercicios.md"
```

Para días con varios problemas, `ejercicios.md` actúa como compositor y delega
la tabla de contenidos y cada problema a archivos independientes. No agregues
un `# Ejercicios` dentro del snippet compositor, porque el título ya está en
`docs/{nivel}/dia-XX/ejercicios/index.md`.

```markdown
--8<-- "snippets/inicial/dia-01/ejercicios/_listado.md"

--8<-- "snippets/inicial/dia-01/ejercicios/a_is_it_a_cat.md"

--8<-- "snippets/inicial/dia-01/ejercicios/b_sublime_sequence.md"
```

Para contests compartidos entre niveles, usa `snippets/compartidos/` como único
origen de verdad y haz que los wrappers de cada nivel apunten al mismo módulo:

```markdown
--8<-- "snippets/compartidos/dia-05-topsort/ejercicios.md"
```

## Días especiales

- Día 4: no crear carpeta de ejercicios por nivel. Hubo concurso del sponsor Outliers en plataforma externa.
- Día 5: usar solo `snippets/compartidos/dia-05-topsort/` porque fue un contest compartido.
- Día 12: no crear carpeta de ejercicios. Fue el cierre de la actividad, sin clases regulares ni ejercicios.

## Plantilla de problema

Cada archivo de problema debe seguir la plantilla de contribución usada en
`plantillas/ejercicio.md`:

````markdown
## X — Nombre del problema

### Idea

[Qué pide el problema en 1-2 líneas + la observación clave que lo resuelve]

### Pasos

1. [Primer paso]
2. [Segundo paso]
3. [Agrega más pasos si los necesitas]

### Algoritmo

Ad hoc

### Código

```cpp
--8<-- "snippets/inicial/dia-01/ejercicios/x_nombre_del_problema.cpp"
```

**Idea contribuida por:** Nombre de persona o anónimo
````

El archivo `.cpp` puede quedar inicialmente como placeholder:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    cout << "NOT CODE" << endl;
    return 0;
}
```
