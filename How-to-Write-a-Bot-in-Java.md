As of version 1.1.0.2, Scalatron provides limited support for bots written in Java. You cannot write them in the browser-based Scalatron IDE, but you can upload bots you compiled locally and you can use git or the command line interface to push Java sources to the server and compile them there. 

To create a Scalatron bot in Java, follow the steps outlined below.


## Interface

In addition to the existing entry points, the Scalatron server now looks in plug-in `.jar` files for a class called `ControlFunction` implementing a method called `respond` which expects a `String` and returns a `String`. To get your Java bot into the game, you must ensure that such a class and method can be found in your plug-in.  


## Example Java Source Code

A minimal bot consists of a single Java file called `ControlFunction.java` which contains the following code:

```
    // this is a Scalatron bot written in Java
    public class ControlFunction { 
        final public String respond(String input) { 
            return "Status(text=Written in Java)"; 
        } 
    }
```

Note that for bots written in Java, only stateless control functions are permitted (which is better anyway - store your state on the entities, not in your plug-in).


## Building Your Java Bot

There are two ways to build and publish a bot written in Java:

* The "serious" path: compile the Java code on your local computer, then copy the resulting plug-in into your plug-in directory on the server 
* The "intermediate" path: push the Java code to the server via *git*, then publish it with the command line tool

Both procedures are derived from the development paths outlined in the [Scalatron Player Setup](https://github.com/scalatron/scalatron/blob/master/Scalatron/doc/markdown/Scalatron%20Player%20Setup.md) 
 guide and are explained in more detail below. Unfortunately, the "casual" path - using the browser-based Scalatron IDE - is not currently supported for bots written in Java. 

### The "Serious" Path

* Install a local IDE and JDK
* Create a project containing your Java source code file(s)
* Compile these file into a `.jar` artifact with the name `ScalatronBot.jar`
* On the computer hosting the Scalatron server, create a sub-directory under `Scalatron/bots/` with a name like `MyJavaBot`
* Place your `ScalatronBot.jar` file into that directory
* Voila - your bot written in Java should show up in the arena when the next game round starts

### The "Intermediate" Path

Note that this will only work if the Scalatron server is running on certain platforms where the Java Compiler is installed as part of the Java runtime; this is the case on MacOSX, but not on Windows; but there you may be able to copy the required `tools.jar` file into Scalatron's `/bin` directory manually - let me know if this works :-)

* Create a user account for yourself on the Scalatron server, via the *Administrator* account in the browser UI. For this example, we'll assume the name you use is `JavaUser` and the password is `abc123`.
* This will generate a workspace on the server for you, which initially contains a default (Scala) source file.
* Install Git on your local computer (details [here](https://github.com/scalatron/scalatron/blob/master/Scalatron/doc/markdown/Scalatron%20Player%20Setup.md#install-git-on-your-computer)) or figure out how to access Git repos from your IDE or editor.
* Use Git to clone the source code in your server-side workspace into a working directory on your local computer (details [here].(https://github.com/scalatron/scalatron/blob/master/Scalatron/doc/markdown/Scalatron%20Player%20Setup.md#clone-your-bot), or use your IDE or editor).
* Delete the `Bot.scala` file and replace it with your `ControlFunction.java` file
* Use Git to push your changes to the server (details [here](https://github.com/scalatron/scalatron/blob/master/Scalatron/doc/markdown/Scalatron%20Player%20Setup.md#synchronising-your-changes), or use your IDE or editor)
* This should automatically build your code into an unpublished `ScalatronBot.jar` file on the server.
* Now use the Scalatron command line interface to publish your bot into the tournament: 

```
    cd Scalatron/bin
    java -jar ScalatronCLI.jar -cmd publish -user JavaUser -password abc123
```

