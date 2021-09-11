# Access points

| Access point | Method | Input | Output | 
| ------ | ------ | ------ | ------ |
| /ReserveSeats | POST | {name,email,seats,screeningId} | Results |
| /AllScreenings | GET | - | List of Screenings|
| /AllMovies | GET | - | List of Movies |
| /AllHalls | GET | - | List of Halls |
| /AllScreeningByMovie | POST | {movieId} | List of Screenings|
| /HallByScreeningId | POST | {screeningId} | Hall |
| /MovieByScreeningId | POST | {screeningId} | Movie |
| /ScreeningById | POST | {screeningId} | Screening |
| /MovieById| POST | {movieId} | Movie  |  


Input Data types  

| Data Name | Data Type |
| ------ | ------ |
| name | String |
| email | String |
| movieId | String |
| screeningId | String |
| seats | int[] |  

Output Data types   

| Data Name | Data Type |
| ------ | ------ |
| Results | String |
| Hall | see database section | 
| Movie | see database section | 
| Screening | see database section | 




Response Object  
```sh
{
status:"status msg",
payload: T
}
```

# Database design
```sh
Hall
{
    String id;
    String name;
    int seatCapacity;
    int row;
    int col;
}

Movie
{
    String id;
    String name;
    String description;
    String imageUrl;
    int length;
}

Screening
{
    String id;
    String movieId;
    Date startTime;
    Date endTime;
    String hallId;
    SeatStatus[] seatStatus;
}

Reservation
{
    String id;
    String screeningId;
    String name;
    String email;
    int[] seats;
}
```