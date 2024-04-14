# Message System Project

## Introduction
Welcome to the Message System project. This project serves as the communication hub for the Multi-Platform Tic Tac Toe Game, acting as an intermediary channel between players.
The Message System project is designed to handle and transfer specific types of messages to specific registers. Each decision made by a player is considered a message, which is then processed and transferred by the system.
This project is akin to a “mail center” for other projects, receiving and forwarding messages accordingly. It plays a crucial role in enabling communication between different components of the Tic Tac Toe game, ensuring smooth and efficient gameplay across multiple platforms.
There is one principle that I followed when designing this message system all instructions have to be able to be set up in the main function.

## Solution Strategy
The library being developed provides two distinct message systems - the ‘Setup Match Message System’ and the ‘Inmatch Players Communication Message System’. These systems are designed to facilitate communication in a multiplayer gaming environment.

The ‘Setup Match Message System’, which includes the ‘Organizer’, is a specific implementation of the message pattern. This system is responsible for handling connection requests and setting up matches between players. The ‘Organizer’ acts as the primary receiver and handler of connection request messages, and it uses a dependent performer to execute the received messages.

The ‘Inmatch Players Communication Message System’ is designed to handle communication between players once a match has been set up. This system is still under development.

Both these systems are designed to be easily used by other projects. The expectation is that the code from these message systems will be running on a server, through which all messages are processed and routed. 

The design of these systems follows the principles outlined in the ‘Message Pattern’ as described in the ‘Messaging Patterns Overview - Enterprise Integration Patterns’. This pattern aligns perfectly with the communication requirements between players.

The project is structured to be easily extendable, thereby accommodating future growth and changes. However, it’s important to note that the ‘Setup Match Message System’ is currently in the testing phase.

The library aims to provide a robust and flexible solution for multiplayer communication, making it a valuable tool for developers working on multiplayer games.

## Building Block View
*Note: both Setup Match Message System and Player Communication Message System are underdevelopment, they aren’t tested or fully develop all functions that they need to provide.

### System Context Diagram
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/662bb732-57f1-4359-8341-64489a725a5f)

The project contain 2 main message system: Setup Match Message System and Player Communication Message System. The Connection Requestor will send connection request message to the Setup Match Message System, the Setup Match Message System will track on this information to be later used by Player Communication Message System, which will used the tracked information to establish communication channel between players. In my thought, the Setup Match Message System should be the one that create new channels and keep track on those channels so the Player Communication Message System will route message via those information which save via track process.

### Container Diagram

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/6239592e-a22a-4efc-86e6-e78cbe0944d1)
 
When a player want to establish communication to anther players, it first need to request connection to Setup Match Message System. Base on current situation, the Setup Match Message System can setup communication method or not, if it does then it will track that information so that Player Communication Message System can use it later to establish communication between two players and when Setup Match Message System doesn’t accept request it will notify to requestor about it.

### Component Diagram
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/a935c3af-316b-4a5c-a101-819fa562abe4)


The Organizer of Setup Match Message System is the one that receive connection request from communication requestor and then pass the request to Connection Request Replier and the connection request replier will be the one that reply to the connection request of communication requestor and also be the one that keep track connection information to later provide for Communicator to establish communication between communication requestor or in other words, route message to correct receiver. It is easy to imagine and see that organizer is a mail collector, connection request replier is mail center and communicator is mail transfer.

### Code diagram

The Setup Match Message System begin with the Organizer class:

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/573553da-a6ce-4a8f-8930-defbae5b83d3)
 
As a receiver, organizer is the one that receive connection request message. As an async dispatcher, it will only request its async performer to process the message if and only if the incoming message is TConnectionRequestMessage. What will organizer do will change base on what its performer dependency is.
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/4bb1c017-ba72-47ad-b697-1439efb48bf7)

