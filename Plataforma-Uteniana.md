# Welcome to the ProyectoIntegradorFinal3_EncryptedCode wiki!

Inicios del proyecto,la idea desde los proyectos anteriores como fueron en Java y Pseint: -Creamos una plataforma de estudio.
***En este proyecto la idea es realizarlo en Python(Consigna cuatrimestral del profesor Ariel Betancud)***
"Se trata de una Base de datos de alumnos en plataforma Uteniana, en la que los alumnos se inscriban en la Universidad.
En este caso el codigo sera desarrollado en Python, a traves SQlite3, donde se creara un framework y una tabla que represente los datos de usuarios inscriptos, actualizaciones y eliminacion dependiendo del estado de cada alumno, utilizando el metodo CRUD.
Tambien se mostraran graficos de los datos, se crearan distintas maneras de representar esos datos.
Se modificaran las salidas de representacion de datos. Para que el codigo sea ejecutable.
La idea es trabajar en equipo dando lo mejor de cada uno, segun lo aprendido en este cuatrimestre.

# Aporte al proyecto, de Andrea Llavel
# LaGui.py ES LA PRIMER GUI
# Base de datos para trabajar en Sqlite3.

from tkinter import *  / Tkinter es una libreria que facilita el posicionamiento y desarrollo de una interfaz grafica de escritorio con Python
import tkinter as tk
from tkinter import messagebox as mb
import sqlite3          / SQlit3 : es una biblioteca de C , que provee una ligera base de datos basada en disco que no requiere un proceso de servidor
import sys              separado y permite acceder a la base de datos usando una variacion estandar del lenguaje de consulta SQL
from PIL import Image  /  Pil: es una libreria gratuita que permite la edicion de imagenes directamente desde Python.

 Configuración de la ventana Principal

ventana=tk.Tk()
ventana.title("Plataforma Uteniana")
ventana.geometry("940x400+50+50")
ventana.config(bg="white")
ventana.iconbitmap(sys.executable)

db=sqlite3.connect('Plataforma.db')
c=db.cursor()
**** Continua hasta 236 lineas

# Practica de tabla Sqlite3
# PRIMER TABLA
# Tabla1.py

import sqlite3

conn=sqlite3.connect('Plataforma.db')
c=conn.cursor()

def create_table():
	c.execute("CREATE TABLE IF NOT EXISTS usuarios(Nombre TEXT,Valor INT ,Alumnos TEXT,Lenguaje TEXT, Creador TEXT)")
	conn.commit()
	c.close()
	conn.close()

create_table()
# GRAFICO
# graf1.py
#Andrea Llavel. Este Grafico es para cargar los datos de estudiantes y para poder ver una manera de como se hacen

import matplotlib.pyplot as plt    /Matplotlib: libreria ,cuyo objetivo es visualizar las señales electricas del cerebro de personas epilepticas.Desarrollado por un Biologo.Para conseguirlo, queria replicar las funcionalidades de creacion grafica de MATLAB con Python

from mpl_toolkits.mplot3d import Axes3D  /Es el contenedor de la grafica.Una figura puede contener varios axes y un axes puede contener varias graficas
import numpy as np     /Numpy: Numerical Python.Se utiliza para programacion cientifica ,la ingenieria y las matemiaticas o la ciencia

from numpy import *
fig = plt.figure(figsize = (8, 5))
   Creamos una figura
ax1 = fig.add_subplot(111, projection='3d')   /Creamos un Eje

x3 = [1,2,3,4,5,6,7,8,9,10] /Se crea un arreglo con datos
y3 = [5,6,7,8,2,5,6,3,7,2]  / En una lista
z3 = np.zeros(10)           /Se crea unaMatriz
 Datos a la superficie en 3D
dx = np.ones(10)
dy = np.ones(10)
dz = [1,2,3,4,5,6,7,8,9,10]
 graficar la superfie en 3D
surface= ax1.bar3d(x3 , y3 , z3, dx, dy, dz,  cmap = "coolwarm")
fig.colorbar(surface)
 Mostrar el Grafico
plt.show()

# LAGUI_MODIF ES LA MODIFICADA
# Rocio Pulitta: Se realizaron los cambios para que el codigo funcione correctamente

from tkinter import *
import tkinter as tk
from tkinter import messagebox as mb
import sqlite3
import sys
from PIL import Image, ImageTk

 Configuración de la ventana Principal

ventana = tk.Tk()
ventana.title("Plataforma Uteniana")
ventana.geometry("940x400+50+50")
ventana.config(bg="white")
ventana.iconbitmap(sys.executable)

db = sqlite3.connect('Plataforma.db')    
**** Continua hasta 195 lineas ****

# SEGUNDA TABLA
# ROCIO PULITTA: Se realizo la carga de datos en la BD 
# Tabla_modif.py

import sqlite3

conn = sqlite3.connect('Plataforma.db')
c = conn.cursor()

def create_table():
    c.execute("CREATE TABLE IF NOT EXISTS usuarios(Legajo INTEGER PRIMARY KEY, Nombre TEXT, Apellido TEXT, Domicilio TEXT, Mail TEXT)")

create_table()

 Insertar datos en la tabla

 Definir la clase 'usuarios' como una tupla en lugar de una llamada de función
