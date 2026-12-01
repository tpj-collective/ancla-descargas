# Ancla para Windows

Ancla deja tu tarea #1 a la vista encima de cualquier programa de Windows y te ayuda a volver a ella cuando te desvías. Está pensada para personas con déficit de atención (TDAH).

Este repositorio guarda solo los instaladores. El código de Ancla es privado.

## Descargar

Baja el instalador de la última versión en [Releases](https://github.com/tpj-collective/ancla-descargas/releases/latest).

- Windows 10 u 11 de 64 bits.
- Se instala para tu usuario, sin pedir permisos de administrador.
- Tus datos se quedan en tu PC, en `%APPDATA%\ancla`.

## El aviso de Windows

El instalador todavía no tiene firma digital, así que la primera vez Windows muestra «Windows protegió su PC». Toca «Más información» y luego «Ejecutar de todas formas».

Para comprobar que el archivo es el original, compara su huella SHA-256 con la que aparece en las notas de cada versión. En PowerShell:

```powershell
Get-FileHash .\Ancla-Setup-0.1.0.exe -Algorithm SHA256
```
