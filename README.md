# 🎙️ Dictado de Macroscopía por voz

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Web Speech API](https://img.shields.io/badge/Web_Speech_API-4285F4?logo=googlechrome&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)

Prueba de concepto para **dictar por voz las descripciones macroscópicas** en Anatomía Patológica.

---

## 🎯 El problema

En Anatomía Patológica, el patólogo describe a simple vista la muestra que recibe (tamaño, color, consistencia…) mientras la manipula con guantes. Escribir en ese momento no es práctico, así que la descripción suele anotarse después o la transcribe otra persona, con el riesgo de errores y de demoras.

**La idea: que el patólogo hable y el texto se escriba solo.**

## ✨ Cómo funciona

- Usa la **Web Speech API** del navegador (`SpeechRecognition`), configurada en **español de Chile** (`es-CL`).
- Reconocimiento **continuo** y con **resultados parciales**: el texto aparece mientras se habla.
- Cada descripción dictada se guarda en una lista y se puede **copiar con un clic** para pegarla en el sistema clínico.
- **Sin servidor ni dependencias**: un solo HTML con CSS y JavaScript puros.

```mermaid
flowchart LR
    V[🗣️ Voz del patólogo] --> SR[SpeechRecognition<br/>es-CL, continuo]
    SR --> T[Texto en vivo]
    T --> L[Lista de descripciones]
    L -->|copiar| SIS[Sistema clínico]
```

## 🚀 Probarlo

Requiere **Chrome o Edge** (los navegadores compatibles con `SpeechRecognition`) y permiso de micrófono. El micrófono solo funciona desde `localhost` o HTTPS:

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## 🔭 Siguientes pasos

- Vocabulario médico personalizado para mejorar el reconocimiento de términos técnicos.
- Plantillas por tipo de muestra.
- Integración directa con el sistema de Anatomía Patológica.

---
Desarrollado por **Brayan Onofre Calle** · [Portafolio](https://bonofreproyectos.cl)
