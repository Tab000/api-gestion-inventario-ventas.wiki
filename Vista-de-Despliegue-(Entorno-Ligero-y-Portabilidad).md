La API se diseñó siguiendo el principio de Entorno Ligero (RNF-01) y Portabilidad (ASR-PORTABILITY), utilizando un stack Node.js minimalista.

**Portabilidad (ASR-PORTABILITY)**

La selección de SQLite elimina la dependencia de un servidor de base de datos externo (ej. PostgreSQL o MySQL). El proyecto es un "Entorno Ligero" que puede ser clonado y ejecutado en cualquier sistema operativo que soporte Node.js y npm, simplemente ejecutando npm install y npm run dev.

Guía de Instalación Rápida

1. Clonar el Repositorio: git clone [URL]

2. Instalar Dependencias: npm install

3. Iniciar el Servidor: npm run dev