#+TITLE:     Método De La Secante
#+AUTHOR:    Wilson S. Tubin
#+EMAIL:     soyw@protonmail.com

Para encontrar la solución ~f(x)=0~ se necesita el intervalo
~[p_0, p_1]~ en el cual se encuentra la raiz.

1) ENTRADA
    - valores ~p_0~ ~p_1~
    - exponente ~expo~ de la tolerancia. Por ejemplo en la tolerancia
      ~1*10^(-3)~ ~expo~ vale ~3~
    - maximo numero de iteraciones ~N~
2) SALIDA
    - matriz con valores varios para cada iteración, conteniendo
      los valores aproximados de la solución en la columna ~X_n+1~
3) EJEMPLO: Aplique el método de la secante para encontrar la raiz en
    el intervalo ~[0, 1.5708]~ de la función ~f(x):=x-0.8-0.2*sin(x)~ con
    una ~tolerancia<1*10^(-5)~

    solución: haga esto en /Maxima/. Lo siguiente es la muestra de una
        sesión en /Maxima/ utilizando la función /secante/.
	
	#+BEGIN_EXAMPLE
        (%i1) f(x):=x-0.8-0.2*sin(x); secante(0,1.5708, 5, 15);

        (%o1)          f(x) := x - 0.8 + (- 0.2) sin(x)

              [ N  X_n - 1     X_n     X_n + 1       error     ]
              [                                                ]
              [ 1     0       1.5708   0.91672      0.65408    ]
              [                                                ]
              [ 2   1.5708   0.91672   0.961551    0.0448311   ]
        (%o5) [                                                ]
              [ 3  0.91672   0.961551  0.964346   0.00279479   ]
              [                                                ]
              [ 4  0.961551  0.964346  0.964334  1.22007888E-5 ]
              [                                                ]
              [ 5  0.964346  0.964334  0.964334  3.14643311E-9 ]
	#+END_EXAMPLE

    por lo tanto la solución es ~X_n + 1=0.964334~.

    La función /secante/ se encuentra en el paquete
   [[https://github.com/wilsoneliseo/maxima/blob/master/secante.mac][secante.mac]]. Recuerde cargar con ~load~ antes de utilizar.
