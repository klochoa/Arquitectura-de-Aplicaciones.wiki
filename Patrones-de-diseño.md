# **Patrones de Diseño**
                                                              
## ¿Qué son los patrones de diseño de software?
> Es una solución general y reutilizable aplicable a diferentes problemas de diseño de software. Se trata de plantillas que identifican problemas en el sistema y proporciona soluciones apropiadas a problemas generales a los que se han enfrentado los desarrolladores durante un largo periodo de tiempo, a través de prueba y error.

## Utilidad de los patrones de diseño

Los patrones de diseño por útiles por diferentes motivos:

* Si los conoces y los aplicas, te van a ahorrar tiempo, porque evitan volver a pensar en cómo resolver ese tipo de problema que resuelve el patrón.
* Ayudan a estar seguro de que el código es válido, porque es una solución que, aparte de que la estás usando tú, la utilizan millones de desarrolladores, con lo cual están más que probadas y testeadas, y son soluciones que funcionan.
* Establecen el empleo de un lenguaje común, ya que cuando hables con tus compañeros de desarrollo les puedes decir que estás utilizando un patrón y van a saber a qué te estás refiriendo.
* Ayudan a avanzar más rápido, porque va a ser un código fácil de entender para el resto de desarrolladores.

## Beneficios de usar patrones de diseño
* Ayudan a reducir el tiempo de aprendizaje de una librería de clases o framework.
* Ayudan al refactoring del código, inclusive en fases de diseño.
* Se construyen en una base de experiencias reutilizables para construir software reusable.

## Clasificación de los patrones de diseño

Existen varios patrones de diseño,y seguro en la actualidad aparecerá muchos mas, ahora nombraremos las 4 categorías mas usadas que son:


## **1. Patrones de creación.**

Los patrones de creación proporcionan diversos mecanismos de creación de objetos, que aumentan la flexibilidad y la reutilización del código existente de una manera adecuada a la situación. Esto le da al programa más flexibilidad para decidir qué objetos deben crearse para un caso de uso dado

Dentro de esta categoría se agrupan los siguientes patrones:

### 1.1 Abstact Factory

**Nivel de aplicación:** objetos.

**Definición:** El patrón Abstract Factory nos permite crear, mediante una interfaz, conjuntos o familias de objetos (denominados productos) que dependen mutuamente y todo esto sin especificar cual es el objeto concreto.

**Cuando utilizar:**

* Un sistema debe configurarse con una de entre varias familias de productos

* Una familia de productos relacionados están hechos para usarse juntos, y se necesita cumplir esa restricción

**Inconvenientes:** El patrón Abstract Factory está aconsejado cuando se prevé la inclusión de nuevas familias de productos, pero puede resultar contraproducente cuando se añaden nuevos productos o cambian los existentes, puesto que afectaría a todas las familias creadas.

**Diagrama de clases:**

