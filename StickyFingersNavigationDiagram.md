```mermaid
graph TD;
    Start-Screen-->Main-Menu;
    Main-Menu-->Tutorial;
    Main-Menu-->Options;
    Main-Menu-->Start-Screen;
    Main-Menu-->Game-Setup;
    Main-Menu-->Credits;
    Tutorial-->Tutorial-How-To-Play-Goal;
    Tutorial-How-To-Play-Goal-->Tutorial-How-To-Play-Gameplay;
    Tutorial-How-To-Play-Gameplay-->Tutorial-How-To-Play-Winnings;
    Tutorial-How-To-Play-Winnings-->Tutorial-How-To-Play-Alarms;
    Tutorial-How-To-Play-Alarms-->Tutorial-How-To-Play-Police;
    Options-->Main-Menu;
    Game-Setup-->Play-Screen;
    Play-Screen-->Status-Screen;
    
```
