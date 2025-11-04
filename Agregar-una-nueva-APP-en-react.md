# Guía Completa: Crear, Empaquetar y Publicar Componentes React

**Tecnologías:** Node.js, React, Vite, TypeScript, Tailwind CSS

---

## 📋 Tabla de Contenidos

1. [Estructura del Proyecto](#1-estructura-del-proyecto)
2. [Configuración Inicial](#2-configuración-inicial)
3. [Desarrollo del Componente](#3-desarrollo-del-componente)
4. [Gestión de Dependencias](#4-gestión-de-dependencias)
5. [Compilación y Build](#5-compilación-y-build)
6. [Publicación en GitHub](#6-publicación-en-github)
7. [Integración en Proyecto Host](#7-integración-en-proyecto-host)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Estructura del Proyecto

Cada App se servirá como un único componente y tendrá que trabajar de manera independiente al resto de componentes. La autenticación será manejada por el proyecto principal. Todo proyecto en React debe tener un punto de entrada llamado `index`

```
mi-componente-libreria/
├── src/
│   ├── components/
│   │   └── MiComponente.tsx
│   ├── hooks/
│   │   └── useMiHook.ts
│   ├── types/
│   │   └── index.ts
│   ├── services/
│   │   └── api.ts
│   └── index.ts   # <------------- Punto de entrada
├── .gitignore
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── README.md
```

---

## 2. Configuración Inicial


### 2.1 `package.json`

**⚠️ IMPORTANTE:** Es necesario configurar de manera correcta el parámetro `"exports"`, para que se genere el código necesario para JavaScript y TypeScript. Al compilar o construir el proyecto, el proyecto se almacenará en la carpeta `dist`.

De la misma forma es necesario que se añada el script `prepare` a la lista. Este comando se usará por NPM para construir el componente desde el código de GitHub.

```json
{
  "name": "@tu-org/mi-componente",
  "version": "0.1.0",
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    }
  },
  "files": [
    "dist"
  ],
  "scripts": {
    "build": "tsc && vite build",
    "prepare": "npm build",   
    "prepublishOnly": "npm run build"
  },
  "peerDependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  },
  "dependencies": {
    "@tanstack/react-query": "^5.0.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/react": "^18.0.0",
    "@types/react-dom": "^18.0.0",
    "@vitejs/plugin-react": "^4.0.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "tailwindcss": "^3.3.0",
    "typescript": "^5.0.0",
    "vite": "^5.0.0",
    "vite-plugin-dts": "^3.0.0"
  }
}
```

**📌 Nota sobre dependencias:**
- `peerDependencies`: React y React DOM (el proyecto host las proveerá)
- `dependencies`: Librerías que SÍ se empaquetan con tu componente
- `devDependencies`: Solo para desarrollo

### 2.3 `vite.config.ts`

**Si se está usando TypeScript**: Es necesario instalar el plugin `vite-plugin-dts` y añadirlo al atributo `plugins` y añadir las rutas donde se buscarán y generarán los tipos.

**build**: Es necesario añadir el atributo `build` junto con toda su configuración. Esta es una configuración genérica. Debe revisarse en busca de casos especiales. También es importante recordar que en `rollupOptions` se tienen que configurar las dependencias que ya se encuentran en el proyecto HOST.

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { resolve } from 'path';
import dts from 'vite-plugin-dts';

export default defineConfig({
  plugins: [
    react(),
    dts({
      insertTypesEntry: true,
      include: ['src/**/*'],
      exclude: ['**/*.test.tsx', '**/*.test.ts']
    }),
  ],
  build: {
    lib: {
      entry: resolve(__dirname, 'src/index.ts'),
      name: 'MiComponente',
      formats: ['es', 'cjs'],
      fileName: (format) => `index.${format === 'es' ? 'js' : 'cjs'}`,
    },
    rollupOptions: {
      external: [
        'react', 
        'react-dom', 
        'react/jsx-runtime'
      ],
      output: {
        globals: {
          react: 'React',
          'react-dom': 'ReactDOM',
        },
      },
    },
  },
});
```
 **NOTA:** Si se tienen problemas con `import { resolve } from 'path';` es necesario instalar los tipos de node con `npm install @types/node`

### 2.4 `tsconfig.json`
Esta es una configuración básica. En caso de que se esté usando TypeScript. Puede modificarse en caso de alguna condición específica.

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "declaration": true,
    "declarationDir": "./dist",
    "emitDeclarationOnly": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

### 2.5 `tailwind.config.js` o `index.css`

**⚠️ IMPORTANTE:** A partir de Tailwind v4, se dejó de utilizar `tailwind.config.js`, toda la configuración se hace a través del archivo CSS principal. 

Ejemplo de CSS del componente desarrollado:
```css
@import "tailwindcss";

@font-face {
    font-family: "Roboto";
    src: url(/src/assets/Roboto.woff2) format("woff2");
    font-style: normal;
    font-weight: 100 900;
    font-display: swap;
}
@theme{
    --color-primary: #8B1538;
    --color-primary-md: #C58A9C;
    --color-primary-dark: #52041b;
    --color-primary-ligth: #f72f6a;
    --font-robot: "Roboto", system-ui, sans-serif;
}

@layer utilities {
  .no-spinners::-webkit-outer-spin-button,
  .no-spinners::-webkit-inner-spin-button {
    -webkit-appearance: none;
    margin: 0;
  }

  .no-spinners {
    -moz-appearance: textfield;
  }
}
```
Este código CSS corresponde a un componente/app desarrollado que se desea integrar al proyecto HOST.

Para evitar errores o colisiones entre los distintos estilos de los componentes, el proyecto Host es el encargado de generar los estilos CSS mediante Tailwind. Por lo que es necesario revisar que la configuración del componente a desarrollar esté en concordancia con la configuración de estilos del proyecto Host.

Ejemplo de CSS del proyecto Host: 
```css
@import "tailwindcss";

/* Escanear archivos del paquete en node_modules */
@source "../node_modules/@udi-encb/admin-comunidad/dist";

@font-face {
    font-family: "Roboto";
    src: url(/src/assets/Roboto.woff2) format("woff2");
    font-style: normal;
    font-weight: 100 900;
    font-display: swap;
}
@theme{
    --color-primary: #8B1538;
    --color-primary-md: #C58A9C;
    --font-robot: "Roboto", system-ui, sans-serif;
}
```

Una vez empaquetado y agregado el componente/app al proyecto host, es necesario agregar su ruta al archivo de configuración `index.css` utilizando la etiqueta `@source`, esto con el fin de que Tailwind también busque dentro de esos componentes y genere el CSS necesario.


### 2.7 `.gitignore`

Es importante que se descarten los siguientes archivos del repositorio y cualquier archivo que contenga información sensible o que se pueda autogenerar.

```
node_modules/
dist/
.DS_Store
*.log
.env
.env.local
```

---

## 3. Desarrollo del Componente

### 3.1 Punto de Entrada: `src/index.ts`

Este archivo siempre será el punto de entrada y este tendrá que exportar todos los componentes necesarios para la ejecución de la aplicación.

Es recomendable que el proyecto solo exporte 1 solo componente para evitar conflictos con otras aplicaciones.

```typescript
// Exportar componentes principales
export { default as MiComponente } from './components/MiComponente';
export { default as OtroComponente } from './components/OtroComponente';

// Exportar hooks personalizados
export { useMiHook } from './hooks/useMiHook';

// Exportar tipos
export type { MiComponenteProps, ConfiguracionProps } from './types';
```

### 3.2 Definir Props de Configuración

**⚠️ IMPORTANTE:** Siempre incluye props para configuración externa. Debido a que cada APP es independiente se deben de incluir props en lugar de variables de entorno. (URLs, API keys, etc.)

```typescript
// src/types/index.ts
export interface ConfiguracionProps {
  /**
   * URL base para las peticiones HTTP
   * @example "https://api.miapp.com"
   */
  baseURL: string;
  
  /**
   * Token de autenticación (opcional)
   */
  authToken?: string;
  
  /**
   * Configuración adicional
   */
  config?: {
    timeout?: number;
    retries?: number;
  };
}

export interface MiComponenteProps extends ConfiguracionProps {
  // Props específicas del componente
  titulo?: string;
  onSuccess?: (data: any) => void;
  onError?: (error: Error) => void;
}
```

## 4. Gestión de Dependencias

### 4.1 React Query: Versiones Compatibles

**⚠️ CRÍTICO:** Las versiones de `@tanstack/react-query` deben coincidir entre tu componente y el proyecto host.

**En tu componente (`package.json`):**
```json
{
  "dependencies": {
    "@tanstack/react-query": "^5.56.2"
  }
}
```

**En el proyecto host, verificar:**
```bash
npm list @tanstack/react-query
```

Si las versiones no coinciden, actualiza ambos proyectos:
```bash
# En tu componente
npm install @tanstack/react-query@5.56.2

# En el proyecto host
npm install @tanstack/react-query@5.56.2
```

### 4.2 Otras Dependencias Críticas

Verifica compatibilidad de versiones para:
- **React Router** (si usas routing)

**Regla general:** Usa `peerDependencies` para librerías grandes que el host ya tiene instaladas.

---

## 5. Compilación y Build

### 5.1 Verificar Pre-Build

```bash
# Verificar errores de TypeScript
npx tsc --noEmit

# Si tienes ESLint
npm run lint
```

### 5.2 Compilar

```bash
npm run build
```

**Resultado esperado:**
```
dist/
├── assets/          # Otros archivos
├── index.js          # ESM bundle
├── index.cjs         # CommonJS bundle
├── index.d.ts        # TypeScript types
└── [otros archivos .d.ts]
```

---

## 6. Publicación en GitHub

### 6.1 Inicializar Git

```bash
git init
git add .
git commit -m "Initial commit: Mi componente empaquetado"
```

### 6.2 Crear Repositorio en GitHub

1. Ve a https://github.com/new
2. Nombra tu repo: `mi-componente-libreria`
3. **NO inicialices** con README, .gitignore o licencia

### 6.3 Subir a GitHub

```bash
git remote add origin https://github.com/tu-usuario/mi-componente-libreria.git
git branch -M main
git push -u origin main
```

### 6.4 Crear Release (Opcional pero Recomendado)

```bash
# Crear tag
git tag v0.1.0
git push origin v0.1.0
```

En GitHub:
1. Ve a "Releases" → "Create a new release"
2. Selecciona el tag `v0.1.0`
3. Agrega notas de la versión
4. Publica

---

## 7. Integración en Proyecto Host

### 7.1 Instalar el Componente

```bash
# Desde GitHub
npm install github:tu-usuario/mi-componente-libreria

# Desde un tag específico
npm install github:tu-usuario/mi-componente-libreria#v0.1.0

# Desde una rama
npm install github:tu-usuario/mi-componente-libreria#develop
```

### 7.2 Configurar Tailwind en el Proyecto Host

**⚠️ PASO CRÍTICO:** Configura Tailwind para escanear tu componente.

**`src/index.css` del proyecto host:**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@source "../node_modules/ruta/a/tu/paquete"

/* 
  No necesitas importar estilos del componente.
  Tailwind compilará las clases automáticamente.
*/
```

### 7.3 Configurar React Query en el Proyecto Host

**⚠️ IMPORTANTE:** Si tu componente usa React Query, el proyecto host DEBE tener el `QueryClientProvider`.

**`App.tsx` del proyecto host:**

```typescript
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { MiComponente } from '@tu-org/mi-componente';

// Crear QueryClient UNA SOLA VEZ
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,
      retry: 3,
    },
  },
});

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MiComponente 
        baseURL="https://api.miapp.com"
        authToken="tu-token-aqui"
        titulo="Admin de Usuarios"
      />
    </QueryClientProvider>
  );
}

export default App;
```

### 7.4 Usar Variables de Entorno

**`.env` del proyecto host:**

```env
VITE_API_BASE_URL=https://api.miapp.com
VITE_AUTH_TOKEN=tu-token-secreto
```

**Uso en el componente host:**

```typescript
<MiComponente 
  baseURL={import.meta.env.VITE_API_BASE_URL}
  authToken={import.meta.env.VITE_AUTH_TOKEN}
/>
```

---

## 8. Troubleshooting

### Problema 1: Estilos de Tailwind no aparecen

**Solución:**
1. Verifica que `index.css` incluya la ruta correcta a `node_modules`
2. Reinicia el servidor de desarrollo: `npm run dev`
3. Limpia cache: `rm -rf node_modules/.vite`

### Problema 2: Error "Multiple instances of React Query"

**Causa:** Versiones diferentes de `@tanstack/react-query`.

**Solución:**
```bash
# Verificar versiones
npm list @tanstack/react-query

# Actualizar a la misma versión en ambos proyectos
npm install @tanstack/react-query@5.56.2 --save-exact
```

### Problema 3: Tipos TypeScript no se encuentran

**Solución:**
```typescript
// En tsconfig.json del proyecto host
{
  "compilerOptions": {
    "moduleResolution": "bundler",
    "skipLibCheck": true  // ← Agregar esto temporalmente
  }
}
```

### Problema 4: "Cannot find module" al importar

**Solución:**
```bash
# Reinstalar dependencias
rm -rf node_modules package-lock.json
npm install
```

### Problema 5: Props no reconocidas

**Causa:** Tipos no exportados correctamente.

**Solución en tu componente:**
```typescript
// src/index.ts
export type { MiComponenteProps } from './types';
```

---

## 📚 Ejemplo Completo: [UDI_ADMIN_USUARIOS](https://github.com/UDI-ENCB/UDI-ADMIN-COMUNIDAD)

