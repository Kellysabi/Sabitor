# 🏡 Sabitor - Real Estate Application

A modern, full-featured real estate platform that connects property buyers, sellers, and renters. Built with Next.js, Sabitor provides a seamless property search experience with advanced filtering, interactive maps, and comprehensive property details.

![Next.js](https://img.shields.io/badge/-Next_JS-black?style=for-the-badge&logoColor=white&logo=nextdotjs&color=000000)
![React](https://img.shields.io/badge/-React-black?style=for-the-badge&logoColor=white&logo=react&color=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=06B6D4)

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)
- [API Integration](#api-integration)
- [Screenshots](#screenshots)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

Sabitor is a comprehensive real estate solution designed to simplify the property search and listing process. Whether you're looking to buy, sell, or rent, Sabitor provides all the tools needed to make informed real estate decisions with an intuitive and modern interface.

## ✨ Features

### 🔍 **Property Search & Discovery**
- Advanced search with multiple filters (location, price, property type, bedrooms, bathrooms)
- Interactive map integration for geographic property visualization
- Real-time property availability updates
- Save favorite properties for later viewing

### 🏠 **Property Listings**
- Detailed property information with high-quality images
- Virtual tours and 360° views
- Neighborhood insights and local amenities
- Property history and price trends

### 👤 **User Features**
- User authentication and profile management
- Save searches and get notifications for new listings
- Schedule property viewings directly through the platform
- Contact agents and property owners

### 📊 **Analytics & Tools**
- Mortgage calculator
- Property value estimator
- Market trends and analytics
- Compare multiple properties side-by-side

### 📱 **Responsive Design**
- Fully responsive across all devices
- Mobile-first approach
- Progressive Web App (PWA) capabilities
- Fast loading times with optimized images

### 🔐 **Security**
- Secure authentication system
- Data encryption
- Privacy-focused design
- GDPR compliant

## 🛠️ Tech Stack

**Frontend:**
- Next.js 13+ (App Router)
- React 18
- TypeScript
- Tailwind CSS
- Framer Motion (animations)

**Backend & Services:**
- Node.js
- Express.js
- MongoDB/PostgreSQL
- JWT Authentication

**APIs & Integration:**
- RapidAPI (Bayut Real Estate API)
- Google Maps API
- Payment Gateway (Stripe)
- Email Service (SendGrid/Nodemailer)

**Deployment:**
- Vercel/Netlify
- AWS S3 (image storage)
- MongoDB Atlas/Supabase

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ or 20 (LTS versions recommended)
- npm or yarn
- Git
- MongoDB (local or Atlas)

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/Kellysabi/sabitor.git
cd sabitor
```

2. **Install dependencies**

```bash
npm install
# or
yarn install
```

3. **Set up environment variables**

Create a `.env.local` file in the root directory (see [Environment Variables](#environment-variables) section)

4. **Run the development server**

```bash
npm run dev
# or
yarn dev
```

5. **Open your browser**

Navigate to [http://localhost:3000](http://localhost:3000)

### Build for Production

```bash
npm run build
npm start
```

## ⚙️ Environment Variables

Create a `.env.local` file with the following variables:

```env
# Database
MONGODB_URI=your_mongodb_connection_string
DATABASE_URL=your_database_url

# Authentication
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_nextauth_secret
JWT_SECRET=your_jwt_secret

# APIs
NEXT_PUBLIC_RAPID_API_KEY=your_rapidapi_key
NEXT_PUBLIC_RAPID_API_HOST=bayut.p.rapidapi.com
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_key

# Payment
STRIPE_SECRET_KEY=your_stripe_secret_key
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key

# Email
SENDGRID_API_KEY=your_sendgrid_api_key
EMAIL_FROM=noreply@sabitor.com

# Storage
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_S3_BUCKET=your_s3_bucket_name

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Getting API Keys

- **RapidAPI (Bayut):** [Sign up and subscribe to Bayut API](https://rapidapi.com/apidojo/api/bayut)
- **Google Maps:** [Get API key](https://developers.google.com/maps)
- **Stripe:** [Create account](https://stripe.com/)
- **SendGrid:** [Register here](https://sendgrid.com/)

## 📁 Project Structure

```
sabitor/
├── app/                      # Next.js app directory
│   ├── (auth)/              # Authentication routes
│   ├── (root)/              # Main application routes
│   ├── api/                 # API routes
│   ├── properties/          # Property listing pages
│   └── layout.tsx           # Root layout
├── components/              # Reusable components
│   ├── ui/                  # UI components
│   ├── forms/               # Form components
│   ├── maps/                # Map components
│   └── shared/              # Shared components
├── lib/                     # Utility functions
│   ├── api/                 # API client functions
│   ├── utils/               # Helper functions
│   └── validations/         # Form validations
├── models/                  # Database models
├── public/                  # Static assets
│   ├── images/              # Images
│   └── icons/               # Icons
├── styles/                  # Global styles
├── types/                   # TypeScript types
└── constants/               # Constants and configs
```

## 🔌 API Integration

Sabitor integrates with RapidAPI's Bayut service to provide comprehensive real estate data for properties across the UAE and other regions.

### Property Data API (RapidAPI - Bayut)
```typescript
// Example API call to fetch properties
const fetchProperties = async (filters) => {
  const options = {
    method: 'GET',
    headers: {
      'X-RapidAPI-Key': process.env.NEXT_PUBLIC_RAPID_API_KEY,
      'X-RapidAPI-Host': 'bayut.p.rapidapi.com'
    }
  };
  
  const response = await fetch(
    `https://bayut.p.rapidapi.com/properties/list?locationExternalIDs=${filters.location}&purpose=${filters.purpose}`,
    options
  );
  return response.json();
};
```

### Google Maps Integration
```typescript
// Map initialization
const initMap = () => {
  const map = new google.maps.Map(mapRef.current, {
    center: { lat: 25.2048, lng: 55.2708 }, // Dubai, UAE
    zoom: 12
  });
};
```

## 📸 Screenshots

*Add screenshots of your application here*

- Home page with featured properties
- Property search results
- Property detail page
- User dashboard
- Mobile responsive views

## 🚢 Deployment

### Deploy to Vercel

1. Push your code to GitHub
2. Import project to Vercel
3. Configure environment variables
4. Deploy

```bash
# Or use Vercel CLI
npm install -g vercel
vercel
```

### Deploy to Netlify

```bash
npm run build
netlify deploy --prod
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Developer

**Developed by Sabidev (Kelechi Akwara)**

Full Stack Developer | Software Engineer | Data Science Enthusiast

- 💼 LinkedIn: [Kelechi Akwara](https://www.linkedin.com/in/kelechi-akwara-8a7862248)
- 🐙 GitHub: [@Kellysabi](https://github.com/Kellysabi)
- 📧 Email: [Kelechiemmanuel888@gmail.com](mailto:Kelechiemmanuel888@gmail.com)

*Computer Science graduate from Veritas University Abuja with expertise in full-stack development, cloud architecture, and AI/ML applications.*

## 🙏 Acknowledgments

- Next.js team for the amazing framework
- RapidAPI for property data
- Google Maps for location services
- The open-source community

---

**Built with ❤️ using Next.js, React, and TypeScript**

⭐ Star this repo if you find it helpful!