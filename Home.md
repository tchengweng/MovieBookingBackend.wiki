Welcome to the MovieBookingBackend wiki!

# Movie Booking Web Application (Backend)  
This movie booking application consists of two parts: frontend and backend.  
Frontend: https://github.com/tchengweng/MovieBookingFrontend  
Backend: https://github.com/tchengweng/MovieBookingBackend (This repo)  

Frontend is created using [React.js] and hosted on [Heroku].  
Backend is created using [Spring Boot], [MongoDB] and hosted on [Heroku].  

Web app can be accessed via the link below.  
https://movie-booking-frontend-cw.herokuapp.com  
(May take a while to load as Heroku goes to sleep when there is no access for 30 minutes.)  

  
# Installation
For local testing  
Intellij java ide(or others): https://www.jetbrains.com/idea/  
Maven: https://maven.apache.org/install.html  
  
# Backend Application
Spring Boot application developed using [IntelliJ IDEA].  
  
## Spring Boot
Spring Boot was chosen for its ease of use and setup process.  
Initial Spring Boot project was created using [Spring Initializr].  
  
### Spring Boot dependencies used
Project type: Maven
| Dependency | Uses |
| ------ | ------ |
| Spring Web | Build web, including RESTful, applications using Spring MVC. |
| Spring Data MongoDB | Store data in flexible, JSON-like documents |
| Java Mail Sender | Send email using Java Mail and Spring Framework's JavaMailSender. |
  
### MongoDB Database with Spring Boot  
MongoDB was selected as it allows easy conversion of MongoDB documents to Plain Old Java Objects in Spring Boot.  
The ease of use greatly reduces to work needed to set up the Java server and database.  
  
Each MongoDB document is recreate as an java class in Spring Boot.  
```sh
package com.movieBooking.backend.model;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;
  
@Document("Hall")
public class Hall {

    @Id
    private String id;
    
    private String name;
    private int seatCapacity;
    private int row;
    private int col;
    ...
}
```
  
Each MongoDB document has an accompanying MongoRepository class.  
MongoRepository supports basic queries such as findAll/findbyId.  
The functionality of the Hall MongoRepository can be extended if required.    

```sh
package com.movieBooking.backend.repository;

import com.movieBooking.backend.model.Hall;
import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.data.mongodb.repository.Query;

public interface HallRepository extends MongoRepository<Hall, String> {

    @Query("{name:'?0'}")
    Hall findItemByName(String name);
}
```

With the MongoDB document java object and MongoRepository, we can read and update the MongoDB database in the main application.  
Example
```sh
@Autowired
HallRepository hallRepo;

...
@EnableMongoRepositories
public class BackendApplication {

    public void foo() {
    List<Hall> halls = hallRepo.findAll();
    hallRepo.save(modifiedHall);
```

MongoDB object is stored in **model** folder.  
MongoRepository class/interface is stored in **repository** folder.  

### Spring Boot REST APIs
Creating REST APIs is straight forward.  
Create access point following the format shown below.  
```sh
@RequestMapping(
	value = "/ReserveSeats",
	method = RequestMethod.POST)
public ReturnPayload<Object> reserveSeatsPost(@RequestBody Map<String, Object> payload) {
```

```sh
@RequestMapping(
	value = "/AllScreenings",
	method = RequestMethod.GET)
public ReturnPayload<List<Screening>> allScreeningsGet() {
```

All return object is wrapped in ReturnPayload class for a consistent  Json response object.
```sh
public class ReturnPayload<T> {
    private String status;
    private T payload;
    ...
}
```
```sh
@RequestMapping(
	value = "/AllScreenings",
	method = RequestMethod.GET)
public ReturnPayload<List<Screening>> allScreeningsGet() {
    return new ReturnPayload<>("status msg",screenings);
```

All REST access points are created in BackendApplication.java.  

### Email Sender
Email is sent using JavaMailSender.  

```sh
@Autowired
JavaMailSender javaMailSender;

...
SimpleMailMessage msg = new SimpleMailMessage();
msg.setTo("Recipient");
msg.setSubject("Movie Reservation Details");
String body = "...";
msg.setText(body);
javaMailSender.send(msg);
```

# Account management
Email password and MongoDB Url is managed in Heroku - [Config Vars]  

Retrieved by Spring Boot in application.properties file.  
```sh
#MongoDB
spring.data.mongodb.uri=${MONGODB_URL}
spring.data.mongodb.database=${MONGODB_DATABASE}

#Gmail email sender
spring.mail.username=${GMAIL_SENDER_EMAIL}
spring.mail.password=${GMAIL_SENDER_PASSWORD}
```

# Heroku
The project is uploaded to Heroku via [Heroku Github integration].  


# Database Design  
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

[Web app]: <https://movie-booking-frontend-cw.herokuapp.com>
[Heroku]: <https://heroku.com/>
[React.js]: <https://reactjs.org/>
[Spring Boot]: <https://spring.io/>
[MongoDB]: <https://www.mongodb.com/>
[Spring Initializr]: <https://start.spring.io/>
[IntelliJ IDEA]: <https://www.jetbrains.com/idea/>
[Config Vars]:<https://devcenter.heroku.com/articles/config-vars>
[Heroku Github integration]:<https://devcenter.heroku.com/articles/github-integration>