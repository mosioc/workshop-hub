# WEB DEVELOPMENT ROADMAP WORKSHOP GUIDE

## Workshop Overview

**Duration:** 4 weeks  
**Prerequisites:** Basic computer literacy, familiarity with using a web browser  
**Goal:** Take a complete beginner to building full-stack web applications  

---

## LEVEL 1: FOUNDATIONS

### Week 1: HTML & Web Fundamentals

#### Pre-Work

- [ ] Install VS Code (or preferred editor)
- [ ] Install Git and create GitHub account
- [ ] Read: "How the Internet Works" (HTTP basics)

#### Workshop Session 1: HTML Structure (2 hours)

**Opening Discussion (15 min)**  

- What happens when you type a URL into a browser?
- Show network tab in DevTools, examine a simple page load

**Hands-On Exercise 1: Build Your First Page (30 min)**  

```html
<!-- Walk through building this together -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Developer Portfolio</title>
</head>
<body>
    <header>
        <h1>Your Name</h1>
        <nav>
            <ul>
                <li><a href="#about">About</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
    <!-- We'll fill this in together -->
</body>
</html>
```

**Guided Practice (40 min)**  
Add these sections to your portfolio page:

1. An "About Me" section with semantic HTML
2. A skills list using appropriate list elements
3. A contact form with validation attributes

**Independent Challenge: Semantic Restaurant Menu (30 min)**  
Build a restaurant menu page that includes:

- Navigation to different menu sections (Appetizers, Mains, Desserts)
- Proper use of `<article>`, `<section>`, `<aside>`
- Accessible form for reservations
- All images must have proper alt text

**Wrap-Up & Code Review (15 min)**  

- Peer review: Check each other's HTML for semantic correctness
- Instructor tip: Show how screen readers interpret different elements

---

#### Workshop Session 2: CSS Fundamentals (2 hours)

**Opening Demo: CSS Zen Garden (15 min)**  

- Show the same HTML with different CSS
- Discuss separation of concerns

**Hands-On Exercise 1: The Box Model Detective (25 min)**  

```css
/* Investigate this together */
* {
    box-sizing: border-box;
}

.debug * {
    outline: 1px solid red;
}
```

- Add borders to everything and identify box model issues
- Experiment with `box-sizing: content-box` vs `border-box`
- Use DevTools to inspect computed styles

**Guided Practice: Layout Challenge (45 min)**
Build this layout using Flexbox:

```
┌─────────────────────────────────────┐
│            Header (fixed)           │
├──────────┬──────────────────────────┤
│          │                          │
│ Sidebar  │    Main Content Area     │
│  25%     │         75%              │
│          │                          │
├──────────┴──────────────────────────┤
│            Footer                   │
└─────────────────────────────────────┘
```

Then rebuild the same layout using CSS Grid.

**Discuss:** When would you use Flexbox vs Grid?

**Independent Challenge: Responsive Portfolio (45 min)**  

- Take your HTML portfolio from Session 1
- Style it using CSS Grid for layout
- Add media queries for 3 breakpoints:
  - Mobile: < 480px (single column)
  - Tablet: 480px - 768px (two columns for skills)
  - Desktop: > 768px (full layout with sidebar)
- Implement a hamburger menu for mobile

**Wrap-Up (10 min)**  

- Common CSS pitfalls and how to debug them
- Introduction to DevTools as your best friend

---

### Week 2: JavaScript Fundamentals

#### Pre-Work  

- [ ] Complete "JavaScript First Steps" on MDN
- [ ] Watch: "What the heck is the event loop anyway?" (Philip Roberts)

#### Workshop Session 3: JavaScript Basics (2.5 hours)

**Opening Exercise: Predict the Output (20 min)**  

```javascript
// Without running this, what will it log?
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');

// Answer: 1, 4, 3, 2
// Discuss: Microtasks vs Macrotasks
```

**Hands-On Exercise 1: Build a Todo List (Console Version) (40 min)**  

```javascript
// Build this together step by step
const todoList = {
    todos: [],
    
    add(todo) {
        this.todos.push({ text: todo, completed: false, id: Date.now() });
        this.display();
    },
    
    complete(id) {
        const todo = this.todos.find(t => t.id === id);
        if (todo) todo.completed = !todo.completed;
        this.display();
    },
    
    display() {
        console.clear();
        this.todos.forEach(t => {
            console.log(`${t.completed ? '✓' : '○'} ${t.text}`);
        });
    }
};

// Test it in the console
todoList.add('Learn JavaScript');
todoList.add('Build something cool');
todoList.complete(/* first todo id */);
```

