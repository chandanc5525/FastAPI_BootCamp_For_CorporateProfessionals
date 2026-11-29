## What is an API 

An API (Application Programming Interface) is a set of rules and protocols that allows two different software programs to communicate and share data with each other.

```
Example:
Imagine if a food delivery app (like Zomato or Swiggy) wanted to show you a map of your delivery driver. Building a global mapping system from scratch would take years and millions of dollars.
Instead, Google Maps provides an API. It acts as a controlled doorway: Google lets the food app borrow its map data without letting the food app access Google's private code or user databases.
```

## Types of API 

```
Types by Access Level (Who Can Use Them)

• Open / Public APIs. Available to any external developer or business with minimal restrictions. They are used to expand a platform's reach (e.g., Google Maps API, OpenWeather API).

• Partner APIs. Shared only with specific, authorized business partners under a formal agreement. They require strict authentication and are common in B2B integrations (e.g., an airline sharing seat inventory with a travel booking site).

• Internal / Private APIs. Hidden from external users and used strictly within a single company. They help different internal teams or microservices share data safely (e.g., an HR system syncing with an internal payroll app).

• Composite APIs. Combine multiple data or service requests into a single API call. Instead of making five separate round-trips to a server, a client makes one call and gets everything back at once—ideal for speeding up mobile apps.
```

## Cliet Server Architecture

```
Client-server architecture is a distributed computing framework where software systems are split into two decoupled entities—clients and servers—that communicate over a network using standardized protocols (like HTTP/HTTPS, TCP/IP, or WebSockets) to share resources, data, and processing power.
Understanding this concept in depth requires looking at the lifecycle of a network request, the architectural layers, state management, and how modern systems scale.
```