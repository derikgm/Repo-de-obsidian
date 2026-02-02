#### Nodo arbol

```java
public class Nodo {
    int dato;
    Nodo izquierdo;
    Nodo derecho;
    
    public Nodo(int dato) {
        this.dato = dato;
        this.izquierdo = null;
        this.derecho = null;
    }
    
    @Override
    public String toString() {
        return "Nodo{" + dato + "}";
    }
}
```
#### Insertar recursivo
```java
public void insertar(int dato) {
    raiz = insertarRec(raiz, dato);
}

private Nodo insertarRec(Nodo nodo, int dato) {
    // Caso base: crear nuevo nodo
    if (nodo == null) {
        return new Nodo(dato);
    }
    
    // Insertar en el lugar correcto
    if (dato < nodo.dato) {
        nodo.izquierdo = insertarRec(nodo.izquierdo, dato);
    } else if (dato > nodo.dato) {
        nodo.derecho = insertarRec(nodo.derecho, dato);
    }
    // Si el dato ya existe, no hacemos nada
    
    return nodo;
}
```
#### Recorridos

##### Preorden
```java  
public void preorden() {
        System.out.print("Preorden: ");
        preordenRec(raiz);
        System.out.println();
    }
    
private void preordenRec(Nodo nodo) {
    if (nodo == null) return;
        System.out.print(nodo.dato + " ");
        preordenRec(nodo.izquierdo);
        preordenRec(nodo.derecho);
    }

```
##### Iorden
```java
public void inorden() {
    System.out.print("Inorden: ");
    inordenRec(raiz);
    System.out.println();
}

private void inordenRec(Nodo nodo) {
    if (nodo == null) return;
    inordenRec(nodo.izquierdo);
    System.out.print(nodo.dato + " ");
    inordenRec(nodo.derecho);
    }
```
##### Posorden
``` Java
public void postorden() {
        System.out.print("Postorden: ");
        postordenRec(raiz);
        System.out.println();
    }
    

private void postordenRec(Nodo nodo) {
        if (nodo == null) return;
        postordenRec(nodo.izquierdo);
        postordenRec(nodo.derecho);
        System.out.print(nodo.dato + " ");
    }
```
#### Funciones
##### Buscar
```java
public boolean buscar(int dato) {
    return buscarRec(raiz, dato);
}

private boolean buscarRec(Nodo nodo, int dato) {
    // Caso base: nodo nulo o encontrado
    if (nodo == null) {
        return false;
    }
    if (nodo.dato == dato) {
        return true;
    }
    
    // Buscar en el subárbol correspondiente
    if (dato < nodo.dato) {
        return buscarRec(nodo.izquierdo, dato);
    } else {
        return buscarRec(nodo.derecho, dato);
    }
}
```
##### Insertar
```java
public void insertar(int dato) {
    raiz = insertarRec(raiz, dato);
}

private Nodo insertarRec(Nodo nodo, int dato) {
    // Caso base: crear nuevo nodo
    if (nodo == null) {
        return new Nodo(dato);
    }
    
    // Insertar en el lugar correcto
    if (dato < nodo.dato) {
        nodo.izquierdo = insertarRec(nodo.izquierdo, dato);
    } else if (dato > nodo.dato) {
        nodo.derecho = insertarRec(nodo.derecho, dato);
    }
    // Si el dato ya existe, no hacemos nada
    
    return nodo;
}
```
