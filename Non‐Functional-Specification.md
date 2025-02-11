# Description
![image8](https://github.com/user-attachments/assets/9c4c411f-f96e-4e7a-b8cc-33c596df6458)

IAQ agent and Lifebeing agent send 1 message every 2 seconds or 0.5 message per second
Power meter agent send 1 message every 5 second or 0.2 message per second
Overall the transaction would be 1.2 message sending through the broker and send to 2 subscriber being Supabase and Timescale data logger being 2.4 message in total.

![image9](https://github.com/user-attachments/assets/05f27dfd-ad09-46be-8865-ef2acb4c20b2)

In total this would result in ~144*2.4 = ~345.6 byte per second

![image10](https://github.com/user-attachments/assets/8d60b7b7-0496-4e40-97c4-380c1537d8ff)
CPU usage is at around ~11% and will fluctuate with starting up taking the most CPU. Container memory usage is at 822.96 MB. 

With host computer using 12th gen intel(r) core(tm) i3-12100f

# Constrain
The mock IoT data was done to mimic real sensor update time. With real sensor sending reading json message once every ~15 seconds, the mock IoT send data in once every 2 second instead but in a pre determined process (sensor send data in order from 1-20, and 21-40). All database and system are hosted in virtual docker container so the system will not be able to function across multiple device or network.
# Scalability
The application is created with scalability in mind and almost all module are packed into their own container that can be scale individually. If this system were to be use in real production settings the system should work as intended as long as the IoT agent is replaced with real IoT device correctly. The chatbot was created and bundle together with django backend api to reduced complexity and to not use an extra fastAPI endpoint.