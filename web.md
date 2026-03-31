Based on the HEC-aligned curriculum from the National Curriculum Revision Committee (as implemented by universities like PMAS-Arid Agriculture University), the **Web Design and Development (CS-709)** and **Web Engineering (CS-723)** courses form the core of this syllabus [-1](http://uaar.edu.pk/uiit/scheme-of-studies-mcs.php?dept_id=31).

Here is the structured roadmap mapping the 17 HEC topics to the **React, Node.js, Express, and TypeScript** stack you want to learn.

### Part 1: The Foundation (HEC Topics 1–5)

_Before touching code, you must understand the "why" and "how" of the web._

1.  **Introduction to Web Development** & **Web Architecture & Protocols**
    
    *   _Concept:_ Client-Server model, HTTP/HTTPS (Requests/Responses), URL structure, and RESTful architecture.
        
    *   _Stack Application:_ How a React SPA sends `fetch` requests to a Node.js API.
        
2.  **HTML & CSS Fundamentals**
    
    *   _Concept:_ Semantic HTML, CSS Box Model, Flexbox/Grid, Forms, and DOM tree.
        
    *   _Stack Application:_ Writing clean JSX (which is HTML in JavaScript) and styling components.
        
3.  **Advanced CSS & Responsive Design**
    
    *   _Concept:_ Media Queries, Mobile-first design, CSS Variables, Transitions, and Animations.
        
    *   _Stack Application:_ Using CSS-in-JS libraries or Tailwind CSS with React to build responsive layouts.
        

### Part 2: Frontend Development (HEC Topics 6–8)

_This section directly translates to your React/TypeScript work._

4.  **JavaScript Fundamentals** & **Advanced JavaScript**
    
    *   _Concept:_ ES6+ features (Arrow functions, Destructuring, Spread/Rest), Promises (Async/Await), Closures, and the Event Loop.
        
    *   _Stack Application:_ Writing pure TS/JS logic before React; managing state immutably.
        
5.  **Frontend Frameworks & Libraries (React & TypeScript)**
    
    *   _Concept:_ Component lifecycle (Mounting/Updating), State (useState), Side-effects (useEffect), Props, Context API, and Routing.
        
    *   _TypeScript Specific:_ Defining `interface` for Props, `type` for state, and handling strict typing for API responses.
        

### Part 3: Backend & Database (HEC Topics 9–11)

_This covers the "Server-Side" part of your stack._

6.  **Backend Development** & **Server-Side Programming (Node.js/Express)**
    
    *   _Concept:_ Routing (GET, POST, PUT, DELETE), Middleware (for logging, auth, parsing), Controllers, and environment variables.
        
    *   _TypeScript Specific:_ Typing `Request`, `Response`, and `NextFunction` objects.
        
7.  **Databases for Web Applications**
    
    *   _Concept:_ SQL (PostgreSQL/MySQL) vs NoSQL (MongoDB). Relationships, Indexing, and Connection Pooling.
        
    *   _Stack Integration:_ Using **Prisma** (ORM) or **Mongoose** (ODM) with TypeScript to connect Node.js to the DB.
        

### Part 4: Professional Deployment (HEC Topics 12–17)

_This is what makes a project "industry-ready" according to HEC._

8.  **Web Security**
    
    *   _Concept:_ CORS, XSS, CSRF, SQL Injection, Helmet.js, Rate Limiting, and JWT authentication.
        
9.  **Web Performance & Optimization**
    
    *   _Concept:_ Code splitting, Lazy loading, Bundle analysis, and caching strategies (HTTP caching vs Redis).
        
10.  **Web Testing & Debugging**
    
    *   _Concept:_ Unit Tests (Jest), Integration Tests (Supertest), End-to-End (Playwright), and React DevTools.
        
11.  **Deployment & Hosting (Nginx Examples)**
    
    *   _Concept:_ Building static files (`npm run build`), reverse proxies, and serving multiple apps on one server.
        
    *   _Nginx Config:_
        
        *   **React:** Serve static build folder.
            
        *   **Node.js:** Proxy pass requests from port 80 to `localhost:5000`.
            
12.  **Web APIs & Integration** & **Modern Practices**
    
    *   _Concept:_ Third-party APIs (Stripe, Google), Webhooks, GraphQL basics, and Git (Version Control).
        

- - -

### How to study this with React + Node.js + TypeScript

To cover the HEC syllabus effectively with this stack, follow this sequence:

1.  **Start with TypeScript:** Learn it _before_ React and Node. Master `type` vs `interface`, generics, and utility types (Pick, Omit).
    
2.  **Build the Frontend (React):**
    
    *   Create a Vite project with the React + TS template.
        
    *   Focus on Functional Components and Hooks (`useState`, `useEffect`, `useContext`).
        
    *   Use `react-router-dom` for navigation (Topic 8).
        
3.  **Build the Backend (Node.js + Express):**
    
    *   Set up `ts-node` or `tsx` for running TS natively.
        
    *   Create REST endpoints (Topic 10).
        
    *   Connect to a database (PostgreSQL or MongoDB) using an ORM like Prisma (Topic 11).
        
4.  **Connect Them:**
    
    *   Use `fetch` or `axios` in React to call your Node API.
        
    *   Handle CORS in your Express server (Topic 12).
        
5.  **Deploy (The Nginx Requirement):**
    
    *   Deploy your React build folder and Node server on a free AWS EC2 or DigitalOcean droplet.
        
    *   **Nginx Example:**
        
```nginx
        
        # Serve React App on root
        location / {
            root /var/www/react-app/build;
            try_files $uri /index.html;
        }
        # Proxy API requests to Node.js
        location /api/ {
            proxy_pass http://localhost:5000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
        }
        
```

### Recommended Project to test all 17 topics

Build a **"Task Management System"** (or a Blog Platform):

*   **React/TS:** UI, Forms, Hooks (Covers 6, 7, 8).
    
*   **Node/Express/TS:** JWT Auth, CRUD endpoints (Covers 9, 10, 16).
    
*   **PostgreSQL:** Store users and tasks (Covers 11).
    
*   **Nginx:** Serve both on port 80 (Covers 15).
    
*   **Security:** Sanitize inputs, hash passwords (Covers 12).
    
*   **Testing:** Write a single Jest test for your login API (Covers 14).
    

Here's an **interview-ready deep dive** into each HEC Web Development topic with **real-world examples** and **code snippets** using your React + Node.js + TypeScript stack.

- - -

## **1. Introduction to Web Development**

**What to know:** Evolution from static pages to dynamic SPAs. Client vs Server responsibilities.

**Real-world example:**

*   **1990s:** Static HTML brochures
    
*   **2005:** AJAX (Gmail)
    
*   **2010:** Single Page Apps (Facebook)
    
*   **2020:** SSR/ISR (Next.js)
    

**Interview Answer:**

> "Modern web development separates concerns: React handles UI state on the client, Node.js manages business logic on the server. The trend is toward full-stack TypeScript for type safety across the entire application."

- - -

## **2. Web Architecture & Protocols**

**What to know:** HTTP methods, status codes, headers, REST vs GraphQL, CORS.

**Real-world example:** Loading a user profile

```ts

// Frontend (React)
const fetchUserProfile = async (userId: string) => {
  const response = await fetch(`/api/users/${userId}`, {
    method: 'GET',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    }
  });
  
  // Status codes you must know
  if (response.status === 200) // Success
  if (response.status === 401) // Unauthorized
  if (response.status === 404) // Not found
  if (response.status === 500) // Server error
  
  return response.json();
};
// Backend (Node.js + Express)
app.get('/api/users/:id', authenticate, async (req, res) => {
  const user = await db.user.findUnique({ where: { id: req.params.id } });
  if (!user) return res.status(404).json({ error: 'User not found' });
  res.status(200).json(user);
});
```
**CORS Example (why it happens):**

```ts

// Your React app on localhost:3000 calling API on localhost:5000
// Browser blocks it. Fix:
app.use(cors({
  origin: 'http://localhost:3000',
  credentials: true
}));
```
- - -

## **3. HTML Fundamentals**

**What to know:** Semantic HTML, forms, accessibility (a11y).

**Real-world example:** Login form with proper semantics

```tsx

// React component with semantic HTML
const LoginForm = () => {
  return (
    <main>
      <form onSubmit={handleSubmit} aria-label="Login form">
        <label htmlFor="email">Email address</label>
        <input 
          type="email" 
          id="email"
          name="email"
          required
          aria-required="true"
          placeholder="you@example.com"
        />
        
        <button type="submit">Sign In</button>
      </form>
    </main>
  );
};
```
**Interview tip:** Mention `alt` text for images, `aria-labels` for screen readers, and proper heading hierarchy (`h1` to `h6`).

- - -

## **4. CSS Fundamentals**

**What to know:** Box model, specificity, positioning, Flexbox.

**Real-world example:** Card component

```css

/* Box model: content → padding → border → margin */
.card {
  width: 300px;
  padding: 20px;      /* Space inside */
  border: 1px solid #ccc;
  margin: 10px;       /* Space outside */
}
/* Flexbox - most common layout */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
/* Specificity scoring (1-0-0 for ID, 0-1-0 for class, 0-0-1 for element) */
#header { }     /* 1-0-0 - highest */
.nav { }        /* 0-1-0 */
div { }         /* 0-0-1 - lowest */
```
**React with CSS Modules (scoped CSS):**

```tsx

import styles from './Button.module.css';
export const Button = () => (
  <button className={styles.primary}>Click me</button>
);
```
- - -

## **5. Advanced CSS & Responsive Design**

**What to know:** Media queries, CSS Grid, animations, mobile-first.

**Real-world example:** Responsive dashboard

```css

/* Mobile-first approach (default styles for mobile) */
.dashboard {
  display: grid;
  grid-template-columns: 1fr;  /* Single column on mobile */
  gap: 1rem;
}
/* Tablet: 768px and up */
@media (min-width: 768px) {
  .dashboard {
    grid-template-columns: repeat(2, 1fr);
  }
}
/* Desktop: 1024px and up */
@media (min-width: 1024px) {
  .dashboard {
    grid-template-columns: repeat(3, 1fr);
  }
}
/* Smooth hover effects */
.button {
  transition: transform 0.2s ease, background-color 0.2s;
}
.button:hover {
  transform: translateY(-2px);
  background-color: #2563eb;
}
```
**React with Tailwind CSS (modern approach):**

```tsx

// Responsive classes directly in JSX
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {items.map(item => <Card key={item.id} {...item} />)}
</div>
```
- - -

## **6. JavaScript Fundamentals**

**What to know:** Hoisting, closures, `this`, event loop, promises.

**Real-world example:** Event loop in action

```ts

// Can you predict the output?
console.log('1: Start');
setTimeout(() => console.log('2: Timeout'), 0);
Promise.resolve().then(() => console.log('3: Promise'));
console.log('4: End');
// Output: 1, 4, 3, 2
// Why? Microtasks (Promises) run before macrotasks (setTimeout)
```
**Closure example (common interview question):**

```ts

// Real-world: Creating a counter
const createCounter = () => {
  let count = 0;  // This variable is "closed over"
  return {
    increment: () => ++count,
    get: () => count
  };
};
const counter = createCounter();
console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
// 'count' persists but is not directly accessible
```
- - -

## **7. Advanced JavaScript**

**What to know:** Async/await, event delegation, debouncing/throttling, prototypal inheritance.

**Real-world example:** Search input with debouncing

```ts

// Debounce: Wait for user to stop typing before searching
const debounce = <T extends (...args: any[]) => any>(
  func: T,
  delay: number
): ((...args: Parameters<T>) => void) => {
  let timeoutId: NodeJS.Timeout;
  return (...args: Parameters<T>) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => func(...args), delay);
  };
};
// React component using debounce
const SearchBar = () => {
  const handleSearch = debounce(async (term: string) => {
    const results = await fetch(`/api/search?q=${term}`);
    console.log(await results.json());
  }, 500); // Wait 500ms after last keystroke
  return (
    <input 
      onChange={(e) => handleSearch(e.target.value)}
      placeholder="Search..."
    />
  );
};
```
**Event delegation (for dynamic lists):**

```ts

// Instead of attaching click handlers to 1000 list items
document.getElementById('list-container')?.addEventListener('click', (e) => {
  const target = e.target as HTMLElement;
  if (target.matches('.list-item')) {
    console.log('Item clicked:', target.textContent);
  }
});
```
- - -

## **8. Frontend Frameworks & Libraries (React + TypeScript)**

**What to know:** Hooks, component lifecycle, state management, virtual DOM.

**Real-world example:** Todo app with TypeScript

```ts

// types.ts
interface Todo {
  id: string;
  text: string;
  completed: boolean;
}
// TodoList.tsx
import { useState, useEffect } from 'react';
export const TodoList = () => {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [loading, setLoading] = useState(true);
  // useEffect: Run on component mount
  useEffect(() => {
    fetchTodos();
  }, []); // Empty dependency array = run once
  const fetchTodos = async () => {
    const response = await fetch('/api/todos');
    const data = await response.json();
    setTodos(data);
    setLoading(false);
  };
  const toggleTodo = (id: string) => {
    setTodos(prev => prev.map(todo => 
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    ));
  };
  if (loading) return <div>Loading...</div>;
  return (
    <ul>
      {todos.map(todo => (
        <li 
          key={todo.id}
          onClick={() => toggleTodo(todo.id)}
          style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}
        >
          {todo.text}
        </li>
      ))}
    </ul>
  );
};
```
**Custom hook example:**

```ts

// Reusable data fetching hook
const useFetch = <T>(url: string) => {
  const [data, setData] = useState<T | null>(null);
  const [error, setError] = useState<string | null>(null);
  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(setData)
      .catch(err => setError(err.message));
  }, [url]);
  return { data, error };
};
// Usage
const { data: user, error } = useFetch<User>('/api/user/123');
```
- - -

## **9. Backend Development Fundamentals**

**What to know:** Server vs client, API design, middleware, request/response cycle.

**Real-world example:** Express server structure

```ts

// index.ts - Entry point
import express, { Express, Request, Response, NextFunction } from 'express';
const app: Express = express();
const PORT = process.env.PORT || 5000;
// Middleware (executes in order)
app.use(express.json()); // Parse JSON bodies
app.use(express.urlencoded({ extended: true })); // Parse form data
app.use(loggerMiddleware); // Custom middleware
// Custom logging middleware
const loggerMiddleware = (req: Request, res: Response, next: NextFunction) => {
  console.log(`${req.method} ${req.path} - ${new Date().toISOString()}`);
  next(); // Pass control to next middleware/route
};
// Routes
app.get('/api/health', (req: Request, res: Response) => {
  res.json({ status: 'OK', timestamp: Date.now() });
});
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```
- - -

## **10. Server-Side Programming (Node.js + Express + TypeScript)**

**What to know:** Routing, controllers, error handling, environment variables.

**Real-world example:** Complete CRUD API

```ts

// types/user.types.ts
export interface User {
  id: number;
  email: string;
  name: string;
  createdAt: Date;
}
// controllers/user.controller.ts
import { Request, Response } from 'express';
import { UserService } from '../services/user.service';
export class UserController {
  static async createUser(req: Request, res: Response) {
    try {
      const user = await UserService.create(req.body);
      res.status(201).json(user);
    } catch (error) {
      res.status(400).json({ error: error.message });
    }
  }
  static async getUsers(req: Request, res: Response) {
    const page = parseInt(req.query.page as string) || 1;
    const limit = parseInt(req.query.limit as string) || 10;
    
    const users = await UserService.findAll({ page, limit });
    res.json(users);
  }
}
// routes/user.routes.ts
import { Router } from 'express';
import { UserController } from '../controllers/user.controller';
import { authenticate, validate } from '../middleware';
const router = Router();
router.post('/users', 
  validate('createUser'), // Request validation
  authenticate,           // JWT check
  UserController.createUser
);
router.get('/users', UserController.getUsers);
router.get('/users/:id', UserController.getUserById);
router.put('/users/:id', UserController.updateUser);
router.delete('/users/:id', UserController.deleteUser);
export default router;
```

**Error handling middleware:**

```ts

// Global error handler (must be last)
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  console.error(err.stack);
  
  if (err.name === 'ValidationError') {
    return res.status(400).json({ error: 'Invalid input data' });
  }
  
  res.status(500).json({ error: 'Something went wrong!' });
});
```
- - -

## **11. Databases for Web Applications**

**What to know:** SQL vs NoSQL, indexing, transactions, ORMs.

**Real-world example:** Prisma ORM with PostgreSQL

```prisma

// schema.prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  posts     Post[]
  createdAt DateTime @default(now())
}
model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  Int
}
```
```ts
// Database operations in service layer
import { PrismaClient } from '@prisma/client';
const prisma = new PrismaClient();
export class PostService {
  // Create post with relation
  static async createPost(authorId: number, data: { title: string; content: string }) {
    return prisma.post.create({
      data: {
        ...data,
        author: { connect: { id: authorId } }
      },
      include: { author: true } // Include author data in response
    });
  }
  // Transaction: Multiple operations as one unit
  static async publishUserPosts(userId: number) {
    return prisma.$transaction([
      prisma.post.updateMany({
        where: { authorId: userId, published: false },
        data: { published: true }
      }),
      prisma.user.update({
        where: { id: userId },
        data: { lastPublishedAt: new Date() }
      })
    ]);
  }
  // Raw SQL for complex queries
  static async getPopularPosts() {
    return prisma.$queryRaw`
      SELECT p.*, COUNT(c.id) as comment_count
      FROM posts p
      LEFT JOIN comments c ON c.post_id = p.id
      GROUP BY p.id
      HAVING COUNT(c.id) > 10
    `;
  }
}
```
**Indexing strategy:**

```sql

-- Without index: Full table scan (slow on millions of rows)
SELECT * FROM users WHERE email = 'john@example.com';
-- Create index: O(log n) lookup
CREATE INDEX idx_users_email ON users(email);
-- Composite index for multiple conditions
CREATE INDEX idx_posts_author_published ON posts(author_id, published);
```
- - -

## **12. Web Security**

**What to know:** JWT, bcrypt, XSS, CSRF, SQL injection, helmet, rate limiting.

**Real-world example:** Complete security setup

```ts

// 1. Password Hashing (bcrypt)
import bcrypt from 'bcrypt';
class AuthService {
  private static SALT_ROUNDS = 12;
  static async hashPassword(password: string): Promise<string> {
    return bcrypt.hash(password, this.SALT_ROUNDS);
  }
  static async verifyPassword(password: string, hash: string): Promise<boolean> {
    return bcrypt.compare(password, hash);
  }
}
// 2. JWT Authentication
import jwt from 'jsonwebtoken';
const generateToken = (userId: number): string => {
  return jwt.sign(
    { userId, exp: Math.floor(Date.now() / 1000) + (60 * 60) }, // 1 hour
    process.env.JWT_SECRET!,
    { algorithm: 'HS256' }
  );
};
const authenticate = (req: Request, res: Response, next: NextFunction) => {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ error: 'No token provided' });
  }
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as { userId: number };
    req.userId = decoded.userId;
    next();
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
};
// 3. Security Middlewares
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';
app.use(helmet()); // Sets various HTTP headers for security
// Rate limiting: 100 requests per 15 minutes
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  message: 'Too many requests, please try again later.'
});
app.use('/api/auth', limiter);
// 4. Prevent SQL Injection (Use parameterized queries)
// BAD: const query = `SELECT * FROM users WHERE email = '${email}'`;
// GOOD:
const user = await prisma.user.findUnique({
  where: { email: email } // Prisma sanitizes automatically
});
// 5. XSS Prevention (Sanitize user input)
import DOMPurify from 'dompurify';
const sanitizeInput = (input: string): string => {
  return DOMPurify.sanitize(input);
};
```
- - -

## **13. Web Performance & Optimization**

**What to know:** Code splitting, lazy loading, caching, bundle optimization.

**Real-world example:** React performance

```ts

// 1. Code Splitting with React.lazy
import { lazy, Suspense } from 'react';
// Dashboard is only loaded when needed
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Analytics = lazy(() => import('./pages/Analytics'));
function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/analytics" element={<Analytics />} />
      </Routes>
    </Suspense>
  );
}
// 2. Memoization to prevent re-renders
import { useMemo, useCallback, memo } from 'react';
const ExpensiveComponent = memo(({ data, onItemClick }) => {
  // Only re-renders if props change
  return <div>{/* ... */}</div>;
});
function ParentComponent({ items, filterTerm }) {
  // Memoize filtered results
  const filteredItems = useMemo(() => {
    return items.filter(item => item.name.includes(filterTerm));
  }, [items, filterTerm]); // Only recompute when items or filterTerm changes
  // Memoize callback
  const handleClick = useCallback((id) => {
    console.log('Clicked:', id);
  }, []); // Empty deps = same function reference forever
  return <ExpensiveComponent data={filteredItems} onItemClick={handleClick} />;
}
// 3. Image Optimization
const OptimizedImage = ({ src, alt }) => {
  return (
    <img
      src={src}
      alt={alt}
      loading="lazy" // Only load when near viewport
      sizes="(max-width: 768px) 100vw, 50vw"
      srcSet={`${src}?w=400 400w, ${src}?w=800 800w`}
    />
  );
};
// 4. Cache API responses
const cache = new Map();
const fetchWithCache = async (url: string) => {
  if (cache.has(url)) {
    return cache.get(url);
  }
  
  const response = await fetch(url);
  const data = await response.json();
  
  cache.set(url, data);
  setTimeout(() => cache.delete(url), 5 * 60 * 1000); // Clear after 5 minutes
  
  return data;
};
```
- - -

## **14. Web Testing & Debugging**

**What to know:** Unit tests, integration tests, E2E tests, debugging tools.

**Real-world example:** Testing stack

```ts

// 1. Unit Test with Jest
// user.service.test.ts
import { UserService } from './user.service';
describe('UserService', () => {
  test('should create user with valid email', async () => {
    const userData = { email: 'test@example.com', name: 'Test User' };
    const user = await UserService.create(userData);
    
    expect(user.email).toBe('test@example.com');
    expect(user.id).toBeDefined();
  });
  test('should throw error for duplicate email', async () => {
    await UserService.create({ email: 'duplicate@example.com', name: 'First' });
    
    await expect(
      UserService.create({ email: 'duplicate@example.com', name: 'Second' })
    ).rejects.toThrow('Email already exists');
  });
});
// 2. Integration Test for API
import request from 'supertest';
import app from '../app';
describe('POST /api/users', () => {
  test('should return 201 when user created', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({ email: 'test@example.com', name: 'Test' })
      .expect(201);
    
    expect(response.body.email).toBe('test@example.com');
  });
});
// 3. React Component Test
import { render, screen, fireEvent } from '@testing-library/react';
import { LoginForm } from './LoginForm';
test('submits form with email and password', () => {
  const mockSubmit = jest.fn();
  render(<LoginForm onSubmit={mockSubmit} />);
  
  fireEvent.change(screen.getByLabelText(/email/i), {
    target: { value: 'user@example.com' }
  });
  
  fireEvent.click(screen.getByText('Submit'));
  expect(mockSubmit).toHaveBeenCalledWith({
    email: 'user@example.com'
  });
});
// 4. Debugging techniques
// Chrome DevTools: debugger statement
const problematicFunction = (data) => {
  debugger; // Execution pauses here
  return data.map(item => item.value);
};
// Node.js debugging: node --inspect server.js
// Console logging with context
console.log({ function: 'getUser', userId, timestamp: Date.now() });
```
- - -

## **15. Deployment & Hosting (Nginx Examples)**

**What to know:** Build process, reverse proxy, SSL, process management.

**Real-world example:** Deploying React + Node.js with Nginx

```nginx

# /etc/nginx/sites-available/myapp
server {
    listen 80;
    server_name mydomain.com;
    
    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}
server {
    listen 443 ssl http2;
    server_name mydomain.com;
    
    # SSL Configuration (Let's Encrypt)
    ssl_certificate /etc/letsencrypt/live/mydomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mydomain.com/privkey.pem;
    
    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    
    # Serve React build
    location / {
        root /var/www/myapp/frontend/build;
        try_files $uri $uri/ /index.html;
        
        # Cache static assets
        location ~* .(js|css|png|jpg|jpeg|gif|ico|svg)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }
    
    # Proxy API requests to Node.js
    location /api/ {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        
        # Add request timing
        proxy_set_header X-Request-Start $msec;
    }
    
    # WebSocket support
    location /socket.io/ {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```
**Process management with PM2:**

```bash

# Deploy script (deploy.sh)
#!/bin/bash
# Build frontend
cd /var/www/myapp/frontend
npm install
npm run build
# Build and restart backend
cd /var/www/myapp/backend
npm install
npm run build
# Restart with PM2
pm2 stop myapp-api
pm2 start dist/index.js --name myapp-api
pm2 save
# Reload Nginx
sudo nginx -t && sudo systemctl reload nginx
```
- - -

## **16. Web APIs & Integration**

**What to know:** RESTful design, OpenAPI/Swagger, third-party APIs, webhooks.

**Real-world example:** Payment integration with Stripe

```ts

// 1. API Documentation with Swagger
import swaggerJsdoc from 'swagger-jsdoc';
import swaggerUi from 'swagger-ui-express';
const swaggerOptions = {
  definition: {
    openapi: '3.0.0',
    info: { title: 'E-commerce API', version: '1.0.0' },
    components: {
      schemas: {
        Product: {
          type: 'object',
          properties: {
            id: { type: 'integer' },
            name: { type: 'string' },
            price: { type: 'number' }
          }
        }
      }
    }
  },
  apis: ['./src/routes/*.ts']
};
app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerJsdoc(swaggerOptions)));
// 2. Third-party API integration (Stripe)
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
class PaymentService {
  static async createPaymentIntent(amount: number, currency: string) {
    const paymentIntent = await stripe.paymentIntents.create({
      amount: Math.round(amount * 100), // Convert to cents
      currency,
      payment_method_types: ['card']
    });
    
    return { clientSecret: paymentIntent.client_secret };
  }
  
  static async handleWebhook(signature: string, payload: Buffer) {
    const webhookSecret = process.env.STRIPE_WEBHOOK_SECRET!;
    const event = stripe.webhooks.constructEvent(payload, signature, webhookSecret);
    
    switch (event.type) {
      case 'payment_intent.succeeded':
        await this.handleSuccessfulPayment(event.data.object);
        break;
      case 'payment_intent.payment_failed':
        await this.handleFailedPayment(event.data.object);
        break;
    }
  }
}
// Webhook endpoint
app.post('/webhooks/stripe', express.raw({ type: 'application/json' }), async (req, res) => {
  const sig = req.headers['stripe-signature'] as string;
  await PaymentService.handleWebhook(sig, req.body);
  res.json({ received: true });
});
```
- - -

## **17. Modern Web Development Practices**

**What to know:** Git workflows, CI/CD, Docker, environment management, monitoring.

**Real-world example:** Complete modern setup

```dockerfile

# Dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 5000
CMD ["node", "dist/index.js"]
```
```yml

# .github/workflows/deploy.yml (CI/CD)
name: Deploy to Production
on:
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with: { node-version: '18' }
      - run: npm ci
      - run: npm test
      - run: npm run lint
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to server
        uses: appleboy/ssh-action@v0.1.2
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /var/www/myapp
            git pull origin main
            docker-compose down
            docker-compose up -d --build
```

**Environment management:**

```ts

// config.ts
import dotenv from 'dotenv';
// Load environment-specific config
const env = process.env.NODE_ENV || 'development';
dotenv.config({ path: `.env.${env}` });
export const config = {
  env,
  port: process.env.PORT || 5000,
  database: {
    url: process.env.DATABASE_URL!,
    poolSize: parseInt(process.env.DB_POOL_SIZE || '10')
  },
  redis: {
    host: process.env.REDIS_HOST!,
    port: parseInt(process.env.REDIS_PORT!)
  },
  logging: {
    level: env === 'production' ? 'info' : 'debug'
  }
};
// .env.development
DATABASE_URL="postgresql://localhost/myapp_dev"
REDIS_HOST="localhost"
// .env.production
DATABASE_URL="postgresql://prod-db:5432/myapp"
REDIS_HOST="redis.prod.internal"
```
**Monitoring & logging:**

```ts

import winston from 'winston';
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});
// Request tracking with correlation IDs
app.use((req, res, next) => {
  req.id = crypto.randomUUID();
  logger.info({ 
    event: 'request_start',
    requestId: req.id,
    method: req.method,
    url: req.url 
  });
  next();
});
// Performance monitoring
const trackPerformance = async (req: Request, res: Response, next: NextFunction) => {
  const start = process.hrtime();
  
  res.on('finish', () => {
    const diff = process.hrtime(start);
    const timeMs = diff[0] * 1000 + diff[1] / 1e6;
    
    if (timeMs > 1000) {
      logger.warn({ 
        event: 'slow_request',
        requestId: req.id,
        durationMs: timeMs,
        url: req.url 
      });
    }
  });
  
  next();
};
```
- - -

## **Interview Quick Reference Card**

| Topic | Must-Know Answer |
| --- | --- |
| **Event Loop** | "JavaScript is single-threaded; async operations go to Web APIs, then callback queue, then call stack when empty." |
| **Closure** | "Function that remembers its lexical scope even when executed outside that scope. Used for data privacy." |
| **Virtual DOM** | "React keeps in-memory representation; diffs changes and batches real DOM updates for performance." |
| **CORS** | "Browser security that blocks cross-origin requests. Fix: Set `Access-Control-Allow-Origin` header." |
| **JWT vs Session** | "JWT is stateless (scales better), session requires server storage. JWT can't be invalidated easily." |
| **useEffect deps** | "Empty array = run once. No array = run every render. With values = run when values change." |
| **Indexing** | "B-tree structure that speeds up WHERE/JOIN at cost of slower INSERT/UPDATE. Use on frequently queried columns." |
| **SQL Injection** | "Attacker injects SQL via input. Prevent with parameterized queries/ORMs." |
| **Debounce vs Throttle** | "Debounce: wait for pause (search). Throttle: limit rate (scroll events)." |
| **Nginx reverse proxy** | "Receives client requests, forwards to backend servers. Handles SSL, load balancing, caching." |

This covers everything you need for interviews and practical development!
