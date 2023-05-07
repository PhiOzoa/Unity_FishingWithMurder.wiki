Functions, classes, and methods will be named in PascalCase.

**Eg:**
* CatchCalculation()
* HookControl.cs

***

Variables will be named in camelCase.

**Eg:**
* float sinkRotFactor
* bool attentionGrabbed

***

Variables that are a unique instantiated instance of a class, enumerator, list, or array will be preceded with an _underscore.

**Eg:**
* GameObject[] _spawnedFish
* _fishInfos 

***

All operations other than the not "!" before a bool will be written with spaces on either side.

**Eg**
* ```c = a + b```
* ```if(!on && (switchPower >= blowOutCapacity) )```
* ```if(dog.colour == "Brown")```

***

All neighbouring braces will have a space between.

**Eg**
* ```if( (WithinRange(position1, position2) ) && (AtSpeed(curSpeed) ) && (!scared) )```

***

Any statements that can be written as either a single line without curly braces or any number of lines with curly braces will be written with curly braces.

Curly braces will always be on a separate line to their relevant statement.

**Eg:**
```
if(!bool)
{
    Function();
}
else
{
    OtherFunction();
}

```



