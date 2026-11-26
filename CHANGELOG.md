# Changelog

Todos los cambios relevantes de este proyecto se documentan en este archivo.
El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto sigue [Versionado Semántico](https://semver.org/lang/es/).

## [0.1.0] - 2026-11-26

Primera versión etiquetada del prototipo (código de agosto-septiembre de 2025, sin cambios de lógica).

### Añadido
- Captura loopback WASAPI, FFT de 512 puntos con cuFFT y 256 barras escritas por un kernel CUDA en un VBO de OpenGL.
- README con requisitos, compilación y fallos conocidos.
- Licencia MIT.

### Cambiado
- `.gitignore`: se ignoran `vcpkg_installed/`, `CMakeCache.txt`, `CMakeFiles/`, `build/`, `out/`, `x64/` y `.vs/`.

### Eliminado
- `vcpkg_installed/` deja de estar versionado (2 275 archivos sacados del índice; siguen en el disco de quien compila). El historial no se reescribió.

[0.1.0]: https://github.com/mrln-trrs/audio-visualizer-cuda/releases/tag/v0.1.0
