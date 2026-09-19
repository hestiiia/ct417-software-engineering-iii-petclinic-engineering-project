# Week 2 Inherited System Audit

## Baseline
- Repository: `ct417-software-engineering-iii-petclinic-engineering-project-hestiiia`
- Runtime: `Spring Boot 2.1.5 RELEASE`, `JDK 11`
- Build/test state: Project builds successfully. Tests run: 169, Failures: 0, Errors: 0, Skipped: 0

## Request traced
- Request: `GET /api/visits`
- Controller:`VisitRestController#getAllVisits()` &rarr; `src/main/java/org/springframework/samples/petclinic/rest/VisitRestController.java`
- Service contract: `ClinicService#findAllVisits()` &rarr; `src/main/java/org/springframework/samples/petclinic/service/ClinicService.java`
- Service implementation: `ClinicServiceImpl#findAllVisits()` &rarr;`src/main/java/org/springframework/samples/petclinic/service/ClinicServiceImpl.java`
- Repository: `VisitRepository#findAll()` &rarr; `src/main/java/org/springframework/samples/petclinic/repository/VisitRepository.java`

## Behavioural evidence
- Relevant test: `VisitRestControllerTests#testGetAllVisitsSuccess()` &rarr; `src/test/java/org/springframework/samples/petclinic/rest/VisitRestControllerTests.java`
- What this test supports: The test supports that an authenticated user with the `OWNER_ADMIN` role can send a `GET /api/visits/` request and receive a `200 OK` response containing a JSON collection of visits. It also verifies that the response contains the expected visit IDs and descriptions, including visit 2 (`"rabies shot"`) and visit 3 (`"neutered"`).
- What it does not establish: The test doesn't establish that the real `ClinicServiceImpl` or `VisitRepository` can retrieve visits from the database, because `clinicService.findAllVisits()` is mocked to return the predefined `visits` collection. It also only verifies the successful case and doesn't establish the behaviour when no visits are returned.

## Repository orientation
- Build definition: `pom.xml` (Maven) defines the Maven build, project dependencies and plugins.
- Runtime configuration: `application.properties` contains Spring Boot runtime configurations, including active profiles `hsqldb` and `spring-data-jpa`, port `9966`, and server context path `/petclinic/`.
- REST code: `src/main/java/org/springframework/samples/petclinic/rest` contains all REST controllers, serializers and deserializer classes.
- Tests: `src/test/java/org/springframework/samples/petclinic` contains all of the test classes for the repository.
- Inherited CI: `.travis.yml` contains the inherited legacy Travis CI configuration. The project also includes a GitHub Actions workflow at `.github/workflows/submit-checkpoint.yml`.

## Initial engineering observations
- Observation: The application follows a layered structure for the traced visit endpoint.
    - Evidence:`VisitRestController` calls `ClinicService#findAllVisits()`, which is implemented by `ClinicServiceImpl` and delegates to `VisitRepository`.
- Observation: The existing tests provide controller-level evidence but do not exercise the real service or repository for the traced endpoint.
    - Evidence: `testGetAllVisitsSuccess()` mocks `clinicService.findAllVisits()` to return the `visits` collection.
