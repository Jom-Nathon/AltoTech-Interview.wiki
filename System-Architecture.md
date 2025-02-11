
![image](https://github.com/user-attachments/assets/9cd40202-e72c-426b-8132-625dccf46cf4)

# IoT
Using Python script to create mock iot sensor reading. There are total of 46 sensors with 20 being iaq and 20 being life being and last 6 being power meter.
# Database
Using TimescaleDB for historical sensor reading data.
Supabase for latest sensor reading data.
Postgresql for relational data.
# Backend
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
Using React and vite to create frontend to host result from chat/ endpoint and show it in a simple chatbot format.





