After looking for the best API framework with regards to lightweight in memory and high in throughput i came upon Light-4j Micro service chassis. Light-4J promises better throughput and lighter weight corresponding to memory and CPU. 

Following is the updated Micro-Service Architecture that will be used based on the Light-4J Chasis.

![Architecture-Image](https://user-images.githubusercontent.com/5641222/90849702-7d483700-e38d-11ea-9b49-e7bde4f8cacf.png)

please have a look at the following Light-4J documentation for us to decide to move from Springboot application to Light-4J

1. [Gateway-Architecture](https://www.networknt.com/architecture/gateway/)
1. [Why-Not-Spring](https://www.networknt.com/architecture/spring-is-bloated/)
1. [Light 4J Chasis](https://www.networknt.com/architecture/service-mesh-plus/)
1. [Light 4J Inbuilt Security](https://www.networknt.com/architecture/security/)

![Current-Architecture-View](https://user-images.githubusercontent.com/5641222/90923673-b45d2d80-e40b-11ea-826a-6ca80e8b0a32.png)

Following is the simple Architecture of the Sahaay Platform.

![Architecture-Image](https://user-images.githubusercontent.com/5641222/88141009-6b4d6a00-cc10-11ea-99f6-821b05ed56d5.png)

The API Gateway has the below capabilities along with a good resiliency.

![API Gateway Functionalities](https://user-images.githubusercontent.com/5641222/88141856-17dc1b80-cc12-11ea-84e2-e2939ebf0194.png)

Make the levels(Electoral ward,District,Taluk,State, Country) Hierarchy configurable. This will make the platform configurable to different countries.

The platform data design should also allow new configuration being added to the platform work without breaking any working of the current ones.

There should be a top level BDD suite to test the accommodation of Hierarchy as configurable levels.

Things to look for:
1. Strong Gateway
2. Automated Tests in every phases
3. Integrating the practice of Acceptance Test ==> integration tests ==> (Unit testing & Write Code)
4. A Good On-Boarding Wiki
5. Anybody can contribute towards tests. Contribution to tests earns Sahaay coins as well. People can write unit test, integrations tests, acceptance tests. It is developers responsibility to make sure that all these tests keep running in every build, in every code check-in. 
6. BDD Backend will have to Accommodate each new Backend system integration. i.e Initially the Backend BDD will just test the sahaay-backend system. Then once the Sahaay coins is ready then the BDD should accommodate the working of integration of these two system. There will also be a separate BDD repository to cover the working of Sahaay coins in isolation.

Acceptance Tests
1. https://www.youtube.com/watch?v=SBhgteA2szg
1. Loose coupling, Parallel run capable, create and destroy all the data in each run, start with injecting wrong configuration and checking weather the app runs properly.

Minimum Viable Product Evolution: (With the current contributors)
1. Phase 1 : Android App with Firebase as Backend along with the Acceptance tests for both Backend and android.
1. Phase 2 : Sahaay Backend.
1. Phase 3 : Sahaay Karma System. 
1. Phase 4 : Sahaay Coins System. 
1. Phase 5 : Sahaay Authentication.
1. Phase 6 : Sahaay Gateway.


Minimum Viable Product Evolution: (With the one dedicated android contributor and 2 dedicated Backend contributor)
1. Phase 1 : Android App with Sahaay Backend, Sahaay Authentication Service.
1. Phase 2 : Sahaay Karma System.
1. Phase 3 : Sahaay Coins System.
1. Phase 4 : Sahaay Gateway.