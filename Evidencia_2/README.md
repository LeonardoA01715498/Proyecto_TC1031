# Soluciones de Algoritmos y Estructuras de Datos en C++

## Enlaces principales

* **Perfil en la plataforma:** `https://leetcode.com/u/RB9Gl7FA78/`
* **Repositorio / Archivos de solución:**
  * [Design Circular Queue (`MyCircularQueue`)](#1-design-circular-queue) — `[./Circular_Queue.cpp]` 
  * [Sort Vowels by Frequency (`sortVowels`)](#2-sort-vowels-by-frequency) — `[./Sort_Vowels.cpp]` 
  * [187. Repeated DNA Sequences (`findRepeatedDnaSequences`)](#3-187-repeated-dna-sequences) — `[./DNA_Sequences.cpp]`
---

## Resumen del trabajo realizado

### 1. Design Circular Queue
* **Enlace al problema:** `https://leetcode.com/problems/design-circular-queue/?envType=problem-list-v2&envId=queue`
* **Estructura de datos:** Estructura lineal basada en un arreglo (`std::vector<int>`) de capacidad fija `k`, dos índices (`frontIdx` y `rearIdx`) y un contador `count` con aritmética modular (`% capacity`) para reutilizar los espacios liberados al frente sin usar `std::queue`
* **Complejidad:** Tiempo O(1) en todas las operaciones y espacio O(k).

### 2. Sort Vowels by Frequency
* **Enlace al problema:** `https://leetcode.com/problems/sort-vowels-by-frequency/`
* **Estructura y algoritmo:** Extracción de las vocales (`a`, `e`, `i`, `o`, `u`) y sus índices originales, registro de frecuencias (`freq`) y primera aparición (`firstPos`) en arreglos auxiliares, ordenamiento manual mediante **Merge Sort** (sin usar `std::sort`) y reinserción en las posiciones originales de las vocales
* **Complejidad:** Tiempo O(n + v \log v) (donde n es la longitud de la cadena y v el número de vocales) y espacio O(n)

### 3. 187. Repeated DNA Sequences
* **Enlace al problema:** `https://leetcode.com/problems/repeated-dna-sequences/submissions/2208029622/?envType=problem-list-v2&envId=hash-function`
* **Estructura no lineal:** Árbol binario de búsqueda balanceado (`std::map<uint32_t, int>`, implementado como árbol rojo-negro) combinado con ventana deslizante y codificación de 2 bits por nucleótido (`A`, `C`, `G`, `T` en 20 bits) para contar apariciones y agregar al resultado únicamente cuando el contador alcanza `2`
* **Complejidad:** Tiempo O(n \log m) (donde m es el número de subsecuencias distintas de longitud 10) y espacio O(m)