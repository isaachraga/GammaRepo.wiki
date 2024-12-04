```mermaid
graph TD;
    Pause-Screen;
    Start-Screen-->Main-Menu;
    subgraph one
    Main-Menu-->Tutorial;
    Main-Menu-->Options;
    Main-Menu-->Start-Screen;
    Main-Menu-->Game-Setup;
    Main-Menu-->Credits;
    Credits-->Main-Menu;
    end
    subgraph two
    Tutorial-->Tutorial-How-To-Play-Goal;
    Tutorial-How-To-Play-Goal-->Tutorial-How-To-Play-Gameplay;
    Tutorial-How-To-Play-Gameplay-->Tutorial-How-To-Play-Winnings;
    Tutorial-How-To-Play-Winnings-->Tutorial-How-To-Play-Alarms;
    Tutorial-How-To-Play-Alarms-->Tutorial-How-To-Play-Police;
    Tutorial-How-To-Play-Police-->Tutorial;
    end
    Options-->Main-Menu;
    Game-Setup-->Play-Screen;
    Play-Screen-->Status-Screen;
    Status-Screen-->Mod-Screen;
    Mod-Screen-->Play-Screen;
    Play-Screen-->Win-Screen;
    Win-Screen-->Main-Menu;
    

  
    
```
