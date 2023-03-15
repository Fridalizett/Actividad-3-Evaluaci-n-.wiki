Welcome to the Actividad-3-Evaluaci-n- wiki!

# Actividad 3: Evaluación

Obtener   el vector de velocidades lineales y el vector de velocidades angulares para los siguientes robots manipuladores:

###  Robot 1
![imagen](https://user-images.githubusercontent.com/100945720/222845245-c0249a64-c5d7-480c-95b8-e7a4e3885403.png)


El primero es un robot cilindrico de tres grados de libertad, una junta rotacional seguida de dos juntas prismáticas.
Para ello se define la configuración para cada una de estas juntas

```MATLAB

%Configuración del robot, 0 para junta rotacional, 1 para junta prismática
RP=[0 0 0];

```
La primera articulación se encuentra elevada en una altura que se está representando como l1 en la matriz de posición, mientras que en la articulación 1 y 2, las longitudes de cada una están mostradas por a1 y a2. siendo así que en la tercera articulación al girar sobre su mismo eje no cuenta con dicha longitud.

```MATLAB
%Articulación 1 
%Posición de la articulación 1 respecto a 0
P(:,:,1)= [a1*cos(th1); 
           a1*sin(th1);
                    l1];
%Matriz de rotación de la junta 1 respecto a 0
R(:,:,1)= [cos(th1) -sin(th1)  0;
           sin(th1)  cos(th1)  0;
           0         0         1];
%Articulación 2
%Posición de la articulación 2 respecto a 1
P(:,:,2)= [a2*cos(th2); 
           a2*sin(th2);
                    0];
%Matriz de rotación de la junta 1 respecto a 0
R(:,:,2)= [cos(th2) -sin(th2)  0;
           sin(th2)  cos(th2)  0;
           0         0         1];

%Articulación 3
%Posición de la articulación 3 respecto a 2
P(:,:,3)= [cos(th3); 
           sin(th3);
                    0];
%Matriz de rotación de la junta 1 respecto a 0
R(:,:,3)= [cos(th3) -sin(th3)  0;
           sin(th3)  cos(th3)  0;
           0         0         1];
```

Se calculan los jaobianos para realizar las rotaciones, considerando las thetas de cada articulación
```MATLAB
%Calculamos el jacobiano lineal de forma diferencial
disp('Jacobiano lineal obtenido de forma diferencial');
%Derivadas parciales de x respecto a th1 y th2
Jv11= functionalDerivative(PO(1,1,GDL), th1);
Jv12= functionalDerivative(PO(1,1,GDL), th2);
Jv13= functionalDerivative(PO(1,1,GDL), th3);
%Derivadas parciales de y respecto a th1 y th2
Jv21= functionalDerivative(PO(2,1,GDL), th1);
Jv22= functionalDerivative(PO(2,1,GDL), th2);
Jv23= functionalDerivative(PO(2,1,GDL), th3);
%Derivadas parciales de z respecto a th1 y th2
Jv31= functionalDerivative(PO(3,1,GDL), th1);
Jv32= functionalDerivative(PO(3,1,GDL), th2);
Jv33= functionalDerivative(PO(3,1,GDL), th3);

%Creamos la matríz del Jacobiano lineal
jv_d=simplify([Jv11 Jv12 Jv13;
               Jv21 Jv22 Jv23;
              Jv31 Jv32 Jv33]);
pretty(jv_d);

```

Resultado de la velocidad lineal

Se involucra el movimiento de cada unas de las juntas, ya que el movimiento simultaneo afecta el movimiento y posición del efector final

![Captura de pantalla de 2023-03-03 18-43-47](https://user-images.githubusercontent.com/100945720/222862277-ada4b9d0-54d6-46ed-ac27-80871f8326cb.png)

Resultado de la velocidad angular
Se comprueba que el movimineto se refleja unicamente en el eje z debido al tipo de movimiento que se efectua y depende del movimiento de las tres juntas

![Captura de pantalla de 2023-03-03 18-41-46](https://user-images.githubusercontent.com/100945720/222862164-bd6e9ed3-73f0-4961-a7eb-840fa4c3af55.png)



### Robot 2

![imagen](https://user-images.githubusercontent.com/100945720/222845340-232e8d24-e3b9-48ae-a256-a11cce99d553.png)

Resultado de la velocidad lineal

En X y Y afecta la theta de la articulación 1, así como la longitud del mismo efector final debido al movimiento lineal que efectua, mientras que en Z, se considera solamente el valor de l2 por donde se desliza la pieza.
![Captura de pantalla de 2023-03-03 18-45-56](https://user-images.githubusercontent.com/100945720/222862524-823cf884-ae3c-4fa7-9641-29a92567ee77.png)

Resultado de la velocidad angular
Se involucra solamente el ángulo de movimiento de la primera articulación, ya que es la única que es rotacional.

![Captura de pantalla de 2023-03-03 18-46-20](https://user-images.githubusercontent.com/100945720/222862612-c8fe84a0-e2bf-4aa1-85e1-46b5966ca085.png)


