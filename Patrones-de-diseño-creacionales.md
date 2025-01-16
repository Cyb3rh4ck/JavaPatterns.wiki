Los **patrones de diseño creacionales** son un conjunto de soluciones probadas que se enfocan en la creación de objetos de manera controlada, flexible y reutilizable. La idea principal detrás de estos patrones es **abstraer el proceso de instanciación de objetos**, evitando el uso excesivo de la palabra clave `new` y promoviendo la reutilización y la escalabilidad en los sistemas.

En lugar de crear objetos directamente en el código, los patrones creacionales proporcionan formas de instanciar objetos de forma más eficiente, manteniendo el código más limpio, desacoplado y fácil de modificar.

---

### Características principales de los patrones creacionales:
1. **Abstracción de la creación de objetos**:
   - Permiten crear objetos sin especificar explícitamente la clase concreta.
   - Ayudan a desacoplar la lógica de creación del cliente (quien usa el objeto).

2. **Flexibilidad**:
   - Facilitan la adición de nuevos tipos de objetos sin necesidad de cambiar el código existente.

3. **Reutilización**:
   - Reducen la duplicación del código relacionado con la instanciación de objetos.

4. **Principio de inversión de dependencias**:
   - Fomentan que las clases dependan de **abstracciones** en lugar de implementaciones concretas.

---

### Tipos de patrones creacionales más comunes:
Los patrones creacionales más conocidos son los siguientes:

---

#### 1. **Factory Method** (Método de Fábrica)
- Proporciona una interfaz para crear objetos, pero delega la responsabilidad de decidir qué clase instanciar a las subclases.
- Útil cuando tienes una familia de productos relacionados.

**Ejemplo básico en Java**:
```java
// Interfaz Producto
interface Producto {
    void mostrarInfo();
}

// Implementaciones concretas
class ProductoA implements Producto {
    public void mostrarInfo() {
        System.out.println("Soy el Producto A");
    }
}

class ProductoB implements Producto {
    public void mostrarInfo() {
        System.out.println("Soy el Producto B");
    }
}

// Fábrica abstracta
abstract class Creador {
    abstract Producto crearProducto();
}

// Subclases específicas
class CreadorProductoA extends Creador {
    public Producto crearProducto() {
        return new ProductoA();
    }
}

class CreadorProductoB extends Creador {
    public Producto crearProducto() {
        return new ProductoB();
    }
}

// Cliente
public class Main {
    public static void main(String[] args) {
        Creador creador = new CreadorProductoA(); // Decide qué producto crear
        Producto producto = creador.crearProducto();
        producto.mostrarInfo();
    }
}
```

---

#### 2. **Abstract Factory** (Fábrica Abstracta)
- Permite crear **familias de objetos relacionados** sin especificar sus clases concretas.
- Es útil cuando necesitas asegurarte de que los objetos creados sean compatibles entre sí.

**Ejemplo básico**:
```java
// Interfaces abstractas
interface Boton {
    void render();
}

interface Checkbox {
    void render();
}

// Implementaciones concretas para un estilo Windows
class BotonWindows implements Boton {
    public void render() {
        System.out.println("Renderizando botón estilo Windows");
    }
}

class CheckboxWindows implements Checkbox {
    public void render() {
        System.out.println("Renderizando checkbox estilo Windows");
    }
}

// Implementaciones concretas para un estilo Mac
class BotonMac implements Boton {
    public void render() {
        System.out.println("Renderizando botón estilo Mac");
    }
}

class CheckboxMac implements Checkbox {
    public void render() {
        System.out.println("Renderizando checkbox estilo Mac");
    }
}

// Fábrica abstracta
interface GUIFactory {
    Boton crearBoton();
    Checkbox crearCheckbox();
}

// Fábricas concretas
class WindowsFactory implements GUIFactory {
    public Boton crearBoton() {
        return new BotonWindows();
    }
    public Checkbox crearCheckbox() {
        return new CheckboxWindows();
    }
}

class MacFactory implements GUIFactory {
    public Boton crearBoton() {
        return new BotonMac();
    }
    public Checkbox crearCheckbox() {
        return new CheckboxMac();
    }
}

// Cliente
public class Main {
    public static void main(String[] args) {
        GUIFactory factory = new MacFactory(); // Cambia a WindowsFactory para otro estilo
        Boton boton = factory.crearBoton();
        Checkbox checkbox = factory.crearCheckbox();

        boton.render();
        checkbox.render();
    }
}
```

