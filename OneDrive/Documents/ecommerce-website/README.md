# E-commerce Website

This is a full-stack e-commerce website built with the MERN stack (MongoDB, Express, React, Node.js) and vanilla JavaScript on the frontend.

## Features

- User authentication (login/register) with JWT
- Product listing, search, and pagination
- Shopping cart with persistence
- Order management for admins
- Admin dashboard for managing products and orders
- Responsive, mobile-first design with Tailwind CSS

## Prerequisites

- Node.js and npm
- MongoDB (local or Atlas)

## Setup

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/your-username/ecommerce-website.git
    cd ecommerce-website
    ```

2.  **Install backend dependencies:**

    ```bash
    cd backend
    npm install
    ```

3.  **Install frontend dependencies:**

    ```bash
    cd ../frontend
    npm install
    ```

4.  **Create a `.env` file in the `backend` directory** and add the following environment variables:

    ```
    PORT=5000
    MONGODB_URI=your_mongodb_atlas_uri
    JWT_SECRET=your_jwt_secret
    STORE_ID=your_store_id
    STORE_PASSWORD=your_store_password
    ```

5.  **Start the backend server:**

    ```bash
    cd ../backend
    npm run dev
    ```

6.  **Build the frontend CSS and start a live server** in the `frontend` directory. You can use an extension like "Live Server" in VS Code.

    To build the CSS:
    ```bash
    cd ../frontend
    npm run build:css
    ```

    To watch for changes and automatically rebuild the CSS:
    ```bash
    npm run watch:css
    ```

## Best Practices

- **Environment Variables:** Never commit your `.env` file to version control. Use `.env.example` as a template.
- **Error Handling:** Implement robust error handling on both the client and server.
- **Security:** Sanitize user input to prevent XSS attacks. Use a library like `helmet` in Express for added security.
- **Code Style:** Use a linter and formatter (like ESLint and Prettier) to maintain a consistent code style.
- **Component-Based UI:** For more complex applications, consider using a frontend framework like React, Vue, or Svelte to create reusable UI components.