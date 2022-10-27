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




#Tipos de dato complex o complejo
#python complex cpmplejo...5j
ComplexValue = 6j;
print("Variable ComplexValue : ",ComplexValue," the data type is " + str(type(ComplexValue)));

#complex value
ComplexValue2 = 4+5j;
print ("The result of the complexVariable is:" , ComplexValue2);


#list data type
VariableLista = list(("uno","dos","tres"));
print("The value of the VariableLista is:", VariableLista," the data type is:", str(type(VariableLista)));


#tupla data type
numbers = tuple(("one","two","three"));
print ("The variable numbers have the value:",numbers," the data type is:",str(type(numbers)));


#range data type
rangeX = range(5);
rangeX =[6,2,3,4,5];
print("The range variable is:", rangeX , " and we can access the index 0:" , rangeX[0], " , the datatype is: " , str(type(rangeX)));


#dict data type
PersonalData = dict(name = "samuel",genero = "masculino",estadoCivil="casado");
print("The variable Personal have the value:", PersonalData, " the data type is:",str(type(PersonalData)));
print("To access a value of the PersonalData Variable is:", PersonalData["name"]);


#set data type
setDataTypeCities=set(("San Salvador","Tegucigalpa","Guatemala","San Jose","Managua"))
print("The variable setDataTypeCities the value is:", setDataTypeCities, " the data type is:", setDataTypeCities);


#frozenset datatype
frozensetDatatype=frozenset((1,2));
print( "the frozensetDatatype:",frozensetDatatype, "  type is:", str(type(frozensetDatatype)));

#the frozenset can be use like a key in a dictionary.
d = {frozensetDatatype:"Valor obtenido"}
print(d, " datatype is:" , str((type(d))));

 
BooleanType=bool(6);
Bool2 = True;

print("The variable BooleanType is:",BooleanType ," the data type is:",str(type(BooleanType)))
print("The variable Bool2 is:",Bool2 ," the data type is:",str(type(Bool2)))



#Al crear tipos de datos set ...se crean asi set((1,3,4,5)) o asi set([1,2,3,4,5])

setNumbers = set((1,2,3,4,5));
print("The variable setNumbers is:",setNumbers, " the data type is:",str(type(setNumbers)))

#asi utilizamos el for
for n in setNumbers:
    print("number:" + str(n))


#ejemplo de como se utiliza frozenset y un for para recorrer:
#el frozenset es un tipo de set de constantes que no pueden repetirse:

numbersFrozenset = frozenset([1,2,3,6,6,7,7,7,7,7]);
for n in numbersFrozenset:
    print("Printing frozenset",str(n));
    





#import random library
import random;

#use of random..
intrandom = random.randrange(1,5);
print("Random values:",intrandom);










	