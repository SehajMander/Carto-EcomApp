# Carto - E-Commerce Platform

A full-stack e-commerce web application built with React and Spring Boot, featuring a modern UI for browsing products, managing inventory, and handling shopping cart operations.

## 🚀 Features

- **Product Catalog**: Browse and search through a comprehensive product catalog
- **Shopping Cart**: Add items to cart, manage quantities, and proceed to checkout
- **Product Management**: Create, update, and delete products with image upload support
- **Category Filtering**: Filter products by category
- **Search Functionality**: Real-time product search across name, description, brand, and category
- **Product Images**: Upload and display product images stored in the database
- **Responsive Design**: Modern, mobile-friendly UI built with React and Bootstrap
- **Dark/Light Theme**: Theme switching capability

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool and dev server
- **React Router DOM** - Client-side routing
- **Axios** - HTTP client for API calls
- **Bootstrap 5** - CSS framework
- **React Bootstrap** - Bootstrap components for React
- **Bootstrap Icons** - Icon library
- **React Icons** - Additional icon library

### Backend
- **Spring Boot 4.0** - Java framework
- **Spring Data JPA** - Data persistence
- **H2 Database** - In-memory database (with console access)
- **Lombok** - Boilerplate reduction
- **Java 21** - Programming language
- **Maven** - Build automation tool

## 📁 Project Structure

```
Carto - Ecom Project/
├── frontend/
│   └── ecom-frontend/
│       ├── src/
│       │   ├── components/      # React components
│       │   │   ├── Home.jsx
│       │   │   ├── Cart.jsx
│       │   │   ├── Product.jsx
│       │   │   ├── AddProduct.jsx
│       │   │   ├── UpdateProduct.jsx
│       │   │   ├── Navbar.jsx
│       │   │   └── CheckoutPopup.jsx
│       │   ├── Context/         # Context API for state management
│       │   ├── assets/          # Static assets
│       │   └── App.jsx          # Main app component
│       └── package.json
│
└── backend/
    └── ecom-project/
        ├── src/
        │   └── main/
        │       ├── java/
        │       │   └── com/example/ecom_project/
        │       │       ├── controller/   # REST controllers
        │       │       ├── service/      # Business logic
        │       │       ├── repository/   # Data access layer
        │       │       └── model/        # Entity models
        │       └── resources/
        │           ├── application.properties
        │           └── data2.sql         # Initial data
        └── pom.xml
```

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Java 21** or higher
- **Node.js** (v16 or higher) and **npm**
- **Maven** (or use the Maven wrapper included)
- **Git** (for cloning the repository)

## 🔧 Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd "Carto - Ecom Project"
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend/ecom-project
```

The project uses Maven wrapper, so you don't need Maven installed globally. Build the project:

```bash
# Windows
mvnw.cmd clean install

# Linux/Mac
./mvnw clean install
```

### 3. Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend/ecom-frontend
```

Install dependencies:

```bash
npm install
```

## 🚀 Running the Application

### Start the Backend Server

From the `backend/ecom-project` directory:

```bash
# Windows
mvnw.cmd spring-boot:run

# Linux/Mac
./mvnw spring-boot:run
```

The backend server will start on `http://localhost:8080`

**H2 Console Access:**
- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:ecom_db`
- Username: `sa`
- Password: (leave empty)

### Start the Frontend Development Server

From the `frontend/ecom-frontend` directory:

```bash
npm run dev
```

The frontend will be available at `http://localhost:5173` (or another port if 5173 is busy)

## 📡 API Endpoints

The backend exposes the following REST endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products |
| GET | `/api/product/{id}` | Get product by ID |
| GET | `/api/product/{productId}/image` | Get product image |
| GET | `/api/products/search?keyword={keyword}` | Search products |
| POST | `/api/product` | Create new product (multipart/form-data) |
| PUT | `/api/product/{id}` | Update product (multipart/form-data) |
| DELETE | `/api/product/{id}` | Delete product |

### Example API Usage

**Get all products:**
```bash
curl http://localhost:8080/api/products
```

**Search products:**
```bash
curl "http://localhost:8080/api/products/search?keyword=laptop"
```

**Add product (with image):**
```bash
curl -X POST http://localhost:8080/api/product \
  -F "product={\"name\":\"Product Name\",\"brand\":\"Brand\",\"price\":99.99,\"category\":\"Electronics\"}" \
  -F "imageFile=@/path/to/image.jpg"
```

## 🎯 Usage

1. **Browse Products**: Navigate to the home page to see all available products
2. **Search**: Use the search bar in the navbar to find specific products
3. **Filter by Category**: Select a category from the navbar to filter products
4. **Add to Cart**: Click "Add to Cart" on any available product
5. **View Cart**: Click the cart icon to view and manage cart items
6. **Checkout**: Proceed to checkout from the cart page
7. **Manage Products**: Access product management features to add, update, or delete products

## 🔐 Configuration

### Backend Configuration

Edit `backend/ecom-project/src/main/resources/application.properties` to customize:

- Database configuration
- Server port (default: 8080)
- H2 console settings
- JPA settings

### Frontend Configuration

The frontend is configured to connect to `http://localhost:8080` by default. If you change the backend port, update the API URLs in:

- `frontend/ecom-frontend/src/components/*.jsx`
- `frontend/ecom-frontend/src/axios.jsx`

## 🧪 Testing

### Backend Tests

Run backend tests:

```bash
cd backend/ecom-project
mvnw test
```

### Frontend Build

Create a production build:

```bash
cd frontend/ecom-frontend
npm run build
```

The build artifacts will be stored in the `dist/` directory.

## 🗄️ Database

The application uses **H2 in-memory database** for development. The database schema is automatically created by Hibernate based on the entity models.

**Product Model Fields:**
- id (Integer, Auto-generated)
- name (String)
- description (String)
- brand (String)
- price (BigDecimal)
- category (String)
- releaseDate (Date)
- productAvailable (Boolean)
- stockQuantity (Integer)
- imageName (String)
- imageType (String)
- imageDate (byte[]) - Stored as BLOB

## 🎨 Features in Detail

### Shopping Cart
- Add/remove items
- Update quantities
- Calculate total price
- Persist cart state in context

### Product Management
- Upload product images (stored as BLOB in database)
- Create products with full details
- Update existing products
- Delete products
- Real-time search and filtering

### User Interface
- Responsive grid layout
- Product cards with images
- Category-based filtering
- Search with live results
- Theme switching (light/dark)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 👨‍💻 Author

Sehajpreet Kaur

---

**Note**: This is a demo/learning project. For production use, consider:
- Using a persistent database (PostgreSQL, MySQL)
- Implementing authentication and authorization
- Adding payment gateway integration
- Implementing order management
- Adding user reviews and ratings
- Setting up proper error handling and logging

