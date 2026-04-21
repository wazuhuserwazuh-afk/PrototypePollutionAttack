# PrototypePollutionAttack

Por medio de investigacion se logro crear el sigueinte exploit "PrototypePollution.py" para posibles usos unirsales en sitios que cuenten con esta vulnerabilidad.

╔════════════════════════════════════════════════════════════╗
║                    MENÚ PRINCIPAL                          ║
╚════════════════════════════════════════════════════════════╝
[1] Reverse Shell (bash)
[2] Reverse Shell (python3)
[3] Reverse Shell (netcat)
[4] Ejecutar comando personalizado
[5] Crear archivo de prueba (/tmp/pwned)
[6] Leer archivo del sistema
[7] Test de conectividad (ping)
[8] Ejecutar múltiples payloads (fuerza bruta)
[9] Configuración
[0] Salir



# Leviathan SIEM - Prototype Pollution to RCE Exploit

[![Python](https://img.shields.io/badge/Python-3.7%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Research](https://img.shields.io/badge/Based%20on-Silent%20Spring%20Paper-red.svg)](https://github.com/yuske/silent-spring)

Una herramienta educativa para demostrar la explotación de **Prototype Pollution** que conduce a **Remote Code Execution (RCE)** en aplicaciones Node.js que utilizan el motor de plantillas EJS con una función `merge()` vulnerable.

## 📋 Tabla de Contenidos

- [Descripción General](#descripción-general)
- [Vulnerabilidad Técnica](#vulnerabilidad-técnica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Explicación del Exploit](#explicación-del-exploit)
- [Versiones Afectadas](#versiones-afectadas)
- [Mecanismo de Defensa](#mecanismo-de-defensa)
- [Referencias Académicas](#referencias-académicas)
- [Disclaimer](#disclaimer)

## Descripción General

Este exploit demuestra cómo un atacante puede aprovechar una vulnerabilidad de **Prototype Pollution** en una aplicación Node.js para ejecutar código arbitrario en el servidor. La vulnerabilidad se basa en dos componentes críticos:

1. **Función `merge()` recursiva insegura** que permite contaminar `Object.prototype`
2. **Motor de plantillas EJS** que expone gadgets universales para ejecución de código

### ¿Qué es Prototype Pollution?

Prototype Pollution es una vulnerabilidad específica de JavaScript que permite a un atacante inyectar propiedades arbitrarias en el prototipo raíz (`Object.prototype`). Esto afecta a **todos los objetos** que heredan de este prototipo, permitiendo al atacante modificar el comportamiento esperado de la aplicación.

## Vulnerabilidad Técnica

### Código Vulnerable

```javascript
// Función merge recursiva vulnerable
function merge(target, source) {
    for (let key in source) {
        if (typeof source[key] === 'object' && source[key] !== null) {
            if (typeof target[key] !== 'object' || target[key] === null) {
                target[key] = {};
            }
            merge(target[key], source[key]);
        } else {
            target[key] = source[key];
        }
    }
}
