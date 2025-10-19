# ERP System Backend

This is the backend API for the ERP System, providing authentication, inventory management, and other core ERP functionalities.

## Features

- User authentication (register, login, JWT)
- Role-based access control (admin, manager, employee)
- Product/inventory management
- Customer management
- Invoice generation (coming soon)

## Tech Stack

- Node.js
- Express.js
- MongoDB (with Mongoose)
- JWT for authentication

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- MongoDB database (local or Atlas)

### Installation

1. Clone this repository
```
git clone https://github.com/yourusername/erp-system-backend.git
```

2. Install dependencies
```
cd erp-system-backend
npm install
```

3. Create a `.env` file in the root directory with the following variables:
```
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

4. Start the server
```
npm run dev
```

## Deployment to Vercel

1. Push your code to GitHub
```
git add .
git commit -m "Initial commit"
git push origin main
```

2. Sign up or log in to [Vercel](https://vercel.com)

3. Import your GitHub repository
   - Click "Add New" → "Project"
   - Select your repository
   - Configure project settings:
     - Framework Preset: Other
     - Build Command: `npm install`
     - Output Directory: Leave empty
     - Install Command: `npm install`

4. Add Environment Variables
   - Add the same variables from your `.env` file

5. Deploy
   - Click "Deploy"

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get product by ID
- `POST /api/products` - Create new product (manager/admin only)
- `PUT /api/products/:id` - Update product (manager/admin only)
- `DELETE /api/products/:id` - Delete product (admin only)
- `PATCH /api/products/:id/stock` - Update stock quantity
- `GET /api/products/low-stock` - Get low stock products

### Customers
- Coming soon

### Invoices
- Coming soon

## Connecting to Frontend

To connect this backend to your React frontend:

1. Update your frontend API calls to point to your deployed Vercel URL
2. Store the JWT token in localStorage or a secure cookie
3. Include the token in the Authorization header for protected routes:
```javascript
const headers = {
  'Content-Type': 'application/json',
  'Authorization': `Bearer ${token}`
};
```

## License

MIT