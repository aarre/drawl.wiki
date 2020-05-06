Welcome to the drawl wiki! Drawl is the world's best drawing language.

# Example 

Here's a simple example. The following code:

    package com.aarrelaakso.drawl.examples;
    
    import com.aarrelaakso.drawl.Circle;
    import com.aarrelaakso.drawl.Drawing;
    
    import java.io.IOException;
    
    public class ThreeCirclesHorizontal
    {
        public static void main(String[] args) throws IOException
        {
            Drawing drawing = new Drawing();
            Circle circle1 = new Circle();
            drawing.add(circle1);
            Circle circle2 = new Circle();
            drawing.add(circle2);
            circle2.setRightOf(circle1);
            Circle circle3 = new Circle();
            drawing.add(circle3);
            circle3.setRightOf(circle2);
            drawing.writeToFile("src/main/java/com/aarrelaakso/drawl/examples/ThreeCirclesHorizontal.svg", 200, 70);
        }
    }

Gives us a drawing with three horizontally adjacent circles:

![Three horizontally adjacent circles](https://raw.githubusercontent.com/aarre/drawl/299199cf69685270ae79ba8c3826aebcc427fa41/src/main/java/com/aarrelaakso/drawl/examples/ThreeCirclesHorizontal.svg)

Note how we did not have to specify any coordinates to lay out this drawing. The only numbers we used were to specify the desired size of the final drawing. Moreover, by simply changing `setRightOf()` to `setAbove()` as follows:

    import com.aarrelaakso.drawl.Circle;
    import com.aarrelaakso.drawl.Drawing;
    
    import java.io.IOException;
    
    public class ThreeCirclesVertical
    {
        public static void main(String[] args) throws IOException {
            Drawing drawing = new Drawing();
            Circle circle1 = new Circle();
            drawing.add(circle1);
            Circle circle2 = new Circle();
            drawing.add(circle2);
            circle2.setAbove(circle1);
            Circle circle3 = new Circle();
            drawing.add(circle3);
            circle3.setAbove(circle2);
            drawing.writeToFile("src/main/java/com/aarrelaakso/drawl/examples/ThreeCirclesVertical.svg", 70, 200);
        }
    }

We get a drawing with three vertically adjacent circles instead!

![Three vertically adjacent circles](https://raw.githubusercontent.com/aarre/drawl/3af1ab1a9e51640ecfe95d75b7df7c2d6c99476e/src/main/java/com/aarrelaakso/drawl/examples/ThreeCirclesVertical.svg)

Again, no explicit coordinates were specified.

# User Guide

* [[Port]]s
* [[Version History]]

# Developer's Manual

* [[Coding Conventions]]
* [[Release Process]]