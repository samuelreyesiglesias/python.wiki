Welcome to the python wiki!



Basic commands and statements


print('hello world');

python --version

# inline comment

... multiple line comment...

Declarar variables: 

x=1;

name = "samuel";



Especificar tipo:

v = str(1);

v = int(1);

v = float(1);


Conocer el tipo de dato de una variable:

print(type(str(1)));



Python es un lenguaje Case Sensitive:

A=1;

a=2;

#A y a contienen valores diferentes no se sobre escriben.


print (A);

print (a);



Las variables pueden comenzar por guion bajo, o letras mayúsculas o minúsculas.

no se pueden usar guiones medios. 


Escritura de variables:

PascalCaseVariable =1

snake_case_variable = 2

camelCaseVariable = 3



Asignar valores a multiples variables.

x , y ,z = 10, 20, 30;


Asignar un mismo valor a multiples variables:


a = b = c = 30;


Listas o arreglos

listado = ["samuel","santy","gl"]



Acceder listado en la posicion 0:

name1 = listado[0]



desempacar en variables los valores:

name1, name2, name3 = listado;




Impresion o salida multiples variables:

x = 1;

y = 2;

t = 8;

print("Numeros" , x, " " y, " ", t);



Para imprimir datos tambien se puede utilizar 
el operador + para poder concatenar datos:




n1= "samuel";

ap1="reyes";

ap2="iglesias";




print(n1 + " " + ap1 + " " + ap2)





Si lo que estamos imprimiento son valores numericos
el valor de concatenacion + funciona como operador aritmetico de 
suma, a menos que le agreguemos comillas concatenadas:


por ejemplo:


x= 1;

y=2;

print(x+y);//operador usado matematicamente

print(x + " " + y); //esto nos dara una salida de error.

print(str(x) + " " + str(y)); //debemos convertir a str el valor, para que concatene


print(x , " " , y); //usado como concatenacion de string o caracteres






Como se definen las funciones y como se llaman:


def myFunction: print("hello world function";


#call the funcion

myFunction(); #this will ouput "hello world function"





#uso de funciones en python


#definicion de funcion:

def restar(x):
    uno=1;
    dos=2;
    tres=3;
    return "retorno";


def x():
    print("hello world my friends");

#llamada a funciones

x();

print(restar(10));





Uso de variables globales:

x  = 100;

def changeNumber ( ):
    global x;
    x = 200;

changeNumber();
print ("The value of x is: " + str(x));



#string

stringValue = str("Hola Mundo");
print("\stringValue contiene el valor:" + stringValue+ " , es una variable de tipo: " + str(type(stringValue)) );

#int
intNumber = int(100);

print("\nVariable intNumber contiene el valor:", intNumber, " el tipo de dato es", str(type(intNumber)));

#float

floatNumber = float(20.5);

print("\nLa Variable FloatNumber contiene el valor:",floatNumber," el tipo es:",str(type(floatNumber)));


















	