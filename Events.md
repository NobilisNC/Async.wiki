# Events

Events and Event Families are the main feature of Async library.  
Events are used to safely pass custom data across Threads.  
An event family are based on en `enum class` type.  

At first, we need to declare all kinds of event by using an enum.

Example : 
```c++
enum class Command {
    FindPrimeNumber,
    SayHello,
    SearchinBigArray
};

```

Now declare the event Family associated to this `enum`.
```c++
using FCommand = async_event_family(Command);
```

Ok, now you can access each event with `FCommand::event< /* enum value */>`. But to use it, we need to defined each one of them.  
Each event is a struct, so all members are visible unless you mark them as `private`.  
To defined an event you have to use this macro :
```c++
async_event ( /* Family */, /* enum value */ ) 
{
    // The constructor is optionnal is you don't have data.
    event()
      : super() // Do not forget to use super() constructor
        {}
        
    // every data you want 
};
```
For example our `FCommand` family has 3 events defined.
```c++
async_event (FCommand, Command::FindPrimeNumber) 
{
    int limit; 

    event(int limit)
      : super(), limit(limit) 
         {}
};

async_event (FCommand, Command::SayHello) 
{
    std::string name;
    
    event(const std::string& name)
      : super(), name(name) 
         {}
};

async_event (FCommand, Command::SearchBigArray) 
{
    std::vector<int>& array;
    int value;
    
    event(std::vector<int>& array, int value)
      : super(), array(array), value(value)
        {}
};

```

Ok, now we can use them and store them together.
```
auto event_1 = new FCommand::event<Command::FindPrimeNumber>(100);
auto event_2 = new FCommand::event<Command::SayHello>("John Doe");
std::vector<int> array = {1,2,3,4,5,6,6,8, ... };
auto event_3 = new FCommand::event<Command::SayHello>(array, 6);

// We can abstract them with base_event class
FCommand::base_event* base = event_1;

//To cast them use
auto event_1_come_back = FCommand::cast<Command::FindPrimeNumber>(base);
```

You know how to declare, defined and use an event family. You can know use tham to pass data across thread.  
See [async::consummer_thread](consummer_thread).
