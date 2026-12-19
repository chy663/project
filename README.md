# Hotel Booking for WeChat

A WeChat Mini Program that lets guests describe the stay they want, compare rooms, and book by date. Hotel managers can update nightly rates and occupancy limits in a separate admin view.

**Vue 3 · uni-app · Java 17 · Spring Boot 3.2.5 · Spring Data JPA · MySQL 8 · Doubao**

[Run the demo](README.en.md) · [Search and booking logic](#how-it-works) · [API examples](README.en.md#check-the-api)

| Find a hotel | Compare rooms | View amenities and reviews |
|:---:|:---:|:---:|
| <img src="docs/screenshots/home.jpg" width="245" alt="Hotel search with an AI Search field, date filters, guest count and nightly price ranges"> | <img src="docs/screenshots/hotel.jpg" width="245" alt="Hotel description and two room types with prices, favorite buttons and booking controls"> | <img src="docs/screenshots/room.jpg" width="245" alt="Executive King Suite with amenities, guest reviews and a Book Now button"> |

## How it works

### From a request to a ranked list

> “I need a quiet hotel with fast internet and a gym.”

[DoubaoService](backend/src/main/java/com/Stephen/hotel_booking/service/DoubaoService.java) asks the model to select tags from a fixed vocabulary. For this request, the tags might be `quietenvironment`, `high-speedinternet`, and `gym`.

[HotelService](backend/src/main/java/com/Stephen/hotel_booking/service/HotelService.java) scores each hotel by the fraction of requested tags it matches. A hotel matching two of those three tags scores **0.67**. The API keeps scores of **0.25 or higher**, ranks them from highest to lowest, and breaks ties by hotel ID. It caches the extracted tags in memory so repeated queries can reuse them.

The [home screen](frontend/p/pages/index/index.vue) also lets guests filter by region and group size or sort by price and star rating. Its default sort uses hotel ID, so the displayed order can differ from the API ranking.

### How a two-night stay affects inventory

A guest who checks in on Friday and leaves on Sunday reserves **Friday and Saturday nights**. The [order controller](backend/src/main/java/com/Stephen/hotel_booking/controller/OrderController.java) checks each night's inventory, reduces the nightly counts and the room total by one, and saves the order. Cancelling restores those counts.

Guests can save favorite rooms, view orders, and review a room after check-in. **Pay & Book** simulates payment. **Check In** moves a paid order to `COMPLETED` in the demo.

## Architecture

```mermaid
flowchart LR
    UI["WeChat Mini Program<br/>Vue 3 + uni-app"] -->|REST / JSON| API["Spring Boot"]
    API -->|Spring Data JPA| DB[(MySQL)]
    API -->|Tag extraction| AI["Doubao"]
```

| Area | Where to start |
| --- | --- |
| Guest and admin screens | [Vue pages](frontend/p/pages) and [navigation](frontend/p/pages.json) |
| Hotel, room, order, and account APIs | [REST controllers](backend/src/main/java/com/Stephen/hotel_booking/controller) |
| Availability and persistence | [JPA entities](backend/src/main/java/com/Stephen/hotel_booking/entity) and [repositories](backend/src/main/java/com/Stephen/hotel_booking/repository) |

## Run locally

Use JDK 17 and a fresh MySQL 8 database for the backend. The desktop client uses HBuilderX and WeChat DevTools. The booking demo needs no AI key.

The [local setup guide](README.en.md) includes an isolated configuration, a sample hotel with two nights of availability, and a booking and cancellation walkthrough.

```sh
git clone https://github.com/chy663/project.git
cd project/backend
sh ./mvnw -Dmaven.test.skip=true package
```

On Windows, run `.\mvnw.cmd "-Dmaven.test.skip=true" package` from the same directory. This command skips test compilation and execution because an AI test is out of date. See the [demo limitations](README.en.md#demo-limitations) before starting the server.

This is an undergraduate software project designed for local demonstration. Use synthetic guest data and keep the API on localhost.
