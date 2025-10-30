# RestoTunsi - Complete Restaurant Cost Control Platform

## Overview
RestoTunsi is a comprehensive restaurant cost control platform specifically designed for Tunisian restaurant owners. This full-stack web application provides complete SaaS functionality with user authentication, database storage, responsive dashboard, and multi-language support.

## Features

### 🏠 Landing Page
- Modern hero section with value proposition
- Features showcase with interactive elements
- Pricing section with subscription plans
- Testimonials from Tunisian restaurant owners
- Language switcher (Arabic/French)

### 🔐 Authentication System
- Secure login/signup with email/phone
- Multi-tenant architecture
- Session management with protected routes
- Mock authentication for demonstration

### 📊 Dashboard
- Key metrics cards (Today's Sales, Costs, Profit, Cost Percentage)
- Interactive charts (profit trend, cost vs revenue)
- Quick actions for adding sales and purchases
- Recent activity feed
- Real-time calculations

### 💰 Sales Management
- Complete CRUD operations for sales
- Category-based sales (Dine-in, Delivery, Takeaway)
- Advanced filtering and search
- Export functionality

### 🛒 Purchases Management
- Ingredient and purchase tracking
- Category-based purchases (Meat, Vegetables, Dairy, etc.)
- Supplier management
- Unit conversion support
- Cost tracking per ingredient

### 📈 Analytics & Reporting
- Advanced charts and visualizations
- Monthly performance overview
- Cost percentage trend analysis
- Category-wise spending breakdown
- Top selling items analysis
- PDF and Excel export capabilities

### 🌍 Internationalization
- Complete Arabic (RTL) and French (LTR) support
- Dynamic language switching
- Locale-specific formatting
- Cultural adaptation

### ⚙️ Settings
- Restaurant information management
- Language preferences
- Notification settings
- Subscription management
- Security settings

## Technology Stack

### Frontend
- **Next.js 14+** with App Router
- **React 18** with Server Components
- **TypeScript** for type safety
- **Tailwind CSS** for styling
- **Recharts** for data visualization
- **Lucide React** for icons

### Backend & Database
- **Supabase** (configured for demonstration)
- **PostgreSQL** database
- **JWT authentication**
- **Real-time subscriptions**

### Libraries & Tools
- **PDF Export**: jsPDF
- **Excel Export**: xlsx
- **Date Handling**: date-fns
- **Internationalization**: next-i18next
- **Form Validation**: Built-in React validation

## Installation & Setup

### Prerequisites
- Node.js 18+
- npm or yarn
- Git

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd restotunsi
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Environment Configuration**
   Create a `.env.local` file:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. **Open your browser**
   Navigate to `http://localhost:3000`

### Demo Credentials
- **Email**: demo@restotunsi.com
- **Password**: demo123

## Database Schema

### Users Table
```sql
CREATE TABLE profiles (
  id UUID PRIMARY KEY,
  restaurant_name TEXT NOT NULL,
  phone TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  subscription_status TEXT DEFAULT 'trial'
);
```

### Sales Table
```sql
CREATE TABLE sales (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  profile_id UUID REFERENCES profiles(id),
  date DATE NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  category TEXT NOT NULL,
  notes TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Purchases Table
```sql
CREATE TABLE purchases (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  profile_id UUID REFERENCES profiles(id),
  date DATE NOT NULL,
  ingredient_name TEXT NOT NULL,
  category TEXT NOT NULL,
  quantity DECIMAL(10,2) NOT NULL,
  unit TEXT NOT NULL,
  cost DECIMAL(10,2) NOT NULL,
  supplier TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

## Business Logic

### Calculations
- **Daily Profit** = Total Sales - Total Purchases
- **Cost Percentage** = (Total Purchases / Total Sales) × 100
- **Monthly Totals** = Sum of daily values for the month

### Multi-tenancy
- Each restaurant sees only their data
- User authentication ensures data isolation
- Profile-based data filtering

## Deployment

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Configure environment variables
3. Deploy with automatic builds

### Other Platforms
- **Netlify**: Static site deployment
- **AWS**: EC2 or Lambda deployment
- **DigitalOcean**: Droplet deployment

## Mobile Optimization

The application is fully responsive with:
- Mobile-first design approach
- Touch-friendly interfaces
- Optimized navigation for small screens
- Swipe gestures for data tables
- Collapsible sidebar for mobile

## Internationalization Features

### Arabic Support
- Right-to-left (RTL) layout
- Arabic font (Cairo)
- Cultural number formatting
- Hijri calendar support (future)

### French Support
- Left-to-right (LTR) layout
- French typography
- European number formatting
- French date formats

## Security Features

- JWT-based authentication
- Protected API routes
- Input validation and sanitization
- XSS protection
- CSRF protection
- Secure session management

## Performance Optimizations

- **Code Splitting**: Automatic with Next.js
- **Image Optimization**: Next.js Image component
- **Lazy Loading**: For charts and heavy components
- **Caching**: Browser and server-side caching
- **Compression**: Gzip/Brotli compression

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support or questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

## Roadmap

### Phase 1 (Current)
- ✅ Basic functionality
- ✅ Authentication system
- ✅ Dashboard and analytics
- ✅ Multi-language support

### Phase 2 (Future)
- 📱 Native mobile app
- 🤖 AI-powered insights
- 📊 Advanced reporting
- 🔗 Third-party integrations

### Phase 3 (Future)
- 🏪 Multi-location support
- 👥 Team management
- 📱 Customer app integration
- 🚚 Delivery management

---

**RestoTunsi** - Empowering Tunisian restaurants with modern cost control technology.