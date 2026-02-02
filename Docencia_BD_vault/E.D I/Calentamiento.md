#### Enseñar función 
- Crear una función para imprimir 
- Crear una función que sume
- Crear una función que imprima hasta n

#### Enseñar recursividad 
##### función base
``` Java

public static void descender (int n){
	if (n < 0){
		return;
	}

	System.out.println(n);

	descender (n - 1);
}
```

##### Ejercicios:

1. Hacer recursividad que sea ascendente (lo contrario de arriba)
2. Hacer una escalera con **
3. Invertir la escalera 
4. Hacerla con números de 1 -> n y de n -> 1