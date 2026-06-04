
pom.xml
```xml
	<dependencies>
		<!-- Observability / Management Endpoints -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-actuator</artifactId>
		</dependency>

		<!-- API Documentation (Swagger UI / OpenAPI) -->
		<dependency>
			<groupId>org.springdoc</groupId>
			<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
			<version>2.6.0</version>
		</dependency>
	<dependencies>
	<profiles>
		<profile>
			<id>dev</id>
			<properties>
				<spring-boot.run.profiles>dev</spring-boot.run.profiles>
			</properties>
		</profile>
		<profile>
			<id>qa</id>
			<properties>
				<spring-boot.run.profiles>qa</spring-boot.run.profiles>
			</properties>
		</profile>
		<profile>
			<id>sit</id>
			<properties>
				<spring-boot.run.profiles>sit</spring-boot.run.profiles>
			</properties>
		</profile>
		<profile>
			<id>uat</id>
			<properties>
				<spring-boot.run.profiles>uat</spring-boot.run.profiles>
			</properties>
		</profile>
		<profile>
			<id>prod</id>
			<properties>
				<spring-boot.run.profiles>prod</spring-boot.run.profiles>
			</properties>
		</profile>
	</profiles>
```

**Enabled Swagger interactive mode in** `src/main/resources/application.yml`

 * Add Swagger annotations so sessionId is clearly shown/editable
 * Enable Swagger Try it out by default

```properties
springdoc.swagger-ui.tryItOutEnabled: true
springdoc.swagger-ui.display-request-duration: true
```

```
src/main/resources/
├── application.yml              # Base config (Swagger enabled)
├── application-dev.yml          # Dev profile (Swagger enabled)
├── application-qa.yml           # QA profile (Swagger enabled)
├── application-sit.yml          # SIT profile (Swagger enabled)
├── application-uat.yml          # UAT profile (Swagger disabled)
└── application-prod.yml         # Prod profile (Swagger disabled)
```

`application.yml` and for the profiles (dev, qa, sit)
```yml
springdoc:
  api-docs:
    enabled: true
  swagger-ui:
    enabled: true
    tryItOutEnabled: true
    display-request-duration: true
```

`application-prod.yml`
```yml
springdoc:
  api-docs:
    enabled: false
  swagger-ui:
    enabled: false
```
Run:
```
mvn spring-boot:run -Pdev      # Swagger ON
mvn spring-boot:run -Pprod     # Swagger OFF
```
**PaymentController**