![factory](https://refactoring.guru/images/patterns/diagrams/abstract-factory/structure.png)


### **Ejemplo en Python**

`

    from __ future __ import annotations

    from abc import ABC, abstractmethod

 > La interfaz Abstract Factory declara un conjunto de métodos que devuelven diferentes productos abstractos. Estos productos se denominan familia y están 
  relacionados por un tema o concepto de alto nivel. Los productos de una familia suelen colaborar entre sí. Una familia de productos puede tener varias 
  variantes, pero los productos de una variante son incompatibles con los productos de otra.

    class AbstractFactory(ABC):

        @abstractmethod

        def create_product_a(self) -> AbstractProductA:

            pass

        @abstractmethod

        def create_product_b(self) -> AbstractProductB:

            pass


>   ConcreteFactories produce una familia de productos que pertenecen a una única variante. La fábrica garantiza que los productos resultantes son compatibles. Tenga en cuenta que las firmas de los métodos de Concrete Factory devuelven un producto abstracto, mientras que dentro del método se instancia un producto concreto.


    class ConcreteFactory1(AbstractFactory):

        def create_product_a(self) -> AbstractProductA:
            return ConcreteProductA1()

        def create_product_b(self) -> AbstractProductB:
            return ConcreteProductB1()

>  Cada Concrete Factory tiene una variante de producto correspondiente.
    

    class ConcreteFactory2(AbstractFactory):

        def create_product_a(self) -> AbstractProductA:
            return ConcreteProductA2()

        def create_product_b(self) -> AbstractProductB:
            return ConcreteProductB2()

> Cada producto distinto de una familia de productos debe tener una interfaz básica. Todas las variantes del producto deben implementar esta interfaz.

    class AbstractProductA(ABC):

        @abstractmethod
        def useful_function_a(self) -> str:
            pass

> Los productos de hormigón son creados por las correspondientes fábricas de hormigón.

     class ConcreteProductA1(AbstractProductA):

        def useful_function_a(self) -> str:
           return "The result of the product A1."


     class ConcreteProductA2(AbstractProductA):

        def useful_function_a(self) -> str:
            return "The result of the product A2."

> Aquí está la interfaz base de otro producto. Todos los productos pueden interactuar entre sí, pero la interacción adecuada solo es posible entre productos de la misma variante de hormigón.

class AbstractProductB(ABC):

   > El producto B puede hacer sus propias cosas

    @abstractmethod
    def useful_function_b(self) -> None:
        pass

> Pero tambien puede colaborar con productos A

> Abstract Factory se asegura de que todos los productos que crea sean de la misma variante y, por lo tanto, compatibles.

    @abstractmethod
    def another_useful_function_b(self, collaborator: AbstractProductA) -> None:
        pass


> ConcreteProducts son creados correspondientemente por ConcreteFactories.


    class ConcreteProductB1(AbstractProductB):

       def useful_function_b(self) -> str:
           return "El resultado del producto B1."

> La variante, Producto B1, solo puede funcionar correctamente con la variante, Producto A1. Sin embargo, acepta cualquier instancia de AbstractProductA como argumento.

    def another_useful_function_b(self, collaborator: AbstractProductA) -> str:
        result = collaborator.useful_function_a()
        return f"El resultado de la B1 colaborando con el ({result})"

> La variante, Producto B2, solo puede funcionar correctamente con la variante, Producto A2. Sin embargo, acepta cualquier instancia de AbstractProductA como argumento.

    class ConcreteProductB2(AbstractProductB):

      def useful_function_b(self) -> str:
         return "El resultado del producto B2."

      def another_useful_function_b(self, collaborator: AbstractProductA):

         result = collaborator.useful_function_a()
         return f"El resultado de la B2 colaborando con el ({result})"

> El código de cliente funciona con fábricas y productos solo a través de tipos abstractos: AbstractFactory y AbstractProduct. Esto le permite pasar cualquier subclase de fábrica o producto al código del cliente sin romperlo.

    def client_code(factory: AbstractFactory) -> None:
      product_a = factory.create_product_a()
      product_b = factory.create_product_b()

      print(f"{product_b.useful_function_b()}")
      print(f"{product_b.another_useful_function_b(product_a)}", end="")

> El código del cliente puede funcionar con cualquier clase de concretefactory

    if __name__ == "__main__":
    
        print("Client: Prueba del código de cliente con el primer tipo de fábrica:")
        client_code(ConcreteFactory1())

        print("\n")

        print("Client: Probando el mismo código de cliente con el segundo tipo de fábrica:")
        client_code(ConcreteFactory2())`

### 1.2 Singleton

**Nivel de aplicación:** Objeto

**Definición:** Es un patrón de diseño creacional que garantiza que tan solo exista un objeto de su tipo y proporciona un único punto de acceso a él para cualquier otro código.

**Donde utilizar:** Se lo utiliza cuando necesitamos tener una única instancia.

**Beneficios:** Tener la certeza de que una clase tiene una única instancia, obtener un punto de acceso global a dicha instancia; el objeto Singleton solo se inicializa cuando se requiere por primera vez.

**Diagrama de clases:**

![singleton](https://refactoring.guru/images/patterns/diagrams/singleton/structure-es.png)

### **Ejemplo en Ruby**

> La clase Singleton define el método de "instancia" que permite a los clientes acceder a la instancia única de singleton.

```     class Singleton
        @instance = new

        private_class_method :new
``` 

> El método estático que controla el acceso a la instancia de singleton.

> Esta implementación le permite crear una subclase de la clase Singleton mientras mantiene solo una instancia de cada subclase.


```
def self.instance
    @instance
  end

```

> Finalmente, cualquier singleton debe definir alguna lógica empresarial, que se puede ejecutar en su instancia
```  
  def some_business_logic
    # ...
  end
end
```
>  El código de cliente.

```
s1 = Singleton.instance
s2 = Singleton.instance

if s1.equal?(s2)

  print 'Singleton funciona, ambas variables contienen la misma instancia'
else
  print 'Singleton falló, las variables contienen diferentes instancias.'
end

```

### 1.3 Builder

**Nivel de aplicación:** objetos.

**Deinicion:** es un patrón de diseño creacional que nos permite construir objetos complejos paso a paso. El patrón nos permite producir distintos tipos y representaciones de un objeto empleando el mismo código de construcción.

**Donde utilizar:**

* Cuando se quiera que el código sea capaz de crear distintas representaciones de ciertos productos.
* La creación etapa por etapa de un objeto complejo combinando objetos simples

**Beneficios:**

* Principio de responsabilidad única. Puedes aislar un código de construcción complejo de la lógica de negocio del producto.

* Puedes utilizar Builder al crear árboles Composite complejos porque puedes programar sus pasos de construcción para que funcionen de forma recursiva.

**Diagrama de clases:**

![Builder](https://refactoring.guru/images/patterns/diagrams/builder/structure.png)


### **Ejemplo en C#**
```
using System;
using System.Collections.Generic;
```
> La interfaz Builder especifica métodos para crear las diferentes partes de los objetos del Producto.
```
namespace RefactoringGuru.DesignPatterns.Builder.Conceptual
{

    public interface IBuilder
    {
        void BuildPartA();
        
        void BuildPartB();
        
        void BuildPartC();
    }

```
> Las clases de Concrete Builder siguen la interfaz de Builder y proporcionan implementaciones específicas de los pasos de construcción. Su programa puede tener varias variaciones de Builders, implementadas de manera diferente.
```
 public class ConcreteBuilder : IBuilder
    {
        private Product _product = new Product();
```        
> Una nueva instancia de Builder debe contener un objeto de producto en blanco, que se usa en ensamblajes posteriores
```
        public ConcreteBuilder()
        {
            this.Reset();
        }
        
        public void Reset()
        {
            this._product = new Product();
        }      
```
>  Todos los pasos de producción funcionan con la misma instancia de producto.
```
        public void BuildPartA()
        {
            this._product.Add("PartA1");
        }
        
        public void BuildPartB()
        {
            this._product.Add("PartB1");
        }
        
        public void BuildPartC()
        {
            this._product.Add("PartC1");
        }
```
> Por lo general, después de devolver el resultado final al cliente, se espera que una instancia de constructor esté lista para comenzar a producir otro producto. Por eso es una práctica habitual llamar al método de reinicio al final del cuerpo del método `GetProduct`. Sin embargo, este comportamiento no es obligatorio y puede hacer que sus constructores esperen una llamada de restablecimiento explícita desde el código del cliente antes de deshacerse del resultado anterior.

```
public Product GetProduct()
        {
            Product result = this._product;

            this.Reset();

            return result;
        }
    }

```
> Tiene sentido usar el patrón Builder solo cuando sus productos son bastante complejos y requieren una configuración extensa

```
public class Product
    {
        private List<object> _parts = new List<object>();
        
        public void Add(string part)
        {
            this._parts.Add(part);
        }
        
        public string ListParts()
        {
            string str = string.Empty;

            for (int i = 0; i < this._parts.Count; i++)
            {
                str += this._parts[i] + ", ";
            }

            str = str.Remove(str.Length - 2); // eliminando la ultima ",c"

            return "Product parts: " + str + "\n";
        }
    }

```
> Estrictamente hablando, la clase Director es opcional, ya que el cliente puede controlar a los constructores directamente.
```
 public class Director
    {
        private IBuilder _builder;
        
        public IBuilder Builder
        {
            set { _builder = value; } 
        }
```
> El director puede construir varias variaciones de producto usando los mismos pasos de construcción.        
```       
        public void buildMinimalViableProduct()
        {
            this._builder.BuildPartA();
        }
        
        public void buildFullFeaturedProduct()
        {
            this._builder.BuildPartA();
            this._builder.BuildPartB();
            this._builder.BuildPartC();
        }
    }
```
> El código del cliente crea un objeto Builder, se lo pasa al director y luego inicia el proceso de construcción. El resultado final se recupera del objeto Builder
```
class Program
    {
        static void Main(string[] args)
        {
          
            var director = new Director();
            var builder = new ConcreteBuilder();
            director.Builder = builder;
            
            Console.WriteLine("Producto básico estándar:");
            director.buildMinimalViableProduct();
            Console.WriteLine(builder.GetProduct().ListParts());

            Console.WriteLine("Producto estándar con todas las funciones:");
            director.buildFullFeaturedProduct();
            Console.WriteLine(builder.GetProduct().ListParts());

            Console.WriteLine("Producto personalizado:");
            builder.BuildPartA();
            builder.BuildPartC();
            Console.Write(builder.GetProduct().ListParts());
        }
    }
}

```

### 1.4 Factory Method

Proporciona una interfaz para crear objetos en una superclase, pero permite que las subclases alteren el tipo de objetos que se crearán. Proporciona instanciación de objetos implícita a través de interfaces comunes

### 1.5 Prototype

Permite copiar objetos existentes sin hacer que su código dependa de sus clases. Se utiliza para restringir las operaciones de memoria / base de datos manteniendo la modificación al mínimo utilizando copias de objetos.


**2. Patrones estructurales.**

Facilitan soluciones y estándares eficientes con respecto a las composiciones de clase y las estructuras de objetos. El concepto de herencia se utiliza para componer interfaces y definir formas de componer objetos para obtener nuevas funcionalidades.

### 2.1 Adapter

**Nivel de aplicación:** Clases y objetos.

**Definición:** Se utiliza para vincular  interfaces con clases para que trabajen juntas gracias a que permite crear un objeto común a través del cual las cuales pueden comunicarse e interactuar. 

**Beneficios:** Facilidad en la reutilización de clases con tan solo introducir un unico objeto.

**Diagrama de clases:**

![adapter](https://refactoring.guru/images/patterns/diagrams/adapter/structure-object-adapter.png)


### **Ejemplo en C#**

```
namespace RefactoringGuru.DesignPatterns.Adapter.Conceptual
{
    
```
> Target define la interfaz específica del dominio utilizada por el código de cliente.
```
public interface ITarget    
{
        string GetRequest();
    }

    class Adaptee
    {
        public string GetSpecificRequest()
        {
            return "Specific request.";
        }
    }
```
> El Adapter hace que la interfaz del Adapter sea compatible con la interfaz de Target
```  
    class Adapter : ITarget
    {
        private readonly Adaptee _adaptee;

        public Adapter(Adaptee adaptee)
        {
            this._adaptee = adaptee;
        }

        public string GetRequest()
        {
            return $"This is '{this._adaptee.GetSpecificRequest()}'";
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Adaptee adaptee = new Adaptee();
            ITarget target = new Adapter(adaptee);

            Console.WriteLine("La interfaz del adaptador es incompatible con el cliente.");
            Console.WriteLine("Pero con el adaptador el cliente puede llamar a su método.");

            Console.WriteLine(target.GetRequest());
        }
    }
}

```
### 2.2 Brigde

**Nivel de aplicación:** Objetos.

**Definición:** es un patrón de diseño estructural que te permite dividir una clase grande, o un grupo de clases estrechamente relacionadas, en dos jerarquías separadas (abstracción e implementación) que pueden desarrollarse independientemente la una de la otra.

**Donde utilizar:** Se lo usa cuando se desea ocultar a los  clientes detalles de la implementacion.

**Beneficios:** El mayor beneficio es la abstracción y la implementación pueden ser extendidas o compuestas de manera independiente.

**Diagrama de clases:**

![brigde](https://refactoring.guru/images/patterns/diagrams/bridge/structure-es.png)

### **Ejemplo en C#**

```
using System;

namespace RefactoringGuru.DesignPatterns.Adapter.Conceptual
{

```
> El destino define la interfaz específica del dominio utilizada por el código del cliente

```
    public interface ITarget
    {
        string GetRequest();
    }
```
> El Adaptee contiene algunos comportamientos útiles, pero su interfaz es incompatible con el código de cliente existente. El Adaptee necesita alguna adaptación antes de que el código del cliente pueda usarlo.

```
    class Adaptee
    {
        public string GetSpecificRequest()
        {
            return "Specific request.";
        }
    }
```
> El adaptador hace que la interfaz del Adaptee sea compatible con la interfaz de Target.
    
```
    class Adapter : ITarget
    {
        private readonly Adaptee _adaptee;

        public Adapter(Adaptee adaptee)
        {
            this._adaptee = adaptee;
        }

        public string GetRequest()
        {
            return $"This is '{this._adaptee.GetSpecificRequest()}'";
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Adaptee adaptee = new Adaptee();
            ITarget target = new Adapter(adaptee);

            Console.WriteLine("La interfaz del adaptador es incompatible con el cliente.");
            Console.WriteLine("Pero con el adaptador el cliente puede llamar a su método.");

            Console.WriteLine(target.GetRequest());
        }
    }
}
```
### 2.3 Composite

Se usa para agrupar objetos como un solo objeto. Permite componer objetos en estructuras de árbol y luego trabajar con estas estructuras como si fueran objetos individuales.

### 2.4 Decorator

Este patrón restringe la alteración de la estructura del objeto mientras se le agrega una nueva funcionalidad. La clase inicial permanece inalterada mientras que una clase decorator proporciona capacidades adicionales.

### 2.5 Facade

Proporciona una interfaz simplificada para una biblioteca, un marco o cualquier otro conjunto complejo de clases.

### 2.6 Flyweight

El patrón Flyweight se usa para reducir el uso de memoria y mejorar el rendimiento al reducir la creación de objetos. El patrón busca objetos similares que ya existen para reutilizarlo en lugar de crear otros nuevos que sean similares.

### 2.7 Proxy

Se utiliza para crear objetos que pueden representar funciones de otras clases u objetos y la interfaz se utiliza para acceder a estas funcionalidades.

## **3. Patrones de comportamiento.**

El patrón de comportamiento se ocupa de la comunicación entre objetos de clase. Se utilizan para detectar la presencia de patrones de comunicación ya presentes y pueden manipular estos patrones.

Estos patrones de diseño están específicamente relacionados con la comunicación entre objetos.

### 3.1 Chain of Responsibility 

**Nivel de aplicación:** Objetos.

**Definición:** El patrón de diseño Chain of Responsibility es un patrón de comportamiento que evita acoplar el emisor de una petición a su receptor dando a más de un objeto la posibilidad de responder a una petición.

**Donde utilizar:** Se lo puede implementar cuando se busca que el cliente tenga un debil comportamiento con los objetos.

**Beneficios:** Al implementarlo se reduce el acoplamiento y aumenta la flexibilidad para manejar una solicitud.

**Diagrama de clases:**

![chair](https://refactoring.guru/images/patterns/diagrams/chain-of-responsibility/structure.png)

### **Ejemplo en C#**

```
using System;
using System.Collections.Generic;

namespace RefactoringGuru.DesignPatterns.ChainOfResponsibility.Conceptual
{
```
> La interfaz Handler declara un método para construir la cadena de controladores. También declara un método para ejecutar una solicitud.   

```
    public interface IHandler
    {
        IHandler SetNext(IHandler handler);
        
        object Handle(object request);
    }
```
> El comportamiento de encadenamiento predeterminado se puede implementar dentro de una clase de controlador base.

```
    abstract class AbstractHandler : IHandler
    {
        private IHandler _nextHandler;

        public IHandler SetNext(IHandler handler)
        {
            this._nextHandler = handler;
```
> Devolver un controlador desde aquí nos permitirá vincular los controladores de una manera conveniente
```           
            return handler;
        }
        
        public virtual object Handle(object request)
        {
            if (this._nextHandler != null)
            {
                return this._nextHandler.Handle(request);
            }
            else
            {
                return null;
            }
        }
    }

    class MonkeyHandler : AbstractHandler
    {
        public override object Handle(object request)
        {
            if ((request as string) == "Banana")
            {
                return $"Monkey: I'll eat the {request.ToString()}.\n";
            }
            else
            {
                return base.Handle(request);
            }
        }
    }

    class SquirrelHandler : AbstractHandler
    {
        public override object Handle(object request)
        {
            if (request.ToString() == "Nut")
            {
                return $"Squirrel: I'll eat the {request.ToString()}.\n";
            }
            else
            {
                return base.Handle(request);
            }
        }
    }

    class DogHandler : AbstractHandler
    {
        public override object Handle(object request)
        {
            if (request.ToString() == "MeatBall")
            {
                return $"Dog: I'll eat the {request.ToString()}.\n";
            }
            else
            {
                return base.Handle(request);
            }
        }
    }
``` 
> El código de cliente suele ser adecuado para trabajar con un solo controlador. En la mayoría de los casos, ni siquiera se da cuenta de que el manejador es parte de una cadena.
``` 
    class Client
    {
       
        public static void ClientCode(AbstractHandler handler)
        {
            foreach (var food in new List<string> { "Nut", "Banana", "Cup of coffee" })
            {
                Console.WriteLine($"Client: Who wants a {food}?");

                var result = handler.Handle(food);

                if (result != null)
                {
                    Console.Write($"   {result}");
                }
                else
                {
                    Console.WriteLine($"   {food} was left untouched.");
                }
            }
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            // The other part of the client code constructs the actual chain.

            var monkey = new MonkeyHandler();
            var squirrel = new SquirrelHandler();
            var dog = new DogHandler();

            monkey.SetNext(squirrel).SetNext(dog);

            // The client should be able to send a request to any handler, not
            // just the first one in the chain.

            Console.WriteLine("Chain: Monkey > Squirrel > Dog\n");
            Client.ClientCode(monkey);
            Console.WriteLine();

            Console.WriteLine("Subchain: Squirrel > Dog\n");
            Client.ClientCode(squirrel);
        }
    }
}
```

### Bibliografia

- https://refactoring.guru/es/design-patterns/abstract-factory/python/example
- https://refactoring.guru/es/design-patterns/singleton/ruby/example
- https://refactoring.guru/es/design-patterns/ruby
- https://profile.es/blog/patrones-de-diseno-de-software/
- https://refactoring.guru/es/design-patterns/composite
- https://refactoring.guru/es/design-patterns/chain-of-responsibility/csharp/example

### Video expicando 3 patrones implementados

https://vimeo.com/507808907





