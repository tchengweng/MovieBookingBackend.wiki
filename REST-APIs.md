# Access points

| Access point | Method | Input |  
| ------ | ------ | ------ |
| /ReserveSeats | POST | name,email,seats,screeningId |
| /AllScreenings | GET | - |
| /AllScreeningByMovie | POST | movieId |
| /ScreeningById | POST | screeningId |
| /HallByScreeningId | POST | screeningId |
| /MovieByScreeningId | POST | screeningId |
| /AllMovies | GET | -|
| /AllHalls | GET | -|
| /MovieById| POST | movieId |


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