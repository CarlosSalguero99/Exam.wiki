
***
# Protocolo de sanidad COVID-19
# Entrada Segura
Nombre del Proyecto:

Dispositivo de Sanidad Automatizado

## Integrantes
* Carlos Jesús Salguero Rosales (A01732325)
* Laura Patricia Carrasco Molina (A01731531)
* Víctor Darío Alor López (A01731643)
## Introducción
En el ultimo año hemos vivido una situación muy complicada para toda la sociedad y en todos los ámbitos. El COVID-19 resulto ser una de las situaciones de gran impacto, sin embargo, como sociedad hemos podido salir adelante y listo para afrontar lo que se aproxime. No obstante, debemos seguir con los protocolos de seguridad para que esta enfermedad no se siga propagando y volvamos a tener una nueva normalidad. Es por eso que diseñamos un sistema el cual nos permite hacer la entrada a cualquier local comercial más seguro, ágil e incluso con la recopilación de datos.
## Desarrollo
Para este proyecto el sistema implementado cuenta con tres sensores los cuales son: un sensor de temperatura, un sensor de proximidad y un push button el cual funcionará como un dispensador de gel. Todo esto será implementado a través de una Raspberry y un Arduino los cuales se comunicarán por medio de los protocolos de UART e I2C.
Para la recopilación de datos se utilizara la aplicación de WIA la cual se actualizará cada 10 segundos y en esta nos mostrada los datos obtenidos como lo son la temperatura de las personas, la proximidad del sensor al tomar la temperatura y si es que presiono el botón para poder tomar gel y acceder al local. 

## Diagrama de Conexiones
https://drive.google.com/file/d/1Xq3szRQ_m6mMBXBKODIwNmF1H87VKEQe/view?usp=sharing

### Conexiones Arduino:
https://drive.google.com/file/d/1wVCR7esJUi2ocdu7TRQF3_MM_yEOTJJA/view?usp=sharing
https://drive.google.com/file/d/19_vRoYZeCT36IO0GAbvrKWM8qpOKSKt0/view?usp=sharing


### Conexiones de Raspberry:
https://drive.google.com/file/d/1hjC962y2dg_uDtG76Hf2pQwjQzEq7v1K/view?usp=sharing
https://drive.google.com/file/d/1jsGewmk1xtW8lNRI5x94TGeodBstQCMt/view?usp=sharing
## Videos

https://youtu.be/D2TLoMchnRk

## Secuencia y Guía de Usuario

Nuestro sistema funciona de una manera simple. Al iniciar nos mostrara un mensaje de bienvenida el cual será mostrado en la interfaz de usuario. Posteriormente nos tendremos que acercar al sensor para que tome nuestra temperatura, en caso de estar lejos del sensor, la interfaz nos indicara que nos acerquemos. Una vez cerca del sensor de temperatura, nos la tomara y nos la mostrara en la misma interfaz. Para finalizar nos pedirá oprimir el botón que nos dispensará el gel antibacterial, una vez cumpliendo todos los requisitos, nos mostrará una luz verde que nos dará acceso al local. En caso de no cumplir, ya sea con la temperatura, se encenderá una luz roja que nos negara el acceso y en caso de no tomar gel, nos pedirá que tomemos gel.

## Código
### Main

