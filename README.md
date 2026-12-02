# 2D Platformer — Unity 6

**Estado del proyecto:** En desarrollo (Semana 1 de 4).

**Jugar en el navegador (Itch.io):** *Disponible al finalizar la Semana 4*  
**Herramientas:** Unity 6 y C#

---

## ¿De qué trata este proyecto?
Es un juego de plataformas en 2D desarrollado durante 4 semanas (unas 60 horas de trabajo) como pieza de portafolio. El objetivo es crear una experiencia de juego fluida, divertida y bien organizada por dentro, demostrando cómo estructuro un proyecto desde cero hasta su publicación.

## Plan de desarrollo (4 Semanas)
- [ ] **Movimiento y controles:** Desplazamiento fluido y soporte para teclado y mando.
- [ ] **Salto responsivo:** Ajustes para que saltar se sienta preciso y cómodo (tiempo de gracia en bordes, respuesta rápida al tocar el suelo y control de altura del salto).
- [ ] **Diseño de nivel y obstáculos:** Creación de un nivel jugable con plataformas, peligros y puntos de control.
- [ ] **Interfaz, sonido y publicación:** Menú principal, efectos de sonido y versión lista para jugar desde el navegador.

## Organización de carpetas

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

## Aprendizajes y retos resueltos
*(Aquí iré anotando los problemas reales que surjan durante el mes y cómo los solucioné).*

## Cómo probar el proyecto en tu PC
1. Haz clic en el botón verde **Code** arriba en esta página y descarga el proyecto en tu computadora.
