3D MODEL
SPRING     ![](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(35).png?raw=true)
![VENDING MACHINE](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(33).png?raw=true)
![DC MOTOR](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(34).png)
![STORAGE](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(36).png)
STORAGE FLOW CHART-
![](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(38).png)
INPUT-
dispensing unit
![](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(46).png?raw=true)
user input
![](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(45).png?raw=true)
Bill of materials
![](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(39).png)
CIRCUIT DIAGRAM-
dispensing system
![](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/Screenshot_20191209-104348_2.png)
user input
![](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/screenshot45.png?raw=true)
whole system
![](https://github.com/B-division-2019-2020-odd/Repo-10/blob/master/screenshot46.png)
program of system

int value;
void setup() {
  // put your setup code here, to run once:
  pinMode(1,OUTPUT);
  pinMode(2,OUTPUT);
   pinMode(3,OUTPUT);
  pinMode(4,OUTPUT);
   pinMode(5,OUTPUT);
  pinMode(6,OUTPUT);
pinMode(22,INPUT);
pinMode(26,INPUT);
pinMode(24,INPUT);

Serial.begin(9600);
}
 
void loop() {
  // put your main code here, to run repeatedly:

if(digitalRead(22)==0)
{
  digitalWrite(1,HIGH);
  digitalWrite(2,LOW);
    delay(1000);
    digitalWrite(1,HIGH);
  digitalWrite(2,HIGH);
    delay(1000);
  
}
if(digitalRead(26)==0)
{
   
  digitalWrite(3,HIGH);
  digitalWrite(4,LOW);
   delay(1000);
   digitalWrite(3,HIGH);
  digitalWrite(4,HIGH);
   delay(1000);
    
}
if(digitalRead(24)==0)
{
  digitalWrite(5,HIGH);
  digitalWrite(6,LOW);
  delay(1000);
  digitalWrite(5,HIGH);
  digitalWrite(6,HIGH);
  delay(1000);
   
}
else
{
    digitalWrite(1,HIGH);
    digitalWrite(2,HIGH);
    digitalWrite(3,HIGH);
    digitalWrite(4,HIGH);
    digitalWrite(5,HIGH);
    digitalWrite(6,HIGH);
  
}

}


