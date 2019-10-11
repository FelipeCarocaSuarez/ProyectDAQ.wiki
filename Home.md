**Informe Laboratorio N°2**
* **Tópicos de la Especialidad**
* **Profesor: Marcelino Araya**
* **Alumno: Felipe Caroca**

**Introducción**

En el presente informe, se presenta el desarrollo elaborado respecto al estudio de un circuito simple eléctrico, en donde se utiliza un diodo led, y se hacen variaciones en el los códigos de arduino para ver las variaciones de funcionamiento.

**1. Diodo Led**[1]

El diodo led, es un dispositivo electrónico el cual básicamente consiste en un semiconductor  que al ser excitado hasta un cierto umbral de intensidad de corriente, emite luz, y en la cual su color depende del material de cual este formado.
Sus nombre proviene de sus siglas en inglés **"Ligth-Emitting Diodo"**, y fue creado en la época del 1927 por el ruso Oleg Vladimirovich, y estaba compuesto de por oxido de zinc y carburo de silicio.

Cuando los diodos se encuentran conectados en polaridad directa, los electrones van de desde el material tipo n al tipo p, cuando el material alcanza el nivel de excitación, los electrones van a la región activa, este movimiento de electrones el lo que produce luz, a través de la liberación de banda de energía, este fenómeno se basa el denominado _"Efecto Fotoeléctron o Fotoeléctrico"_ (descubierto por Einstein).

![Estructura Diodo Led](https://photos.app.goo.gl/Goz1E649c2nGSzcx9)

Es importante mencionar que los diodos led, al ser semiconductores en condiciones normales se comportan como aislantes pero al haber un aumento de la temperatura, provocado por el aumento de la intensidad de corriente (Efecto Joule), este se comporta como conductor permitiendo el flujo de electrones hacia la los huecos correspondiente en la banda de valencia.

![Simbología Diodo Led](https://photos.app.goo.gl/EEKsRx88hZ28o26F8)

**Desarrollo**

La experiencia consta de dos parte, la primera consiste la realización de un circuito eléctrico (adjuntado en la siguiente imagen) que consta de un dispositivo led, un resistencia eléctrica que funciona como elemento de protección para el led, y una placa arduino. El fin de esto, es poder general un código básico para poder encender el led asociado a la salida número 13 de la placa arduino. y comprender la sintaxis de programación con la cual trabaja arduino.

![Circuito Led Simple](https://photos.app.goo.gl/1WgsdGM3CNz6acEn7)

La segunda parte de la experiencia consta en una variación del código básico para el mismo circuito, mediante la inclusión de "Ciclo For", con el fin de poder variar el tiempo de encendido y apagado del led.

**Conclusiones**

Respecto a los objetivos de la experiencia (implícitas), se puede entender que se comprendió el funcionamiento básico de un dispositivo como el diodo led, el cual dentro de la industria son generalmente usado en la automatización como mecanismo de alerta visual (luces de alerta, puestas en marchas, etc.) y que a través de una placa arduino podemos manipular estas alertas para distintos propósitos.

Y finalmente respecto a la programación en arduino, se puede comprender que es un sistema que permite una variedad de funciones dado, el alcance que tiene dicha placa como hardware, lo cual permite trabajar con distintos dispositivos como sensores, elementos de visualización y también variedades de entradas analogas, pero en base a la sentencia for, dado su sintaxis es muy parecida a programas ya utilizados (Python, Octave, Matlab), no presento un problema en entenderla.

**Códigos**
* Blink

https://github.com/FelipeCarocaSuarez/ProyectDAQ/blob/master/Blinklab2.ino

* Ciclo for

https://github.com/FelipeCarocaSuarez/ProyectDAQ/blob/master/Ciclo_for_led_13.ino

**Referencias**

[1] Segura, César, "Estudio de la fiabilidad mediante ensayos acelerados en diodos ultravioleta de alta potencia", Escuela Técnica Superior de Ingeniería y Sistemas de Telecomunicaciones, Universidad Politécnica de Madrid.
