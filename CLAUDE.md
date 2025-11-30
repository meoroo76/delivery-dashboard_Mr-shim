# CLAUDE.md - AI Assistant Guide for Delivery Dashboard

## Project Overview

**Project Name:** delivery-dashboard_Mr-shim
**Type:** Delivery Dashboard Application
**Purpose:** A comprehensive dashboard system for managing and monitoring delivery operations
**Status:** Initial Development Phase

## Repository Structure

This is a fresh repository. When building out the codebase, follow this recommended structure:

```
delivery-dashboard_Mr-shim/
├── src/                    # Source code
│   ├── components/         # Reusable UI components
│   ├── pages/             # Page components/routes
│   ├── services/          # API and business logic services
│   ├── hooks/             # Custom React hooks (if React)
│   ├── utils/             # Utility functions
│   ├── types/             # TypeScript type definitions
│   ├── styles/            # Global styles and themes
│   ├── assets/            # Static assets (images, icons)
│   └── config/            # Configuration files
├── public/                # Public static files
├── tests/                 # Test files
│   ├── unit/              # Unit tests
│   ├── integration/       # Integration tests
│   └── e2e/               # End-to-end tests
├── docs/                  # Documentation
├── .github/               # GitHub workflows and templates
└── config/                # Build and deployment configs
```

## Technology Stack Recommendations

### Frontend
- **Framework:** React with TypeScript (recommended) or Next.js for SSR
- **State Management:** React Context API, Redux Toolkit, or Zustand
- **UI Library:** Material-UI, Ant Design, or Tailwind CSS
- **Charts/Visualization:** Chart.js, Recharts, or D3.js
- **Date/Time:** date-fns or dayjs
- **HTTP Client:** axios or fetch API
- **Forms:** React Hook Form with Zod validation

### Backend (if applicable)
- **Runtime:** Node.js with Express or Next.js API routes
- **Database:** PostgreSQL, MongoDB, or Firebase
- **ORM:** Prisma, TypeORM, or Mongoose
- **Authentication:** JWT, NextAuth.js, or Auth0
- **Real-time:** Socket.io or Server-Sent Events

### DevOps
- **Package Manager:** npm, yarn, or pnpm
- **Build Tool:** Vite, webpack, or Next.js built-in
- **Linting:** ESLint with TypeScript support
- **Formatting:** Prettier
- **Testing:** Jest, Vitest, React Testing Library
- **E2E Testing:** Playwright or Cypress
- **CI/CD:** GitHub Actions

## Core Features for Delivery Dashboard

When implementing features, prioritize these common delivery dashboard requirements:

### 1. Dashboard Overview
- Real-time delivery statistics (total deliveries, pending, completed, failed)
- Active delivery map with live tracking
- Performance metrics (on-time delivery rate, average delivery time)
- Revenue and order value analytics
- Driver availability and status

### 2. Order Management
- Order list with filtering and search
- Order details view
- Order status tracking (pending, assigned, in-transit, delivered, failed)
- Order creation and editing
- Bulk operations support

### 3. Delivery Tracking
- Real-time GPS tracking integration
- Route optimization
- Estimated time of arrival (ETA) calculations
- Delivery proof (signature, photo)
- Delivery history and timeline

### 4. Driver Management
- Driver profiles and information
- Driver performance metrics
- Shift scheduling
- Driver assignments and workload
- Communication tools

### 5. Analytics & Reports
- Daily/weekly/monthly reports
- Custom date range analytics
- Export functionality (PDF, Excel, CSV)
- Performance dashboards
- Trend analysis

### 6. Notifications
- Real-time alerts for critical events
- Email/SMS notifications
- Push notifications
- Notification preferences

### 7. Settings & Configuration
- User management and roles
- System configuration
- API integrations
- Customization options

## Development Workflows

### Starting a New Feature

1. **Plan First**: Use TodoWrite to break down the feature into tasks
2. **Read Existing Code**: Always read related files before making changes
3. **Follow Patterns**: Maintain consistency with existing code patterns
4. **Test**: Write tests for new functionality
5. **Document**: Update relevant documentation

### Git Workflow

**Current Branch:** `claude/claude-md-miljpf2v4nsxx6rz-01VUxwvYuAvQXmzrjsNcHuw5`

