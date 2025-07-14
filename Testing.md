Has your code been tested? How?

# Frontend Testing:

![image](https://github.com/user-attachments/assets/a004649c-95af-4070-992f-e2586cef2afe)

The frontend has been thoroughly tested using unit tests, integration tests, and custom hooks testing written with Vitest, React Testing Library, and axios-mock-adapter. We focused on testing both core functionalities across files and UI pages (e.g. Home, Login, Interview Session, etc). All services and hooks were tested with mocked API responses to simulate success and failure scenarios. Components were tested for correct rendering, state transitions, and user interaction flows. We aimed for a minimum of 80% code coverage, which is a widely accepted threshold in industry projects, and met this goal with 80% or above overall coverage across statements, branches, functions, and lines.

# Backend Testing:

### Overall
<img width="1096" alt="image" src="https://github.com/user-attachments/assets/e785b58d-2db1-4c05-a275-bb4579691eeb" />

### Service Package
<img width="1002" alt="image" src="https://github.com/user-attachments/assets/26d2b2c3-64be-4f3e-be11-bdc0652bff78" />

### Controller Package
<img width="977" alt="image" src="https://github.com/user-attachments/assets/aa4601be-1c27-43cc-9368-f8c3318ba6e5" />

### Utility Package
<img width="1004" alt="image" src="https://github.com/user-attachments/assets/f61966ee-88cf-47f8-87e5-e4127a55122a" />

The backend has been thoroughly tested using a combination of unit and integration tests written with JUnit 5, Mockito, and Spring Boot's @WebMvcTest and @SpringBootTest frameworks. We focused on controller-level and service-layer testing, mocking dependencies and verifying REST endpoint responses under success and failure scenarios. As shown, we achieved 91% overall instruction coverage. Key services like JwtService, ChatService, and OAuthUserProcessor hit 96–100% coverage, while utilities like ApiResponseBuilder and TokenUtils also maintained 95%+ coverage. Even controllers tests achieved up to 81% instruction coverage.
