# Ejercicios — Día 3

## R — Password

**Link:** [Enunciado](https://codeforces.com/group/Vw7fssnrtv/contest/706275/problem/R)

### Idea (sin código)

Queremos encontrar la subcadena más larga que cumpla tres condiciones al mismo tiempo:

1. Sea prefijo del string.
2. Sea sufijo del string.
3. Aparezca también en alguna posición intermedia (no solo como prefijo y sufijo completo).

Si no existe ninguna, la respuesta es `"Just a legend"`.

### Conceptos clave a revisar

- **Prefix Function (KMP):**  
  Permite calcular, para cada posición `i`, el largo del mayor prefijo propio que también es sufijo del prefijo `s[0..i]`.  
  En particular, `pi[n-1]` entrega el mejor candidato inicial (prefijo-sufijo más largo del string completo).

- **Árbol de Segmentos (máximos):**  
  Se usa para consultar rápidamente el máximo valor de `pi` en un rango.  
  Aquí sirve para verificar si un candidato de largo `L` aparece en la parte media del string (revisando `pi[0..n-2]`).

- **Algoritmo ad hoc con cadena de bordes:**  
  Si el candidato más largo no sirve, pasamos al siguiente candidato usando `L = pi[L-1]`, recorriendo todos los bordes posibles de mayor a menor.

### Conceptualización técnica

1. Calcular `pi` del string `s`.
2. Si `pi[n-1] == 0`, no existe prefijo-sufijo no vacío ⇒ imprimir `"Just a legend"`.
3. Construir un Segment Tree de máximos sobre `pi`.
4. Iterar candidatos `L` empezando en `pi[n-1]`, y luego `L = pi[L-1]`:
   - Consultar si `max(pi[0..n-2]) >= L`.
   - Si se cumple, existe una aparición intermedia de ese borde ⇒ respuesta `s.substr(0, L)`.
5. Si ningún candidato funciona, imprimir `"Just a legend"`.

**Complejidad:**
- Prefix function: `O(n)`
- Construcción Segment Tree: `O(n)`
- Consultas (como mucho cantidad de bordes, cada una `O(log n)`): `O(n log n)` en el peor caso.
- Memoria: `O(n)`

### Solución

```cpp
--8<-- "snippets/avanzado/dia-03/r.cpp"
```
