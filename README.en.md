# Hotel Booking for WeChat · Local demo

[Project overview and screenshots](README.md) · [Check the API](#check-the-api) · [Demo limitations](#demo-limitations)

This walkthrough sets up one hotel, one room, and two nights of inventory. You can book the room and cancel the reservation without a live AI key.

## 1. Build the backend

Install JDK 17, set `JAVA_HOME` to that JDK, and start MySQL 8. The project includes the Maven Wrapper. If you already built the JAR from the [overview](README.md#run-locally), continue to step 2.

```sh
git clone https://github.com/chy663/project.git
cd project/backend
sh ./mvnw -Dmaven.test.skip=true package
```

In Windows PowerShell, replace the last command with `.\mvnw.cmd "-Dmaven.test.skip=true" package`. The output is `target/hotel-booking-0.0.1-SNAPSHOT.jar`.

## 2. Start an isolated instance

Create an empty database in a local MySQL instance. Give a local development user permission to create and update tables in this database only.

```sql
CREATE DATABASE hotel_demo CHARACTER SET utf8mb4;
```

Save the following as `hotel-demo.properties` **beside the cloned project directory**, outside the repository. Replace the two database placeholders with your local credentials. Leave both AI values as dummy strings for the booking demo.

```properties
server.address=127.0.0.1
server.port=8089
spring.main.allow-bean-definition-overriding=true
spring.datasource.url=jdbc:mysql://localhost:3306/hotel_demo
spring.datasource.username=YOUR_LOCAL_DB_USER
spring.datasource.password=YOUR_LOCAL_DB_PASSWORD
spring.jpa.hibernate.ddl-auto=update
spring.ai.openai.api-key=demo-only
spring.ai.openai.chat.options.model=demo-only
```

From `project/backend`, run the JAR with the external file in place of the packaged configuration.

```sh
java -jar target/hotel-booking-0.0.1-SNAPSHOT.jar --spring.config.location=file:../../hotel-demo.properties
```

Wait for the application to start. Hibernate creates the tables from the [current entities](backend/src/main/java/com/Stephen/hotel_booking/entity). Skip the old SQL dumps. They contain table resets and predate the nightly inventory model.

### Using the default configuration from an IDE

The demo above uses its own settings. For a regular IDE or JAR launch with the default `hotel_db` database, the backend reads `HOTEL_DB_PASSWORD` and `HOTEL_DOUBAO_API_KEY` from the environment or from a local file in your home directory.

| Platform | Private settings file |
| --- | --- |
| Windows | `%USERPROFILE%\.config\chy663-hotel-booking\secrets.properties` |
| macOS / Linux | `~/.config/chy663-hotel-booking/secrets.properties` |

Use the following keys in that file. Replace the sample values locally. Environment variables take precedence, so you can also supply both settings without creating a file.

```properties
HOTEL_DB_PASSWORD=YOUR_LOCAL_DB_PASSWORD
HOTEL_DOUBAO_API_KEY=YOUR_DOUBAO_API_KEY
```

Keep the file outside the repository and outside `src/main/resources`. Restart the backend after changing the values. The separate `--spring.config.location` demo command above uses only the demo file.

## 3. Add a sample stay

Schedule the walkthrough outside **14:00–14:59** server time to avoid the [inventory reset](#demo-limitations).

Run this script **once** in the fresh database, after the tables exist. Use the same MySQL session for the entire block so the generated IDs carry over. The two dates are relative to the database server's current date.

```sql
USE hotel_demo;

INSERT INTO hotel
    (name, address, description, capacity, max_capacity, star_rating, tags)
VALUES
    ('InterContinental Grand', 'Beijing CBD', 'Quiet rooms with fast internet and a gym.',
     '2 Persons', 2, 5, 'quietenvironment,high-speedinternet,gym');
SET @hotel_id = LAST_INSERT_ID();

INSERT INTO room
    (hotel_id, hotel_name, room_type, price, is_available, max_people, total_inventory)
VALUES
    (@hotel_id, 'InterContinental Grand', 'Executive King Suite', 450, TRUE, 2, 1);
SET @room_id = LAST_INSERT_ID();

INSERT INTO room_inventory (room_id, inventory_date, remaining_inventory)
VALUES
    (@room_id, CURDATE() + INTERVAL 1 DAY, 1),
    (@room_id, CURDATE() + INTERVAL 2 DAY, 1);
```

The sample uses names recognized by the client's bundled hotel and room photos. The screenshots in the [overview](README.md) show a larger catalog.

## 4. Open the Mini Program

1. Import [`frontend/p/`](frontend/p) into HBuilderX as a uni-app project. Use your own WeChat Mini Program AppID under `mp-weixin` in `manifest.json`.
2. Build for **WeChat Mini Program**. Open the generated `frontend/p/unpackage/dist/dev/mp-weixin/` directory in WeChat DevTools if it does not open automatically.
3. Use the desktop simulator on the same computer as the API. The Vue pages call `http://localhost:8089`. Edit the [source pages](frontend/p/pages) and rebuild when making changes.
4. Register a test account and sign in. On **Home**, leave the search text empty and choose tomorrow as check-in and three days from today as check-out.
5. Open **InterContinental Grand**, choose **Executive King Suite**, and select **Book Now**. Enter fictional guest details and choose **Pay & Book**.
6. In **Order → Paid**, choose **Cancel**. The order moves to **Cancelled** and both nights become available again.

## Check the API

With the server running, this request should return the sample hotel and its room.

```sh
curl "http://localhost:8089/api/hotels"
```

Run the following query before booking, after booking, and after cancelling. Each night's `remaining_inventory` should go from **1 → 0 → 1** across the full demo.

```sql
SELECT room_id, inventory_date, remaining_inventory
FROM hotel_demo.room_inventory
WHERE inventory_date IN (CURDATE() + INTERVAL 1 DAY, CURDATE() + INTERVAL 2 DAY)
ORDER BY room_id, inventory_date;
```

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/hotels?startDate=YYYY-MM-DD&endDate=YYYY-MM-DD` | Filter hotels by dates |
| GET | `/api/rooms/hotel/{hotelId}` | List a hotel's room types |
| POST | `/api/orders` | Create an order and adjust inventory |
| POST | `/api/orders/{id}/cancel` | Cancel and return inventory |
| POST | `/api/orders/{id}/complete` | Mark the guest as checked in |
| PUT | `/api/rooms/{id}` | Update the nightly price and maximum occupancy |

### Optional AI search

To try natural-language search, set `spring.ai.openai.api-key` and `spring.ai.openai.chat.options.model` in the **external** properties file to your own Doubao API key and model endpoint ID, then restart the server. The [Doubao client](backend/src/main/java/com/Stephen/hotel_booking/service/DoubaoService.java) sends the query to the external provider. Use non-sensitive text. Provider charges may apply.

```sh
curl -G "http://localhost:8089/api/hotels/ai-search" --data-urlencode "query=A quiet hotel with a gym"
```

The sample hotel already has tags. The response includes a `searchScore` for each match. Search ranks preferences separately from date availability. Booking still requires an inventory row for every night.

## Demo limitations

- **Local use only.** The current API permits requests without enforcing user roles. Payments are simulated.
- **Inventory reset.** The [demo scheduler](backend/src/main/java/com/Stephen/hotel_booking/service/InventoryScheduler.java) repeatedly resets room stock to one during the 14:00–14:59 server-time window. Run the booking walkthrough outside that hour.
- **Travel guide.** The client and service include guide generation, but the order controller does not expose the route the client calls.
- **Tests.** [AiTest](backend/src/test/java/com/Stephen/hotel_booking/AiTest.java) references a removed method. The build command above skips test compilation and execution.
