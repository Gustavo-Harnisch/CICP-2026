# Recursos

Esta sección reúne plataformas, herramientas y materiales de referencia para estudiar con continuidad después de cada clase. La idea no es acumular enlaces sin orden, sino separar recursos según el momento de estudio: practicar problemas, probar código rápidamente, repasar teoría o consultar implementaciones cuando una técnica ya está entendida pero falta afinar los detalles.

## Practicar

<div class="resource-grid">
  <a class="resource-card" href="https://codeforces.com/">
    <span class="resource-card__label">Contests y práctica</span>
    <strong>Codeforces</strong>
    <span>Problemas, rondas oficiales, grupos y entrenamiento por dificultad.</span>
  </a>
  <a class="resource-card" href="https://open.kattis.com/">
    <span class="resource-card__label">Juez online</span>
    <strong>Kattis</strong>
    <span>Problemas variados con foco universitario e ICPC.</span>
  </a>
  <a class="resource-card" href="https://atcoder.jp/">
    <span class="resource-card__label">Contests regulares</span>
    <strong>AtCoder</strong>
    <span>Buenas rondas para practicar implementación, greedy, DP y matemáticas.</span>
  </a>
  <a class="resource-card" href="https://www.spoj.com/">
    <span class="resource-card__label">Archivo clásico</span>
    <strong>SPOJ</strong>
    <span>Banco grande de problemas para entrenar técnicas específicas.</span>
  </a>
</div>

## Herramientas

<div class="resource-grid resource-grid--compact">
  <a class="resource-card" href="https://godbolt.org/">
    <span class="resource-card__label">Compilador online</span>
    <strong>Compiler Explorer</strong>
    <span>Permite compilar C++ y revisar el ensamblador generado.</span>
  </a>
  <a class="resource-card" href="https://wandbox.org/">
    <span class="resource-card__label">Compilador rápido</span>
    <strong>Wandbox</strong>
    <span>Sirve para probar C++ sin instalar herramientas locales.</span>
  </a>
</div>

## Referencia y teoría

<div class="resource-feature">
  <span class="resource-feature__label">Recomendado para el campamento</span>
  <h3>Handbook UTFSM</h3>
  <p>El <a href="https://github.com/ProgramacionCompetitivaUTFSM/Handbook-USM">Handbook UTFSM</a> es una referencia especialmente útil para tener a mano durante el entrenamiento: concentra implementaciones, fórmulas y técnicas frecuentes de programación competitiva en un formato pensado para consulta rápida.</p>
  <p>Úsalo como apoyo después de entender la idea principal de un algoritmo. Es una buena fuente para revisar detalles de implementación, comparar estructuras conocidas y construir una plantilla personal más completa.</p>
</div>

<div class="resource-grid">
  <a class="resource-card" href="https://cp-algorithms.com/">
    <span class="resource-card__label">Implementaciones</span>
    <strong>cp-algorithms</strong>
    <span>Algoritmos explicados con implementación en C++.</span>
  </a>
  <a class="resource-card" href="https://usaco.guide/">
    <span class="resource-card__label">Ruta de estudio</span>
    <strong>USACO Guide</strong>
    <span>Guía progresiva por nivel, tema y dificultad.</span>
  </a>
  <a class="resource-card" href="https://cses.fi/book/book.pdf">
    <span class="resource-card__label">Libro gratuito</span>
    <strong>Competitive Programmer's Handbook</strong>
    <span>Texto de Antti Laaksonen para estudiar bases y técnicas comunes.</span>
  </a>
  <a class="resource-card" href="https://github.com/ProgramacionCompetitivaUTFSM/Handbook-USM">
    <span class="resource-card__label">Recomendado</span>
    <strong>Handbook UTFSM</strong>
    <span>Referencia compacta del equipo de Programación Competitiva UTFSM para repasar técnicas e implementaciones.</span>
  </a>
</div>

## Plantilla de código

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);

    // Código aquí

    return 0;
}
```

!!! tip "Antes del contest"
    Verifica que tu plantilla, el `.vimrc` o snippets del editor y los
    atajos de tu IDE estén listos antes de que empiece cada bloque de
    contest, para no perder tiempo configurando.