**Guided Practice: Understanding Closures (30 min)**  

```javascript
// Exercise: Create a counter factory
function createCounter(initialValue = 0) {
    let count = initialValue;
    
    return {
        increment: () => ++count,
        decrement: () => --count,
        getValue: () => count,
        reset: () => { count = initialValue; }
    };
}

// Challenge: Build createScoreboard() that tracks 
// points, fouls, and period for a basketball game
```

**Independent Challenge: DOM Manipulation (50 min)**  

- Take the console todo list and connect it to the DOM
- Requirements:
  - Add items via a form
  - Display items with complete/incomplete toggle
  - Delete functionality
  - Local storage persistence
  - Keyboard accessibility

**Code Review & Refactoring (20 min)**  

- Review solutions, discuss different approaches
- Introduce: What's working but could be better?

---

### Week 3: Async JavaScript & APIs

#### Workshop Session 4: Working with Data (2.5 hours)

**Opening Demo: The Async Problem (15 min)**  

```javascript
// Demonstrate callback hell
getUser(userId, (user) => {
    getPosts(user.id, (posts) => {
        getComments(posts[0].id, (comments) => {
            // Welcome to callback hell
        });
    });
});

// Refactor to promises
getUser(userId)
    .then(user => getPosts(user.id))
    .then(posts => getComments(posts[0].id))
    .then(comments => console.log(comments));

// Refactor to async/await
async function displayFirstPostComments(userId) {
    const user = await getUser(userId);
    const posts = await getPosts(user.id);
    const comments = await getComments(posts[0].id);
    console.log(comments);
}
```

**Guided Practice: Build a Weather Dashboard (60 min)**
Step-by-step, we'll build:

```javascript
async function getWeather(city) {
    const API_KEY = 'your_key_here'; // Use environment variable
    try {
        const response = await fetch(
            `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${API_KEY}`
        );
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const data = await response.json();
        return {
            temp: Math.round(data.main.temp - 273.15), // Kelvin to Celsius
            description: data.weather[0].description,
            humidity: data.main.humidity,
            windSpeed: data.wind.speed
        };
    } catch (error) {
        console.error('Failed to fetch weather:', error);
        return null;
    }
}
```

Features to add:

1. Search bar for city input
2. Display current weather
3. Loading state while fetching
4. Error handling with user-friendly messages
5. Cache recent searches (use a Map with TTL)

**Independent Challenge: Movie Database Explorer (50 min)**
Using the OMDB API (or similar free API):

- Build a movie search app
- Display results in a grid
- Add infinite scroll or pagination
- Show detailed view on click
- Implement debounced search (300ms)

**Wrap-Up: Debugging Async Code (15 min)**  
  
- Common async pitfalls
- Using DevTools async stack traces
- The importance of loading/error/empty states

---

### Week 4: Git & Project Foundation

#### Workshop Session 5: Git Collaboration (2 hours)

**Opening: Git Is Your Time Machine (15 min)**  

- Live demo: Create a project, make a mistake, fix it with git
- Visualize branches with `git log --graph --oneline --all`

**Hands-On Exercise: Merge Conflict Resolution (45 min)**
In pairs:

```
1. Person A: Create repo, add index.html, push to GitHub
2. Person B: Clone, create feature branch, add styles.css
3. Person A: On main, add script.js
4. Person B: Create PR
5. Resolve conflicts together
6. Discuss: What strategies prevented conflicts?
```

**Guided Practice: Collaborative Todo App (60 min)**  

- Divide features among pairs
- Each pair works on a feature branch
- Create pull requests
- Review each other's code
- Merge and handle conflicts

---

## LEVEL 2: INTERMEDIATE FRONTEND

### Week 5: React Fundamentals

#### Workshop Session 6: Thinking in Components (3 hours)

