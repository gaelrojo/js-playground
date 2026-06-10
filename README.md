# JS Playground — Ejercicios técnicos

Aplicación React para demostrar tres ejercicios de programación con código comentado y pruebas interactivas.

## Ejercicios incluidos

| Función | Descripción |
|---|---|
| `digitsSum(inputInt)` | Suma de dígitos usando aritmética modular |
| `isPalindrome(inputStr)` | Verificación de palíndromos con dos punteros |
| `integerSort(inputArray)` | Ordenamiento con Bubble Sort |

## Estructura del proyecto

```
src/
├── algorithms/          # Funciones puras con JSDoc
│   ├── digitsSum.js
│   ├── isPalindrome.js
│   ├── integerSort.js
│   └── index.js         # Barrel export
├── components/
│   ├── layout/          # Header, TabBar, TabPanel
│   ├── exercises/       # Un componente por ejercicio
│   └── ui/              # CodeBlock, ResultBox, TestCase
├── hooks/               # Custom hooks (estado + lógica)
│   ├── useDigitsSum.js
│   ├── useIsPalindrome.js
│   └── useIntegerSort.js
├── constants/
│   └── tabs.js          # Configuración de pestañas
└── styles/
    └── global.css       # Tokens de diseño (variables CSS)
```

## Cómo correr el proyecto

```bash
npm install
npm start
```

Abre [http://localhost:3000](http://localhost:3000) en el navegador.

## Build de producción

```bash
npm run build
```
