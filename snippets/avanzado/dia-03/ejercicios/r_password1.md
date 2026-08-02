## R — Password1

??? info "Plantilla de contribución — índice de algoritmos"
    1. Copia el bloque completo (desde `### Idea` hasta el final).
    2. Reemplaza cada `[...]` por tu contenido. No debe quedar ningún corchete en la versión final.
    3. Guarda tu código en un archivo `.cpp` dentro del repo y actualiza la ruta del `--8<--` para que apunte a ese archivo.
    4. Deja `Ad hoc` en Algoritmo si tu solución no usa una técnica conocida. Si sí la usa, escribe el nombre exacto (ej: `Búsqueda binaria`, `DFS`, `Programación dinámica`).
    5. No elimines ni cambies los encabezados `###` — la página no se va a renderizar bien sin ellos.
    6. Antes de subir tu Pull Request revisa: que no queden `[...]`, que el código compile, y que la ruta del `--8<--` exista.

### Idea

Se busca la subcadena más larga que sea prefijo, sufijo y que también aparezca en una posición intermedia. La función prefijo entrega los bordes candidatos y el Segment Tree permite comprobar si alguno de esos largos aparece antes del final.

### Pasos

1. Leer la cadena `s`.
2. Calcular `pi`, donde `pi[i]` guarda el largo del mayor prefijo propio que también es sufijo de `s[0..i]`.
3. Si `pi[n - 1]` es `0`, responder `Just a legend`.
4. Construir un Segment Tree de máximos sobre `pi`.
5. Recorrer los bordes candidatos empezando desde `pi[n - 1]` y saltando con `L = pi[L - 1]`.
6. Para cada candidato `L`, consultar si `max(pi[0..n-2]) >= L`.
7. Si se cumple, imprimir `s.substr(0, L)`; si ningún candidato sirve, imprimir `Just a legend`.

### Algoritmo

Prefix Function, Segment Tree

### Código

```cpp
--8<-- "snippets/avanzado/dia-03/ejercicios/r_password1.cpp"
```
<!-- Reemplaza la ruta por la ruta real dentro del repo si cambias el archivo de código -->

**Idea contribuida por:** Felipe Colli (@F-Patata2008)
