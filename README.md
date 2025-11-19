//Türkçe

🚗 Ultrasonik Park Sensörü (Arduino Projesi)
Bu proje, HC-SR04 ultrasonik sensörü ve aktif buzzer kullanarak basit bir park sensörü sistemi oluşturmak için yapılmıştır. Sensör cisme yaklaşınca mesafe ölçülür ve buzzer uyarı verir.

📌 1. Projenin Amacı
Gerçek araç park sensörlerinin çalışma mantığını anlamak ve Arduino üzerinde temel bir mesafe algılama sistemi kurmak.

🧩 2. Kullanılan Malzemeler
Arduino UNO
HC-SR04 Ultrasonik Mesafe Sensörü
Aktif Buzzer
Breadboard
Jumper kablolar
Direnç

🧠 3. Projenin Çalışma Mantığı
HC-SR04 sensörü, önündeki cisme ait mesafeyi ölçmek için bir ultrasonik sinyal gönderir.
Arduino bu sinyalin gidip gelme süresini hesaplar.
Mesafe belirli bir seviyenin altına düştüğünde buzzer sesli uyarı verir.
Uzak mesafede ise buzzer kapalı kalır.
Bu yapı, gerçek araçlarda bulunan park sensörlerinin basitleştirilmiş bir versiyonudur.

📂 4. Kod Dosyası
Proje kodu, repo içindeki .ino dosyasında bulunmaktadır.
Mesafe ölçümü ve buzzer kontrolü basit mantık ifadeleriyle yapılmaktadır.

//English

🚗 Ultrasonic Parking Sensor (Arduino Project)
This project uses the HC-SR04 ultrasonic distance sensor and an active buzzer to create a simple parking sensor system. When an object gets closer, the sensor measures the distance and the buzzer provides an audible warning.

📌 1. Purpose of the Project
To understand the basic working principle of real vehicle parking sensors and to build a simple distance detection system using Arduino.

🧩 2. Components Used
Arduino UNO
HC-SR04 Ultrasonic Distance Sensor
Active Buzzer
Breadboard
Jumper wires
Resistor

🧠 3. How the Project Works
The HC-SR04 sensor sends an ultrasonic signal to detect the distance of an object in front of it.
Arduino measures the time it takes for the echo to return.
When the distance is below a certain threshold, the buzzer starts beeping.
If the object is far enough, the buzzer remains silent.
This is a simplified version of the parking sensor systems used in real vehicles.

📂 4. Code File
The project code is located in the .ino file inside this repository.
Distance measurement and buzzer control are implemented using simple conditional logic.
