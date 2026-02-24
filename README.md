import turtle
import time
import random

# Fenster erstellen
wn = turtle.Screen()
wn.title("Kleine Snake")
wn.bgcolor("black")
wn.setup(width=600, height=600)
wn.tracer(0)

# Snakekopf
kopf = turtle.Turtle()
kopf.speed(0)
kopf.shape("square")
kopf.color("green")
kopf.penup()
kopf.goto(0, 0)
kopf.direction = "stop"

# Essen
essen = turtle.Turtle()
essen.speed(0)
essen.shape("circle")
essen.color("red")
essen.penup()
essen.goto(0, 100)

# Snakekörper
koerper = []

# Bewegung
def gehoben():
    if kopf.direction != "down":
        kopf.direction = "up"

def gesenkt():
    if kopf.direction != "up":
        kopf.direction = "down"

def links():
    if kopf.direction != "right":
        kopf.direction = "left"

def rechts():
    if kopf.direction != "left":
        kopf.direction = "right"

def bewegen():
    if kopf.direction == "up":
        y = kopf.ycor()
        kopf.sety(y + 20)
    if kopf.direction == "down":
        y = kopf.ycor()
        kopf.sety(y - 20)
    if kopf.direction == "left":
        x = kopf.xcor()
        kopf.setx(x - 20)
    if kopf.direction == "right":
        x = kopf.xcor()
        kopf.setx(x + 20)

# Tastatur
wn.listen()
wn.onkey(gehoben, "w")
wn.onkey(gesenkt, "s")
wn.onkey(links, "a")
wn.onkey(rechts, "d")

# Hauptspiel
while True:
    wn.update()

    # Kollision mit Rand
    if abs(kopf.xcor()) > 290 or abs(kopf.ycor()) > 290:
        time.sleep(1)
        kopf.goto(0, 0)
        kopf.direction = "stop"
        for segment in koerper:
            segment.goto(1000, 1000)
        koerper.clear()

    # Kollision mit Essen
    if kopf.distance(essen) < 20:
        # Essen an neue Position
        x = random.randint(-14, 14) * 20
        y = random.randint(-14, 14) * 20
        essen.goto(x, y)

        # Körper erweitern
        neu_segment = turtle.Turtle()
        neu_segment.speed(0)
        neu_segment.shape("square")
        neu_segment.color("green")
        neu_segment.penup()
        koerper.append(neu_segment)

    # Körper bewegen
    for i in range(len(koerper)-1, 0, -1):
        x = koerper[i-1].xcor()
        y = koerper[i-1].ycor()
        koerper[i].goto(x, y)
    if len(koerper) > 0:
        koerper[0].goto(kopf.xcor(), kopf.ycor())

    bewegen()
    time.sleep(0.1)
