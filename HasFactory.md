```C#
ISystemDefinition system = new SystemDefinition();
system.HasFactory().Provides();
IBanana b1 = system.Get(); IBanana b2 = system.Get();
Assert.AreNotEqual(b1,b2); 
```