usuario1 = (1111, 'ana', 'Perez', 'Avellaneda N56', 'aperez@mail.com')
usuario2 = (2222, 'Sofia', 'Cruz', 'Independencia N° 589', 'scruz@mail.com')
usuario3 = (3333, 'Kevin', 'Gomez', 'San Martin N° 150', 'kgomez@mail.com')
usuario4 = (4444, 'Alan', 'Rodriguez', '9 de Julio N° 650', 'arodr@mail.com')
usuario5 = (5555, 'Mariana', 'Ruiz', '25 de Mayo N° 1580', 'mruiz@mail.com')
usuario6 = (6666, 'Jose', 'Quienteros', 'Pueyrredon N° 456', 'jquinteros@mail.com')
usuario7 = (7777, 'Belen', 'Pereyra', 'Tucuman N°890 ', 'bpereyra@mail.com')
usuario8 = (8888, 'Angel', 'Martinez', 'Buenos Aires N° 998', 'amartinez@mail.com')
usuario9 = (9999, 'Sergio', 'Nuñez', 'Mitre N°85 ', 'snoñez@mail.com')
usuario10 = (1010, 'Martina', 'Toledo', 'Jujuy N° 1246', 'mtoledo@mail.com')
usuario11 = (1212, 'Joaquina', 'Zarate', 'Salta N° 510', 'jzarate@mail.com')

  Insertar los datos de los usuarios utilizando el comando executemany
c.executemany("INSERT INTO usuarios VALUES (?,?,?,?,?)", [usuario1, usuario2, usuario3, usuario4, usuario5, usuario6, usuario7, usuario8, usuario9, usuario10, usuario11])
conn.commit()

 Seleccionar y mostrar todos los usuarios de la tabla
c.execute("SELECT * FROM usuarios")
usuarios = c.fetchall()
print(usuarios)

 Cerrar la conexión
conn.close()

# ROBERTO PEREZ
# LaGui_optimizada.py
# Roberto Perez - Codigo optimizado y ejecutable con graficos

import tkinter as tk
from tkinter import messagebox as mb
import sqlite3
import matplotlib.pyplot as plt

# Clase principal de la ventana
class VentanaPrincipal(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Plataforma de Usuarios")
        self.geometry("500x400")
        self.config(bg="white")

        self.create_menu()

        self.tabControl = tk.ttk.Notebook(self)
        self.tabControl.pack(expand=1, fill="both")

        # Primera pestaña: Registro
        self.tab1 = tk.Frame(self.tabControl)
        self.tabControl.add(self.tab1, text="Registro")
        RegistroVentana(self.tab1, self)

        # Segunda pestaña: Actualización
        self.tab2 = tk.Frame(self.tabControl)
        self.tabControl.add(self.tab2, text="Actualización")

**** continua hasta 206 lineas ****

# Lucas Limachi
# graf2.py
#Lucas Limachi - se realizo un grafico con datos de estudiantes

import matplotlib.pyplot as plt
import numpy as np

 Datos de los estudiantes
nombres = ['Ana Perez', 'Sofia Cruz', 'Kevin Gomez', 'Alan Rodriguez', 'Mariana Ruiz',
           'Jose Quinteros', 'Belen Pereyra', 'Angel Martinez', 'Sergio Nuñez', 'Martina Toledo', 'Joaquina Zarate']
calificaciones = [8.5, 9.0, 7.2, 8.8, 9.5, 7.9, 8.0, 7.6, 8.3, 9.1, 9.6]

 Crear un arreglo con los índices de los estudiantes
indices = np.arange(len(nombres))

 Crear una figura y un eje
fig, ax = plt.subplots(figsize=(8, 5))

 Graficar los datos de los estudiantes
ax.bar(indices, calificaciones)

 Configurar las etiquetas del eje x
ax.set_xticks(indices)
ax.set_xticklabels(nombres, rotation=45, ha='right')

Configurar el título y los nombres de los ejes
ax.set_title('Calificaciones Finales Promedio de Carrera')
ax.set_xlabel('Estudiantes')
ax.set_ylabel('Calificaciones')

 Mostrar el gráfico
plt.tight_layout()
plt.show()

# Codigo guimodificadalucas.py

import tkinter
import tkinter.ttk as ttk
import tkinter as tk
from tkinter import messagebox as mb
import sqlite3
import matplotlib.pyplot as plt

 crear clase ventanaprincipal
class VentanaPrincipal(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Plataforma Uteniana")
        self.geometry("500x400")
        self.config(bg="white")

        self.create_menu()

        self.tabControl = tk.ttk.Notebook(self)
        self.tabControl.pack(expand=1, fill="both")

         Primera pestaña: Registro
        self.tab1 = tk.Frame(self.tabControl)
        self.tabControl.add(self.tab1, text="Registro")
        RegistroVentana(self.tab1, self)
        label_example = tk.Label(self, text="Registro", bg="white", font=("Comic Sans MS", 16), fg="red")

        
 *****
# EL EQUIPO DE ENCRYPTED CODE TENIA EL OBJETIVO DE LA IDEA PLANTEADA EN EL PROYECTO,DE QUE CADA INTEGRANTE COMPROMETIDO EN EL:
# MUESTRE SU EXPERIENCIA EN BASE A LO APRENDIDO EN EL CUATRIMESTRE TRABAJANDO EN LA MODIFICACION DEL CODIGO LIBREMENTE,
# CON UNA EXITOSA EJECUCION Y CUMPLIMIENTO DE TAREAS ASIGNADAS.

