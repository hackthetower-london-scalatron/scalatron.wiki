Currently, Scalatron support for Java bots extends only to manually compiled bots - you cannot write them in the browser-based Scalatron IDE. To create a Scalatron bot in Java, follow these steps:

* the overall procedure is based on the "serious" path outlined in the 
  [Scalatron Player Setup](https://github.com/scalatron/scalatron/blob/master/Scalatron/doc/markdown/Scalatron%20Player%20Setup.md) 
  guide, i.e. you are responsible for compiling and publishing the bot

* create a Java file containing code based on the following template:

```
    public class ControlFunction { 
        final public String respond(String input) { 
            return "Status(text=Written in Java)"; 
        } 
    }
```

* compile this file into a `.jar` file with the name `ScalatronBot.jar`
* create a sub-directory under `Scalatron/bots/` with a name like `MyJavaBot`
* place your `ScalatronBot.jar` file into that directory
* Voila - your bot written in Java should show up in the arena

Note that for bots written in Java, only stateless control functions are permitted (which is better anyway - store your state on the entities, not in your plug-in).