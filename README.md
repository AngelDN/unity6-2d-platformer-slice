# 2D Platformer Vertical Slice — Unity 6

**Estado del proyecto:** En desarrollo (Sprint 1 de 4 — Arquitectura y Movimiento Base).

**Jugar en el navegador (Itch.io):** *Próximamente (Build WebGL al finalizar Semana 4)*  
**Motor:** Unity 6 (URP 2D) | **Lenguaje:** C#

---

## Sobre el Proyecto
Prototipo jugable (*vertical slice*) desarrollado en un plazo de 4 semanas (~60 horas) con el objetivo de implementar mecánicas responsivas de plataformas en 2D bajo una arquitectura de código limpia, modular y escalable.

## Roadmap y Características Técnicas
- [ ] **Controlador de Personaje Custom (Físicas 2D):** Movimiento basado en `Rigidbody2D` optimizado para respuesta inmediata.
- [ ] **Unity Input System:** Mapeo de controles desacoplado mediante eventos de C#, compatible con teclado y gamepad.
- [ ] **Game Feel & Mecánicas Avanzadas de Salto:**
  - [ ] *Coyote Time* (margen de gracia al dejar una plataforma).
  - [ ] *Jump Buffering* (registro anticipado del salto antes de tocar el suelo).
  - [ ] Gravedad variable (caída más rápida que el ascenso y corte de salto al soltar el botón).
- [ ] **Arquitectura Desacoplada:** Uso de `ScriptableObjects` para parámetros de física y eventos para comunicar lógica con UI y audio.
- [ ] **Build WebGL:** Despliegue jugable en navegador.

## Arquitectura del Proyecto
```text
Assets/
├── _Project/
│   ├── Art/               # Sprites, materiales y animaciones
│   ├── Audio/             # SFX y música
│   ├── Prefabs/           # Jugador, plataformas, cámaras (Cinemachine)
│   ├── Scenes/            # MainMenu, Level_01
│   ├── ScriptableObjects/ # Datos de configuración (PlayerStats)
│   └── Scripts/
│       ├── Player/        # Movimiento, detección de suelo, estados
│       ├── Core/          # GameManager, eventos, sistema de respawn
│       └── UI/            # Controladores de interfaz
```

## Retos Técnicos y Soluciones
*(Esta sección se documentará con problemas reales resueltos durante el desarrollo).*

## Cómo ejecutar el proyecto localmente
1. Clona este repositorio:
   ```bash
   git clone https://github.com
   ```
2. Abre el proyecto usando **Unity Hub** con la versión **Unity 6000.x**.
3. Abre la escena principal en `Assets/_Project/Scenes/` y presiona **Play**.
