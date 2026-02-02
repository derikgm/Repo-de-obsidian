Se desea construir una aplicación para gestionar los materiales de una Biblioteca Universitaria. La Biblioteca maneja diferentes tipos de Materiales: libros, revistas y DVDs. De todos los materiales se registra: código único, título y estado (disponible/prestado). Además los libros tienen: autor, ISBN y año de publicación. Las revistas tienen número de edición y año de publicación. Los DVDs tienen: duración en minutos y director.

Una vez que el material ingresa al sistema, se determina si requiere revisión especial. Un libro requiere revisión especial si tiene más de 10 años de antigüedad. Una revista requiere revisión especial si tiene más de 5 años de antigüedad. Un DVD requiere revisión especial si su duración supera los 120 minutos.

---

a) Agregue al diagrama la clase necesaria para completar el diseño del caso de estudio.
b) Diga qué tipo de clase es Revista: controladora_ entidad_ interfaz_
c) Complete el constructor de la clase Biblioteca.
d) Implemente el método cantRevistasPrestadas().

```java
public class Biblioteca {  
    private String nombre;  
    private Material[] materiales;  
    private int cantReal; 
    private int cantMax;  

    public Biblioteca(String nombre, int cmax) {  
        this.nombre = nombre; 
        this.cantReal = 0; 
        this.cantMax = cmax;  
        // Completar constructor
    }  
    
    public int cantRevistasPrestadas() {
        // Implementar método
    }  
}
```

---
##### Respuestas:
B) Entidad

C)
```java
public class Biblioteca {
    private String nombre;
    private Material[] materiales;
    private int cantReal;
    private int cantMax;

    public Biblioteca(String nombre, int cmax) {
        this.nombre = nombre;
        this.cantReal = 0;
        this.cantMax = cmax;
        
this.materiales = new Material[cmax]; // Faltaba esta línea
    }
    
    public int cantRevistasPrestadas() {
        // Implementación en d)
    }
}
```

D)
```java
public int cantRevistasPrestadas() {
    int contador = 0;
    for (int i = 0; i < cantReal; i++) {
        if (materiales[i] instanceof Revista) {
            Revista revista = (Revista) materiales[i];
            if ("prestado".equals(revista.getEstado())) {
                contador++;
            }
        }
    }
    return contador;
}
```