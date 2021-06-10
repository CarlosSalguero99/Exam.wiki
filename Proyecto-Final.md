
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
### Ardduino
https://drive.google.com/file/d/19_vRoYZeCT36IO0GAbvrKWM8qpOKSKt0/view?usp=sharing

### Raspbery
https://drive.google.com/file/d/1jsGewmk1xtW8lNRI5x94TGeodBstQCMt/view?usp=sharing
https://drive.google.com/file/d/1hjC962y2dg_uDtG76Hf2pQwjQzEq7v1K/view?usp=sharing

## Videos
https://youtu.be/FBV8T7Mcpv8

https://youtu.be/D2TLoMchnRk

## Secuencia y Guía de Usuario

Nuestro sistema funciona de una manera simple. Al iniciar nos mostrara un mensaje de bienvenida el cual será mostrado en la interfaz de usuario. Posteriormente nos tendremos que acercar al sensor para que tome nuestra temperatura, en caso de estar lejos del sensor, la interfaz nos indicara que nos acerquemos. Una vez cerca del sensor de temperatura, nos la tomara y nos la mostrara en la misma interfaz. Para finalizar nos pedirá oprimir el botón que nos dispensará el gel antibacterial, una vez cumpliendo todos los requisitos, nos mostrará una luz verde que nos dará acceso al local. En caso de no cumplir, ya sea con la temperatura, se encenderá una luz roja que nos negara el acceso y en caso de no tomar gel, nos pedirá que tomemos gel.

## Código
### Main

