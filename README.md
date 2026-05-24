# School Timetable Management System 🎓

A comprehensive AI-powered school timetable management dashboard for generating conflict-free schedules with advanced features like real-time updates, resource allocation, and intelligent substitution management.

## 📋 Project Overview

**Target School:** Single school with ~1000 students and 42 teachers  
**Session:** 2026-27  
**Platform:** Web Dashboard (Localhost)  
**Development:** Full-stack with AI scheduling engine

## ✨ Features

### Core Features
- ✅ AI-Powered Scheduling - Automatically generates conflict-free timetables
- ✅ Conflict Detection - Prevents double bookings and scheduling clashes
- ✅ Customizable Timetables - Drag-and-drop manual editing
- ✅ Resource Allocation - Manages teachers, rooms, and subjects
- ✅ Substitute Teacher Management - Automated absence coverage
- ✅ Real-Time Updates - WebSocket synchronization
- ✅ Multi-User Access - Role-based permissions
- ✅ Room Booking Management - Efficient resource tracking
- ✅ Reporting & Exports - PDF/Excel generation
- ✅ Notifications - Real-time alerts for changes
- ✅ Historical Data Analysis - Past data optimization
- ✅ Custom Constraints - Flexible scheduling rules
- ✅ Bell Schedule Configuration - Period and break management
- ✅ Leave Management - Staff absence tracking
- ✅ Attendance Tracking - Student attendance management

## 🏗️ Project Structure

```
school-timetable-system/
├── backend/              # Node.js Express API
├── frontend/             # React Dashboard
├── docs/                 # Documentation
├── docker-compose.yml    # Docker setup
└── README.md
```

## 🛠️ Tech Stack

- **Frontend:** React 18, Redux, Material-UI
- **Backend:** Node.js, Express.js
- **Database:** PostgreSQL
- **Real-time:** Socket.io
- **AI Algorithm:** Custom Scheduling Engine
- **Export:** PDF & Excel

## 🚀 Quick Start

### Backend
```bash
cd backend
npm install
cp .env.example .env
npm run migrate
npm start
```

### Frontend
```bash
cd frontend
npm install
npm start
```

## 🌐 Access Points

- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:5000
- **API Docs:** http://localhost:5000/api/docs

## 🔐 Default Credentials

- **Admin:** admin@school.com / Admin@123
- **Teacher:** teacher@school.com / Teacher@123
- **Student:** student@school.com / Student@123

## 📚 Documentation

See `/docs` for detailed guides on setup, API, and deployment.

---

**Build Date:** 2026-05-24  
**Version:** 1.0.0  
**Status:** ✅ Ready for Development