**Opening: The Component Mindset (20 min)**
Show a complex UI (like Twitter's feed) and break it down:

```
App
├── Sidebar
│   ├── NavigationMenu
│   └── UserProfile
├── MainFeed
│   ├── ComposeTweet
│   ├── Tweet (repeated)
│   │   ├── TweetHeader
│   │   ├── TweetContent
│   │   └── TweetActions
│   └── LoadMore
└── TrendingSidebar
    └── TrendingItem (repeated)
```

**Hands-On Exercise: From Mockup to Components (45 min)**
Given this mockup:

```
┌──────────────────────────────────┐
│  📚 My Reading List    [ + ]    │
├──────────────────────────────────┤
│ ┌──────────────────────────────┐ │
│ │ The Pragmatic Programmer     │ │
│ │ David Thomas, Andrew Hunt    │ │
│ │ ★★★★☆  [Mark Complete]      │ │
│ └──────────────────────────────┘ │
│ ┌──────────────────────────────┐ │
│ │ Clean Code                   │ │
│ │ Robert C. Martin             │ │
│ │ ★★★★★  [Mark Complete]      │ │
│ └──────────────────────────────┘ │
└──────────────────────────────────┘
```

Build this in React step-by-step:

```jsx
// 1. Identify components
// 2. Determine data structure
const books = [
    {
        id: 1,
        title: "The Pragmatic Programmer",
        authors: ["David Thomas", "Andrew Hunt"],
        rating: 4,
        completed: false
    },
    // ...
];

// 3. Build static version
function BookCard({ book, onToggle }) {
    return (
        <div className="book-card">
            <h3>{book.title}</h3>
            <p>{book.authors.join(', ')}</p>
            <StarRating rating={book.rating} />
            <button onClick={() => onToggle(book.id)}>
                {book.completed ? 'Read Again' : 'Mark Complete'}
            </button>
        </div>
    );
}
```

**Guided Practice: State Management Evolution (50 min)**
Build a counter, then evolve it:

1. Simple useState counter
2. Add useEffect to update document title
3. Extract to custom useCounter hook
4. Lift state up when we need two counters that share data
5. Discuss: When do we need useMemo? useCallback?

**Independent Challenge: Shopping Cart (60 min)**
Build a mini e-commerce experience:

- Product listing page
- Add to cart functionality
- Cart sidebar with quantity management
- Calculate totals
- Apply discount codes
- Persist cart to localStorage

Requirements:

- At least 3 custom hooks
- Proper use of useEffect cleanup
- Optimized re-renders (React.memo where needed)

---

### Week 6: Next.js & Full-Stack React

#### Workshop Session 7: Server Components & Routing (3 hours)

**Opening: CSR vs SSR vs SSG (20 min)**
Live demo with Lighthouse:

1. Show a purely client-rendered page (slow paint, bad SEO)
2. Show the same page with SSR (faster FCP)
3. Show SSG version (instant load)
4. Discuss tradeoffs and use cases

**Hands-On Exercise: Build a Blog (60 min)**  

```jsx
// Create this together
// app/blog/page.js - Server Component
async function BlogPage() {
    const posts = await fetchPosts(); // Automatically cached
    
    return (
        <div>
            <h1>Blog Posts</h1>
            <div className="grid">
                {posts.map(post => (
                    <PostCard key={post.id} post={post} />
                ))}
            </div>
        </div>
    );
}

// app/blog/[slug]/page.js
async function BlogPost({ params }) {
    const post = await getPost(params.slug);
    
    return (
        <article>
            <h1>{post.title}</h1>
            <div dangerouslySetInnerHTML={{ __html: post.content }} />
            <CommentSection postId={post.id} /> {/* Client Component */}
        </article>
    );
}
```

Features to implement:

- MDX-based blog posts
- Static generation with revalidation
- Dynamic OG images
- RSS feed generation

**Guided Practice: Auth Flow with Server Actions (45 min)**  

```jsx
// app/actions.js
'use server';

export async function login(formData) {
    const email = formData.get('email');
    const password = formData.get('password');
    
    // Validate on server
    const { error } = loginSchema.validate({ email, password });
    if (error) return { error: error.message };
    
    // Check credentials
    const user = await verifyCredentials(email, password);
    if (!user) return { error: 'Invalid credentials' };
    
    // Create session
    await createSession(user.id);
    
    // Revalidate and redirect
    revalidatePath('/dashboard');
    redirect('/dashboard');
}
```

**Independent Challenge: URL Shortener (60 min)**
Build a full-stack URL shortener with:

- Server action to create short links
- Middleware for redirects
- Click tracking with server components
- Dashboard showing analytics
- Rate limiting implementation

---

### Week 7: State Management Deep Dive

#### Workshop Session 8: Choosing the Right Tool (3 hours)

**Opening Discussion: State Categories (20 min)**
Whiteboard exercise - categorize all state in a social media app:

```
Server State (TanStack Query):
- User profile
- Timeline posts
- Notifications

Client State (Zustand):
- Draft post content
- UI theme
- Modal open/close

URL State:
- Current route
- Search filters
- Selected tab

Form State (React Hook Form):
- Login form
- Post composer
```

**Hands-On Exercise 1: Build a Global Store (45 min)**  

```javascript
// Implement Zustand store together
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

const useStore = create(
    persist(
        (set, get) => ({
            // State
            cart: [],
            
            // Derived state (using get)
            get totalItems() {
                return get().cart.reduce((sum, item) => sum + item.quantity, 0);
            },
            
            // Actions
            addItem: (product) =>
                set((state) => {
                    const existing = state.cart.find(item => item.id === product.id);
                    if (existing) {
                        return {
                            cart: state.cart.map(item =>
                                item.id === product.id
                                    ? { ...item, quantity: item.quantity + 1 }
                                    : item
                            ),
                        };
                    }
                    return { cart: [...state.cart, { ...product, quantity: 1 }] };
                }),
                
            removeItem: (productId) =>
                set((state) => ({
                    cart: state.cart.filter(item => item.id !== productId),
                })),
        }),
        { name: 'cart-storage' }
    )
);
```

**Guided Practice: TanStack Query Integration (45 min)**  

```javascript
// Build a data-fetching layer
function usePosts() {
    return useQuery({
        queryKey: ['posts'],
        queryFn: () => fetch('/api/posts').then(res => res.json()),
        staleTime: 5 * 60 * 1000, // 5 minutes
    });
}

function useCreatePost() {
    const queryClient = useQueryClient();
    
    return useMutation({
        mutationFn: (newPost) =>
            fetch('/api/posts', {
                method: 'POST',
                body: JSON.stringify(newPost),
            }).then(res => res.json()),
        onSuccess: () => {
            queryClient.invalidateQueries({ queryKey: ['posts'] });
        },
        onMutate: async (newPost) => {
            // Optimistic update
            await queryClient.cancelQueries({ queryKey: ['posts'] });
            const previous = queryClient.getQueryData(['posts']);
            queryClient.setQueryData(['posts'], old => [...old, newPost]);
            return { previous };
        },
        onError: (err, newPost, context) => {
            queryClient.setQueryData(['posts'], context.previous);
        },
    });
}
```

**Independent Challenge: Real-Time Dashboard (50 min)**
Build a collaborative whiteboard app:

- Canvas with drawing tools
- Real-time sync via WebSockets
- User presence (who's online)
- Persistent drawings (save to DB)
- Undo/redo stack

---

## LEVEL 3: ADVANCED FRONTEND

### Week 8: Performance Optimization

#### Workshop Session 9: Performance Auditing & Fixing (3 hours)

**Opening: The Performance Budget (20 min)**  

- Run Lighthouse on popular sites
- Establish budgets: FCP < 1.8s, LCP < 2.5s, TBT < 200ms, CLS < 0.1
- Show: How performance impacts business metrics

**Hands-On Exercise: Fix a Slow App (60 min)**
Start with this intentionally slow app:

```jsx
// ❌ Problematic Code - Let's fix it together
function SlowApp() {
    const [data, setData] = useState([]);
    const [search, setSearch] = useState('');
    
    // Problem 1: Expensive calculation on every render
    const filteredData = data.filter(item => {
        // Simulating expensive operation
        let result = item.title.toLowerCase();
        // ... complex matching logic
        return result.includes(search.toLowerCase());
    });
    
    // Problem 2: No image optimization
    return (
        <div>
            {filteredData.map(item => (
                <div key={item.id}>
                    <img src={item.highResImage} alt={item.title} />
                    <h2>{item.title}</h2>
                </div>
            ))}
        </div>
    );
}
```

Fix these issues step-by-step:

1. Add useMemo for filtered data
2. Implement useDeferredValue for search
3. Add proper image optimization (next/image)
4. Virtualize the list for 1000+ items
5. Implement intersection observer for lazy loading

**Guided Practice: Bundle Analysis (40 min)**  

```bash
# Analyze bundle together
ANALYZE=true npm run build

# Find and fix issues:
# 1. Moment.js → date-fns (saves 200KB)
# 2. Lodash → native methods (saves 70KB)
# 3. Dynamic import for heavy components
const HeavyChart = dynamic(() => import('./Chart'), {
    loading: () => <Skeleton />,
    ssr: false
});
```

**Independent Challenge: Performance Optimization Sprint (50 min)**
Given a React app, improve:

1. Get Lighthouse score from 45 to 90+
2. Reduce JavaScript bundle by 50%
3. Implement proper code splitting
4. Add resource hints (preload, prefetch)
5. Optimize fonts (swap, subset)

---

### Week 9: Testing & Quality

#### Workshop Session 10: Testing Pyramid (3 hours)

**Opening: Why Tests Matter (15 min)**  

- Show a bug in production
- Demonstrate how a test would have caught it
- Live TDD: Write test → watch it fail → implement → watch it pass

**Hands-On Exercise: Unit Testing (45 min)**

```javascript
// Build tests for a utility function
// utils/search.js
export function fuzzySearch(items, query) {
    if (!query) return items;
    
    const normalizedQuery = query.toLowerCase().trim();
    
    return items.filter(item => {
        const searchString = `${item.title} ${item.description}`.toLowerCase();
        return searchString.includes(normalizedQuery);
    });
}

// utils/__tests__/search.test.js
describe('fuzzySearch', () => {
    const items = [
        { id: 1, title: 'React Guide', description: 'Learn React' },
        { id: 2, title: 'Vue Handbook', description: 'Master Vue' },
        { id: 3, title: 'Node.js Cookbook', description: 'Server recipes' },
    ];
    
    test('returns all items when query is empty', () => {
        expect(fuzzySearch(items, '')).toHaveLength(3);
    });
    
    test('matches partial strings', () => {
        const results = fuzzySearch(items, 'rea');
        expect(results).toHaveLength(2); // React and Learn
    });
    
    test('is case insensitive', () => {
        expect(fuzzySearch(items, 'REACT')).toHaveLength(1);
    });
    
    test('handles no matches', () => {
        expect(fuzzySearch(items, 'python')).toHaveLength(0);
    });
});
```

**Guided Practice: Component Testing (45 min)**  

```jsx
// Test a complex component
// __tests__/SearchableList.test.jsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import SearchableList from '../SearchableList';

describe('SearchableList', () => {
    const mockItems = [
        { id: 1, title: 'Apple' },
        { id: 2, title: 'Banana' },
        { id: 3, title: 'Cherry' },
    ];
    
    test('renders all items initially', () => {
        render(<SearchableList items={mockItems} />);
        expect(screen.getByText('Apple')).toBeInTheDocument();
        expect(screen.getByText('Banana')).toBeInTheDocument();
        expect(screen.getByText('Cherry')).toBeInTheDocument();
    });
    
    test('filters items on search', async () => {
        const user = userEvent.setup();
        render(<SearchableList items={mockItems} />);
        
        await user.type(screen.getByRole('searchbox'), 'an');
        
        await waitFor(() => {
            expect(screen.queryByText('Apple')).not.toBeInTheDocument();
            expect(screen.getByText('Banana')).toBeInTheDocument();
        });
    });
    
    test('shows empty state when no matches', async () => {
        render(<SearchableList items={mockItems} />);
        
        await userEvent.type(screen.getByRole('searchbox'), 'xyz');
        
        expect(screen.getByText(/no results found/i)).toBeInTheDocument();
    });
    
    test('handles loading state', () => {
        render(<SearchableList items={[]} loading={true} />);
        expect(screen.getByTestId('skeleton-loader')).toBeInTheDocument();
    });
    
    test('handles error state', () => {
        render(<SearchableList items={[]} error="Failed to load" />);
        expect(screen.getByText(/failed to load/i)).toBeInTheDocument();
    });
});
```

**Independent Challenge: Full Test Suite (50 min)**
For a Todo app, write:

1. Unit tests for business logic (add, remove, toggle, filter)
2. Integration tests for data flow
3. Component tests with user interactions
4. Error boundary tests
5. Accessibility tests (axe-core)

---

## LEVEL 4: BACKEND & DATABASE

### Week 10: APIs & Databases

#### Workshop Session 11: Full-Stack Integration (3 hours)

**Opening: Database Design (20 min)**
Whiteboard exercise - Design a schema for a social media app:

```
Users
- id (uuid, primary key)
- email (unique)
- username (unique)
- created_at

Posts
- id (uuid, primary key)
- user_id (foreign key → users.id)
- content (text)
- created_at
- parent_id (self-referencing for replies)

Likes
- user_id (composite key)
- post_id (composite key)
- created_at
```
  
**Hands-On Exercise: Build an API (60 min)**  

```typescript
// Build together: Next.js API with Prisma
// app/api/posts/route.ts
import { NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';
import { getServerSession } from 'next-auth';
import { z } from 'zod';

const createPostSchema = z.object({
    content: z.string().min(1).max(280),
    parentId: z.string().uuid().optional(),
});

export async function GET(request: Request) {
    const { searchParams } = new URL(request.url);
    const cursor = searchParams.get('cursor');
    const limit = 20;
    
    const posts = await prisma.post.findMany({
        take: limit + 1,
        where: {
            parentId: null, // Only top-level posts
        },
        include: {
            user: {
                select: {
                    id: true,
                    username: true,
                    avatar: true,
                },
            },
            _count: {
                select: {
                    likes: true,
                    replies: true,
                },
            },
        },
        orderBy: { createdAt: 'desc' },
        ...(cursor && {
            cursor: { id: cursor },
            skip: 1,
        }),
    });
    
    let nextCursor = null;
    if (posts.length > limit) {
        const nextItem = posts.pop();
        nextCursor = nextItem.id;
    }
    
    return NextResponse.json({
        posts,
        nextCursor,
    });
}

export async function POST(request: Request) {
    const session = await getServerSession();
    if (!session) {
        return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }
    
    const body = await request.json();
    const validation = createPostSchema.safeParse(body);
    
    if (!validation.success) {
        return NextResponse.json(
            { error: validation.error.flatten() },
            { status: 400 }
        );
    }
    
    const post = await prisma.post.create({
        data: {
            content: validation.data.content,
            userId: session.user.id,
            ...(validation.data.parentId && {
                parentId: validation.data.parentId,
            }),
        },
        include: {
            user: {
                select: {
                    id: true,
                    username: true,
                    avatar: true,
                },
            },
        },
    });
    
    return NextResponse.json(post, { status: 201 });
}
```

**Guided Practice: Database Queries & Optimization (45 min)**  

```sql
-- Analyze query performance together
EXPLAIN ANALYZE
SELECT p.*, u.username, COUNT(l.id) as like_count
FROM posts p
LEFT JOIN users u ON p.user_id = u.id
LEFT JOIN likes l ON p.id = l.post_id
WHERE p.created_at > NOW() - INTERVAL '7 days'
GROUP BY p.id, u.username
ORDER BY like_count DESC
LIMIT 20;

-- Add indexes based on analysis
CREATE INDEX idx_posts_created_at ON posts(created_at DESC);
CREATE INDEX idx_likes_post_id ON likes(post_id);
```

**Independent Challenge: Build a Booking System (50 min)**
Create:

- Database schema for hotels, rooms, bookings, users
- API endpoints for searching available rooms
- Booking creation with transaction (prevent double booking)
- Admin dashboard showing occupancy rates
- Rate limiting on API routes

---

## CAPSTONE PROJECT

### Project: Build a Full-Stack SaaS Application

Choose from these project ideas:

**Option 1: Project Management Tool**  

- Kanban board with drag-and-drop
- Real-time collaboration
- Team management
- File attachments
- Activity feed

**Option 2: Learning Management System**  

- Course creation with rich text editor
- Video hosting integration
- Quiz system with scoring
- Progress tracking
- Certificate generation

**Option 3: Marketplace Platform**  

- Product listings with search/filter
- Cart and checkout flow
- Payment integration (Stripe)
- Seller dashboard
- Review system

#### Week 11: Planning & Architecture

**Day 1: Project Planning**  

- [ ] Define core features (MVP)
- [ ] Create wireframes for all pages
- [ ] Design database schema
- [ ] Plan API routes
- [ ] Set up project repository
- [ ] Configure CI/CD pipeline

**Day 2: Component Architecture**  

- [ ] Break down into reusable components
- [ ] Define props interfaces
- [ ] Plan state management strategy
- [ ] Set up Storybook for isolated development
- [ ] Create design tokens/themes

**Day 3: Data Layer**  

- [ ] Set up database and ORM
- [ ] Implement authentication
- [ ] Create seed data
- [ ] Write database tests
- [ ] Set up API client with error handling

#### Week 12: Build & Deploy

**Day 1-2: Core Features**  

- [ ] Implement main user flows
- [ ] Build responsive layouts
- [ ] Add form validation
- [ ] Implement error boundaries
- [ ] Write integration tests

**Day 3: Polish & Optimize**  

- [ ] Add loading skeletons
- [ ] Implement optimistic updates
- [ ] Optimize images and fonts
- [ ] Add metadata and SEO
- [ ] Accessibility audit and fixes

**Day 4: Testing & Deployment**  

- [ ] Run full test suite
- [ ] Performance audit (Lighthouse)
- [ ] Security review
- [ ] Deploy to production
- [ ] Set up monitoring and error tracking

**Day 5: Demo Day**  

- [ ] Prepare 5-minute presentation
- [ ] Show live demo
- [ ] Walk through architecture decisions
- [ ] Discuss challenges and learnings
- [ ] Code review session

---

## APPENDIX: Workshop Resources

### Debugging Toolkit

```javascript
// Add to your debugging arsenal

// 1. Conditional breakpoints
debugger; // Stops execution, but only when triggered

// 2. Performance measurement
console.time('expensiveOperation');
expensiveOperation();
console.timeEnd('expensiveOperation');

// 3. Trace function calls
console.trace('Called from:');

// 4. Monitor variables
let count = 0;
// In console: monitor(count)

// 5. Measure renders
function useRenderCount(componentName) {
    const renders = useRef(0);
    console.log(`${componentName} renders: ${++renders.current}`);
}
```

### Common Mistakes & Solutions

| Mistake | Solution |
| --------- | ---------- |
| Mutating state directly | Create new objects/arrays |
| Missing dependency array in useEffect | Follow eslint-plugin-react-hooks |
| Large bundle sizes | Use bundle analyzer, code split |
| Uncontrolled/controlled input mix | Pick one approach, stick with it |
| Prop drilling | Context, composition, or state management |
| Over-optimizing too early | Measure first, then optimize |

### Cheat Sheet: When to Use What

```
Data Fetching:
- Server Components → Default choice
- Route Handlers → When you need request info
- Server Actions → Mutations and forms
- tRPC → Full-stack type safety

State:
- useState → Component-local state
- useReducer → Complex state logic
- Context → Theme, auth, preferences
- Zustand → Client global state
- TanStack Query → Server state

Caching:
- Next.js cache → Page/data cache
- React cache() → Deduplicate requests
- useMemo → Expensive calculations
- memo → Prevent re-renders
```

---

## WORKSHOP COMPLETION CHECKLIST

### Level 1 Graduate

- [ ] Can build a responsive website from scratch
- [ ] Understands how the browser renders pages
- [ ] Can manipulate the DOM with vanilla JavaScript
- [ ] Uses Git for version control
- [ ] Has deployed at least 3 static sites

### Level 2 Graduate

- [ ] Builds applications with React and Next.js
- [ ] Implements proper state management
- [ ] Understands Server vs Client Components
- [ ] Can integrate with APIs and databases
- [ ] Has built and deployed a full-stack app

### Level 3 Graduate

- [ ] Optimizes for Core Web Vitals
- [ ] Writes comprehensive tests
- [ ] Implements advanced patterns (PWA, i18n)
- [ ] Designs scalable component architecture
- [ ] Mentors other developers

### Level 4 Graduate

- [ ] Designs database schemas
- [ ] Builds secure, performant APIs
- [ ] Implements real-time features
- [ ] Manages deployment and CI/CD
- [ ] Can architect full applications

---

*Remember: This workshop is a guide, not a race. Spend more time on concepts you find challenging, and always prioritize understanding over completion speed.*
