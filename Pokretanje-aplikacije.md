IDE: Eclipse sa Spring tool suite
Database: MySQL
Spring: Spring Boot 2.4.0-SNAPSHOT
Java: 8
## BAZA
U folderu db nalazi se person.sql koju je potrebno importovati. Baza se zove "asynctask" i u okviru nje postoji tabela "person" koja ima 4 zapisa
podesavanje za samo bazu se nalazi u application.properties

spring.jpa.hibernate.ddl-auto=update
spring.datasource.url=jdbc:mysql://localhost:3306/asynctask
spring.datasource.username=root
spring.datasource.password=root

## ASYNC CALL
Async call se poziva na sledeci nacin: GET localhost:8080/api/asynchCall

https://postimg.cc/7fTmbpZy

## Dodavanje osoba

Dodavanje osoba se vrsi na sledeci nacin: POST localhost:8080/api/insertPersons

primer JSON fajla

[
    {
        "name": "pera",
        "lastName": "peric",
        "email": "p@p.com"
    },
    {
        "name": "marko",
        "lastName": "markovic",
        "email": "m@m.com"
    }
]
## Ucitavanje svih osoba iz baze

GET localhost:8080/api/allPerons

U body vraca JSON fajl

https://postimg.cc/xcCX9znk
