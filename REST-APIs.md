# Access points

| Access point | Method | Input |  
| ------ | ------ | ------ |
| /ReserveSeats | POST | name,email,seats,screeningId |
| /AllScreenings | GET | - |
| /AllMovies | GET | -|
| /AllHalls | GET | -|
| /AllScreeningByMovie | POST | movieId |
| /HallByScreeningId | POST | screeningId |
| /MovieByScreeningId | POST | screeningId |
| /ScreeningById | POST | screeningId |
| /MovieById| POST | movieId |  


Input Data types  

| Data Name | Data Type |
| ------ | ------ |
| name | String |
| email | String |
| movieId | String |
| screeningId | String |
| seats | int[] |  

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