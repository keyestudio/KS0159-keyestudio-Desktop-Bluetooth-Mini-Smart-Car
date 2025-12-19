### Project 3 Bluetooth smart car

**1.Introduction**

This project is a smart car system based on Bluetooth communication, including software and hardware design. The controller part is a REV4 board. A Bluetooth module is used to receive the Bluetooth signal from the cellphone and pass on to the REV4. REV4 will analyze the signal to determine and control the motors movement to adjust car moving direction. Therefore the smart car can be controlled by cellphone.

**2.Working principle**

1. The UNO is connected to a Bluetooth module; the module communicates with cell phone through a Bluetooth APP.
2. The Bluetooth APP on the cell phone will pass information of “U”“D”“L”“R”“S” to the Bluetooth module.
3. The Bluetooth module will pass the information to the REV4, so the REV4 can determine car movement according to the information received.
4. When the REV4 receives a “U”, the car goes straight forward; when it receives a “D”, the car goes backward; “L” for turning left; “R” for turning right; and “S” for stop.

**3.Main hardware introduction**

![](media/wps37.jpg)

**4.Bluetooth communication**

The term “Bluetooth” is derived from a Denmark king’s name in 10th century. The king is named Harald Blatand, while “Blatand” in English means Bluetooth. 

The so-called bluetooth technology is actually a type of short distance wireless transmission technology.

We can use “Bluetooth” to effectively simplify the communication between terminal devices such as laptop and mobile phone.

It can also simplify communication between these devices and the Internet, thus improving the speed and efficiency of data transmission between them, widening the application scope of wireless communication.

**5.Performance parameter**

1. The Bluetooth module used here is a HC-06 slave module. It has 4 pins namely VCC, GND, TXD and RXD.
2. With an LED indicator to indicate connection status, quick flashing means no Bluetooth connected; steadily on means Bluetooth is connected and the channel is open.
3. Module bottom is equipped with anti-reverse diode, with 3.3V LDO; input voltage between 3.6~6V. When the Bluetooth is not paired, the current is around 30mA; when Bluetooth is paired, current is around 10mA. The input voltage should not be over 7V.
4. Interface level is 3.3V, can be directly connected to various MCU (51, AVR, PIC, ARM, MSP430 etc.), also 5V MCU, no need for MAX232, and can not be used with MAX232.
5. 10m effective distance in open area (power class is CLASS 2). The distance can be further, but the connection quality can not be ensured.

6. Can be used as full duplex com after it’s paired, no need to have knowledge of any Bluetooth protocols; supports 8 data bit, 1 stop bit; can set up odd-even check communication format, which is the most commonly used communication format, does not support other formats.
7. Compact design (40mm*15.5mm), factory SMD production ensures quality; with transparent heat shrinkable film for dust-proof and anti-static.

8. Supports standard baud rate between 4800bps~1382400bps.
9. Module size: 40mm*15mm

**6.Usage**

1. The sensor has 4 pins, GND, VCC, RX and TX. Connect main board +5V to Bluetooth VCC, main board GND to Bluetooth GND, main board TX to Bluetooth RX and RX to Bluetooth TX.
2. Remember to open the Bluetooth on your phone; when you open the Bluetooth APP, it will remind you.
3. Pair up Bluetooth device on your phone, search and pair.
4. Pair up device, PIN No. is 1234.
5. Open Bluetooth APP and pair up Bluetooth device. After it’s paired, the Bluetooth module can communicate with cell phone.

**7.Module test**

Since this is your first try with Bluetooth module, we’ll do a simple test of having Arduino to successfully communicate with PC. 

First is the wire connection. Connect the module to the main board as stated in usage (refer to below figure). When the Bluetooth module is successfully connected to PC, the power indicator of the module will blink and connection indicator the green one will be on.

![](media/wps38.png)

Now, let’s move on to the program. I’ll enter “r” and after Arduino receives my command “r”, the pin13 LED on the main board will blink and serial monitor will print “keyes”.

The program is as follows:

```c
char val;
int ledpin=13;

void setup()
{
    Serial.begin(9600);
    pinMode(ledpin,OUTPUT);
}

void loop()
{
    val=Serial.read();
    if(val=='r')
    {
        digitalWrite(ledpin,HIGH);
        delay(500);
        digitalWrite(ledpin,LOW);
        delay(500);
        Serial.println("keyes");
    }
}
```

**8.Schematic and connection diagram**

![](media/wps39.png)

![](media/wps40.png)

**9.Bluetooth smart car program**

Arduino Bluetooth remote control programmable smart car.

```c
//
#define E1  3    
#define E2  11   
#define M1  12           
#define M2  13          
int val;

void M_Control_IO_config(void)// initialization function of motor driver shield IO 
{
  pinMode(M1,OUTPUT); // 
  pinMode(M2,OUTPUT); // 
  pinMode(E1,OUTPUT); // 
  pinMode(E2,OUTPUT); //   
}

void advance(void)     // move forward
{
    digitalWrite(M1,LOW);    // right wheel moves forward
    digitalWrite(M2, LOW);  // left wheel moves forward
    analogWrite(E1,150);   
    analogWrite(E2, 150);
}

void turnR(void)        // turn right
{
   digitalWrite(M1,LOW);  // left wheel moves forward
   digitalWrite(M2,HIGH); // right wheel moves forward
   analogWrite(E1,150);   
   analogWrite(E2, 150);
}

void turnL(void)        // turn left 
{
   digitalWrite(M1,HIGH);   // left wheel moves backward
   digitalWrite(M2, LOW);   // right wheel moves forward
   analogWrite(E1,150);   
   analogWrite(E2, 150);
}  

void stopp(void)              // stop
{
    digitalWrite(M1,LOW);    
    digitalWrite(M2, LOW);  
    analogWrite(E1, 0);   
    analogWrite(E2, 0);  // both left and right wheel stop
}

void back(void)            // move backward
{
   digitalWrite(M1,HIGH);   // both left and right wheel move backward
   digitalWrite(M2, HIGH);  
   analogWrite(E1,150);   
   analogWrite(E2, 150);  
}

void setup() 
{ 
   Serial.begin(9600);
   M_Control_IO_config();        // initialization of motor driver shield IO
   stopp();
} 

void loop() 
{ 
    val=Serial.read(); 
    if(val=='U')
    	advance();
    if(val=='D')
    	back();
    if(val=='L')
    	turnL();
    if(val=='R')
    	turnR();
    if(val=='S')
    	stopp();
}
```

