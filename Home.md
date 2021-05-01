# Examen 2° Parcial

## Integrantes:
* _Carlos Jesús Salguero Rosales (A01732325)_
* _Laura Patricia Carrasco Molina (A01731531)_
* _``Víctor Darío Alor López (A01731643)_

### **Enlace:**
https://youtu.be/VxWSS5wO7iI

## Descripción:
Escribir 20 diferentes datos en las 10 primeras localidades de memoria de una 24LC256. Los datos serán ingresado por el usuario a través de la terminal. Los datos los vamos a etiquetar del 1 al 20 y se realizarán las siguientes operaciones.

     a. Las localidades pares se suman y se almacena el resultado en la localidad 21
     b. Las localidades nones se restan y se almacena el resultado en la localidad 22
     c. Las localidades que son número primo se multiplican y se almacenan en la localidad 23
     d. Las localidades que son múltiplo de 3 se eleva cada valor al cuadrado y se suman y se almacena en la localidad 24

2. Al finalizar las operaciones, se muestran los datos usados en cada operación y el resultado de la misma en una pantalla OLED
3. Después de mostrar los resultados en la pantalla OLED se permite al usuario escribir en las localidades 21 a 24 con los valores que decida.
4. Se toma el resultado de la suma de las localidades pares y se suman los valores recién agregados a las localidades 21 a 24. Se imprime el resultado en la pantalla OLED
5. Finaliza el programa

### Conexiones:
RaspBerry->Memoria 24LC256->Pantalla Oled

Pin 1    ->      Vcc      ->     Vcc   
Pin 3    ->      SDA      ->     SDA  
Pin 5    ->      SCL      ->     SCL   
Pin 6    ->      Vee      ->     Vee   

### Código:
```import smbus
 import time
 import board
 import digitalio
 from PIL import Image, ImageDraw, ImageFont
 import adafruit_ssd1306


`bus = smbus.SMBus(1)
address = 0x50
regmsbyte = 0x00
reglsbyte = 0x00`

`values=[]`

`RESET_PIN = digitalio.DigitalInOut(board.D4)
	# Very important... This lets py-gaugette 'know' what pins to use in order to reset the display
i2c = board.I2C()
oled = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c, addr=0x3C, reset=RESET_PIN)
	# Clear display.
oled.fill(0)
oled.show()
	# Create blank image for drawing.
image = Image.new("1", (oled.width, oled.height))
draw = ImageDraw.Draw(image)
	# Load a font in 2 different sizes.
font = ImageFont.truetype("/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf", 20)`

def StoB(val):
	Val = []
	Val.append(reglsbyte)
	for c in val:
		Val.append(ord(c))
	Val.append(32)
	return Val
	
def primeNumber(number):
        primo = False
        if number == 1:
            return True
        if number>1:
            for i in range (2,number):
                if(number%i) == 0:
                    primo = True
                break
        if primo == True:
            return False
        else:
            return True

for i in range(5):
	data = input()
	if i == 0:
		datos = data
	else:
		datos = datos + " " + data

print (datos)
print (StoB(datos))
xx = StoB(datos)
bus.write_i2c_block_data(address,regmsbyte,xx)
time.sleep(0.5)
bus.write_i2c_block_data(address,regmsbyte,[reglsbyte])

x = len(xx) - 1
nums = ""
for j in range(x):
	num = ""
	bb = str(bus.read_byte(address))
	if bb == "32":
		numi = int(nums)
		print(numi)
		nums = ""
		values.append(numi)
	else:
		bb = int(bb)
		nums = nums + chr(bb)

parN=[]
nonesN=[]
primoN=[]
tresN=[]

k=0
par=0
nones = 0
primo = 1
tres = 0
print(values[0])
while k<5:
        c = values[k]
        if c%2 == 0:
            par = par + c
            parN.append(c)
        if c%2 != 0:
            nones = nones-c
            nonesN.append(c)
        if primeNumber(c) == True:
            primo = primo*c
            primoN.append(c)
        if c%3 == 0:
            tres = tres + (c*c)
            tresN.append(c)
        k = k + 1
    
print(par)
print(nones)
print(primo)
print(tres)
datos = datos + " " + str(par) + " " + str(nones) + " " + str(primo) + " " + str(tres)
print (datos)
print (StoB(datos))
xx = StoB(datos)
bus.write_i2c_block_data(address,regmsbyte,xx)
time.sleep(0.5)
bus.write_i2c_block_data(address,regmsbyte,[reglsbyte])
    
oled.fill(0)
oled.show()
				# Create blank image for drawing.
image = Image.new("1", (oled.width, oled.height))
draw = ImageDraw.Draw(image)
				# Draw the text
draw.text((0, 0), str("Localidad 21:"+str(par)+" Datos usados:" ), font=font, fill=255)
				# Display image
oled.image(image)
oled.show()
l=0
while l<(len(parN)-1):
                    oled.fill(0)
                    oled.show()
		    # Create blank image for drawing.
                    image = Image.new("1", (oled.width, oled.height))
                    draw = ImageDraw.Draw(image)
                    draw.text((0, 0), str(parN[l]), font=font, fill=255)
                    # Display image
                    oled.image(image)
                    oled.show()
                    l=l+1
                    
draw.text((0, 0), str("Localidad 22:"+str(nones)+" Datos usados:" ), font=font, fill=255)
				# Display image
oled.image(image)
oled.show()
m=0
while m<(len(nonesN)-1):
                
                draw.text((0, 0), str(nonesN[m]), font=font, fill=255)
                    # Display image
                oled.image(image)
                oled.show()
                m=m+1
                

draw.text((0, 0), str("Localidad 23:"+str(primo)+" Datos usados:" ), font=font, fill=255)
				# Display image
oled.image(image)
oled.show()
n=0
while n<(len(primoN)-1):
                
                draw.text((0, 0), str(primoN[n]), font=font, fill=255)
                    # Display image
                oled.image(image)
                oled.show()
                n=n+1
                    
draw.text((0, 0), str("Localidad 24:"+str(tres)+" Datos usados:" ), font=font, fill=255)
				# Display image
oled.image(image)
oled.show()
o=0
while o<(len(tresN)-1):
                    
                    draw.text((0, 0), str(tresN[o]), font=font, fill=255)
                    # Display image
                    oled.image(image)
                    oled.show()
                    o=o+1

for i in range(4):
	data = input()
	if i == 0:
		datos = data
	else:
		datos = datos + " " + data
print("Segunda parte")
print (datos)
print (StoB(datos))
xx = StoB(datos)
bus.write_i2c_block_data(address,21,xx)
time.sleep(0.5)
bus.write_i2c_block_data(address,regmsbyte,[reglsbyte])

valuesN = []
x = len(xx) - 1
nums = ""
for j in range(x):
	num = ""
	bb = str(bus.read_byte(address))
	if bb == "32":
		numi = int(nums)
		print(numi)
		nums = ""
		valuesN.append(numi)
	else:
		bb = int(bb)
		nums = nums + chr(bb)
		
k=0
while k<4:
    c = valuesN[k]
    par = par + c
    k = k + 1

print("Resultado final")
print(par)     
draw.text((0, 0), str("Resultado final"+str(par)), font=font, fill=255)
oled.image(image)
oled.show()