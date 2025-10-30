## 📋 Metodología de análisis de vulnerabilidades y explotación

Este repositorio forma parte de un ejercicio del Máster en Ciberseguridad (UCAM - ENIIT), enfocado en el análisis técnico de vulnerabilidades y el desarrollo de exploits.

## 📌 Objetivos

- Diseñar una metodología técnica para el análisis de vulnerabilidades.
    
- Investigar y documentar casos reales de explotación.
    
- Desarrollar pruebas de concepto (PoC) y payloads funcionales.
    
- Aplicar técnicas como fuzzing, reversing, diffing y evasión de mitigaciones.
    
- Comunicar los hallazgos de forma clara, profesional y reproducible.

## 🧭 Estructura del repositorio

Cada carpeta representa un caso de análisis de vulnerabilidad y explotación. Dentro de cada una contendra:

- `lab/`: Entorno de laboratorio
- `exploit/`: Código fuente del exploit. (Según que casos no lo contendra)
- `analysis/`: Notas técnicas, comandos, offset, shellcode.
- `screenshots/`: Evidencias visuales del proceso.
- `README.md`: Documentación específica del caso.

## 🧨 Casos incluidos

- [Stack-Five (Phoenix VM)](stack-five/README.md): Buffer overflow clásico con control de RIP y ejecución de shellcode.
- [Nombre del siguiente caso](otra-vulnerabilidad/README.md): Breve descripción del tipo de vulnerabilidad.

## 📚 Metodología aplicada

Todos los casos siguen esta metodología:

1. **Identificación de la vulnerabilidad**
2. **Análisis técnico con herramientas**
3. **Desarrollo del exploit**
4. **Documentación y conclusiones**