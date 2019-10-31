```java
//@mithjack
package ej1;
public class Temperatura {
//atrib
private double temp;


//cons
Temperatura(){
	temp=0;
}
Temperatura (double param){
	temp=param;

}//met
public void celfar(/*double param*/) {
	double far = temp*1.8+32;
	System.out.println(far);
}
public void farcel(/*double param*/) {
	double far = (temp-32)/1.8;
	System.out.println(far);
}


public double getCel() {
	return temp;
}
public void setCel(double param) {
	temp=param;
}

public double getFar() {
	return temp;
}
public void setFar(double param) {
	temp=param;
}

public void mostrar(){
}

}

//main
package ej1;
import java.util.*;
public class Main {
public static void main(String[]args) {
Scanner sc=new Scanner(System.in);
Temperatura a=new Temperatura();
double aux = 0;
int op=0;
boolean sw1=false;

while(!sw1) {
System.out.println("Que quieres hacer?");
System.out.println("1. Cel a Far");
System.out.println("2. Far a Cel");
System.out.println("Para salir pulsar otra opción");
System.out.print("Opcion: ");
op=sc.nextInt();
switch (op) {
case 1:
	System.out.println("Cuantos grados tienes?");
	aux=sc.nextDouble();
	/*Temperatura a=new Temperatura(aux);
	a.celfar(aux);
	*/
	a.setCel(aux);
	a.celfar();

	break;

case 2:
	System.out.println("Cuantos grados tienes?");
	aux=sc.nextDouble();
	/*Temperatura b=new Temperatura(aux);
	b.farcel(aux);*/
	a.setFar(aux);
	a.farcel();
	break;
	
default:
	sw1=true;
	break;
}
}

sc.close();
}
}

