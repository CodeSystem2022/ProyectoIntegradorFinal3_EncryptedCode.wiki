Welcome to the ProyectoIntegradorFinal3_EncryptedCode wiki!

Inicios del proyecto,la idea desde los proyectos anteriores como fueron en Java y Pseint: -Creamos una plataforma de estudio.
***En este proyecto la idea es realizarlo en Python(Consigna cuatrimestral del profesor Ariel Betancud)***
"Se trata de una Base de datos de alumnos en plataforma Uteniana, en la que los alumnos se inscriban en la Universidad.
En este caso el codigo sera desarrollado en Python, a traves SQlite3, donde se creara un framework y una tabla que represente los datos de usuarios inscriptos, actualizaciones y eliminacion dependiendo del estado de cada alumno, utilizando el metodo CRUD.
Tambien se mostraran graficos de los datos, se crearan distintas maneras de representar esos datos.
Se modificaran las salidas de representacion de datos. Para que el codigo sea ejecutable.
La idea es trabajar en equipo dando lo mejor de cada uno, segun lo aprendido en este cuatrimestre.
Aporte al proyecto, de Andrea Llavel
LAGUI.PY ES LA PRIMER GUI

# Practica de tabla Sqlite3
# PRIMER TABLA
import sqlite3

conn=sqlite3.connect('Plataforma.db')
c=conn.cursor()

def create_table():
	c.execute("CREATE TABLE IF NOT EXISTS usuarios(Nombre TEXT,Valor INT ,Alumnos TEXT,Lenguaje TEXT, Creador TEXT)")
	conn.commit()
	c.close()
	conn.close()

create_table()

LA GUI MODIF ES LA MODIFICADA
#Rocio Pulitta: Se realizaron los cambios para que el codigo funcione correctamente
from tkinter import *
import tkinter as tk
from tkinter import messagebox as mb
import sqlite3
import sys
from PIL import Image, ImageTk

# Configuración de la ventana Principal

ventana = tk.Tk()
ventana.title("Plataforma Uteniana")
ventana.geometry("940x400+50+50")
ventana.config(bg="white")
ventana.iconbitmap(sys.executable)

db = sqlite3.connect('Plataforma.db')
