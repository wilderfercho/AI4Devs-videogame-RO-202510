# Prompts Utilizados - Space Invaders WFS

## Proceso de Desarrollo

Este documento describe los prompts utilizados y el proceso de desarrollo del juego Space Invaders.

---

## Prompt Principal

**"Desarrolla un videojuego tipo Space Invaders (arcade) con las siguientes características:**

1. **Tecnologías:** HTML para estructurar, CSS para estilos y JavaScript para la lógica del juego
2. **Menú de inicio interactivo** que incluya:
   - Sistema de ranking de partidas con mayor puntaje (top 10)
   - Solicitud de nombre de jugador para iniciar nueva partida
   - Visualización del ranking antes de jugar
3. **Sistema de puntuación avanzado** con diferentes elementos:
   - Enemigos normales: dan puntos base (10 puntos)
   - Enemigos bonus (verdes): multiplican el puntaje x2 por un tiempo limitado (50 puntos base)
   - Enemigos malos (rojos): restan puntos (-20 puntos)
4. **Mecánicas del juego:**
   - Nave del jugador controlable con teclado (flechas izquierda/derecha)
   - Disparos con barra espaciadora
   - Enemigos que se mueven en formación y disparan
   - Power-ups que caen ocasionalmente (vidas extra)
   - Sistema de vidas (3 vidas iniciales)
   - Niveles progresivos con aumento de dificultad
5. **Diseño visual:**
   - Fondo espacial con estrellas animadas
   - Colores neón (cyan, verde, rojo) para efecto arcade
   - Interfaz moderna y atractiva
   - Animaciones suaves
6. **Persistencia de datos:**
   - Guardar ranking en localStorage del navegador
   - Mostrar top 10 mejores puntajes con nombre y fecha
7. **Pantalla de Game Over:**
   - Mostrar puntuación final
   - Opción de volver al menú principal
   - Guardar automáticamente el puntaje en el ranking"**

---

## Características Implementadas

