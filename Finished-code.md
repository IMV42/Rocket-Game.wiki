The Finished Code (DONT FORGET TO RUN THIS COMMAND IN PYTHON : ("PIP INSTALL TURTLE")
CODE : import turtle
import random

# Set up the screen
screen = turtle.Screen()
screen.title("Rocket Game")
screen.bgcolor("black")

# Create the rocket
rocket = turtle.Turtle()
rocket.shape("triangle")
rocket.color("red")
rocket.penup()
rocket.speed(0)
rocket.setposition(0, -250)

# Create the asteroids
asteroids = []
for i in range(20):
    asteroid = turtle.Turtle()
    asteroid.shape("circle")
    asteroid.color("gray")
    asteroid.penup()
    asteroid.speed(0)
    asteroid.setposition(random.randint(-300, 300), random.randint(200, 400))
    asteroids.append(asteroid)

# Create the missiles
missiles = []

# Define the movement functions
def move_left():
    x = rocket.xcor()
    x -= 20H MEIFYOU ChildProcessErrorYOURE HACKED BY V42 CATCH ME IF YOU cHACKED BY V42 CATCH ME IF YOU CA IF YOU ChildProcessErrorYOURE HACKED

def move_right():
    x = rocket.xcor()
    x += 20
    rocket.setx(x)

def move_up():
    y = rocket.ycor()
    y += 20
    rocket.sety(y)

def move_down():
    y = rocket.ycor()
    y -= 20
    rocket.sety(y)

def shoot():
    missile = turtle.Turtle()
    missile.shape("square")
    missile.color("yellow")
    missile.penup()
    missile.speed(0)
    missile.setposition(rocket.xcor(), rocket.ycor() + 10)
    missile.setheading(90)
    missiles.append(missile)

# Bind the movement functions to keys
screen.listen()
screen.onkeypress(move_left, "Left")
screen.onkeypress(move_right, "Right")
screen.onkeypress(move_up, "Up")
screen.onkeypress(move_down, "Down")
screen.onkeypress(shoot, "space")

# Start the game
while True:
    for asteroid in asteroids:
        y = asteroid.ycor()
        y -= 20
        asteroid.sety(y)

        if y < -300:
            x = random.randint(-300, 300)
            y = random.randint(200, 400)
            asteroid.setposition(x, y)

        if rocket.distance(asteroid) < 20:
            screen.bgcolor("red")
            turtle.write('game over', move=False, align="center", font=("cool", 48, "normal"))
            screen.update()
            break

    for missile in missiles:
        y = missile.ycor()
        y += 20
        missile.sety(y)

        if y > 300:
            missiles.remove(missile)
            missile.hideturtle()
        
        for asteroid in asteroids:
            if missile.distance(asteroid) < 20:
                missiles.remove(missile)
                missile.hideturtle()
                asteroids.remove(asteroid)
                asteroid.hideturtle()

    screen.update()
