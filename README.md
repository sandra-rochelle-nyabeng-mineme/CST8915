# CST8915 
</br>

THE LINK OF MY YOUTUBE VIDEO IS : https://youtu.be/viJbh3BqpUg

## Order Service

The Order Service is responsible for receiving customer orders from the front-end and sending them to a message queue so other services can process them. It is implemented in JavaScript using **Node.js** with the Express framework. It also uses **CORS middleware** to allow cross-origin requests and the **AMQP** library to connect to RabbitMQ.
The Order Service interacts with the Store Front through its REST API. It also communicates with RabbitMQ by publishing each order as a message to the order_queue, which can then be consumed by other services like the Product Service.

## Product Service

The Product Service is responsible for managing and providing product information such as IDs, names, and prices. It is implemented in **Rust** using the Warp web framework and runs on top of the **Tokio async runtime**. It also uses CORS to allow cross-origin requests so that the front-end can access the service even if it is hosted on a different domain or port.

The Product Service interacts directly with the Store Front through a REST API by serving product data as JSON. While it doesn’t publish or consume messages from RabbitMQ in this implementation, it complements the other services by acting as a data provider for the front-end.

## Store-Front

The store-front service is the front-end application for the Algonquin Pet Store, built with **Vue.js**. It is responsible for displaying products, allowing users to select items and quantities, calculating the total price, and sending orders to the back-end. The interface also includes images, a styled layout, and responsive user inputs.

It interacts with the back-end via **REST APIs, fetching product data (GET /products) and submitting orders (POST /orders)**. All dynamic updates, such as quantity changes and total price calculations, are handled on the front-end, while the actual business logic and data storage are managed by the back-end service.