---

#### 3. **Builder** (Constructor)
- Se utiliza para construir objetos complejos paso a paso.
- Ayuda a evitar constructores con demasiados parámetros y proporciona una forma clara y fluida de construir objetos.

**Ejemplo básico**:
```java
class Computadora {
    private String procesador;
    private int ram;
    private int almacenamiento;

    // Constructor privado
    private Computadora(Builder builder) {
        this.procesador = builder.procesador;
        this.ram = builder.ram;
        this.almacenamiento = builder.almacenamiento;
    }

    @Override
    public String toString() {
        return "Computadora [procesador=" + procesador + ", RAM=" + ram + "GB, Almacenamiento=" + almacenamiento + "GB]";
    }

    // Builder interno
    static class Builder {
        private String procesador;
        private int ram;
        private int almacenamiento;

        public Builder setProcesador(String procesador) {
            this.procesador = procesador;
            return this; // Devuelve el builder para encadenar
        }

        public Builder setRam(int ram) {
            this.ram = ram;
            return this;
        }

        public Builder setAlmacenamiento(int almacenamiento) {
            this.almacenamiento = almacenamiento;
            return this;
        }

        public Computadora build() {
            return new Computadora(this);
        }
    }
}

// Cliente
public class Main {
    public static void main(String[] args) {
        Computadora pc = new Computadora.Builder()
                .setProcesador("Intel i7")
                .setRam(16)
                .setAlmacenamiento(512)
                .build();

        System.out.println(pc);
    }
}
```

---

#### 4. **Singleton**
- Garantiza que una clase tenga **una única instancia** en todo el programa y proporciona un punto de acceso global a ella.
- Es muy útil para manejar recursos compartidos como conexiones a base de datos, configuraciones globales, etc.

**Ejemplo básico**:
```java
class Singleton {
    private static Singleton instancia;

    private Singleton() {
        // Constructor privado para evitar instancias externas
    }

    public static Singleton getInstancia() {
        if (instancia == null) {
            instancia = new Singleton();
        }
        return instancia;
    }

    public void mostrarMensaje() {
        System.out.println("Soy una única instancia");
    }
}

// Cliente
public class Main {
    public static void main(String[] args) {
        Singleton s1 = Singleton.getInstancia();
        Singleton s2 = Singleton.getInstancia();

        s1.mostrarMensaje();

        System.out.println(s1 == s2); // True, ambas referencias apuntan a la misma instancia
    }
}
```

---

#### 5. **Prototype** (Prototipo)
- Permite crear nuevos objetos **clonando una instancia existente** en lugar de instanciarlos desde cero.
- Muy útil cuando la creación de un objeto es costosa o compleja.

**Ejemplo básico**:
```java
interface Prototipo extends Cloneable {
    Prototipo clonar();
}

class Documento implements Prototipo {
    private String contenido;

    public Documento(String contenido) {
        this.contenido = contenido;
    }

    @Override
    public Prototipo clonar() {
        return new Documento(this.contenido);
    }

    public void mostrar() {
        System.out.println("Contenido: " + contenido);
    }
}

// Cliente
public class Main {
    public static void main(String[] args) {
        Documento docOriginal = new Documento("Hola, soy el documento original");
        Documento docClonado = (Documento) docOriginal.clonar();

        docClonado.mostrar(); // "Hola, soy el documento original"
    }
}
```

---

### Resumen:
Los **patrones de diseño creacionales** son fundamentales para gestionar la creación de objetos en sistemas complejos. Cada patrón tiene un propósito específico y se adapta a diferentes situaciones:
- **Factory Method**: Para familias de productos.
- **Abstract Factory**: Para familias de productos relacionados entre sí.
- **Builder**: Para construir objetos complejos paso a paso.
- **Singleton**: Para asegurar una única instancia.
- **Prototype**: Para clonar objetos existentes.

