# Excercises for Week 34

#### Questions
1. How far you got with a solution
2. Where the solution to each exercise can be found in your commit
3. Which of the weekly learnings goals were covered by your solution

### Overall comments:

Pretty satisfied with the outcome. I learned quite a lot of new stuff, and even learned more about old stuff. I learned how to proplery use equals() to do proper JUnit testing.


## Monday 19th (Set up):
Exercises:  
* [DeveloperSetup](https://docs.google.com/document/d/1rZcZK6Tlhh7NFCG0aZcebr0QID_iBKjawoZ9Crccq6A/edit)
* [DigitalOceanSetup](https://docs.google.com/document/d/1POXowHvFNSTL6C-QOlivkSnL_iF1ogsLGFRTckbBdt8/edit)

1. I think I finished it all. (Except for week 2 stuff, obviously)
2. As follows:
    - Domain: http://www.runivn.dk  
    - Droplet: http://206.189.51.57:8080/
3. As follows:  
- [x] Understand the fundamental benefits in having the same set up locally for all developers, as on the production server
- [x] Start a local Virtual Ubuntu 18.04 Server using Vagrant
- [x] SSH into a local Virtual Ubuntu 18.04 server, started by Vagrant and Virtual Box
- [x] Connect to a MySQL server running on a local Virtual Ubuntu 18.04 server, started by Vagrant and Virtual Box


## Tuesday 20th
Exercises:  
* [Plain JPA and Facades](https://docs.google.com/document/d/1Uib8GtBXmQZJ9x5tqXXHt1UYkkRPo9zKwugWa87bzUI/edit#)
* [Day 2 JPA intro](https://docs.google.com/document/d/1JVXSMz_pw-Fnsid6Eihpam8P2eMd9phqwTQOFRzvrug/edit)

1. I think I finished it all.
2. As follows:
    - [Plain-JPA-And-Facades-With-NetBeans](/https://github.com/Runi-VN/3rdsemester/tree/master/Week34/20-tuesday/Plain-JPA-And-Facades-With-NetBeans)
    - [Point](https://github.com/Runi-VN/3rdsemester/tree/master/Week34/20-tuesday/point) (Intro pt. 1)
    - [Ex-2](https://github.com/Runi-VN/3rdsemester/tree/master/Week34/20-tuesday/ex-2) (Intro pt. 2)

3. As follows:  
- [x] Redegøre for ORM frameworks generelt og deres pros/cons
- [x] Redegøre for forskellen mellem JPA og andre persistensmetoder
- [x] Redegøre for de mest brugte klasser og metoder i JPA
- [x] Oprette et basalt Java projekt med JPA og benytte annoteringer til at persistere entiteter i database
- [x] Redegøre for og demonstrere brug af begreber som EntityManager, EntityManagerFactory samt Persistence.xml
- [ ] Demonstrere Insert og Select
    - We have not had any exercises using **INSERT**. (Although we used *PERSIST*)

`Plain-JPA-And-Facades-With-NetBeans` was made in class and therefore does not have all the tasks listed in the document, nor does it appear to be about *book entities*; we were allowed to skip these and continue with the daily exercise.  
`Ex-2` contains my changes until the exercise ended; for your sake, read wednesdays `ex-2_rest` which is basically the same, just with REST, JPA, JUnit etc added.

## Wednesday 21st
Exercises:  
* [Day 3 REST intro](https://docs.google.com/document/d/1gdtrSIb_RiEE3qv5hPwrzBrNaowHA-MPFXR8LP9CKJk/edit)

1. I think I finished it all.
2. As follows:
    - [Rest1](https://github.com/Runi-VN/3rdsemester/tree/master/Week34/21-wednesday/rest1)
    - [Ex-2_rest](https://github.com/Runi-VN/3rdsemester/tree/master/Week34/21-wednesday/ex-2_rest)
3. As follows:
- [x] Redegøre for begrebet Restfull webservices
- [x] Redegøre for konventioner ved opbygning af REST api'er
- [x] Oprette et Java projekt med REST endpoints
- [x] Implementere kode indeholdende de mest grundlæggende REST annotationer (GET kun)
- [x] Håndtere parametre i REST endpoints i egne kodeeksempler
- [x] Redegøre for, og demonstrere det udleverede start project til brug for JPA/REST-projekter

## Thursday 22nd 
Exercises:  
* [Day-4-JPA_REST_JSON](https://docs.google.com/document/d/1c4uti7oLiipp1Sdny9Rwc1aOStfn9aasmWhhhzuTQS8/edit) 

1. I think I finished it all.
2. As follows:
    -  [Day-4-JPA_REST_JSON](https://github.com/Runi-VN/3rdsemester/tree/master/Week34/22-thursday/Day-4-JPA_REST_JSON)
    - Deployment: http://206.189.51.57:8080/thursday/
      - `/api/employee/populate`: http://206.189.51.57:8080/thursday/api/employee/populate (populates the DB)
      - `/api/employee/all`: http://206.189.51.57:8080/thursday/api/employee/all
      - `/api/employee/{id}`: http://206.189.51.57:8080/thursday/api/employee/4
      - `/api/employee/highestpaid`: http://206.189.51.57:8080/thursday/api/employee/highestpaid
      - `/api/employee/name/{name}`: http://206.189.51.57:8080/thursday/api/employee/name/Bo%20bosen
3. As follows:
- [x] Designe simple GET-endpoints med brug af en underliggende database tilgået via JPA
- [x] Kunne redegøre for nødvendigheden af i brug af JSON
- [x] Kunne redegøre for korrekt JSON syntaks
- [x] Kunne redegøre for Data Tranfer Objects (DTO's) og serialisering mellem Java objekter og JSON
- [x] Kunne konvertere frem og tilbage mellem Java objekter og JSON i egen kode

## Friday 23rd 
Exercises:  
* [JPA, REST and DTO](https://docs.google.com/document/d/1HdHiORGNyteRpn7MoOixowxL10LQuUHt9XxAKtL9r0o/edit)

1. I think I finished it all. 
2. As follows:
    - [fridaysp1](https://github.com/Runi-VN/3rdsemester/tree/master/Week34/23-friday/fridaysp1)
    - Deployment: http://206.189.51.57:8080/friday/
      - `/api/bankcustomer/populate`: http://206.189.51.57:8080/friday/api/bankcustomer/populate (populates the DB)
      - `/api/bankcustomer/{id}`: http://206.189.51.57:8080/friday/api/bankcustomer/1
      - `/api/bankcustomer/all`: http://206.189.51.57:8080/friday/api/bankcustomer/all
3. As follows:
- [x] Nothing.