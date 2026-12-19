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
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

// Interface for train operations
public interface ITrain
{
    int GetNumberOfCoaches();
}

// Interface for coach operations
public interface ICoach
{
    int GetNumberOfSeats();
}

// Seat class
public class Seat
{
    public int SeatNumber { get; set; }
    public string SeatType { get; set; }
    public bool IsBooked { get; set; }
}

// Coach class
public class Coach : ICoach
{
    public int CoachNumber { get; set; }

    public List<Seat> Seats { get; set; } = new List<Seat>();

    public int GetNumberOfSeats()
    {
        return Seats.Count;
    }
}

// Train class
public class Train : ITrain
{
    public int TrainNumber { get; set; }
    public string TrainName { get; set; }

    public List<Coach> Coaches { get; set; } = new List<Coach>();

    public int GetNumberOfCoaches()
    {
        return Coaches.Count;
    }
}

// Main program
class Program
{
    static void Main()
    {
        Train train = new Train
        {
            TrainNumber = 12951,
            TrainName = "Rajdhani Express"
        };

        Coach coach1 = new Coach { CoachNumber = 1 };
        Coach coach2 = new Coach { CoachNumber = 2 };

        for (int i = 1; i <= 72; i++)
        {
            coach1.Seats.Add(new Seat
            {
                SeatNumber = i,
                SeatType = "Sleeper"
            });
        }

        for (int i = 1; i <= 72; i++)
        {
            coach2.Seats.Add(new Seat
            {
                SeatNumber = i,
                SeatType = "Sleeper"
            });
        }

        train.Coaches.Add(coach1);
        train.Coaches.Add(coach2);

        Console.WriteLine("Train: " + train.TrainName);
        Console.WriteLine("Number of Coaches: " +
                          train.GetNumberOfCoaches());

        Console.WriteLine("Seats in Coach 1: " +
                          coach1.GetNumberOfSeats());
    }
}
```
7. Do you have any question?
I asked about If i get selected what kind of Projects will be working on.
His ans: It is a B2B online learning platform.

Prepration for 3rd Round\
https://chatgpt.com/share/6b250906-a754-83ee-8c93-b86543b26906



