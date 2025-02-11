# IoT
Using Python script to create mock iot sensor reading. There are total of 46 sensors with 20 being iaq and 20 being life being and last 6 being power meter. The IoT agent is separated into 2 discrete container each passively send in message through rabbitMQ broker. 

The data each sensor send in being in format below 

Example
* IAQ: {"device_id": 3, "datetime": "2025-02-11 04:58:12.995699", "temperature": 28.4, "humidity": 21.6, "co2": 1112.4}
> IAQ: {string, datetime, string, string, string}
* LifeBeing: {"device_id": 38, "datetime": "2025-02-11 04:59:41.847612", "online_status": "offline", "sensitivity": 1355.5, "presence_state": "occupied"}
> LifeBeing: {string, datetime, string, string, string}
* Powermeter: {"datetime": "2025-02-11 05:00:04.615407", "power_kw_power_meter_1": 2.8, "power_kw_power_meter_2": 16.8, "power_kw_power_meter_3": 0.7, "power_kw_power_meter_4": 1.3, "power_kw_power_meter_5": 3.8, "power_kw_power_meter_6": 17.0}
> Powermeter: {datetime, string, string, string, string, string, string}

All 3 IoT agents will be sending message through RabbitMQ broker using fanout methods for PUB/SUB.

The subscriber will be datalogger for Supabase and Timescale respectively. They will receive data from the RabbitMQ event bus and send it to each database.

![image11](https://github.com/user-attachments/assets/3a395c30-80d3-4c92-b746-709b7c3297c6)


All IoT system will be using python logging for log storage and debugging. The log are set to be shown inside of docker container also. 

# Database

![image12](https://github.com/user-attachments/assets/587832b8-c9df-4466-a13b-1e0962ad8fc9)

Using TimescaleDB for historical sensor reading data.

* Host: timescaledb

* user: postgres

* password: jommy348

Supabase for latest sensor reading data.

* Host: supabase

* user: postgres

* password: jommy348

Postgresql for relational data.

* Host: postgres

* user: postgres

* password: jommy348

# Backend
![image13](https://github.com/user-attachments/assets/c28920f7-5177-4707-8853-e054d45c94fc)

Using Django/Python to create a backend connection. There are total of 8 endpoints.
* hotels/  -> get all hotel list inside DB
* hotels/<str:hotel_id>/floors/  -> get all floors list from hotel id
* floors/<str:floor_id>/rooms/  -> get all rooms list from floor id
* rooms/<str:room_id>/data/  -> get room sensor reading data from supabase using room id
* rooms/<str:room_id>/data/iaq  -> get room just iaq sensor reading data from supabase using room id
* rooms/<str:room_id>/data/lifebeing  -> get room just lifebeing sensor reading data from supabase using room id
* hotels/<str:hotel_id>/energy_summary/  -> get hotel energy usage summary
> energy summary url need to contain the following parameters [resolution] and following parameters is optional [subsystem],[start_date],[end_date]
* chat/  -> Post user message to ai agent and receive answer from the agent to send back to frontend.
# Chat Bot Agent
Using Pydantic AI with Claude Anthropic 3.5 to create a powerful chat bot agent that understand open ended task and can pull data from DB/backend endpoint accurately. Using RAG method and tools calling usage as follows.
* get_all_hotels  -> look through postgres database and return all hotels
* get_floors  -> look through postgres database and return all floors
* get_rooms  -> look through postgres database and return all rooms
* get_current_sensor_data  -> call from rooms/<str:room_id>/data/ endpoint
* get_historical_sensor_data  -> query summarized sensor data from timescaleDB with time bucket functionality
* get_powermeter_from_hotel  -> call from hotels/<str:hotel_id>/energy_summary/ endpoint and add to url according to user prompt
# Frontend

![image14](https://github.com/user-attachments/assets/de01fa3f-5d7b-4dea-aa56-72ecf6132e72)

Using React and vite to create frontend to host result from chat/ endpoint and show it in a simple chatbot format. Also using TailwindCSS and Lucide icon.





