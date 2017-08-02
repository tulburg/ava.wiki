Every major actions in Ava is carried out by special programs called Intents. Intent is a small program that has a set of requirements and a set of actions to satisfy those requirements.

Either processing user inputs or responding to system triggers, intent is the main power house of Ava, after giving set of instructions, intents could trigger other intents to perform smaller tasks. When a sub intent finishes with its required task, the parent intent is called with the result of the sub intent.

![Intent life cycle](https://github.com/tulburg/ava/blob/master/res/img/intent-map.png)

In the diagram, the `module` (e.g. Event Module) hosts two intents: `Intent A` (e.g. Calendar) and `Intent B` (e.g. Reminders). When the module is trigger for either of the intents, take A. After the intents finishes its first block (white) (e.g. parse the date time, title, location etc). At the second block (black), a new intent (Sub Intent A) is trigger for example, get any missing of the required data from the user. After the sub intent requirement has been met, the Intent A is called with the result and the module requirement will be met for intent A.

`note: The sub intent could be from other modules`

### Data Inputs
Most intents are actions that only happens at a user's action. Inputs from the users are parsed to the appropriate intent with a given [stemma](https://github.com/tulburg/ava/wiki/Behavior-Matrix). If the intent has no use of the input, it up triggers the input for the manager to re-dispatch or use an environment intent incase there are no registered module for the said input. 

### Interruption
When an intent's module is interrupted, the intent will be completely dismissed. The intent maybe recalled if the module is continued from its paused state since modules have a persistent state system (see [modules](https://github.com/tulburg/ava/wiki/Modules)). 