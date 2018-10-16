```C#
ISystemDefinition definition = new SystemDefinition();

IBanana b1 = new Banana(); 
definition.HasInstance(b1).Provides();

IBanana b2 = definition.Get(); 
IBanana b3 = definition.Get();

Assert.AreSame(b1, b2); 
Assert.AreSame(b1, b3); 
```