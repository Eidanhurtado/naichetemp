# �� INSTRUCCIONES PARA RECONSTRUIR EL PROYECTO

## �� Archivos ZIP divididos:

### 📁 PARTE 1: Sitio Web Principal (1.2MB)
**Archivo:** `naiche-hurtado-website-part1.zip`
**Contiene:**
- index.html (página principal)
- packs.html (página de packs)
- checkout.html (página de pago)
- success.html (página de éxito)
- Foto Naiche.PNG (imagen principal)
- public/ (archivos públicos)
- components/ (componentes React)
- lib/ (utilidades)
- hooks/ (hooks personalizados)
- types/ (tipos TypeScript)

### 📁 PARTE 2: Configuración y Servidor (32KB)
**Archivo:** `naiche-hurtado-website-part2.zip`
**Contiene:**
- package.json (dependencias)
- package-lock.json (versiones exactas)
- server.js (servidor principal)
- server.js.backup (respaldo)
- simple-server.js (servidor simple)
- start-server.sh (script de inicio)
- next.config.js (configuración Next.js)
- tailwind.config.ts (configuración Tailwind)
- tsconfig.json (configuración TypeScript)
- postcss.config.js (configuración PostCSS)
- .eslintrc.json (configuración ESLint)
- .prettierrc (configuración Prettier)
- .gitignore (archivos ignorados)

### 📁 PARTE 3: Next.js y Documentación (36KB)
**Archivo:** `naiche-hurtado-website-part3.zip`
**Contiene:**
- app/ (aplicación Next.js)
- sanity/ (configuración Sanity CMS)
- README.md (documentación principal)
- CONTENT-GUIDE.md (guía de contenido)
- DEPLOYMENT.md (guía de despliegue)
- PAYMENT_SETUP.md (configuración de pagos)
- diagnostico-red.sh (script de diagnóstico)
- index-con-humo.html (versión con humo)
- index-smoke.html (versión smoke)
- naiche-completo.html (versión completa)
- next-env.d.ts (tipos Next.js)

## 🚀 CÓMO RECONSTRUIR EL PROYECTO:

### 1. Descargar todos los ZIPs
Descarga los 3 archivos ZIP en la misma carpeta.

### 2. Extraer en orden
```bash
# Extraer PARTE 1 primero (archivos principales)
unzip naiche-hurtado-website-part1.zip

# Extraer PARTE 2 (configuración)
unzip naiche-hurtado-website-part2.zip

# Extraer PARTE 3 (Next.js y docs)
unzip naiche-hurtado-website-part3.zip
```

### 3. Instalar dependencias
```bash
npm install
```

### 4. Ejecutar el proyecto
```bash
# Opción 1: Servidor simple (recomendado)
npm run server

# Opción 2: Next.js (si quieres usar React)
npm run dev
```

## 🌐 ACCESO:
- **Local:** http://localhost:3000
- **Red local:** http://TU_IP:3000

## ⚠️ NOTAS IMPORTANTES:
- Todos los archivos están optimizados para GitHub (sin node_modules)
- El proyecto funciona tanto con servidor simple como con Next.js
- Los archivos HTML principales son completamente funcionales
- El sistema de pagos está configurado para Stripe

## 📞 SOPORTE:
Si tienes problemas, revisa los archivos de documentación incluidos en la PARTE 3.