```
#Librerias para importar
import serial
import time
import board
import digitalio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
from wia import Wia
import os
from PyQt5 import QtGui, QtCore
import time
from screen import *
#Clase para desplegar la el menu principal
class Ui_MainWindow(QtWidgets.QMainWindow,Ui_MainWindow):
	
	def _init_(self, *args, **kwargs):
		
		QtWidgets.QMainWindow._init_(self, *args, **kwargs)
		self.setupUi(self)
		#Activar el pin para el protocolo I2C
		# Setting some variables for our reset pin etc.
		RESET_PIN = digitalio.DigitalInOut(board.D4)
 
		# Very important... This lets py-gaugette 'know' what pins to use in order to reset the display
		i2c = board.I2C()
		oled = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c, addr=0x3C, reset=RESET_PIN)

		# Load a font.
		font = ImageFont.truetype("/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf", 15)
		#Acceso para transmitir los datos al WIA
		wia = Wia()
		wia.access_token = "d_sk_Cqq9ciLZkq2S8GTgTbgNEHnv"
		#Activar el puerto serial
		puerto=serial.Serial('/dev/ttyACM0',baudrate=9600, timeout = 0.05)

		# Clear display.
		oled.fill(0)
		oled.show()

		# Create blank image for drawing.
		image = Image.new("1", (oled.width, oled.height))
		draw = ImageDraw.Draw(image)
		
		time.sleep(3)
		if puerto.inWaiting() > 0:
			print("OK")
			dist = (float(puerto.readline()))
			#dist = (float(puerto.readline()))
			print(dist)
#Imprime nuestros datos en WIA
			wia.Event.publish(name="distancia", data=dist)
			draw.text((0, 0), str(int(dist)), font=font, fill=255)
#Detecta si la distancia del sensor ultrasonico
			if dist < 20:
#toma la temperatura
				self.Sensor.append("Por favor, tome su temperatura")
				if puerto.inWaiting() > 0:
					temp = (float(puerto.readline()))
					print(temp)
#imprime los datos en WIA
					wia.Event.publish(name="temperature", data=temp)
					draw.text((0, 25), str(temp), font=font, fill=255)
					self.lcdNumber.display(temp) #imprime en lcd
					if temp < 38:    
#determina si tu temperatura es la correcta según el protocolo
						self.Sensor.append("Por favor, tome gel antibacterial")	
						if puerto.inWaiting() > 0:
							button = (float(puerto.readline()))
							print(button)
#imprime los datos en WIA 
							wia.Event.publish(name="button", data=button)
							draw.text((0, 50), str(int(button)), font=font, fill=255)
							if button == 1:
								self.label = QtWidgets.QLabel(self.centralwidget)
								self.label.setGeometry(QtCore.QRect(220, 190, 51, 51))
								self.label.setText("")
#nos da una luz verde que nos permite el acceso
								self.label.setPixmap(QtGui.QPixmap("/home/pi/Documents/TEC/Arqui/Final/green light.png"))
								self.label.setScaledContents(True)
								self.label.setObjectName("label")
								self.Sensor.append("Pase usted")
							else:
#nos niega el acceso ya que debemos presionar el push buttom
								self.Sensor.append("No ha colocado gel antibacterial")
								self.label = QtWidgets.QLabel(self.centralwidget)
								self.label.setGeometry(QtCore.QRect(220, 190, 51, 51))
								self.label.setText("")
#nos manda una señal roja que nos niega el acceso
								self.label.setPixmap(QtGui.QPixmap("/home/pi/Documents/TEC/Arqui/Final/red light.png"))
								self.label.setScaledContents(True)
								self.label.setObjectName("label")
				else:
#Si la temperatura es mayor a la accesible nos manda un mensaje que nos niega el acceso
					self.Sensor.append("Temperatura alta, no puede pasar")
					self.label = QtWidgets.QLabel(self.centralwidget)
					self.label.setGeometry(QtCore.QRect(220, 190, 51, 51))
					self.label.setText("")
#nos manda una señal roja que nos niega el acceso
					self.label.setPixmap(QtGui.QPixmap("/home/pi/Documents/TEC/Arqui/Final/red light.png"))
					self.label.setScaledContents(True)
					self.label.setObjectName("label")
			else:
#Si estamos muy lejos del sensor, nos pide que nos acerquemos
				self.Sensor.clear()
				self.Sensor.append("Acérquese más por favor")
				self.lcdNumber.display(0)
		#Muestra de los datos en la pantalla oled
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
#Declaracion de todos los bloques que utilizaremos en nuestra interfaz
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
    def retranslateUi(self, MainWindow):
        _translate = QtCore.QCoreApplication.translate
        MainWindow.setWindowTitle(_translate("MainWindow", "MainWindow"))
        self.Bienvenida.setHtml(_translate("MainWindow", "<!DOCTYPE HTML PUBLIC \"-//W3C//DTD HTML 4.0//EN\" \"http://www.w3.org/TR/REC-html40/strict.dtd\">\n"
#Estilos de todos los bloques que se mostraran en nuestra interfaz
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

#Main de nuestra interfaz
if _name_ == "_main_":
    import sys
    app = QtWidgets.QApplication(sys.argv)
    MainWindow = QtWidgets.QMainWindow()
    ui = Ui_MainWindow()
    ui.setupUi(MainWindow)
    MainWindow.show()
    sys.exit(app.exec_())
```
### Arduino
```
//Declaración de nuestros puertos a utilizar 
const int sensorT = A0;
const int Trigger = 2;
const int Echo = 3;
const int button = 4;
const int led = 13;

int buttonState = 0;

void setup() {
  // put your setup code here, to run once:
//Activamos nuestro puerto serial
  Serial.begin(9600);
  pinMode(Trigger, OUTPUT);
  pinMode(Echo, INPUT);
  digitalWrite(Trigger, LOW);
//Declaramos entradas y salidas del programa
  pinMode(led, OUTPUT);
  pinMode(button, INPUT);
}

void loop() {
  // put your main code here, to run repeatedly:

  //Sensor HC-SR04 (Distancia)
  int t;
  int d;
//Detectar la distancia cada cierto tiempo
  digitalWrite(Trigger, HIGH);
  delayMicroseconds(10);
  digitalWrite(Trigger, LOW);

  t = pulseIn(Echo, HIGH);
  d = t/59;

  Serial.println(d); //Distancia
//Condiciones para la distancia
  if (d < 20) {
    //Sendor LM35 (Temperatura)
    int value = analogRead(sensorT);
    float temp = (5.0 * value * 100.0) / 1024.0;
    Serial.println(temp); //Temperatura
//Condicion para la temperatura
    if (temp < 38) {
        buttonState = digitalRead(button);

        if (buttonState == HIGH) {
          digitalWrite(led, HIGH);
        } else {
          digitalWrite(led, LOW);
        }
      Serial.println(buttonState);
    }
  }
  delay(2000);
}
```