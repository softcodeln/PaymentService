# Payment Service

A **Spring Boot** microservice for handling payments with the **Razorpay** payment gateway.

> 🚧 **Status: early setup.** The project skeleton and the Razorpay Java SDK are in place. The payment features are not built yet.

---

## ⚙️ Tech Stack

- Java 21
- Spring Boot 4.0.3
- [Razorpay Java SDK](https://github.com/razorpay/razorpay-java) 1.4.8
- Lombok
- Spring Boot DevTools and Configuration Processor
- Maven (the Maven wrapper is included)

---

## 📂 Project Structure

```
PaymentService/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/example/paymentservice/
    │   │   └── PaymentServiceApplication.java
    │   └── resources/application.yaml
    └── test/java/com/example/paymentservice/
        └── PaymentServiceApplicationTests.java
```

---

## 🗺️ Planned Features

- [ ] Generate payment links through Razorpay for an order
- [ ] Handle Razorpay webhooks to update payment status
- [ ] A REST API for other services, such as an order service
- [ ] A payment gateway abstraction (Strategy/Adapter), so other gateways like Stripe can be added
- [ ] Register with the [Eureka server](https://github.com/softcodeln/EurekaServerApplication) for service discovery

---

## 🚀 Running Locally

**Prerequisites:** JDK 21

```bash
./mvnw spring-boot:run
```

When the Razorpay integration is added, keep the API keys out of source control and pass them in as environment variables, for example:

```bash
export RAZORPAY_KEY_ID=rzp_test_xxxxxxxx
export RAZORPAY_KEY_SECRET=xxxxxxxx
```

### Tests
```bash
./mvnw test
```
