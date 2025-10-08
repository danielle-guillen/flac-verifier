# FLAC Verifier 🎵

Un analizador espectral para detectar archivos FLAC falsos (convertidos desde MP3) mediante análisis de frecuencias.

## 🎯 Propósito

Este proyecto identifica archivos FLAC que fueron convertidos desde formatos lossy (principalmente MP3) analizando sus características espectrales. Los MP3 aplican filtros pasa-bajos que dejan "huellas" detectables incluso después de ser convertidos a FLAC.

## 🔬 Cómo Funciona

### Principio Científico
- **MP3 Lossy**: Corta frecuencias altas (~16-20kHz) y reduce energía espectral
- **FLAC Genuino**: Preserva todo el espectro de frecuencias original
- **Análisis**: Detecta estos patrones mediante STFT (Short-Time Fourier Transform)

### Métricas de Análisis
1. **Frecuencia Máxima (Fmax)**: Última frecuencia con energía significativa (>-60dB)
2. **Diferencia Espectral**: Energía de altas frecuencias (≥16kHz) vs bajas (<8kHz)

### Criterios de Clasificación
| Categoría | Fmax | ΔHigh-Low | Indicador |
|-----------|------|-----------|-----------|
| **FLAC Genuino** | ≥20kHz | ≥-20dB | ✅ |
| **Sospechoso** | 18-20kHz | -25 a -20dB | 🔍 |
| **Probable MP3** | <18kHz | <-25dB | ⚠️ |

## 📋 Requisitos

```bash
pip install librosa soundfile numpy matplotlib
```

## 🚀 Uso

1. **Estructura del proyecto:**
   ```
   flac-verifier/
   ├── flac-verify-v1.ipynb
   ├── music/              # Coloca tus archivos FLAC aquí
   │   ├── archivo1.flac
   │   └── archivo2.flac
   └── README.md
   ```

2. **Ejecutar análisis:**
   - Abre `flac-verify-v1.ipynb` en Jupyter Notebook/VS Code
   - Ejecuta las celdas secuencialmente
   - Los resultados se mostrarán automáticamente

3. **Salida esperada:**
   ```
   archivo.flac                | Fmax:  22050 Hz | ΔHigh-Low:  -15.2 dB | FLAC genuino ✅
   sospechoso.flac            | Fmax:  16000 Hz | ΔHigh-Low:  -28.1 dB | Probable MP3 convertido ⚠️
   ```

## 📊 Funcionalidades

- ✅ **Análisis masivo** de carpetas completas
- 📈 **Visualización espectral** de archivos individuales
- 🔍 **Detección automática** con criterios heurísticos
- 📋 **Reporte detallado** con métricas numéricas

## ⚠️ Limitaciones

- **Heurístico, no absoluto**: Los umbrales son estimaciones
- **Falsos positivos**: Grabaciones naturalmente limitadas pueden marcarse como sospechosas
- **Solo MP3**: Optimizado para detectar conversiones desde MP3, no otros formatos lossy
- **Calidad variable**: MP3 de alta calidad (320kbps) pueden ser más difíciles de detectar

## 🛠️ Estructura del Código

| Celda | Función | Descripción |
|-------|---------|-------------|
| 1 | Configuración | Importa librerías necesarias |
| 2 | Análisis Core | Función principal `analizar_audio()` |
| 3 | Visualización | Genera gráficos espectrales |
| 4 | Procesamiento | Analiza carpetas completas |
| 5 | Ejecución | Procesa automáticamente `/music` |
| 6 | Interfaz | Selección y graficado individual |

## 📈 Ejemplo de Uso

```python
# Análisis individual
fmax, rel_high, clasificacion, mean_db, freqs = analizar_audio("music/archivo.flac")
print(f"Frecuencia máxima: {fmax} Hz")
print(f"Clasificación: {clasificacion}")

# Visualización
graficar_espectro("music/archivo.flac", mean_db, freqs)
```

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:
1. Fork el repositorio
2. Crea una rama para tu feature
3. Commit tus cambios
4. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo licencia MIT. Ver `LICENSE` para más detalles.

---

**Nota**: Esta herramienta es para propósitos educativos y de verificación. Los resultados deben interpretarse como indicadores, no como verdades absolutas sobre la autenticidad de los archivos.