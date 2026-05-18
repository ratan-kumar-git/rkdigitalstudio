# RK Digital Studio

A comprehensive digital services booking platform built with Next.js, React, MongoDB, and TypeScript. This web application allows users to browse, book, and pay for digital services with an admin dashboard for service management.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Models](#database-models)
- [API Routes](#api-routes)
- [Installation & Setup](#installation--setup)
- [Running the Project](#running-the-project)
- [Environment Variables](#environment-variables)
- [Authentication](#authentication)
- [User Roles](#user-roles)
- [Deployment](#deployment)

## 🎯 Project Overview

**RK Digital Studio** is a full-stack web application designed for digital service providers to showcase their services and manage bookings. It includes:

- **User Portal**: Browse services, view details, make bookings, and track orders
- **Admin Portal**: Manage services, bookings, messages, and business analytics
- **Authentication System**: Secure sign-in/sign-up with email and password
- **Payment Integration**: Support for UPI and cash payment modes
- **Media Management**: Image and video handling with ImageKit integration
- **Booking Management**: Complete booking lifecycle from pending to completed
- **Messaging System**: Communication between users and admin

## ✨ Features

### User Features
- 🔐 User authentication (Sign up, Sign in, Profile management)
- 🔍 Browse and search services
- 📄 View detailed service information with images, videos, and packages
- 📦 Package selection with different pricing tiers
- 🛒 Service booking with date selection
- 💳 Multiple payment options (UPI, Cash)
- 📊 View booking history and status
- 📧 Contact and messaging system
- 📱 Responsive mobile-friendly interface

### Admin Features
- 🔐 Admin authentication and authorization
- ➕ Add, edit, and delete services
- 🏷️ Manage service packages and pricing
- 🖼️ Upload and manage service images and videos
- 📦 Edit service descriptions and details
- 📋 View all bookings and manage their status
- 💰 Track payment status and modes
- 📊 Dashboard with business analytics
- 📧 Manage user messages and inquiries
- 👤 Manage admin profile

## 🛠️ Tech Stack

### Frontend
- **Next.js 16.0.1** - React framework with App Router
- **React 19.2.0** - UI library
- **TypeScript 5** - Type safety
- **Tailwind CSS 4** - Utility-first CSS framework
- **Radix UI** - Accessible component library
  - Avatar, Dialog, Dropdown Menu, Label, Scroll Area, Select, Separator, Popover, Slot
- **Lucide React** - Icon library
- **React Hot Toast** - Toast notifications
- **React Day Picker** - Date picker component
- **Date-fns** - Date utility library

### Backend
- **Next.js API Routes** - Backend endpoints
- **MongoDB** - NoSQL database
- **Mongoose 8.19.2** - MongoDB object modeling
- **Better Auth 1.3.34** - Authentication framework

### Media & Files
- **ImageKit** - Image optimization and hosting
- **@imagekit/next** - Next.js ImageKit integration

### Development Tools
- **ESLint 9** - Code linting
- **TypeScript** - Type checking
- **PostCSS** - CSS transformations

## 📁 Project Structure

```
rkdigitalstudio/
├── app/                           # Next.js App Router
│   ├── globals.css               # Global styles
│   ├── layout.tsx                # Root layout
│   ├── not-found.tsx             # 404 page
│   ├── (auth)/                   # Authentication routes (private)
│   │   ├── signin/               # User login page
│   │   └── signup/               # User registration page
│   ├── (home)/                   # User portal routes
│   │   ├── page.tsx              # Home/landing page
│   │   ├── layout.tsx            # Home layout with navbar & footer
│   │   ├── about/                # About page
│   │   ├── booking/              # Booking pages
│   │   │   └── [serviceId]/[packageId]/ # Specific booking
│   │   ├── contact/              # Contact page
│   │   ├── dashboard/            # User dashboard
│   │   ├── profile/              # User profile
│   │   ├── services/             # Services listing
│   │   │   └── [id]/             # Service details
│   │   └── unauthorized/         # Unauthorized access page
│   ├── admin/                    # Admin portal routes
│   │   ├── layout.tsx            # Admin layout
│   │   ├── page.tsx              # Admin dashboard
│   │   ├── add-service/          # Add/edit services
│   │   │   └── [id]/             # Edit specific service
│   │   ├── booking/              # Manage bookings
│   │   ├── dashboard/            # Analytics dashboard
│   │   ├── message/              # Message management
│   │   ├── profile/              # Admin profile
│   │   ├── services/             # View all services
│   │   └── service-details/      # Manage service details
│   │       └── [id]/
│   │           ├── description/  # Edit service description
│   │           ├── images/       # Manage images
│   │           ├── packages/     # Manage packages
│   │           └── videos/       # Manage videos
│   └── api/                      # API routes
│       ├── auth/[...all]/        # Authentication endpoints
│       ├── bookings/             # Booking CRUD operations
│       ├── dashboard/            # Dashboard data
│       ├── imagekit/delete/      # ImageKit deletion
│       ├── message/              # Messaging endpoints
│       ├── service/              # Service CRUD operations
│       ├── service-details/      # Service details endpoints
│       ├── track-visit/          # Analytics tracking
│       └── upload-auth/          # ImageKit auth tokens
├── components/                   # Reusable React components
│   ├── AdminService/             # Admin service components
│   ├── Home/                     # Home page sections
│   │   ├── HeroSection.tsx
│   │   ├── HowItWorks.tsx
│   │   ├── Notification.tsx
│   │   ├── Packages.tsx
│   │   ├── Portfolio.tsx
│   │   ├── ServicesSection.tsx
│   │   ├── Testimonials.tsx
│   │   └── VideoSamples.tsx
│   ├── layout/                   # Layout components
│   │   ├── Footer.tsx
│   │   ├── LoadingScreen.tsx
│   │   ├── Logo.tsx
│   │   ├── Navbar.tsx
│   │   └── UserMenu.tsx
│   ├── service/                  # Service-related components
│   │   ├── Heading.tsx
│   │   ├── ImgGallery.tsx
│   │   ├── PackageCard.tsx
│   │   ├── Packages.tsx
│   │   ├── ServiceCard.tsx
│   │   ├── ServiceVideos.tsx
│   │   └── type.ts
│   └── ui/                       # UI component library
│       ├── avatar.tsx
│       ├── badge.tsx
│       ├── button.tsx
│       ├── card.tsx
│       ├── dialog.tsx
│       ├── dropdown-menu.tsx
│       ├── input.tsx
│       ├── scroll-area.tsx
│       ├── select.tsx
│       ├── separator.tsx
│       ├── spinner.tsx
│       └── textarea.tsx
├── lib/                          # Utility functions and configurations
│   ├── auth.ts                  # Better Auth configuration
│   ├── auth-client.ts           # Client-side auth utils
│   ├── apiAuth.ts               # API authentication helpers
│   ├── dbConnect.ts             # MongoDB connection
│   ├── imageClintAuth.ts        # ImageKit client auth
│   └── utils.ts                 # General utility functions
├── models/                       # Mongoose database schemas
│   ├── Service.ts               # Service schema
│   ├── ServiceDetail.ts         # Service details schema
│   ├── Booking.ts               # Booking schema
│   ├── Message.ts               # Message schema
│   └── Visit.ts                 # Visit tracking schema
├── public/                       # Static assets
├── components.json               # Shadcn components config
├── next.config.ts               # Next.js configuration
├── tsconfig.json                # TypeScript configuration
├── tailwind.config.js           # Tailwind CSS configuration
├── postcss.config.mjs           # PostCSS configuration
├── eslint.config.mjs            # ESLint configuration
├── package.json                 # Project dependencies
└── README.md                    # This file
```

## 🗄️ Database Models

### Service
Represents a digital service offered by the studio.

```typescript
{
  slug: string (unique)
  title: string
  description: string
  imageUrl: string
  imageFileId: string
  createdAt: Date
  updatedAt: Date
}
```

### ServiceDetail
Contains detailed information about a service including packages, images, and videos.

```typescript
{
  serviceId: ObjectId (ref: Service)
  title: string
  description: string
  coverImage?: {
    imageUrl: string
    imageFileId: string
    thumbnailUrl?: string
  }
  packages: [{
    name: string
    price: string
    features: string[]
    highlight?: boolean
  }]
  gallery: [{
    imageUrl: string
    imageFileId: string
    thumbnailUrl?: string
  }]
  videoSamples?: string[]
  createdAt: Date
  updatedAt: Date
}
```

### Booking
Stores booking information and payment details.

```typescript
{
  userId: ObjectId (ref: User)
  serviceDetailId: ObjectId
  packageId: ObjectId
  fullName: string
  email: string
  phone: string (10 digits)
  address: string
  serviceTitle: string
  packageName: string
  packagePrice: string
  packageFeatures: string[]
  bookingDate: Date
  paymentMode: "upi" | "cash"
  amountPaid: number
  paymentStatus: "pending" | "partial" | "paid" | "refunded" | "failed"
  status: "pending" | "confirmed" | "completed" | "cancelled"
  createdAt: Date
  updatedAt: Date
}
```

### Message
Stores user messages and inquiries.

```typescript
{
  name: string
  email: string
  phone: string
  subject: string
  message: string
  createdAt: Date
}
```

### Visit
Tracks user visits for analytics.

```typescript
{
  serviceId: ObjectId
  createdAt: Date
}
```

## 🔌 API Routes

### Authentication (`/api/auth/[...all]`)
- Email & password authentication
- User registration and login
- Session management

### Services (`/api/service`)
- `GET /api/service` - Get all services
- `GET /api/service/[id]` - Get service by ID
- `POST /api/service` - Create service (Admin)
- `PUT /api/service/[id]` - Update service (Admin)
- `DELETE /api/service/[id]` - Delete service (Admin)

### Service Details (`/api/service-details`)
- `GET /api/service-details/[id]` - Get service details
- `POST /api/service-details` - Create details
- `PUT /api/service-details/[id]` - Update details

### Bookings (`/api/bookings`)
- `GET /api/bookings` - Get all bookings (Admin)
- `GET /api/bookings/[id]` - Get booking by ID
- `POST /api/bookings` - Create booking
- `PUT /api/bookings/[id]` - Update booking status

### Messages (`/api/message`)
- `GET /api/message` - Get all messages (Admin)
- `POST /api/message` - Create message
- `DELETE /api/message/[id]` - Delete message

### Media (`/api/upload-auth`, `/api/imagekit/delete`)
- Upload authentication tokens
- Image deletion from ImageKit

### Analytics (`/api/track-visit`, `/api/dashboard`)
- Track service visits
- Get dashboard statistics

## 🔐 Authentication

The application uses **Better Auth** for authentication with the following features:

- Email & password-based authentication
- MongoDB as the database adapter
- Session management
- User roles (User, Admin)
- Protected routes based on user roles

### Authentication Flow
1. Users sign up with email and password
2. Credentials are validated and stored securely in MongoDB
3. Sessions are created upon successful login
4. Admin routes are protected with role-based access control

## 👥 User Roles

### User Role
- Browse services
- Make bookings
- View booking history
- Edit profile
- Contact admin

### Admin Role
- Create and manage services
- Upload images and videos
- Manage bookings and payment status
- View and respond to messages
- Access analytics dashboard

## ⚙️ Installation & Setup

### Prerequisites
- Node.js 18+ or 20+
- npm or yarn
- MongoDB instance (local or cloud)
- ImageKit account (for image hosting)

### 1. Clone the Repository
```bash
git clone <repository-url>
cd rkdigitalstudio
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Variables
Create a `.env.local` file in the root directory:

```env
# MongoDB
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<database>

# ImageKit
NEXT_PUBLIC_IMAGEKIT_PUBLIC_KEY=<your-public-key>
IMAGEKIT_PRIVATE_KEY=<your-private-key>
IMAGEKIT_URL_ENDPOINT=https://ik.imagekit.io/<account-id>

# Better Auth
BETTER_AUTH_URL=http://localhost:3000
BETTER_AUTH_SECRET=<generate-a-random-secret>

# Optional: Admin credentials
NEXT_PUBLIC_ADMIN_EMAIL=admin@example.com
```

## 🚀 Running the Project

### Development Mode
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production
```bash
npm run build
```

### Start Production Server
```bash
npm start
```

### Linting
```bash
npm run lint
```

## 📋 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `MONGODB_URI` | MongoDB connection string | ✅ |
| `NEXT_PUBLIC_IMAGEKIT_PUBLIC_KEY` | ImageKit public key | ✅ |
| `IMAGEKIT_PRIVATE_KEY` | ImageKit private key | ✅ |
| `IMAGEKIT_URL_ENDPOINT` | ImageKit URL endpoint | ✅ |
| `BETTER_AUTH_URL` | Application base URL | ✅ |
| `BETTER_AUTH_SECRET` | Secret key for auth | ✅ |

## 🌐 Deployment

### Deploy on Vercel (Recommended)

1. Push your code to GitHub
2. Go to [Vercel](https://vercel.com)
3. Import your GitHub repository
4. Add environment variables in project settings
5. Deploy

**Note:** Ensure MongoDB and ImageKit credentials are properly configured in Vercel environment variables.

### Deploy on Other Platforms
- Ensure Node.js 18+ is available
- Set all required environment variables
- Build: `npm run build`
- Start: `npm start`

## 📚 Key Technologies

- **Next.js** - Modern React framework with server-side rendering
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework
- **MongoDB + Mongoose** - NoSQL database
- **Better Auth** - Secure authentication
- **ImageKit** - Media hosting and optimization
- **Radix UI** - Accessible component library

## 🔄 Project Workflow

1. **Frontend**: Users interact with the Next.js application
2. **API Routes**: Next.js API routes handle requests and business logic
3. **Database**: Mongoose models interact with MongoDB
4. **Media**: ImageKit handles image uploads and optimization
5. **Authentication**: Better Auth manages user sessions and security

## 📝 Development Guidelines

- Use TypeScript for type safety
- Follow the existing component structure
- Use Tailwind CSS for styling
- Keep API routes modular and organized
- Implement proper error handling
- Add loading states for async operations
- Use React Hot Toast for notifications

## 🐛 Troubleshooting

### MongoDB Connection Issues
- Ensure MONGODB_URI is correct
- Check IP whitelist in MongoDB Atlas
- Verify database exists

### ImageKit Integration
- Verify public and private keys
- Check ImageKit URL endpoint format
- Ensure images are in correct folder structure

### Authentication Issues
- Clear browser cookies and cache
- Verify BETTER_AUTH_URL matches your domain
- Check BETTER_AUTH_SECRET is set

## 📧 Support

For issues or questions, please contact the development team or create an issue in the repository.

---

**Version**: 0.1.0  
**Last Updated**: May 2026  
**Built with** ❤️ **using Next.js**