```
#librerias para importar
import serial
import time
import board
import digitalio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
from wia import Wia
import os
from PyQt5 import QtGui, QtCore
import RPi.GPIO as GPIO
import time
from screen import *


GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)
GPIO_TRIGGER = 18
GPIO_ECHO = 24
value = 25.2

#Declaración de pines de GPIO
#set GPIO direction (IN / OUT)
GPIO.setup(GPIO_TRIGGER, GPIO.OUT)
GPIO.setup(GPIO_ECHO, GPIO.IN)
GPIO.setup(14, GPIO.IN)

class Ui_MainWindow(QtWidgets.QMainWindow,Ui_MainWindow):
	
	def _init_(self, *args, **kwargs):
		
		QtWidgets.QMainWindow._init_(self, *args, **kwargs)
		self.setupUi(self)
		
		# Setting some variables for our reset pin etc.
		RESET_PIN = digitalio.DigitalInOut(board.D4)
#Conexción con la pantalla OLED
		# Very important... This lets py-gaugette 'know' what pins to use in order to reset the display
		i2c = board.I2C()
		oled = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c, addr=0x3C, reset=RESET_PIN)

		# Load a font.
		font = ImageFont.truetype("/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf", 15)
		
		wia = Wia()
		wia.access_token = "d_sk_Cqq9ciLZkq2S8GTgTbgNEHnv"

		# Clear display.
		oled.fill(0)
		oled.show()

		# Create blank image for drawing.
		image = Image.new("1", (oled.width, oled.height))
		draw = ImageDraw.Draw(image)

		# set Trigger to HIGH
		GPIO.output(GPIO_TRIGGER, True)

		# set Trigger after 0.01ms to LOW
		time.sleep(0.00001)
		GPIO.output(GPIO_TRIGGER, False)

		StartTime = time.time()
		StopTime = time.time()

		# save StartTime
		while GPIO.input(GPIO_ECHO) == 0:
			StartTime = time.time()

		# save time of arrival
		while GPIO.input(GPIO_ECHO) == 1:
			StopTime = time.time()

		# time difference between start and arrival
		TimeElapsed = StopTime - StartTime
		# multiply with the sonic speed (34300 cm/s)
		# and divide by 2, because there and back
		dist = (TimeElapsed * 34300) / 2
		print(dist)
		wia.Event.publish(name="distancia", data=dist)
		draw.text((0, 0), str(int(dist)), font=font, fill=255)

		temp = value
		print(temp)
		wia.Event.publish(name="temperature", data=temp)
		draw.text((0, 25), str(temp), font=font, fill=255)
			
		self.lcdNumber.display(temp) #imprime en lcd
		
		button = GPIO.input(14)
		print(button)
		wia.Event.publish(name="button", data=button)
		draw.text((0, 50), str(button), font=font, fill=255)
		#Protocolo de seguimiento donde nos muestra todas las condiciones para entar
		if dist < 20:
			self.Sensor.append("Por favor, tome su temperatura")
			
			if temp < 38:    
				self.Sensor.append("Por favor, tome gel antibacterial")	
				
				if button == 1:
#Imprimimos el foco verde que nos da acceso
					self.label = QtWidgets.QLabel(self.centralwidget)
					self.label.setGeometry(QtCore.QRect(220, 190, 51, 51))
					self.label.setText("")
					self.label.setPixmap(QtGui.QPixmap("/home/pi/Documents/TEC/Arqui/Final/green light.png"))
					self.label.setScaledContents(True)
					self.label.setObjectName("label")
					self.Sensor.append("Pase usted")
				else:
#Al no cumplirse con las condiciones, nos muestra un foco rojo
					self.Sensor.append("Falta colocar gel antibacterial")
					self.label = QtWidgets.QLabel(self.centralwidget)
					self.label.setGeometry(QtCore.QRect(220, 190, 51, 51))
					self.label.setText("")
					self.label.setPixmap(QtGui.QPixmap("/home/pi/Documents/TEC/Arqui/Final/red light.png"))
					self.label.setScaledContents(True)
					self.label.setObjectName("label")
			else:
				self.Sensor.append("Temperatura alta, no puede pasar")
				self.label = QtWidgets.QLabel(self.centralwidget)
				self.label.setGeometry(QtCore.QRect(220, 190, 51, 51))
				self.label.setText("")
				self.label.setPixmap(QtGui.QPixmap("/home/pi/Documents/TEC/Arqui/Final/red light.png"))
				self.label.setScaledContents(True)
				self.label.setObjectName("label")
		else:
			self.Sensor.clear()
			self.Sensor.append("Acérquese más por favor")
			self.lcdNumber.display(0)
		
		# Display image
		oled.image(image)
		oled.show()
	


if _name_ == "_main_":
	app = QtWidgets.QApplication([])
	window = Ui_MainWindow()
	window.show()
	app.exec_()
```
### Interface
```
# -- coding: utf-8 --

# Form implementation generated from reading ui file 'Final.ui'
#
# Created by: PyQt5 UI code generator 5.11.3
#
# WARNING! All changes made in this file will be lost!

from PyQt5 import QtCore, QtGui, QtWidgets
#Muestra nuestra interfaz de usuario
class Ui_MainWindow(object):
    def setupUi(self, MainWindow):
        MainWindow.setObjectName("MainWindow")
        MainWindow.resize(365, 384)
        self.centralwidget = QtWidgets.QWidget(MainWindow)
        self.centralwidget.setObjectName("centralwidget")
        self.lcdNumber = QtWidgets.QLCDNumber(self.centralwidget)
        self.lcdNumber.setGeometry(QtCore.QRect(230, 120, 101, 61))
        self.lcdNumber.setSmallDecimalPoint(False)
        self.lcdNumber.setDigitCount(5)
        self.lcdNumber.setMode(QtWidgets.QLCDNumber.Dec)
        self.lcdNumber.setProperty("value", 36.34)
        self.lcdNumber.setProperty("intValue", 36)
        self.lcdNumber.setObjectName("lcdNumber")
        self.Bienvenida = QtWidgets.QTextBrowser(self.centralwidget)
        self.Bienvenida.setGeometry(QtCore.QRect(30, 10, 311, 41))
        self.Bienvenida.setObjectName("Bienvenida")
        self.Temperatura = QtWidgets.QTextBrowser(self.centralwidget)
        self.Temperatura.setGeometry(QtCore.QRect(30, 130, 181, 41))
        self.Temperatura.setObjectName("Temperatura")
        self.Sensor = QtWidgets.QTextBrowser(self.centralwidget)
        self.Sensor.setGeometry(QtCore.QRect(30, 60, 311, 41))
        self.Sensor.setObjectName("Sensor")
        self.textBrowser_5 = QtWidgets.QTextBrowser(self.centralwidget)
        self.textBrowser_5.setGeometry(QtCore.QRect(30, 200, 181, 41))
        self.textBrowser_5.setObjectName("textBrowser_5")
        MainWindow.setCentralWidget(self.centralwidget)
        self.menubar = QtWidgets.QMenuBar(MainWindow)
        self.menubar.setGeometry(QtCore.QRect(0, 0, 365, 21))
        self.menubar.setObjectName("menubar")
        MainWindow.setMenuBar(self.menubar)
        self.statusbar = QtWidgets.QStatusBar(MainWindow)
        self.statusbar.setObjectName("statusbar")
        MainWindow.setStatusBar(self.statusbar)

        self.retranslateUi(MainWindow)
        QtCore.QMetaObject.connectSlotsByName(MainWindow)
#Recolección de datos de la aplicción de WIA
    def retranslateUi(self, MainWindow):
        _translate = QtCore.QCoreApplication.translate
        MainWindow.setWindowTitle(_translate("MainWindow", "MainWindow"))
        self.Bienvenida.setHtml(_translate("MainWindow", "<!DOCTYPE HTML PUBLIC \"-//W3C//DTD HTML 4.0//EN\" \"http://www.w3.org/TR/REC-html40/strict.dtd\">\n"
"<html><head><meta name=\"qrichtext\" content=\"1\" /><style type=\"text/css\">\n"
"p, li { white-space: pre-wrap; }\n"
"</style></head><body style=\" font-family:\'MS Shell Dlg 2\'; font-size:8.25pt; font-weight:400; font-style:normal;\">\n"
"<p align=\"center\" style=\" margin-top:0px; margin-bottom:0px; margin-left:0px; margin-right:0px; -qt-block-indent:0; text-indent:0px;\"><span style=\" font-size:14pt; font-weight:600; color:#d4468b;\">Bienvenido</span></p></body></html>"))
        self.Temperatura.setHtml(_translate("MainWindow", "<!DOCTYPE HTML PUBLIC \"-//W3C//DTD HTML 4.0//EN\" \"http://www.w3.org/TR/REC-html40/strict.dtd\">\n"
"<html><head><meta name=\"qrichtext\" content=\"1\" /><style type=\"text/css\">\n"
"p, li { white-space: pre-wrap; }\n"
"</style></head><body style=\" font-family:\'MS Shell Dlg 2\'; font-size:8.25pt; font-weight:400; font-style:normal;\">\n"
"<p align=\"center\" style=\" margin-top:0px; margin-bottom:0px; margin-left:0px; margin-right:0px; -qt-block-indent:0; text-indent:0px;\"><span style=\" font-size:12pt; font-weight:600; font-style:italic; color:#0000ff;\">Temperatura</span></p></body></html>"))
        self.textBrowser_5.setHtml(_translate("MainWindow", "<!DOCTYPE HTML PUBLIC \"-//W3C//DTD HTML 4.0//EN\" \"http://www.w3.org/TR/REC-html40/strict.dtd\">\n"
"<html><head><meta name=\"qrichtext\" content=\"1\" /><style type=\"text/css\">\n"
"p, li { white-space: pre-wrap; }\n"
"</style></head><body style=\" font-family:\'MS Shell Dlg 2\'; font-size:8.25pt; font-weight:400; font-style:normal;\">\n"
"<p align=\"center\" style=\" margin-top:0px; margin-bottom:0px; margin-left:0px; margin-right:0px; -qt-block-indent:0; text-indent:0px;\"><span style=\" font-size:12pt; font-weight:600; font-style:italic; color:#0000ff;\">Gel Antibacterial</span></p></body></html>"))


if _name_ == "_main_":
    import sys
    app = QtWidgets.QApplication(sys.argv)
    MainWindow = QtWidgets.QMainWindow()
    ui = Ui_MainWindow()
    ui.setupUi(MainWindow)
    MainWindow.show()
    sys.exit(app.exec_())
```