The main task, at least to this point, of an async performer dependency of organizer is reply to connection request message. Because of that, an marker interface is necessary to point that this is implement work with purpose for replying a connection request message or in other words, the logic for replying request is fully inside of an IConnectionRequestMessageReplier implement. Because C# does not allow to inherit from multiple classes so although there is no way to guarantee implement of IConnectionRequestMessageReplier will keep the promise, but there is no better way than this. A maker interface that show what its implement need to do is better than nothing.

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/4002148c-4c31-48eb-ab5f-ba46d5416533)
 
If .Net/C# allow a class to inherit from multiple classes then this default implement of IConnectionRequestMessageReplier should be the one that all different implement of a connection request message replier which need to other work when replying message need to inherit, instead of marker interface  IConnectionRequestMessageReplier. Because accept an IConnectionRequestReplyingMessageFactorry as dependency, this class will reply different kind of message base on its dependency, even do other works although it is weird to do in it semantic range. Actually, it is possible to make this kind of replier be able to send accepted or denied request reply base on its factory dependency but this also mean the factory is doing something that it shouldn’t do. Because of that, this class is defined:

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/4181410f-0d38-4a14-924e-79eebf76629c)
 
SelectiveConnectionRequestMessageReplier work as a wrapper who only request its wrapped replier to reply message if and only if the incoming connection request message is allowed by its IConnectionRequestMessageAllower dependency. This design allow isolate the logic which should replier accept or deny request inside IConnectionRequestMessageAllower implement, which is maybe a better way to using OOP in C# in my current experiment.
      
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/1d2db58f-0b4f-42f4-af72-114e6ff35532)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/126f2359-b5f8-4a82-8358-dbce9f3f2bc8)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/10bd27a3-043c-4829-b361-0a64b8038471)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/bbeaaa6d-938c-4942-8634-cd3927b9a933)
// different implements of IConnectionRequestMessageAllower

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/de879771-ba2e-4d9e-9d4f-850b6540fe81)
 
A composite connection request message replier, designed and serve like its purpose of its design pattern it follow: provide a way to easy change what should a replier do base on how it is setup. A different form of a wrapper, but in this case is a big wrapper.

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/6924ed57-5963-4b50-9783-26038eb2e287)
 
Work as factory to produce the reply message for replier (Abstract factory design pattern). The interesting point is what is needed to produce a reply message. The reason why factory need to track on channel correlation and connection is because in this specific case, the player accepted connection request replying message include a message receive notifier and a sending channel. The message receive notifier will be used by connection requestor to receive new routed message while the sending channel is where connection requestor send new message to other connected connector. So where is the source and destination of those sending channel and receiver? Because designed like this, it is possible for communicator, which is message router of Player Communication Message System, to be the source and destination. All incoming message going to sending channel will be received by communicator to be later transferred and all message received by connector is sent by the communicator. The factory need to track the channel correlation and connection is because those information is needed to be used by the communicator for finding the correct address of receiver, which this point is the received channel. I will detail in how the communicator work later. It is completely ok if other version of factory don’t track but it is the best if factory do because it is the one that produce and because the one produce it also mean the one know best on its product so it is the most suitable one to setup/track those information.
And the implement to produce accepted player connection request replying message, the replying message is designed like this:
 
 ![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/3cc7f575-0224-466f-bd41-1858d2af9b51)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/dbc81fb0-92f5-4c9e-9077-df4deedff461)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/dd86a57d-253b-40e4-b4a7-d562be45fe68)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/7fda6d44-0967-47b4-bc41-9132f856894f)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/9828b038-9e8b-4774-9e9b-fc6414f30b18)
 
The merge between connection request replying and the instruction will tell how connector would connect to other communicators. And base one who they are, they will can only to receive new message or be able send and receive. In my thought at that point, I want a design that allow it is possible to define any kind of message, and to do that I have think what the core is and those interfaces is my answer. I believe that by merge those interfaces it is possible to create any kind of reply message. Note that those implement class is just a demo code to let me know whether this design work or not.
That’s for Setup Match Message System. There are some classes which are both used by both Setup Match Message System and Player Communication Message System and heavily used by Player Communication Message System will be described in Player Communication Message System.

The Player Communication Message System begin with Communicator:

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/6ed4aadc-cc75-42e2-bfd5-a9e214c65d8a)
 
