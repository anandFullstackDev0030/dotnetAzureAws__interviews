# Persistent Round 1 technical 
**1. Introduce your self**
Screen share and write below code
2. Write a method that accepts an array of integers as input and returns all duplicate elements present in the array.

Each duplicate value should be returned only once, even if it appears multiple times.

Example:
Input:  { 1, 2, 3, 2, 4, 5, 1 }
Output: { 1, 2 }

```csharp
using System;
using System.Collections.Generic;
using System.Linq;			
public class Program
{
	public static void Main()
	{
		int[] arr={ 1, 2, 3, 2, 4, 5, 1 };
		List<int> result=GetDuplicate(arr);
		foreach(int num in result)
		{
			Console.WriteLine(num);
		}
		
	}
	public static List<int> GetDuplicate(int[] arr)
	{
		HashSet<int> seen=new();
		HashSet<int> duplicate=new();
		foreach(int num in arr)
		{
			if(!seen.Add(num))
				duplicate.Add(num);
		}
		return duplicate.ToList();
	}
}
```
---
3. write output for below program.
```csharp
using System;					
public class BaseClass
{
    public virtual void Show()
    {
        Console.WriteLine("Base Show");
    }

    public void Greet()
    {
        Console.WriteLine("Base Greeting");
    }
}
class DerivedClass : BaseClass
{
    public override void Show()
    {
        Console.WriteLine("Derived Show");
    }

    public new void Greet()
    {
        Console.WriteLine("Derived Greeting");
    }
}
class Program
{
    static void Main()
    {
        BaseClass obj1 = new DerivedClass();
        obj1.Show();
       

        DerivedClass obj2 = new DerivedClass();
        obj2.Show();
       

        BaseClass obj3 = new DerivedClass();
        obj3.Show();
        obj3.Greet();

		DerivedClass obj4 = new DerivedClass();
        obj4.Show();
        obj4.Greet();
    }
}
```

Followup questions on overriding program:
---

    3.1 what is method overriding and method hidding.\
    3.2 how to hide a method in c#

4. What all design patterns u have used?
    4.1 Explain CQRS
    4.2 why to use CQRS, what is the benifit of using it.
5. which cloud and cloud services you have used? List all services.
    Azure app service
    Blob storage -> in which senario/use case you used it?
    Azure keyvault
6. Design a system for Railway management system
    There is a Train,Coaches and no of Seats
    Write appropriate Iterface and classess.

7. Do you have any question?
I asked about If i get selected what kind of Projects will be working on.
His ans: It is a B2B online learning platform.