```java
/**
 * REST API controller for Stripe payment operations.
 *
 * <p>Provides endpoints for creating checkout sessions and retrieving payment status.
 *
 * <p>Base path: {@code /api/v1/payment}
 *
 * <p>Stripe reference: https://stripe.com/docs/payments/checkout
 *
 * @author Yashwanth
 */
@RestController
@RequestMapping("/v1/payment")
@Validated
@CrossOrigin(origins = "*", maxAge = 3600)
public class PaymentController {

    private static final Logger logger = LoggerFactory.getLogger(PaymentController.class);

    @Autowired
    private PaymentService paymentService;

    /**
     * Creates a Stripe Checkout session for payment processing.
     *
     * <p>Accepts a booking request with customer, product, and payment details,
     * then initiates a Stripe Checkout session for payment capture.
     *
     * @param checkoutRequest {@link StripeCheckoutRequest} containing booking and payment metadata
     * @return {@link ResponseEntity} with session creation result
     *         - 201 CREATED on success with sessionId and checkout URL
     *         - 400 BAD REQUEST if validation fails
     *         - 500 INTERNAL SERVER ERROR on Stripe API failure
     */
    @PostMapping("/create-session")
    public ResponseEntity<?> createSession(@Valid @RequestBody StripeCheckoutRequest checkoutRequest) {
        try {
            logger.info("Creating Stripe checkout session for booking: {} | customer: {}",
                    checkoutRequest.getBookingId(),
                    checkoutRequest.getCustomer().getCustomerEmail());

            StripeCreateSessionResponse sessionResponse = paymentService.createCheckoutSession(checkoutRequest);

            return ResponseEntity.status(HttpStatus.CREATED).body(sessionResponse);

        } catch (IllegalArgumentException e) {
            logger.warn("Validation error creating checkout session: {}", e.getMessage());
            return ResponseEntity.badRequest()
                    .body(createErrorResponse("Validation error: " + e.getMessage()));

        } catch (Exception e) {
            logger.error("Error creating checkout session: ", e);
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                    .body(createErrorResponse("Failed to create checkout session: " + e.getMessage()));
        }
    }

    /**
     * Retrieves the current status of a Stripe Checkout session.
     *
     * <p>Queries Stripe for session details including payment status, customer information,
     * and amounts.
     *
     * @param sessionId Stripe Session ID (returned from session creation)
     * @return {@link ResponseEntity} with session status details
     *         - 200 OK with session metadata and status
     *         - 404 NOT FOUND if session does not exist
     *         - 500 INTERNAL SERVER ERROR on Stripe API failure
     */
    @GetMapping("/status/{sessionId}")
    @Operation(summary = "Get payment status by path parameter")
    public ResponseEntity<?> getPaymentStatus(
            @Parameter(description = "Stripe Checkout Session ID", required = true,
                    schema = @Schema(example = "cs_test_a1b2c3d4e5f6"))
            @PathVariable("sessionId") String sessionId) {
        return getPaymentStatusInternal(sessionId);
    }

    /**
     * Retrieves payment status using query parameter variant for Swagger Try-it-out.
     */
    @GetMapping("/status")
    @Operation(summary = "Get payment status by query parameter")
    public ResponseEntity<?> getPaymentStatusByQuery(
            @Parameter(description = "Stripe Checkout Session ID", required = true,
                    schema = @Schema(example = "cs_test_a1b2c3d4e5f6"))
            @RequestParam("sessionId") String sessionId) {
        return getPaymentStatusInternal(sessionId);
    }

    private ResponseEntity<?> getPaymentStatusInternal(String sessionId) {
        try {
            logger.info("Retrieving payment status for session: {}", sessionId);

            Map<String, Object> sessionStatus = paymentService.getSessionStatus(sessionId);

            Map<String, Object> response = new HashMap<>();
            response.put("success", true);
            response.put("message", "Payment status retrieved successfully");
            response.put("data", sessionStatus);

            return ResponseEntity.ok(response);

        } catch (RuntimeException e) {
            logger.warn("Session not found: {}", sessionId);
            return ResponseEntity.status(HttpStatus.NOT_FOUND)
                    .body(createErrorResponse("Payment session not found"));

        } catch (Exception e) {
            logger.error("Error retrieving payment status: ", e);
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                    .body(createErrorResponse("Failed to retrieve payment status: " + e.getMessage()));
        }
    }

    /**
     * Invalidates (expires) an active Stripe Checkout session.
     *
     * <p>Calls the Stripe expire API to immediately terminate the session,
     * preventing the customer from completing the payment.
     * A {@code checkout.session.expired} webhook event will be triggered afterward.
     *
     * @param sessionId Stripe Session ID to invalidate
     * @return {@link ResponseEntity} with invalidation result
     *         - 200 OK with session ID and updated status on success
     *         - 400 BAD REQUEST if sessionId is missing or blank
     *         - 404 NOT FOUND if session does not exist in Stripe
     *         - 500 INTERNAL SERVER ERROR on Stripe API failure
     */
    @GetMapping("/invalidate/{sessionId}")
    @Operation(summary = "Invalidate session by path parameter")
    public ResponseEntity<?> invalidateSession(
            @Parameter(description = "Stripe Checkout Session ID to invalidate", required = true,
                    schema = @Schema(example = "cs_test_a1b2c3d4e5f6"))
            @PathVariable("sessionId") String sessionId) {
        return invalidateSessionInternal(sessionId);
    }

    /**
     * Invalidates session using query parameter variant for Swagger Try-it-out.
     */
    @GetMapping("/invalidate")
    @Operation(summary = "Invalidate session by query parameter")
    public ResponseEntity<?> invalidateSessionByQuery(
            @Parameter(description = "Stripe Checkout Session ID to invalidate", required = true,
                    schema = @Schema(example = "cs_test_a1b2c3d4e5f6"))
            @RequestParam("sessionId") String sessionId) {
        return invalidateSessionInternal(sessionId);
    }

    private ResponseEntity<?> invalidateSessionInternal(String sessionId) {
        try {
            logger.info("Invalidating Stripe checkout session: {}", sessionId);

            Map<String, Object> result = paymentService.invalidateSession(sessionId);

            Map<String, Object> response = new HashMap<>();
            response.put("success", true);
            response.put("message", "Session invalidated successfully.");
            response.put("data", result);

            return ResponseEntity.ok(response);

        } catch (IllegalArgumentException e) {
            logger.warn("Validation error invalidating session: {}", e.getMessage());
            return ResponseEntity.badRequest()
                    .body(createErrorResponse("Validation error: " + e.getMessage()));

        } catch (RuntimeException e) {
            if (e.getMessage() != null && e.getMessage().contains("not found")) {
                logger.warn("Session not found for invalidation: {}", sessionId);
                return ResponseEntity.status(HttpStatus.NOT_FOUND)
                        .body(createErrorResponse("Session not found: " + sessionId));
            }
            logger.error("Error invalidating session: ", e);
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                    .body(createErrorResponse("Failed to invalidate session: " + e.getMessage()));

        } catch (Exception e) {
            logger.error("Unexpected error invalidating session: ", e);
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                    .body(createErrorResponse("Failed to invalidate session: " + e.getMessage()));
        }
    }

    /**
     * Helper method to construct error response objects.
     *
     * @param message Error message
     * @return error response map
     */
    private Map<String, Object> createErrorResponse(String message) {
        Map<String, Object> response = new HashMap<>();
        response.put("success", false);
        response.put("error", message);
        return response;
    }
}
```