## Lesson 1 - Creating our First Project and Hello World

Click on "Create a new project"

Once we click on that. We will find that that we need to select the template that should be used. In this first case, we
will keep it simple and create a "Console App".

After the creation, we notice that by default it is a simple project, containing a Program.cs with two lines.

## Difference between traditional Program.cs and top-level statement model

### Old Model

```csharp
namespace ConsoleApp1 // <-- 1. Define um escopo de nomes
{
    internal class Program // <-- 2. Define uma classe
    {
        static void Main(string[] args) // <-- 3. Define o ponto de entrada (método Main)
        {
            Console.WriteLine("Hello, World!");
        }
    }
}
```

This is the old and more verbose model we may have seen for many years

**Structure**

- Needs an explicit structure: The code that runs the program `Console.WriteLine(...)` must be nested inside
  1. A Namespace (optional but common) 
  2. A Class (Program)
  3. A method ' static void  Main(...) 

. Advantage: Offers control and explicit organization, familiar to developers that come from other languages like Java or
C# older versions.

### Simplified Model (Top-Level Statements)

This format was introduced to turn the consoles app code much more cleaner, specially for scripts and small projects.

```csharp
// See https://aka.ms/new-console-template for more information
// 1. The execution code is directly on the file
Console.WriteLine("Ciao, Caio");
Console.WriteLine("Ciao, Mondo");

// The compiler infers the class and main method automatically
```

**Structure**
  - Direct Execution: The code that would be part of the main's body is written directly in the `Program.cs` file, without
   the need of wrapping classes, namespaces or the `Main` method explicitly
  - What happens under the hood: C# compiler automatically creates the Namespace, the class, and the static void 
  Main(string[] args) for us. All the "superior level" code is placed inside that generated Main

  Advantage: Way more concise, quick to write and ideal for beginners or to create simple utilities. Default structure for
  new console projects in .NET 6/7/8
  