Like the organizer work with connection request message, communicator is worked with only decision message – which I’m not sure at this point. I don’t have any figure in my thought to show how would players communicate with each others. As a dispatcher, it delivers it work to its performer dependency. I think I don’t quite understand the reason why there are dispatcher and performer in message pattern, but let’s everything like that at this point. This system is under development because of that reason. It’s hard to design when don’t know how everything should work together, should connect to each other and should expand, should focus to what. The only mechanism that I’ve designed for this message system is route reply message to correct receive Let’s focus in how Player Communication Message System reply mechanism.

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/c2b5db7a-5a25-44cf-a1cf-93213fc64457)
 
The reply mechanism is represent by MessageReplyingPerformer class. When it is requested to process a message and that message is a reply message and because I designed so that every reply message need to include the correlation message identifier which is the message identifier of this message reply to so it is possible to get the message of identifier of being replied message.  From that, it is now possible to find where the being replied message come from which channel (I expect this class is used in the case every sender have their own channel to send message – just like every mail user have an address email that say different between sender, channel can work just like that, but this point I just want to ignore that), get the channel identifier using message source tracker. From that source channel identifier, it is possible to get destination channel identifier by using channel correlation tracker. After got that identifier, now it is possible to retrieve destination channel by using destination channel dictionary. After got destination channel the only remain work is send the message by using destination channel while assume that the destination channel is correctly connect. And this is the place where all tracked information from replying message factory is used. 
Now I will explain everything left:

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/5c164f33-9a4d-42fa-8a11-50811e943aac)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/1c3bdfba-5be8-4bf6-8b1e-ca9870753bf3)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/81ce5aa0-770c-48fc-a5d6-25db3b63a220)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/6b465567-b66f-44ca-8983-024cfff07faa)
       
One dependency that message replying performer require to work is message channel source tracker. Because in my thougth the source-destination channels always in couple, which mean if found source channel it is possible to find destination channel (of course I understand that this only work with a limit number of channel but let just temporary ignore that) and because of that, the being replied message identifier is need to record when it is sent, and FeatureItegrableChannel with MessageTrackFeature integrated is design to serve this purpose.
And these are all tracker that I defined. I don’t think there are too much things to explain about them because I explained how they is used already, and their name have describe their purpose already:

![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/5616c6ec-1a72-4e20-918b-0624b7e2fa24)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/f09cc488-990c-4fe9-ae20-80c1f985eb87)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/8a7b726b-d5ee-4d36-98d0-7adb1b913c46)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/4661f475-513c-4820-ae2d-e444be288ffa)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/4af48046-6caa-4b74-9833-4303493922da)
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/f24f8c4c-0b70-406c-b857-4b6217f33e2d)

## Runtime View
In general case, this is how Setup Match Message System and Player Communication Message System will work like this:
 
![image](https://github.com/SparrowWithBrokenWing/Tic-Tac-Toe-game/assets/110517253/fbb45be6-1df2-4e94-8a2e-b84392994f68)

Base on how Setup Match Message System is set, how setup match message reply connection request will be different. 
With the Setup Match Message System, I expect the user of library will setup using what I have designed. When design this message system, I expect If a new feature is added it unnecessary to change how the organizer is initialized. It’s easy to see something like feature integrable channel is trash, and maybe it won’t never used. But in my situation, it’s the best way to keep track on where message come from even the message itself doesn’t include something fancy like sender address. That’s is my thought when I design this system. It is similar to being able to create an electrical outlet so that any device that is free can be used. Make the actual work be able to injected from outside. That’s what I learned and what I met every time I have to stopped developing a project because I cannot add new feature or it just impossible to create unit test. Make things be able to injected won’t require change the current code, it’s just require replace.
With how the Player Communication Message System, I don’t really have an expected case for it. It’s because I was planned to finish the AI project for computer player first, after that I can develop the endpoint part and after that I think I may have a clearer view on what should Player Communication Message System should provide. At this point, only sure feature is developed to show how 2 message system can cooperate with each other, and how new cooperate features between 2 message system should be added base one what has been built – the reply message feature.

