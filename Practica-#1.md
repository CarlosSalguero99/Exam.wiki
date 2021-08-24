# Practica #1
## Integrantes:
* Carlos Jesús Salguero Rosales
* Jorge Martínez Hernández
* Laura Patricia Carrasco Molina

## Objetivo:
Implementaremos un  sistema  basado  en  microcontrolador,  el  cual  permitirá  decodificar  un ́número de 8 bits que ser ́a mostrado de manera gráfica en un display de 7 segmentos.

### Materiales
* Protoboard
* PIC18F4550
* 4 Push buttom
* Display de 7 segmentos
* Resistencia de 1KΩ

### Desarrollo
1. Elige un puerto del PIC como puerto de entrada y otro puerto como salida (se recomienda usar los puertos B y D)
1. Conecta un push buttom a cuatro de los pines del puerto de entrada y los demás los conecta a 5V
3.  Conecta el puerto de salida elegido a los pines de los displays de 7 segmentos.  Ayúdate del diagrama eléctrico  de  cada  componente,  para  identificar  la  correspondencia  entre  pines  y  segmentos  del  display. Adicionalmente conecta el pin común del display a VCC, en caso de ser de ánodo común.
4.  Al escribir el programa asegúrate de que los puertos de E/S estén configurados como puertos digitales
5.  El programa deber ́a permitir la entrada de dos números de 4 bits en hexadecimal (0-F) mediante los push buttoms.
6.   Se  deber ́a  realizar  la  suma  de  los  números  y  mostrar  el  resultado  en  el  display  de  7  segmentos  en hexadecimal.
7.   Deber ́as  ajustar  el  valor  máximo  que  se  pueda  mostrar.   Te  dar ́as  cuenta  que  la  suma  de  estos  dos números en algún momento excede el valor de “F”, por lo que deber ́as mostrar un símbolo elegido por ti, que indique que el valor resultante esta fuera del rango.
### Preguntas
¿Se presentó algún problema al usar sólo 4 pines del puerto para leer cada uno de los números?  De ser así ¿Cómo lo solucionaste?
Así es, al principio se ingresaban los números en el puerto B pero no se mostraban en el display de 7 segmentos

Menciona algún otro problema presentado y la forma de solucionarlo.

