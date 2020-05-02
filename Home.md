Welcome to the drawl wiki!

Drawl is the world's best drawing language.

Here's a simple example. The following code:

    public static void main(String[] args) throws IOException {
        Drawing drawing = new Drawing();
        Shape shape1 = new Circle();
        drawing.add(shape1);
        Shape shape2 = new Circle();
        drawing.add(shape2);
        shape2.setRightOf(shape1);
        Shape shape3 = new Circle();
        drawing.add(shape3);
        shape3.setRightOf(shape2);
        drawing.writeToFile("src/main/java/com/aarrelaakso/drawl/examples/ThreeCirclesHorizontal.svg", 100, 100);
    }

Gives us a drawing with three horizontally adjacent circles:

![Three horizontally adjacent circles](https://raw.githubusercontent.com/aarre/drawl/87ee9e6ef5864227c08c93dacbefb598e3b79bc5/docs/examples/images/ThreeCirclesHorizontal.svg)

