# Welcome to the invaders wiki!
## Backgrounds graphics
The Stars class keeps a `List<Star>` for storing 300 of `Star structs`. A constructor for `Stars` populates the list. The Stars class constructor gets a Rectangle with the Display boundaries: `rect = Screen.GetBounds(this)` and a Random instance for use in creating the random Points to place each star in a random location.
A struct for each star
```c# 
private struct Star
        {
            public Point point;
            public Pen pen;

            public Star(Point point, Pen pen)
            {
                this.point = point;
                this.pen = pen;
            }
        }
```
Class Stars consists of two main methods: `Draw(Graphics g)` and `Twinkle(Random rand)`, where the first one draw all stars in the list and second remove five random stars and adds five new stars in their place.
The Draw() method is being invoked at Form's Paint event. 