### 1. Menú de Inicio Interactivo ✅
- **Solicitud de nombre:** Campo de texto para ingresar el nombre del jugador (máximo 20 caracteres)
- **Botón "Nueva Partida":** Inicia el juego validando que se haya ingresado un nombre
- **Botón "Ver Ranking":** Actualiza y muestra el ranking completo
- **Ranking Top 10:** Muestra los mejores puntajes con:
  - Posición (#1, #2, #3...)
  - Nombre del jugador
  - Puntuación
  - Fecha de la partida
  - Colores especiales para los top 3 (oro, plata, bronce)

### 2. Sistema de Ranking con localStorage ✅
- **Almacenamiento persistente:** Utiliza localStorage para guardar los puntajes
- **Ordenamiento automático:** Los puntajes se ordenan de mayor a menor
- **Límite de 10:** Solo se guardan los top 10 mejores puntajes
- **Información guardada:**
  - Nombre del jugador
  - Puntuación
  - Fecha de la partida

### 3. Elementos del Juego con Diferentes Efectos en Puntuación ✅

#### Enemigos Normales (Amarillos)
- **Puntos:** +10 puntos base
- **Probabilidad:** 80% de aparecer
- **Comportamiento:** Se mueven en formación, disparan ocasionalmente

#### Enemigos Bonus (Verdes)
- **Puntos:** +50 puntos base
- **Efecto especial:** Activa multiplicador x2 por 5 segundos
- **Probabilidad:** 10% de aparecer
- **Indicador visual:** Muestra "×2" en el enemigo

#### Enemigos Malos (Rojos)
- **Puntos:** -20 puntos (resta puntaje)
- **Probabilidad:** 10% de aparecer
- **Indicador visual:** Muestra "-" en el enemigo
- **Protección:** El puntaje nunca puede ser negativo (mínimo 0)

### 4. Power-ups y Elementos Especiales ✅
- **Vidas extra:** Ocasionalmente caen power-ups que otorgan +1 vida
- **Probabilidad:** 10% de que un enemigo normal deje un power-up al ser destruido
- **Visualización:** Círculo morado con "+1"

### 5. Mecánicas de Juego ✅
- **Controles:**
  - Flecha izquierda (←): Mover nave a la izquierda
  - Flecha derecha (→): Mover nave a la derecha
  - Barra espaciadora: Disparar
- **Sistema de vidas:** 3 vidas iniciales, se pierde una vida al recibir un disparo enemigo
- **Niveles progresivos:**
  - Al eliminar todos los enemigos, avanza al siguiente nivel
  - La velocidad de los enemigos aumenta con cada nivel
  - Se regeneran los enemigos en el nuevo nivel
- **Condiciones de derrota:**
  - Perder todas las vidas
  - Colisión directa con un enemigo
  - Que un enemigo llegue hasta la posición del jugador

### 6. Diseño Visual ✅
- **Fondo espacial:** Gradiente oscuro (azul marino) con estrellas animadas
- **Colores neón:**
  - Cyan (#00ffff) para la nave del jugador y elementos principales
  - Verde (#00ff00) para enemigos bonus
  - Rojo (#ff0000) para enemigos malos
  - Amarillo (#ffff00) para enemigos normales
- **Efectos visuales:**
  - Animación de brillo (glow) en el título
  - Estrellas parpadeantes en el fondo
  - Bordes resplandecientes en elementos interactivos
  - Transiciones suaves en botones

### 7. Pantalla de Game Over ✅
- **Información mostrada:**
  - Mensaje "GAME OVER" en rojo
  - Puntuación final del jugador
  - Botón para volver al menú principal
- **Acciones automáticas:**
  - Guarda el puntaje en el ranking
  - Actualiza el ranking al volver al menú

---

## Desafíos Enfrentados y Soluciones

### Desafío 1: Sistema de Multiplicador de Puntuación
**Problema:** Implementar un sistema donde el multiplicador se active temporalmente y afecte a todos los puntos ganados.

**Solución:** 
- Creé una variable `scoreMultiplier` que inicia en 1
- Al destruir un enemigo bonus, se activa el multiplicador x2 y se inicia un timer (`multiplierTimer`)
- El multiplicador se aplica a todos los puntos ganados mientras esté activo
- Se muestra un indicador visual en pantalla cuando el multiplicador está activo

### Desafío 2: Enemigos que Restan Puntos
**Problema:** Implementar enemigos que resten puntos sin permitir puntajes negativos.

**Solución:**
- Los enemigos tipo "malo" otorgan -20 puntos
- Después de calcular el puntaje, verifico que no sea menor a 0: `if (score < 0) score = 0;`
- Esto asegura que el jugador nunca tenga un puntaje negativo

### Desafío 3: Persistencia del Ranking
**Problema:** Guardar y recuperar el ranking de manera eficiente usando localStorage.

**Solución:**
- Utilicé `localStorage.setItem()` y `localStorage.getItem()` con JSON
- El ranking se guarda como un array de objetos con `name`, `score` y `date`
- Al cargar, se ordena automáticamente de mayor a menor puntaje
- Se limita a los top 10 mejores puntajes

### Desafío 4: Diferentes Tipos de Enemigos con Probabilidades
**Problema:** Generar enemigos con diferentes tipos según probabilidades específicas.

**Solución:**
- Utilicé `Math.random()` para generar probabilidades
- Asigné tipos según rangos:
  - 0-0.1 (10%): Enemigo bonus
  - 0.1-0.2 (10%): Enemigo malo
  - 0.2-1.0 (80%): Enemigo normal
- Cada enemigo tiene propiedades `type` y `color` según su tipo

### Desafío 5: Colisiones Precisas
**Problema:** Detectar colisiones entre múltiples elementos (balas, enemigos, jugador, power-ups).

**Solución:**
- Implementé detección de colisión AABB (Axis-Aligned Bounding Box)
- Verifico colisiones en cada frame del game loop
- Uso `filter()` para eliminar elementos colisionados de los arrays
- Manejo cuidadoso de índices para evitar errores al eliminar elementos durante la iteración

### Desafío 6: Animaciones y Efectos Visuales
**Problema:** Crear una experiencia visual atractiva sin usar librerías externas.

**Solución:**
- Utilicé CSS puro para animaciones (keyframes)
- Creé estrellas de fondo con JavaScript y las animé con CSS
- Implementé efectos de brillo (glow) con `text-shadow` y `box-shadow`
- Usé gradientes CSS para efectos visuales modernos

---

## Estructura del Código

### Organización
El código está completamente contenido en un solo archivo HTML (`index.html`) con:
- **HTML:** Estructura del menú, juego y pantalla de game over
- **CSS:** Estilos inline en `<style>` tag
- **JavaScript:** Lógica del juego en `<script>` tag

### Secciones Principales del Código
1. **Sistema de Ranking:** Funciones para guardar, cargar y mostrar puntajes
2. **Inicialización:** Creación de estrellas, enemigos y configuración inicial
3. **Dibujado:** Funciones para renderizar todos los elementos del juego
4. **Actualización:** Funciones que actualizan el estado del juego cada frame
5. **Colisiones:** Detección y manejo de todas las interacciones
6. **Controles:** Manejo de entrada del teclado
7. **Game Loop:** Bucle principal del juego usando `requestAnimationFrame`

---

## Mejoras Futuras Posibles

1. **Sonidos:** Agregar efectos de sonido para disparos, explosiones y música de fondo
2. **Más tipos de power-ups:** Escudo temporal, disparo mejorado, velocidad aumentada
3. **Jefe final:** Un enemigo grande al final de cada nivel
4. **Diferentes naves:** Selección de nave con diferentes características
5. **Logros:** Sistema de logros desbloqueables
6. **Animaciones de explosión:** Efectos visuales al destruir enemigos
7. **Partículas:** Sistema de partículas para efectos visuales
8. **Modo multijugador:** Competencia en tiempo real

---

## Conclusión

El desarrollo de este Space Invaders fue un excelente ejercicio para practicar:
- Integración de HTML, CSS y JavaScript
- Manejo del DOM y Canvas API
- Lógica de juego y detección de colisiones
- Persistencia de datos con localStorage
- Diseño de interfaces de usuario atractivas
- Organización de código en un proyecto completo

El juego es completamente funcional, interactivo y cumple con todos los requisitos solicitados. Está listo para ser probado en diferentes navegadores web.

---

**Fecha de desarrollo:** Enero 2025  
**Desarrollador:** WFS  
**Tecnologías:** HTML5, CSS3, JavaScript (Vanilla)
