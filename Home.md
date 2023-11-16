**1.Capture various Wi-Fi traffic as per the below instructions:**

**a. Open Wi-Fi (No Password) -Personal**

I was not able to capture the Open WiFi data as an Insider, and hence unable to answer the given questions.

**b. Wi-Fi with WPA2 –Personal (As an insider)**

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

Probe Request

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/e3b0ddac-4a74-4298-8b80-633cf0340db9)

Probe Response

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/e7336300-edf2-4a36-9837-0ff1ab3ee472)

Authentication Request

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/67c16442-b59f-4183-a355-f6ab43e08846)

Authentication Response

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/866e5022-9ad5-4567-82e5-f10724997e38)

Association Request

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/07165934-52eb-40e1-872b-20007c7252ab)

Association Response

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/f702bacf-980e-45c3-8bcf-b93fc9f825c2)

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

The below screenshot will give the information of 4 way handshake which has EAPOL protocol.

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/90c09716-baba-487a-9615-7238d85e9db0)

**c. Wi-Fi with WPA2 –Personal (As an outsider)**

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

As we are an outsider we will not be able to capture the handshake process.

c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

Beacon Frame

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/74ced52f-7702-4b3a-b3cd-f6e933f14d7c)

Probe Request

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/0cfea49d-8770-4de5-9757-34b69110e641)

Probe Response

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/ac32aa3a-3c69-4b8a-8042-82800564ce72)

Acknowledgement

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/1fe3d40b-c9f9-41d6-9d19-2fc2884887cf)

Client making HTTPS request using Web Browser

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/5c938583-2bb2-4255-8e7a-dc0ab9242fcb)


**d. Wi-Fi with WPA3 –Personal**

d. Analyse the difference between key exchanges in wpa2 and wpa3.

I was not able to capture the WPA3 WiFi data as an Insider.

Comparing with the WPA2 PCAP file, we could observe that instead of Beacon Frame, Probe Request, and Probe Response, in WPA3 there are Clear-to-Send, Request-to-Send, Acknowledgement, and Data involved in the 802.11 packets.

**e. Wi-Fi with WPA2 –Enterprise**

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

Beacon Frame

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/34759660-f5db-4624-a3f3-2ab3535eefc6)

Probe Request

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/e2517e49-d829-4878-9273-b849a6450a5c)


Probe Response

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/ad83924d-3697-4b37-aac0-94127c65843d)


Acknowledgement

![image](https://github.com/RagulKrishnan21/Wi-Fi-traffic-/assets/140303514/dafb8516-eb02-4f81-82e5-d60b4d8444ad)

Authentication



Request Identity


Response Identity






***

**2.Analyse the given parameters for each of the traffic files captured.**

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.


b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.
 

c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.


d. Analyse the difference between key exchanges in wpa2 and wpa3.


e. Capture other devices' traffic in open Wi-Fi and try to find its risks.
 

f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.

 
g. Add your further observations on the traffic that can lead to a leak of sensitive information from this captured traffic.


***

**3.Performwardriving using Wigile (Mobile application)and record your observations on various technical and sensitivedetails related to Wi-Fiwhich are available public.**