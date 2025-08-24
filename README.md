# CS465

Architecture

In this project, I experienced two different approaches to frontend development. With Express and Handlebars, the frontend was generated on the server and rendered as HTML templates, which worked but required a full page reload for each interaction. In contrast, the Angular single-page application (SPA) was far more dynamic, with reusable components and real-time updates that gave a smoother user experience. This contrast helped me understand the tradeoff between quick server-side rendering and the richer functionality of client-side SPAs.
The backend used a NoSQL MongoDB database because the data structure needed to be flexible. Travel packages can include different sets of attributes, such as start dates, durations, or package types, and MongoDB’s document model allowed the project to evolve without rigid table structures. Combined with Mongoose, MongoDB provided both schema validation and scalability, making it well-suited for a full-stack JavaScript solution.

Functionality

JSON and JavaScript are closely related but serve different roles. JSON is a lightweight data-interchange format that looks like JavaScript objects but is purely for data representation, not execution. In this project, JSON acted as the “bridge” between the frontend and backend — the Angular SPA sent and received JSON payloads through HTTP requests, and the Express backend responded with JSON, ensuring seamless communication.
Throughout development, I refactored code to use reusable Angular components, like TripCard and TripForm, which improved efficiency and consistency across the application. Instead of rewriting code for every trip-related function, these components handled display, form validation, and updates in a modular way. The benefit of this approach was cleaner, more maintainable code and a professional, unified interface.

Testing

Testing required a combination of approaches. I used Postman to verify that all API endpoints worked correctly for GET, POST, PUT, and DELETE operations, making sure that both successful requests and error cases were handled properly. On the frontend, I tested Angular’s forms to ensure validation worked, such as preventing submission of incomplete or invalid trip data. With security features added in the final iteration, I also tested JWT authentication to confirm that only authorized users could access admin routes. This reinforced my understanding of how testing needs to cover not just functionality, but also security and user experience in a full stack application.

Reflection

This course helped me see how full-stack applications come together, from backend architecture to frontend design. It pushed me to strengthen my skills in JavaScript, Express, Angular, and MongoDB, while also learning industry-standard practices like RESTful API design, JSON communication, and JWT-based security. More importantly, I gained hands-on experience in building a complete, production-ready application, which has given me confidence to showcase this work in my portfolio. The combination of technical skills and practical project experience makes me a stronger candidate for roles in software development, as I can now demonstrate not just theoretical knowledge, but also the ability to deliver a functional, secure, and professional application.
