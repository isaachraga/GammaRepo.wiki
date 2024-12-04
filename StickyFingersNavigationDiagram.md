```mermaid

graph TD;
    Pause-Screen;
    Start-Screen-->Main-Menu;
    subgraph Menu
    Main-Menu-->Tutorial;
    Main-Menu-->Options;
    Main-Menu-->Start-Screen;
    Main-Menu-->Game-Setup;
    Main-Menu-->Credits;
    Credits-->Main-Menu;
    end
    subgraph Tutorials
    Tutorial-->Tutorial-How-To-Play-Goal;
    Tutorial-How-To-Play-Goal-->Tutorial-How-To-Play-Gameplay;
    Tutorial-How-To-Play-Gameplay-->Tutorial-How-To-Play-Winnings;
    Tutorial-How-To-Play-Winnings-->Tutorial-How-To-Play-Alarms;
    Tutorial-How-To-Play-Alarms-->Tutorial-How-To-Play-Police;
    Tutorial-How-To-Play-Police-->Tutorial;
    end
    Options-->Main-Menu;
    Game-Setup-->Create-or-Join-Game;
    Create-or-Join-Game-->Play-Screen;
    subgraph Play
    Play-Screen-->Status-Screen;
    Status-Screen-->Mod-Screen;
    Mod-Screen-->Play-Screen;
    end
    Play-Screen-->Win-Screen;
    Win-Screen-->Main-Menu;

    

  
    
```
