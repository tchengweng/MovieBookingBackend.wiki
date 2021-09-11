# Access points

| Access point | Method | Input | Output | 
| ------ | ------ | ------ | ------ |
| /ReserveSeats | POST | {name,email,seats,screeningId} | Results |
| /AllScreenings | GET | - | screenings |
| /AllMovies | GET | - | movies |
| /AllHalls | GET | - | halls |
| /AllScreeningByMovie | POST | {movieId} | screenings  |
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
| hall | see database section | 
| movie | see database section | 
| screening | see database section | 
| halls | list of halls |
| movies | list of movies |
| screenings | list of screenings |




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