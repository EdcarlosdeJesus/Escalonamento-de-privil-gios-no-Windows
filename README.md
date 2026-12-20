# Capturing Network Data

## :beginner: INTRODUCTION
In this step, we will use Wireshark, a network protocol analyzer—an application that captures packets from a network connection.

Wireshark acts as a network sniffer, reading data packets that traverse the network within the TCP/IP (Transmission Control Protocol/Internet Protocol) stack.

### Tools :hammer_and_wrench:

- Kali Linux :desktop_computer:
- Wireshark :shark:
- DVWA :warning:


### :arrow_right: Getting Started

- Accessing Kali, DVWA, and Wireshark

![image](https://github.com/user-attachments/assets/70ae99ea-481a-48f2-b4cf-228c37803a92)




---

The command ```http.request.method=="POST"``` is used as a display filter to isolate and view only ```HTTP``` request packets of the ```POST``` type.

This specific filter narrows down network packets to show only those that utilize the ```HTTP POST``` method.

The ```POST``` method is commonly used to send form data—such as login credentials or file uploads—in an unencrypted format, as shown in the image below.

![image](https://github.com/user-attachments/assets/578237ed-0667-4201-a852-6cfb6a06dcd4)


---

We can also use the target's IP address to filter and analyze the packets.

![image](https://github.com/user-attachments/assets/5bc0c2b9-09b9-4736-a29c-dd60b13f1491)
