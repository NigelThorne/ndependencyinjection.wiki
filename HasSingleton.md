```C#
ISystemDefinition system = new SystemDefinition(); system.HasSingleton().Provides();

IBanana banana1 = system.Get(); IBanana banana2 = system.Get();

Assert.AreSame(banana1, banana2); 
```