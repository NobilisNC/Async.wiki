## Presentation

Async is a C++14 library, for asynchronous call. 
The library was designed to be easy to use and to provide inter-thread communication and inner-thread communication.

## Example

We have a `async::consummer_thread` which make big computation.
First we declare all events.
```cpp
enum class Operation {
    Sleep,
    GenerateRandomNumber,
    /* ... */
    Dance
};

// We declare event family
using FOperations = async_event_family(Operation);

// We defined each events in family
async_event (FOperations, Operation::Sleep) 
{
    int ms;
    event(int ms) : super(), ms(ms) {}
};

async_event (FOperations, Operation::GenerateRandomNumber)
{
    // No data
};

async_event (FOperations, Operations::Dance)
{
    // No data
};

```

Now declare a `async::consummer_thread` associated with this event family.
```cpp
class OperationsConsummer : public async::consummer_thread<FOperations>
{
  public :
    //Optionnal
    using queue_type = typename async::consummer_thread<FOperations>::queue_type;
    
    OperationsConsummer(queue_type& queue); // The consummed queue
    ~OperationsConsummer;
    
  private :
    // onStart and onEnd are optionnals
    void onStart() final; // final or override
    void loop() final;
    void onEnd() final;   
    
    
    // Dance events
    void dance() const;
};

OperationConsummer::OperationConsummer(queue_type& queue)
  : async::consummer_thread(queue)
    {}

void onStart() {
    std::cerr << "Hey ! I'm wake up " << std::endl;
}

void loop() {
    // see below
}

void onEnd() {
    std::cerr << "I'm gonna be destroyed !" << std::endl;
}
```

The most mportant method is `void loop()`. We will consumme events from queue inside.

```cpp
void loop() {
     
    // Function waitEvent give you an event, you take ownership on it. 
    // Using unique_ptr ensure no memory leaks.
    std::unique_ptr<FOperations::base_event> event( waitEvent() );

    // waitEvent can produce an 'nullptr', you MUST check it and return the function if it is.
    if(!event) return;
    
    // Now we have a fully well-formed event
    // We have to check is type
    if ( event->id() == Operation::Sleep) {
        // We need to cast it to retreive data
        auto operation = FOperations::cast<Operation::Sleep>(event);
        
        std::cerr << "I will sleep for " << operation->ms << " milliseconds" << std::endl;
        std::this_thread::sleep_for(std::chrono::milliseconds(operation->ms));
        std::cerr << "I'm wake up !" << std::endl;
        
    } else if (event->id() == Operation::GenerateRandomNumber) {
        // No need to cast, there is no data
        //Call expensive random generations     
        //To simulate it :
        std::cerr << "I will generate a random number "  << std::endl;
        std::this_thread::sleep_for(std::chrono::seconds(10));
        std::cerr << "I generate the number : " << rand() << std::endl;  
    } else if (event->id() == Operation::Dance) {
        // Do a super dance
        this->dance();
    }   
}
```

We have a fully functionnal consummer thread, we juste need to pass a queue and some events. 
```cpp
int main() {
  async::queue<FOperations> queue;
  OperationsConsummer consummer_1(queue);
  
  consummer_1.start();
  
  // Now consummer_1 wait for events
  
  for(int i = 0; i < 10 ; ++i) {
      queue.push(new FOperations::event<Operation::Sleep>(50000));
  
  }
    


  return 0;
}
```



### Inner-thread Notification
* Class : [async::signal](wiki/signal)

### Inter-thread communication

Inter-Thread communication are possible thanks to Events.


* Class : [async::event](wiki/event)
* Class : [async::queue](wiki/queue)

