# Welcome to the invader's wiki!
## Backgrounds graphics
The Stars class keeps a `List<Star>` for storing 300 of `Star structs`. A constructor for `Stars` populates the list. The Stars class constructor gets a Rectangle with the Display boundaries: `rect = Screen.GetBounds(this)` and a Random instance for use in creating the random Points to place each star in a random location.

A struct for each star:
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
Class Stars consists of two main methods: `Draw(Graphics g)` and `Twinkle(Random rand)`, where the first one draw all-stars in the list and the second remove five random stars and adds five new stars in their place.
The Draw() method is being invoked at Form's Paint event. 
```c#
public void Draw(Graphics g) 
        {
            foreach(Star star in Stars_list)
            {
                g.DrawRectangle(MyPen, new Rectangle(star.point, size));
            }
        }
```

```c#
public void Twinkle() 
        {
            List<Star> starsToRemove = new List<Star>();
            for (int i = 0; i < 5; i++) {
                starsToRemove.Add(Stars_list[rand.Next(Stars_list.Count)]);
            }

            foreach (Star toRemove in starsToRemove) {
                Stars_list.Remove(toRemove);
            }

            for (int i = 0; i < 5; i++) {
                Stars_list.Add(new Star(new Point(rand.Next(rect.Width), rand.Next(rect.Height)), MyPen));
            }

        }
```

