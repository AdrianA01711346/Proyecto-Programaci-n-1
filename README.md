# Proyecto Programación 1

Semestre Agosto - Diciembre 2026

## Tracker de Hábitos

Mi aplicación rastreadora de hábitos busca ser una alternativa para
las personas que quieren tener un seguimiento de cerca de los
diferentes hábitos saludables que siguen en su vida. En la actualidad,
el estilo de vida "healthy" y "fit" vive una fuerte tendencia que
impulsa a miles de personas a mejorar sus costumbres, por lo que
tenemos que ofrecerles alternativas accesibles y cómodas para tener
un seguimiento de su rutina.

Esto es importante debido a que la salud es el pilar fundamental
para que el cuerpo humano sea capaz de responder a las necesidades
del día a día correctamente y con un buen desempeño. Al enfrentar
deficiencias en esta, se le interpone una exigencia mayor al cuerpo,
las cuales a largo plazo son perjudiciales y van presentando
consecuencias silenciosas que no muestran signos aparentes hasta
que se convierten en un problema real.

## Contexto

En este proyecto, se busca atacar a un público joven que quiere
ser consciente del estilo de vida que sobrelleva, mediante una
aplicación que te permite obtener "rachas" al acumular días
realizando ciertas prácticas saludables. Este sistema de rachas
es muy popular en aplicaciones de tipo red social, las cuales
indican cuántos días continuos una persona ha logrado sostener
una práctica. En este caso, el software te dará a escoger entre
dormir 8 horas y hacer ejercicio, en los cuales podrás llevar
tu progreso de cerca.

Al iniciar sesión en la aplicación, esta te dará la bienvenida
con tu nombre y tu código de usuario, y te mostrará el menú
principal con los dos hábitos. Al seleccionar una opción, la
aplicación iniciará un contador dentro de la misma aplicación
que te marcará como cumplido el objetivo al completarse.
Por medio de un sistema de rangos podrás ir subiendo de
categoría: mientras más días acumules, pasarás a la categoría
siguiente y así repetidamente. Esto es para que el usuario
pueda sentir y observar su progreso y encontrar una motivación
en continuar con un mejor estilo de vida y no perder ese
progreso logrado.

## Algoritmo

### Entradas

- `nombre_usuario` - cadena de texto
- `opcion` - número entero (1 a 5)
- `minutos_meta` - número entero (45 a 120, solo para ejercicio)
- `nota` y `palabra_buscar` - cadenas de texto

### Proceso principal

1. INICIO
2. PEDIR `nombre_usuario`, crear su código y cargar o crear
   su sesión desde el archivo
3. MOSTRAR el menú principal y LEER `opcion`
4. SEGÚN `opcion`: 1 dormir, 2 ejercicio con `minutos_meta`
   entre 45 y 120, 3 mostrar la matriz y las notas,
   4 mostrar las rachas y buscar una palabra en las notas,
   5 guardar la sesión y salir
5. SI `opcion` no es de 1 a 5, MOSTRAR "Opción inválida"
   y volver al menú
6. VOLVER al paso 3 mientras no se elija salir
7. FIN

### Proceso de un hábito

1. INICIO
2. ASIGNAR la meta a `contador_restante`, 8 para dormir
   o `minutos_meta` para ejercicio, y 0 a `contador_progreso`
3. MIENTRAS `contador_restante` sea mayor que 0: esperar
   1 unidad de tiempo, SUMAR 1 a `contador_progreso`,
   RESTAR 1 a `contador_restante` y MOSTRAR el progreso
4. SI `contador_restante` es igual a 0
    4.1 ENTONCES acabar el hábito: SUMAR 1 a la racha,
        agregar la fila a la matriz, CALCULAR el rango,
        pedir la nota, GUARDAR la sesión y VOLVER al menú
5. FIN

### Salidas

- `racha_dormir` y `racha_ejercicio` - números enteros
- `matriz_historial` - lista de listas, con horas de sueño
  y minutos de ejercicio por sesión
- `notas_historial` - lista de cadenas de texto
- Rango actual - cadena de texto
- Archivo `sesion_CODIGO.txt` con el usuario, las rachas,
  la matriz y las notas

---