```;Example of how to handle the password of PBL1
;the programmed sequence is RD1, RD0, RD3 and RD2
;*******Header Files***********
list	    p=18f4550        ; list directive to define processor
#include    "p18f4550.inc"

;******Configuration Bits***********
; PIC18F4550 Configuration Bit Settings

; ASM source line config statements

;#include "p18F4550.inc"

; CONFIG1L
  CONFIG  PLLDIV = 5            ; PLL Prescaler Selection bits (Divide by 5 (20 MHz oscillator input))
  CONFIG  CPUDIV = OSC3_PLL4    ; System Clock Postscaler Selection bits ([Primary Oscillator Src: /3][96 MHz PLL Src: /4])
  CONFIG  USBDIV = 2            ; USB Clock Selection bit (used in Full-Speed USB mode only; UCFG:FSEN = 1) (USB clock source comes from the 96 MHz PLL divided by 2)

; CONFIG1H
  CONFIG  FOSC = HSPLL_HS       ; Oscillator Selection bits (HS oscillator, PLL enabled (HSPLL))
  CONFIG  FCMEN = OFF           ; Fail-Safe Clock Monitor Enable bit (Fail-Safe Clock Monitor disabled)
  CONFIG  IESO = OFF            ; Internal/External Oscillator Switchover bit (Oscillator Switchover mode disabled)

; CONFIG2L
  CONFIG  PWRT = ON             ; Power-up Timer Enable bit (PWRT enabled)
  CONFIG  BOR = OFF             ; Brown-out Reset Enable bits (Brown-out Reset disabled in hardware and software)
  CONFIG  BORV = 3              ; Brown-out Reset Voltage bits (Minimum setting 2.05V)
  CONFIG  VREGEN = OFF          ; USB Voltage Regulator Enable bit (USB voltage regulator disabled)

; CONFIG2H
  CONFIG  WDT = OFF             ; Watchdog Timer Enable bit (WDT disabled (control is placed on the SWDTEN bit))
  CONFIG  WDTPS = 32768         ; Watchdog Timer Postscale Select bits (1:32768)

; CONFIG3H
  CONFIG  CCP2MX = OFF          ; CCP2 MUX bit (CCP2 input/output is multiplexed with RB3)
  CONFIG  PBADEN = ON          ; PORTB A/D Enable bit (PORTB<4:0> pins are configured as digital I/O on Reset)
  CONFIG  LPT1OSC = OFF         ; Low-Power Timer 1 Oscillator Enable bit (Timer1 configured for higher power operation)
  CONFIG  MCLRE = ON            ; MCLR Pin Enable bit (MCLR pin enabled; RE3 input pin disabled)

; CONFIG4L
  CONFIG  STVREN = OFF          ; Stack Full/Underflow Reset Enable bit (Stack full/underflow will not cause Reset)
  CONFIG  LVP = OFF             ; Single-Supply ICSP Enable bit (Single-Supply ICSP disabled)
  CONFIG  ICPRT = OFF           ; Dedicated In-Circuit Debug/Programming Port (ICPORT) Enable bit (ICPORT disabled)
  CONFIG  XINST = OFF           ; Extended Instruction Set Enable bit (Instruction set extension and Indexed Addressing mode disabled (Legacy mode))

; CONFIG5L
  CONFIG  CP0 = OFF             ; Code Protection bit (Block 0 (000800-001FFFh) is not code-protected)
  CONFIG  CP1 = OFF             ; Code Protection bit (Block 1 (002000-003FFFh) is not code-protected)
  CONFIG  CP2 = OFF             ; Code Protection bit (Block 2 (004000-005FFFh) is not code-protected)
  CONFIG  CP3 = OFF             ; Code Protection bit (Block 3 (006000-007FFFh) is not code-protected)

; CONFIG5H
  CONFIG  CPB = OFF             ; Boot Block Code Protection bit (Boot block (000000-0007FFh) is not code-protected)
  CONFIG  CPD = OFF             ; Data EEPROM Code Protection bit (Data EEPROM is not code-protected)

; CONFIG6L
  CONFIG  WRT0 = OFF            ; Write Protection bit (Block 0 (000800-001FFFh) is not write-protected)
  CONFIG  WRT1 = OFF            ; Write Protection bit (Block 1 (002000-003FFFh) is not write-protected)
  CONFIG  WRT2 = OFF            ; Write Protection bit (Block 2 (004000-005FFFh) is not write-protected)
  CONFIG  WRT3 = OFF            ; Write Protection bit (Block 3 (006000-007FFFh) is not write-protected)

; CONFIG6H
  CONFIG  WRTC = OFF            ; Configuration Register Write Protection bit (Configuration registers (300000-3000FFh) are not write-protected)
  CONFIG  WRTB = OFF            ; Boot Block Write Protection bit (Boot block (000000-0007FFh) is not write-protected)
  CONFIG  WRTD = OFF            ; Data EEPROM Write Protection bit (Data EEPROM is not write-protected)

; CONFIG7L
  CONFIG  EBTR0 = OFF           ; Table Read Protection bit (Block 0 (000800-001FFFh) is not protected from table reads executed in other blocks)
  CONFIG  EBTR1 = OFF           ; Table Read Protection bit (Block 1 (002000-003FFFh) is not protected from table reads executed in other blocks)
  CONFIG  EBTR2 = OFF           ; Table Read Protection bit (Block 2 (004000-005FFFh) is not protected from table reads executed in other blocks)
  CONFIG  EBTR3 = OFF           ; Table Read Protection bit (Block 3 (006000-007FFFh) is not protected from table reads executed in other blocks)

; CONFIG7H
  CONFIG  EBTRB = OFF           ; Boot Block Table Read Protection bit (Boot block (000000-0007FFh) is not protected from table reads executed in other blocks)


;*****Variables Definition************
;these four GPRs will hold four readings of the port with the four buttons
BUTTON_1		EQU	0x00
BUTTON_2		EQU	0x01
RESULT			EQU	0x02
TEMP			EQU	0X03	
; 

CONSTANT		MASKA = b'00001111'
CONSTANT		MASKB = b'11110000'
;*****Main code**********
			ORG     0x000             	;reset vector
  			GOTO    MAIN              	;go to the main routine

INITIALIZE:
			;as an example PORTD has the four buttons attached
			;BOTONES
			BSF	TRISB, 0
			BSF	TRISB, 1
			BSF	TRISB, 2
			BSF	TRISB, 3
			BSF	TRISB, 4
			BSF	TRISB, 5
			BSF	TRISB, 6
			BSF	TRISB, 7
			
			BCF	TRISD, 0
			BCF	TRISD, 1
			BCF	TRISD, 2
			BCF	TRISD, 3
			BCF	TRISD, 4
			BCF	TRISD, 5
			BCF	TRISD, 6
			BCF	TRISD, 7
			
			MOVLW	0x0F
			MOVWF	ADCON1
			
			BSF     PORTB, 0
			
			RETURN				

MAIN:
			CALL 	INITIALIZE

		
SUM:

			RRNCF	PORTB, 0   ;ROTAR EL PORTB
			MOVWF	TEMP, 0	   ;COPIAR A TEMP
			ANDLW	MASKA	   ;MASCARA PARA PRIMER NUMERO
			MOVWF	BUTTON_1   ;ALMACENAR EN BUTTON_1
			MOVF	TEMP,0	   ;MOVER TEMP A WREG
			ANDLW	MASKB	   ;MASK PARA 2ND NUMBER
			MOVWF	BUTTON_2   ;MOVER A BUTTON_2
			ADDWF	BUTTON_1,0 ;SUMAR BUTTON_1 A BUTTON_2
			MOVF	RESULT	   ;GUARDAR EN RESULT
			
			 
			CALL	TABLE	   ;LLAMAR A TABLE
			BTFSC	C,0	   ; SI HAY CARRY
			MOVLW   0x01
			MOVWF	PORTD	   ;MOVER WREG A PORTD
TABLE:
			ADDWF	PCL, 1
			RETLW	0x3F	    ;0
			RETLW	0x06	    ;1
			RETLW	0x5B	    ;2
			RETLW	0x4F	    ;3
			RETLW	0x66	    ;4
			RETLW	0x6D	    ;5
			RETLW	0x7D	    ;6
			RETLW	0x07	    ;7
			RETLW	0x7F	    ;8
			RETLW	0x67	    ;9
			RETLW	0x77	    ;10
			RETLW	0x1F	    ;11
			RETLW	0x4E	    ;12
			RETLW	0x3D	    ;13
			RETLW	0x4F	    ;14
			RETLW	0x47	    ;15			

			
			
			END                       	;end of the main program



