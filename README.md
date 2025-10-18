# HealthMate – Sehat ka Smart Dost

A modern AI-powered health companion app built with Next.js 15, featuring medical report management, health vitals tracking, and AI-powered insights.

## 🚀 Features

- **Authentication**: Secure login/register with NextAuth.js
- **Medical Reports**: Upload and manage medical documents with ImageKit
- **Health Vitals**: Track blood pressure, heart rate, weight, and more
- **Timeline View**: Chronological health history
- **AI Integration**: Placeholder for AI-powered report analysis
- **Responsive Design**: Modern UI with dark/light mode
- **Modern UI**: Glassmorphic design with Framer Motion animations

## 🛠️ Tech Stack

- **Frontend**: Next.js 15 (App Router), React, TypeScript
- **Styling**: Tailwind CSS
- **Authentication**: NextAuth.js with Credentials Provider
- **Database**: MongoDB Atlas with Mongoose
- **File Storage**: ImageKit
- **Animations**: Framer Motion
- **Forms**: React Hook Form
- **Theme**: next-themes

## 📦 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd healthmate
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp env.example .env.local
```

4. Configure your environment variables in `.env.local`:
```env
# Database
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/healthmate?retryWrites=true&w=majority

# NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key-here

# ImageKit
IMAGEKIT_PUBLIC_KEY=your-imagekit-public-key
IMAGEKIT_PRIVATE_KEY=your-imagekit-private-key
IMAGEKIT_URL_ENDPOINT=https://ik.imagekit.io/your-imagekit-id
```

5. Run the development server:
```bash
npm run dev
```

6. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🎨 Design System

### Color Palette
- **Primary**: `#1f8ef1`
- **Dark Background**: `rgba(17, 25, 40, 0.75)` with `backdrop-filter: blur(19px) saturate(180%)`
- **Light Mode**: White base with soft grey overlays (`#dddddd35`)

### Typography
- **Font Family**: 'Lucida Sans', 'Lucida Sans Regular', 'Lucida Grande', 'Lucida Sans Unicode', Geneva, Verdana, sans-serif

### Components
- **Glassmorphic Design**: Soft shadows, blur effects, rounded edges
- **Smooth Animations**: Framer Motion for page transitions and interactions
- **Responsive Layout**: Mobile-first design with collapsible sidebar

## 📱 Pages & Routes

- `/` - Home (redirects to dashboard or login)
- `/login` - User authentication
- `/register` - User registration
- `/dashboard` - Health overview and quick actions
- `/upload` - Medical report upload
- `/vitals` - Health vitals management
- `/timeline` - Chronological health history
- `/report/[id]` - Individual report viewer
- `/settings` - User profile and preferences

## 🔧 API Routes

- `POST /api/auth/register` - User registration
- `GET /api/reports` - Fetch user reports
- `POST /api/upload` - Upload medical report
- `GET /api/vitals` - Fetch user vitals
- `POST /api/vitals` - Add new vital
- `PUT /api/vitals/[id]` - Update vital
- `DELETE /api/vitals/[id]` - Delete vital
- `GET /api/reports/[id]` - Get specific report
- `PUT /api/user/profile` - Update user profile
- `GET /api/imagekit/auth` - ImageKit authentication

## 🗄️ Database Schema

### User
```typescript
{
  name: string;
  email: string;
  password: string;
  avatar?: string;
  dateOfBirth?: Date;
  gender?: 'male' | 'female' | 'other';
  phone?: string;
}
```

### Report
```typescript
{
  userId: ObjectId;
  title: string;
  type: 'blood_test' | 'xray' | 'mri' | 'ct_scan' | 'ultrasound' | 'ecg' | 'other';
  fileUrl: string;
  fileId: string;
  fileName: string;
  fileSize: number;
  date: Date;
  description?: string;
  aiSummary?: string;
}
```

### Vital
```typescript
{
  userId: ObjectId;
  type: 'blood_pressure' | 'heart_rate' | 'blood_sugar' | 'weight' | 'temperature' | 'oxygen_saturation' | 'other';
  value: string;
  unit: string;
  date: Date;
  notes?: string;
}
```

## 🚀 Deployment

1. Build the application:
```bash
npm run build
```

2. Start the production server:
```bash
npm start
```

## 🔮 Future Enhancements

- **AI Integration**: Gemini API for report analysis
- **Health Analytics**: Trend analysis and insights
- **Reminders**: Medication and appointment reminders
- **Sharing**: Secure report sharing with healthcare providers
- **Mobile App**: React Native mobile application

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📞 Support

For support and questions, please contact the development team.

---

**HealthMate – Sehat ka Smart Dost** 💚
*Your AI-powered health companion*
