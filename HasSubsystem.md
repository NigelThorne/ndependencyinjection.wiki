Say you define a subsystemBuilder that populates a SystemDefinition with a service provider. (In this case IFruit)

```C#
class BananaBuilder: ISubsystemBuilder 
{ 
  public void Build(ISystemDefinition system) { 
    system.HasSingelton<Banana>().Provides<IFruit>(); 
    system.HasSingelton<Bowl>().Provides<IFruitHolder>(); 
  } 
}
```

Then you can use this builder to be the source of the types within it. 
```C# 
ISubsystemBuilder bananaBuilder = new BananaBuilder();

ISystemDefinition system = new SystemDefinition();

system.HasSubsystem(bananaBuilder).Provides<IFruit>().Provides<IFruitHolder>();

IFruit fruit = system.Get<IFruit>(); 
IFruitHolder fruitHolder = system.Get<IFruitHolder>(); 
```

Any Get's for types provided by the subsystem are passed on to the subsystem to resolve.

This effectively also gives you the ability to have mixins in C#.
