1. 
In packages/core/package.json, the paths for main and types are relative to the root folder, but they must be relative to the package.json file they reside in.

Right: "main": "./src/index.ts" (or ./dist/index.js ideally).


2. 
Node.js executes JavaScript, not TypeScript. Unless your consumer project is explicitly configured to transpile node_modules (which is very slow and non-standard), main must point to compiled .js files, and types to .d.ts files.

3. 
base TypeScript configuration is in package.json.
package.json defines the entry point.
A shared config file is in tsconfig.base.json to avoid repeating compiler options.
src/index.ts is where code lives.
tsc compiles src/index.ts to dist/index.js (by default).
Then main: "./dist/index.js" works.

4. Every package must follow the same structure:
/packages
  /core
    /src
      index.ts
      HelloCore.ts
    package.json
    tsconfig.json
  /db
    /src
      index.ts
      HelloDb.ts
    package.json
    tsconfig.json


Inside each package we need:
1. package.json
2. tsconfig.json
3. src/ with classes and an index.ts that exports them

5. Configure each package to compile TypeScript into a dist folder.

// packages/core/package.json
{
  "name": "@distro/core",
  "version": "1.0.0",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "prepare": "tsc" 
  }
}

The prepare script is for Git-based installations. 
It forces the package to compile its .ts to .js locally when another project runs npm install git+ssh://....

6. TSConfig
// packages/core/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"]
}

7. When packages start depending on each other (e.g., db needs core), use project references.
// packages/db/package.json
{
  "name": "@distro/db",
  "dependencies": {
    "@distro/core": "*"
  }
}


8. Orchestrating the Build
To compile everything in the correct dependency order (e.g., core builds before db), add a master tsconfig.json at the root:

// tsconfig.json (Root)
{
  "files": [],
  "references": [
    { "path": "./packages/core" },
    { "path": "./packages/db" },
    { "path": "./packages/mobile" }
  ]
}

Build the entire massive monorepo from the root directory with one command:

npx tsc --build



Estructura:

/distro-monorepo (ROOT)
├── package.json                 # Define los workspaces (packages/*)
├── tsconfig.base.json           # Configuración TS compartida (heredada por todos)
├── tsconfig.json                # Orquestador (referencias a todos los paquetes)
├── .gitignore                   # Ignora carpetas /dist y /node_modules
└── packages/
    ├── core/
    │   ├── package.json         # Define @distro/core
    │   ├── tsconfig.json        # Configuración específica de core
    │   └── src/
    │       ├── index.ts         # Punto de entrada (Exports públicos)
    │       └── HelloCore.ts     # Lógica de clases
    └── db/
        ├── package.json         # Define @distro/db (puede depender de core)
        ├── tsconfig.json        # Configuración específica de db
        └── src/
            ├── index.ts         # Punto de entrada
            └── HelloDb.ts       # Lógica de base de datos

Prueba con git

npm install "file:///C:/Users/matias.eidelman/Documents/Automatizaciones/DISTRO#master:packages/core"