Welcome to the ProyectoIntegradorFinal3_EncryptedCode wiki!

Inicios del proyecto,la idea desde los proyectos anteriores como fueron en Java y Pseint: -Creamos una plataforma de estudio.
***En este proyecto la idea es realizarlo en Python(Consigna cuatrimestral del profesor Ariel Betancud)***
"Base de datos de alumnos en plataforma Uteniana, en la que los alumnos se inscriban en la Universidad.
En este caso el codigo sera desarrollado en Python, a traves SQlite3, donde se creara un framework y una tabla que represente datos de usuarios inscriptos, actualizaciones y eliminacion, dependiendo del estado de cada alumno.,tilizando el metodo CRUD.
Tambien se mostraran graficos de los datos, se crearan distintas maneras de representar esos datos.
Se modifcaran las salidas de represntacion de datos.
La idea es trabajar en equipo dando lo mejor de cada uno, segun lo aprendido este cuatrimestre.
Aporte al proyecto, de Andrea Llavel
# Practica de tabla Sqlite3
import sqlite3

conn=sqlite3.connect('Plataforma.db')
c=conn.cursor()

def create_table():
	c.execute("CREATE TABLE IF NOT EXISTS usuarios(Nombre TEXT,Valor INT ,Alumnos TEXT,Lenguaje TEXT, Creador TEXT)")
	conn.commit()
	c.close()
	conn.close()

create_table()
