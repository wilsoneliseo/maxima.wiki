#+TITLE:     Método De Posición Falsa O Regula Farsi
#+AUTHOR:    Wilson S. Tubin
#+EMAIL:     soyw@protonmail.com

Para encontrar la solución ~f(x)=0~ se necesita el intervalo
~[p_0, p_1]~ en el cual se encuentra la raíz. Ademas ~f(p_0)~ y
~f(p_1)~ tienen signos opuestos.

1) ENTRADA
    - valores ~p_0~ ~p_1~
    - exponente ~expo~ de la tolerancia. Por ejemplo en la tolerancia
      ~1*10^(-3)~ ~expo~ vale ~3~
    - máximo número de iteraciones ~N~
2) SALIDA
    - matriz con valores varios para cada iteración, conteniendo
      los valores aproximados de la solución en la columna ~X_n+1~
3) EJEMPLO
    Aplique el método de posición falsa para encontrar la raíz en el
    intervalo ~[3, 4]~ de la función ~f(x):=3*x^2-e^x~ con una
    ~tolerancia<1*10^(-4)~

    solución: haga esto en /Maxima/. Lo siguiente es la muestra de una
        sesión en /Maxima/ utilizando la función /posicionfalsa/.

	#+BEGIN_EXAMPLE
        (%i1) f(x):=3*x^2-%e^x; posicionfalsa(3,4,4,20);
                                      2     x
        (%o1)              f(x) := 3 x  - %e

               [ N  X_n - 1    X_n     X_n + 1      error     ]
               [                                              ]
               [ 1     3        4      3.511704     0.4883    ]
               [                                              ]
               [ 2     4     3.511704  3.680658    0.16895    ]
               [                                              ]
               [ 3     4     3.680658  3.72156     0.040901   ]
        (%o7)  [                                              ]
               [ 4     4     3.72156   3.730592   0.0090324   ]
               [                                              ]
               [ 5     4     3.730592  3.732544   0.0019521   ]
               [                                              ]
               [ 6     4     3.732544  3.732964  4.1990064E-4 ]
               [                                              ]
               [ 7     4     3.732964  3.733054  9.0229709E-5 ]
	#+END_EXAMPLE

    por lo tanto la solución es ~X_n + 1=3.733054~.

    La función /posicionfalsa/ se encuentra en el paquete
   [[https://github.com/wilsoneliseo/maxima/blob/master/posicionfalsa.mac][posicionfalsa.mac]]. Recuerde cargar con ~load~ antes de utilizar.
