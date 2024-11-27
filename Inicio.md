
# Snake Game

**Snake Game** es el proyecto de escritorio inspirado en el famoso juego arcade Snake, desarrollado como parte de la asignatura Laboratorio de Desarrollo y Herramientas. El juego está implementado en **Java**, utilizando **Maven** para la gestión de dependencias y la construcción del proyecto.


## 🐍 **Sobre el Proyecto**
El **Snake Game** es un clásico juego en el que el jugador controla una serpiente que crece al consumir elementos del escenario. El objetivo principal es alimentar a la serpiente con frutas (como manzanas y piñas), evitando que choque contra los bordes de la pantalla o su propio cuerpo.


## 📚 **Conceptos de Programación Orientada a Objetos (POO)**

Este proyecto aplica los conceptos fundamentales de **POO** para estructurar y desarrollar el juego:

### **Clases y Objetos**
- Las entidades del juego, como la serpiente, las frutas y el escenario, están modeladas como clases.
- Los **objetos** son instancias de estas clases, que interactúan entre sí durante la ejecución del juego.

### **Herencia**
- Se utiliza una jerarquía de clases para reutilizar código y establecer relaciones entre entidades.
- Por ejemplo, la clase base `Food` es heredada por las clases `Apple` y `Pineapple`, que representan diferentes tipos de frutas.

### **Encapsulamiento**
- Los detalles de implementación están ocultos dentro de las clases, exponiendo solo las funcionalidades necesarias mediante métodos públicos.
- Esto mejora la **modularidad** y facilita el mantenimiento del código.

### **Abstracción**
- El juego está dividido en clases y métodos que representan conceptos abstractos como la serpiente, las frutas y el escenario.
- Esto simplifica la implementación y permite un diseño más comprensible.

### **Polimorfismo**
- Se utiliza polimorfismo para tratar objetos de diferentes clases mediante un comportamiento uniforme.
- Esto permite manejar frutas de distintos tipos (como `Apple` o `Pineapple`) dentro del mismo contexto, aumentando la flexibilidad del código.


## 🎮 **Características Adicionales del Juego**

### **Elementos Dinámicos**
- La velocidad de la serpiente aumenta a medida que consume frutas, haciendo el juego más desafiante.
- Las frutas aparecen de manera aleatoria en el escenario, garantizando que cada partida sea única.

### **Sistema de Puntuación**
- El juego incluye un contador de puntuación que aumenta a medida que la serpiente consume frutas.
- Los jugadores pueden intentar superar sus propias marcas, incentivando la rejugabilidad. (Nueva funcionalidad)

### **Diseño Modular**
- La arquitectura del juego permite agregar nuevas características fácilmente, como obstáculos, niveles o nuevos tipos de frutas.
- El diseño modular también facilita el mantenimiento y la actualización del proyecto.

### **Gráficos Simples pero Efectivos**
- Aunque el proyecto utiliza una interfaz gráfica básica, los elementos visuales son claros y funcionales.
- Esto refuerza el enfoque en la jugabilidad, una característica clave en los juegos clásicos.
