# Access points

| Access point | Method | Input | Output | 
| ------ | ------ | ------ | ------ |
| /ReserveSeats | POST | {name,email,seats,screeningId} | Results |
| /AllScreenings | GET | - | List<screening> |
| /AllMovies | GET | - | List<movie> |
| /AllHalls | GET | - | List<hall> |
| /AllScreeningByMovie | POST | {movieId} | List<screening> |
| /HallByScreeningId | POST | {screeningId} | hall |
| /MovieByScreeningId | POST | {screeningId} | movie |
| /ScreeningById | POST | {screeningId} | screening |
| /MovieById| POST | {movieId} | movie  |  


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
| List<screening> | see database section|
| List<movie> | see database section|
| List<hall> | see database section|
| hall | see database section | 
| movie | see database section | 
| screening | see database section | 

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