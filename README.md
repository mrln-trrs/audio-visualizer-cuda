# Audio Visualizer CUDA

Prototipo de visualizador de espectro para Windows que captura el audio del sistema por WASAPI y calcula la FFT y la geometría de las barras en la GPU con CUDA.

![Estado](https://img.shields.io/badge/estado-experimental-orange)
![Licencia](https://img.shields.io/badge/licencia-MIT-green)
![C++ / CUDA](https://img.shields.io/badge/C%2B%2B%20%2F%20CUDA-13.0-76B900)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%20x64%20%2B%20NVIDIA-lightgrey)

## Estado del proyecto

**Experimental.** Es un experimento de agosto-septiembre de 2025 para probar la interoperabilidad CUDA-OpenGL. Tiene fallos conocidos (ver [Limitaciones](#limitaciones-y-fallos-conocidos)) y solo compila en la máquina del autor sin ajustes. El visualizador mantenido es [audio-visualizer](https://github.com/mrln-trrs/audio-visualizer), que resuelve la captura, los formatos y el análisis en CPU.

## Qué hace

1. Captura la salida de audio por defecto en modo loopback WASAPI (`audio_capture`).
2. Copia cada paquete de muestras a la GPU.
3. Calcula una FFT real de 512 puntos con **cuFFT** (`fft_visualizer.cu`).
4. Un kernel CUDA escribe directamente en un VBO de OpenGL (interop CUDA-GL) los vértices de **256 barras**.
5. OpenGL 3.3 Core dibuja las barras en una ventana GLFW de 1280×720.

## Stack

- C++ (estándar por defecto de MSVC) y CUDA 13.0 (BuildCustomizations de Visual Studio), toolset v143 (Visual Studio 2022).
- OpenGL 3.3 Core, GLFW 3.4 y GLEW 2.1.0 (el código solo usa GLEW; `vcpkg.json` declara además `glad`, que no se usa).
- cuFFT, `cudart_static`, WASAPI (COM).
- vcpkg en modo manifiesto (`vcpkg.json`: `glfw3`, `glad`, baseline fijado).

## Requisitos

- Windows 10/11 x64.
- GPU **NVIDIA** compatible con CUDA y controlador actualizado.
- **CUDA Toolkit 13.0** con la integración de Visual Studio (el proyecto importa `CUDA 13.0.props`; con otra versión hay que editar esas dos líneas del `.vcxproj`).
- **Visual Studio 2022** con «Desarrollo para el escritorio con C++».
- **vcpkg** con integración de Visual Studio (`vcpkg integrate install`) para el modo manifiesto.
- GLFW 3.4 (binarios WIN64) y GLEW 2.1.0 (binarios x64) descomprimidos en `C:\proyects\librerias\` (rutas absolutas del `.vcxproj`).

## Cómo compilar

1. Instalar CUDA Toolkit 13.0, Visual Studio 2022 y vcpkg.
2. Descomprimir GLFW y GLEW en `C:\proyects\librerias\glfw-3.4.bin.WIN64` y `C:\proyects\librerias\glew-2.1.0`, o cambiar las rutas en *Propiedades del proyecto → C/C++ → Directorios de inclusión adicionales* y *Vinculador → Directorios de bibliotecas adicionales*.
3. Abrir `audio-visualizer-cuda.sln`, elegir `Release|x64` y compilar. vcpkg instala las dependencias del manifiesto en `vcpkg_installed/` (carpeta local, no versionada).
4. Copiar `glew32.dll` y `glfw3.dll` junto al ejecutable si no están en el `PATH`.

No hay CMake ni CI.

## Estructura

```
audio-visualizer-cuda/
|-- main.cpp                 Punto de entrada
|-- Application.h/.cpp       Ventana GLFW, bucle principal y limpieza
|-- audio_capture.h/.cpp     Captura loopback WASAPI y copia a la GPU
|-- fft_visualizer.h/.cu     Plan cuFFT, kernels CUDA e interop con el VBO de OpenGL
|-- vcpkg.json               Manifiesto de vcpkg
`-- audio-visualizer-cuda.sln / .vcxproj
```

## Limitaciones y fallos conocidos

Revisión de código sin compilar (26-nov-2026):

- `main.cpp` y `Application.cpp` incluyen `"application.h"`, pero el archivo es `Application.h`: solo funciona en sistemas de archivos que no distinguen mayúsculas.
- Rutas absolutas (`C:\proyects\...`) en el `.vcxproj`, mezcla de glad y GLEW y `opengl32.lib` duplicado: no compila en otra máquina sin ajustes.
- La captura hace `cudaMalloc` y `cudaMemcpy` síncrono por cada paquete (unas 100 veces por segundo) y `cudaFree` en cada cuadro.
- Copia `num_frames` valores aunque el formato es intercalado (normalmente 2 canales): se pierde la mitad y se mezclan canales. Supone float32 sin comprobar `GetMixFormat`.
- La FFT de 512 puntos se ejecuta aunque el paquete traiga menos muestras (unas 480 a 48 kHz): lectura fuera de rango en la GPU. El kernel previo escribe en el búfer de la FFT con índices que pueden superar su tamaño y su resultado se sobrescribe.
- Sin ventana de Hann, sin solapamiento, sin normalización ni suavizado; escala de amplitud arbitraria.
- `cleanup()` se ejecuta dos veces (desde `shutdown()` y el destructor) sin anular punteros: doble liberación de recursos.
- No se comprueban errores de compilación de shaders ni de las llamadas CUDA en el bucle.
- El historial de git conserva `vcpkg_installed/` (versionado por error en el segundo commit): el clon pesa unos 110 MB aunque el árbol actual ocupa pocos KB.

## Pendientes

- Migrar a CMake (`LANGUAGES CXX CUDA`, `find_package(CUDAToolkit)`, `glfw3`, `glad`) y quitar GLEW y las rutas absolutas.
- Corregir captura y FFT: búfer anular en host, mezcla a mono, memoria GPU reservada una vez, ventana deslizante con Hann.
- Limpieza idempotente (RAII).

## Autor y licencia

Marlon Torres Espinoza. Licencia [MIT](LICENSE).
