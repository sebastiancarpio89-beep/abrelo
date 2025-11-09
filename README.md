# abrelo
import tkinter as tk
import subprocess
import sys
import os

def abrir_carta():
    global ventana
    ventana.destroy()
    subprocess.Popen([sys.executable, os.path.abspath(__file__), "abrir"])

# --- Si se ejecuta con "abrir", mostrar directamente el fondo y texto ---
if len(sys.argv) > 1 and sys.argv[1] == "abrir":
    import turtle

    # Configuración de la pantalla
    pantalla = turtle.Screen()
    pantalla.title("💖 Nuestro Primer Mes Amor 💖")
    pantalla.bgcolor("pink")
    pantalla.setup(width=1.0, height=1.0)

    # Dibujar un fondo lleno de corazones y texto SIN animación
    t = turtle.Turtle()
    t.hideturtle()
    t.speed(0)

    # --- Corazones de fondo ---
    corazones = [
        (-300, 200), (-100, 250), (150, 220), (300, 200),
        (-250, 100), (0, 150), (250, 100),
        (-300, -50), (-100, -100), (100, -80), (300, -50),
        (-250, -200), (0, -180), (250, -200)
    ]

    t.color("deeppink")
    for (x, y) in corazones:
        t.penup()
        t.goto(x, y)
        t.pendown()
        t.write("❤️", align="center", font=("Arial", 30, "bold"))

    # --- Mensajes de fondo “Te amo 💕” ---
    mensajes = [
        (-250, 250), (200, 250), (-200, 0), (200, 0),
        (-300, -150), (250, -180), (0, -250)
    ]
    for (x, y) in mensajes:
        t.penup()
        t.goto(x, y)
        t.pendown()
        t.color("red")
        t.write("Te amo 💕", align="center", font=("Comic Sans MS", 16, "bold"))

    # --- Snoopy en las esquinas ---
    snoopy = turtle.Turtle()
    snoopy.hideturtle()
    snoopy.penup()
    snoopy.color("black")
    posiciones = [(-330, 260), (300, 260), (-330, -280), (300, -280)]
    for pos in posiciones:
        snoopy.goto(pos)
        snoopy.write("🐶💌", align="center", font=("Arial", 24, "bold"))

    # --- Texto principal ---
    mensaje = turtle.Turtle()
    mensaje.hideturtle()
    mensaje.penup()
    mensaje.color("white")
    mensaje.goto(0, 40)
    mensaje.write("💖 Nuestro Primer Mes Amor 💖",
                  align="center", font=("Comic Sans MS", 32, "bold"))

    # --- Submensaje romántico ---
    mensaje.goto(0, -40)
    mensaje.color("red")
    mensaje.write("Gracias por estar conmigo y hacerme tan feliz 💕",
                  align="center", font=("Comic Sans MS", 18, "italic"))

    turtle.done()

# --- Si no, mostrar la carta inicial ---
else:
    ventana = tk.Tk()
    ventana.title("💌 Carta para mi amor 💌")
    ventana.geometry("400x500")
    ventana.configure(bg="#ffe6f0")

    titulo = tk.Label(ventana, text="💌 Tienes una carta de amor 💌",
                      font=("Comic Sans MS", 16, "bold"), bg="#ffe6f0", fg="#d63384")
    titulo.pack(pady=40)

    emoji_carta = tk.Label(ventana, text="💌", font=("Arial", 100), bg="#ffe6f0")
    emoji_carta.pack(pady=30)

    mensaje_intro = tk.Label(
        ventana,
        text="De: Tu amorcito 💕\nPara: Ti 💞\n\n¿Quieres abrirla?",
        font=("Comic Sans MS", 14),
        bg="#ffe6f0",
        fg="#cc0066",
    )
    mensaje_intro.pack(pady=20)

    boton_abrir = tk.Button(
        ventana,
        text="Abrir 💖",
        font=("Comic Sans MS", 16, "bold"),
        bg="#ff80bf",
        fg="white",
        activebackground="#ffb3d9",
        relief="raised",
        padx=20,
        pady=10,
        command=abrir_carta,
    )
    boton_abrir.pack(pady=30)

    ventana.mainloop()
