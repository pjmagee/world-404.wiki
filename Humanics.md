Humanics are the middle man between the brain and the world. They are similar in shape and size to humans. They were designed by Humans in underground tech factories to explore the surface of the world, in order to help the human civilization continue to live under world.

Humanics are controlled by the `Brain`. The brain is a piece of software programmed by the Humans. As the Humanic explores the world, it feeds this information to the Brain. The Brain has access to what the Humanic can see and touch. This has been abstracted to simple command executions that can be performed by the Brain because the Humanic is advanced enough to interpret what certain commands represent. The Humanic will understand the concepts behind what 'open' or 'consume' means in the context of the tangible object they are interacting with.

This allows the Brain focus on the pure logical decisions that are made. AI has not advanced enough for AI logical reasoning and so Humans must still regularly update and change the brain of Humanics. The programmed brains by many Humans has evolved over time, meaning that some Brains are extremely advanced in particular skill sets such as gathering, defending or offensive manoeuvres against other tangibles in the world.

As the human civilization under ground continues to grow, they must train new programmers to take the places of elites who can no longer code due to the natural course of life, death. Training programmes exist to help aid novice programmers, which emulate the world. These training programmes give the students the basic understanding of how to program a humanic brain for real usage.

Humanics are powered by the natural sun, however the advanced engineering of the humanic has a downside, it requires a huge amount of energy to perform actions in the world. The energy is stored in the humanic energy cells, located on the back of the humanic. Over time, the cells energy regenerates. 

It's important that the programmed brain makes full use of the energy provided per allowed move.

Properties on a Humanic:

```c#
public interface IHumanic
{
     // Inventory of items collected by the Humanic
     IEnumerable<ITangible> Tangibles { get; }

     // The current location of the Humanic
     INode Current { get; }

     // Information could include faction who owns the Humanic, 
     // The name of the Humanic
     // Energy cell capacity
     IEnumerable<IIntangible> Intangibles { get; }
}
```