1. All development happens on feature branches prefixed with `claude/`
2. Commit messages should be clear and descriptive:
   - `feat: add real-time delivery tracking`
   - `fix: resolve map rendering issue`
   - `refactor: optimize order list query`
   - `docs: update API documentation`
3. Push using: `git push -u origin <branch-name>`
4. Branch names must start with `claude/` and end with session ID

### Code Review Checklist

Before committing code, verify:
- [ ] Code follows existing patterns and conventions
- [ ] No console.logs or debug code left behind
- [ ] Error handling is implemented
- [ ] Input validation is in place
- [ ] Responsive design works on mobile/tablet/desktop
- [ ] No security vulnerabilities (XSS, SQL injection, etc.)
- [ ] Performance considerations addressed
- [ ] TypeScript types are properly defined
- [ ] Tests are passing
- [ ] Documentation is updated

## Coding Conventions

### General Principles
- **KISS (Keep It Simple, Stupid)**: Avoid over-engineering
- **DRY (Don't Repeat Yourself)**: Extract reusable logic
- **YAGNI (You Aren't Gonna Need It)**: Don't add unused features
- **Single Responsibility**: Each function/component does one thing well

### TypeScript/JavaScript
```typescript
// Use descriptive names
const fetchDeliveryOrders = async () => { /* ... */ }

// Use const by default, let when reassignment needed
const API_ENDPOINT = '/api/deliveries';
let currentPage = 1;

// Use async/await over promises
async function getOrderById(id: string) {
  try {
    const response = await fetch(`/api/orders/${id}`);
    return await response.json();
  } catch (error) {
    console.error('Failed to fetch order:', error);
    throw error;
  }
}

// Use type definitions
interface DeliveryOrder {
  id: string;
  customerId: string;
  driverId?: string;
  status: OrderStatus;
  items: OrderItem[];
  totalAmount: number;
  createdAt: Date;
  deliveredAt?: Date;
}

type OrderStatus = 'pending' | 'assigned' | 'in-transit' | 'delivered' | 'cancelled';
```

### React Components
```typescript
// Use functional components with TypeScript
interface DeliveryCardProps {
  order: DeliveryOrder;
  onStatusChange?: (orderId: string, newStatus: OrderStatus) => void;
}

export const DeliveryCard: React.FC<DeliveryCardProps> = ({ order, onStatusChange }) => {
  // Custom hooks at the top
  const { updateOrder } = useOrderService();

  // State
  const [isLoading, setIsLoading] = useState(false);

  // Effects
  useEffect(() => {
    // Effect logic
  }, [dependencies]);

  // Event handlers
  const handleStatusChange = async (newStatus: OrderStatus) => {
    setIsLoading(true);
    try {
      await updateOrder(order.id, { status: newStatus });
      onStatusChange?.(order.id, newStatus);
    } catch (error) {
      // Handle error
    } finally {
      setIsLoading(false);
    }
  };

  // Render
  return (
    <div className="delivery-card">
      {/* JSX */}
    </div>
  );
};
```

### File Naming
- **Components:** PascalCase - `DeliveryCard.tsx`, `OrderList.tsx`
- **Utilities:** camelCase - `formatDate.ts`, `apiClient.ts`
- **Hooks:** camelCase with 'use' prefix - `useDeliveries.ts`, `useAuth.ts`
- **Types:** PascalCase - `types.ts`, `DeliveryTypes.ts`
- **Constants:** UPPER_SNAKE_CASE in file - `constants.ts`

### CSS/Styling
- Use CSS modules or styled-components for component scoping
- Follow BEM naming if using plain CSS: `.delivery-card__header--active`
- Use CSS variables for theming
- Mobile-first responsive design

## API Integration Guidelines

### REST API Structure
```typescript
// Base URL configuration
const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:3000/api';

// API endpoints
const ENDPOINTS = {
  orders: '/orders',
  deliveries: '/deliveries',
  drivers: '/drivers',
  analytics: '/analytics',
} as const;

// API client with error handling
class ApiClient {
  private baseURL: string;

  constructor(baseURL: string) {
    this.baseURL = baseURL;
  }

  async get<T>(endpoint: string): Promise<T> {
    const response = await fetch(`${this.baseURL}${endpoint}`);
    if (!response.ok) throw new Error(`API Error: ${response.statusText}`);
    return response.json();
  }

  // POST, PUT, DELETE methods...
}
```

### WebSocket for Real-time Updates
```typescript
// Real-time delivery tracking
const socket = io(SOCKET_URL);

socket.on('delivery:update', (data) => {
  // Update delivery status in real-time
});

socket.on('driver:location', (data) => {
  // Update driver location on map
});
```

## Security Considerations

### Authentication & Authorization
- Implement JWT-based authentication
- Store tokens securely (httpOnly cookies preferred)
- Validate user permissions on all protected routes
- Implement role-based access control (RBAC)

### Data Validation
- Validate all user inputs on both client and server
- Use validation libraries (Zod, Yup, Joi)
- Sanitize data before displaying to prevent XSS
- Use parameterized queries to prevent SQL injection

### Sensitive Data
- Never commit API keys, secrets, or credentials
- Use environment variables for configuration
- Implement proper CORS policies
- Use HTTPS in production
- Implement rate limiting on API endpoints

## Performance Optimization

### Frontend
- **Code Splitting:** Lazy load routes and heavy components
- **Memoization:** Use React.memo, useMemo, useCallback appropriately
- **Virtual Scrolling:** For long lists (react-window, react-virtualized)
- **Image Optimization:** Use WebP format, lazy loading, responsive images
- **Bundle Size:** Analyze with webpack-bundle-analyzer
- **Caching:** Implement service workers for offline support

### Backend
- **Database Indexing:** Index frequently queried fields
- **Query Optimization:** Avoid N+1 queries, use eager loading
- **Caching Layer:** Redis for frequently accessed data
- **Pagination:** Implement cursor or offset pagination
- **Rate Limiting:** Prevent API abuse

## Testing Strategy

### Unit Tests
```typescript
// Example: Testing a utility function
import { calculateDeliveryETA } from './deliveryUtils';

describe('calculateDeliveryETA', () => {
  it('should calculate correct ETA based on distance and speed', () => {
    const distance = 10; // km
    const speed = 40; // km/h
    const eta = calculateDeliveryETA(distance, speed);
    expect(eta).toBe(15); // minutes
  });
});
```

### Integration Tests
```typescript
// Example: Testing API integration
describe('Order API', () => {
  it('should fetch orders successfully', async () => {
    const orders = await api.getOrders();
    expect(Array.isArray(orders)).toBe(true);
    expect(orders[0]).toHaveProperty('id');
  });
});
```

### E2E Tests
```typescript
// Example: Playwright test
test('user can create new delivery order', async ({ page }) => {
  await page.goto('/orders/new');
  await page.fill('[name="customerName"]', 'John Doe');
  await page.fill('[name="address"]', '123 Main St');
  await page.click('button[type="submit"]');
  await expect(page.locator('.success-message')).toBeVisible();
});
```

## Accessibility (a11y)

- Use semantic HTML elements
- Provide alt text for images
- Ensure keyboard navigation works
- Use ARIA labels where appropriate
- Maintain sufficient color contrast (WCAG AA minimum)
- Test with screen readers
- Support reduced motion preferences

## Environment Setup

### Prerequisites
When setting up the project, document:
- Node.js version (use .nvmrc file)
- Package manager version
- Required environment variables
- External dependencies (databases, APIs)

### Environment Variables Template
```env
# API Configuration
REACT_APP_API_URL=http://localhost:3000/api
REACT_APP_SOCKET_URL=ws://localhost:3000

# Map Services
REACT_APP_GOOGLE_MAPS_API_KEY=your_key_here
REACT_APP_MAPBOX_TOKEN=your_token_here

# Authentication
REACT_APP_AUTH_DOMAIN=your_auth_domain
REACT_APP_CLIENT_ID=your_client_id

# Feature Flags
REACT_APP_ENABLE_ANALYTICS=true
REACT_APP_ENABLE_NOTIFICATIONS=true
```

## AI Assistant Best Practices

### When Working on This Project

1. **Always Read Before Modifying**
   - Read existing files before making changes
   - Understand the current implementation patterns
   - Don't propose changes to code you haven't read

2. **Use TodoWrite for Complex Tasks**
   - Break down features into smaller tasks
   - Track progress systematically
   - Mark tasks complete immediately after finishing

3. **Follow Existing Patterns**
   - Maintain consistency with existing code
   - Don't refactor unless explicitly requested
   - Keep solutions simple and focused

4. **Security First**
   - Check for common vulnerabilities (OWASP Top 10)
   - Validate all inputs
   - Handle errors gracefully
   - Don't expose sensitive information

5. **Don't Over-Engineer**
   - Only add what's requested
   - Avoid premature abstractions
   - Don't add extra features "just in case"
   - Keep it simple and maintainable

6. **Testing Matters**
   - Write tests for new functionality
   - Run existing tests before committing
   - Fix broken tests immediately

7. **Document as You Go**
   - Update this file when architecture changes
   - Add comments for complex logic
   - Keep README.md up to date

## Common Patterns & Examples

### State Management Pattern
```typescript
// Context for global state
export const DeliveryContext = createContext<DeliveryContextType | undefined>(undefined);

export const DeliveryProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [deliveries, setDeliveries] = useState<Delivery[]>([]);
  const [loading, setLoading] = useState(false);

  const fetchDeliveries = async () => {
    setLoading(true);
    try {
      const data = await api.getDeliveries();
      setDeliveries(data);
    } catch (error) {
      console.error('Failed to fetch deliveries:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <DeliveryContext.Provider value={{ deliveries, loading, fetchDeliveries }}>
      {children}
    </DeliveryContext.Provider>
  );
};

// Custom hook for consuming context
export const useDeliveries = () => {
  const context = useContext(DeliveryContext);
  if (!context) throw new Error('useDeliveries must be used within DeliveryProvider');
  return context;
};
```

### Error Boundary Pattern
```typescript
class DeliveryErrorBoundary extends React.Component<
  { children: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Delivery Dashboard Error:', error, errorInfo);
    // Log to error tracking service
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback />;
    }
    return this.props.children;
  }
}
```

### Data Fetching Hook Pattern
```typescript
export const useDeliveryData = (orderId: string) => {
  const [data, setData] = useState<DeliveryOrder | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    let mounted = true;

    const fetchData = async () => {
      try {
        setLoading(true);
        const result = await api.getOrder(orderId);
        if (mounted) setData(result);
      } catch (err) {
        if (mounted) setError(err as Error);
      } finally {
        if (mounted) setLoading(false);
      }
    };

    fetchData();

    return () => {
      mounted = false;
    };
  }, [orderId]);

  return { data, loading, error };
};
```

## Deployment Considerations

### Build Process
```bash
# Install dependencies
npm install

# Run linting
npm run lint

# Run tests
npm test

# Build for production
npm run build

# Preview production build
npm run preview
```

### Production Checklist
- [ ] Environment variables configured
- [ ] API endpoints point to production
- [ ] Error tracking enabled (Sentry, LogRocket)
- [ ] Analytics configured
- [ ] HTTPS enabled
- [ ] Compression enabled
- [ ] Caching headers configured
- [ ] Security headers set
- [ ] Performance monitoring active
- [ ] Backup strategy in place

### Monitoring
- Set up application monitoring (New Relic, Datadog)
- Configure error tracking (Sentry)
- Implement logging strategy
- Set up uptime monitoring
- Track key metrics (response time, error rate, user engagement)

## Resources & References

### Documentation Links
- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [MDN Web Docs](https://developer.mozilla.org/)
- [OWASP Security Guide](https://owasp.org/)

### Useful Tools
- **Design:** Figma, Adobe XD
- **API Testing:** Postman, Insomnia
- **Database:** pgAdmin, MongoDB Compass
- **Performance:** Lighthouse, WebPageTest
- **Version Control:** Git, GitHub

## Changelog

### 2025-11-30
- Initial CLAUDE.md created
- Established project structure and conventions
- Documented best practices for delivery dashboard development
- Set up guidelines for AI assistants

---

**Note for AI Assistants:** This document is your primary reference for working on this project. Keep it updated as the codebase evolves. When in doubt, refer to this guide and ask for clarification before making significant architectural decisions.
