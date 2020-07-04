La clases en CS están formadas por campos y métodos. Los objetos aquí son la instancia de la clase. 
Dentro de la clase podemos tener variables o campos. 

¿Cómo creamos objetos?
Person person = new Person();
¿En C++ se diferencia heap y stack?
Person *Pperson = new Person();
Person person();

¿Ejecutar métodos?
person.Name = "Mosh";
person.Introduce();

Modificador Static!! 


***
// Solo tenemos una instancia del método Main en memoria, static! Solo tenemos un punto de entrada en cada CS app. 
class Program
{
  static void Main()
  {
    
  }
}

Por ejemplo, tu no quieres tener objetos de time en memoria que representen la fecha actual. Solo queremos un lugar en memoria donde podemos ver 
el dato actual. 

