# Ejercicios de TypeScript

Este repositorio contiene una serie de ejercicios prácticos en **TypeScript**, creados para practicar conceptos básicos e intermedios del lenguaje.  

## 🚀 Inicialización del proyecto

Para empezar, inicialicé el proyecto con los siguientes pasos:

1. **Crear el `package.json` rápidamente:**
   ```bash
   npm init -y

El -y responde "yes" automáticamente a todas las preguntas, creando un package.json con configuraciones por defecto.

2. **Instalar `TypeScript y dependencias` necesarias:**

    ```npm install typescript ts-node @types/node --save-dev

typescript: El compilador de TypeScript (tsc).

ts-node: Permite ejecutar directamente archivos .ts sin necesidad de compilarlos manualmente.

@types/node: Tipos para trabajar con funcionalidades de Node.js en TypeScript (por ejemplo, fs, path, etc).

3. **Inicializar la configuración de TypeScript:**
    ```npx tsc --init

Esto genera el archivo tsconfig.json, donde se configuran las reglas de compilación (como target, outDir, strict, etc).

## ⚡ Formas de ejecutar archivos .ts

Existen dos maneras principales de ejecutar los archivos TypeScript en este proyecto:

1. **Compilar y ejecutar con Node:**
    ```npx tsc archivo.ts
    node archivo.js

npx tsc archivo.ts: Transpila el archivo .ts a .js (JavaScript).

node archivo.js: Ejecuta el archivo compilado en Node.js.
**Recomendacion:** usar en produccion

2. **Ejecutar directamente con ts-node:**
    ```npx ts-node archivo.ts

Esta forma evita tener que compilar manualmente el archivo a .js.
**Recomendacion:** usar en desarrollo

## 📂 Archivos ignorados en .gitignore

```
    En este repositorio se ignoran los siguientes archivos y carpetas:

    # Directorio de dependencias de Node
    node_modules/

    # Directorio de salida de la compilación de TypeScript
    dist/

    # Archivos de salida de la compilación de TypeScript
    *.js
    *.js.map
    *.d.ts
    *.d.ts.map

    # Archivos de sistema operativo y editores
    .DS_Store
    .env
    npm-debug.log*
```

❓ ¿Por qué se ignoran?

node_modules/: Carpeta que contiene las dependencias instaladas con npm. No se sube porque es muy pesada y puede regenerarse con npm install.

dist/: Carpeta donde se guardan los archivos compilados (.js) generados desde TypeScript. No es necesario versionarlos, ya que se pueden regenerar en cualquier momento.

*.js, *.map, *.d.ts: Son archivos generados automáticamente por el compilador de TypeScript. Tampoco deben versionarse.

.DS_Store: Archivo de configuración de macOS, irrelevante para el proyecto.

.env: Archivos que podrían contener variables sensibles (aunque en este caso no se usan, es buena práctica).

npm-debug.log*: Logs de errores de npm.

## ▶️ Cómo usar este repositorio

- Clonar el repositorio:
git clone <url-del-repo>
cd <nombre-del-repo>

- Instalar las dependencias:
npm install

- Ejecutar un archivo .ts:
npx ts-node src/ejemplo.ts

- o compilarlo primero:
npx tsc src/ejemplo.ts
node src/ejemplo.js

### ✍️ Este README se irá actualizando conforme se agreguen más ejercicios y ejemplos.



