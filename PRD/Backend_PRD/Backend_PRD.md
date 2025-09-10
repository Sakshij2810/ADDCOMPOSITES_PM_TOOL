# Backend PRD - AI-Powered Project Management Platform

**Version:** 1.0  
**Date:** December 2024  
**Author:** Sakshi Jadhav  
**Stakeholders:** Pravin Luthada, Development Team

---

## 1. Executive Summary

### 1.1 Problem Statement

The current Odoo-based project management system suffers from inefficient work allocation, overwhelming user interfaces, and lack of integration with existing Google ecosystem tools. Employees struggle with complex interfaces and cannot easily identify their daily priorities, leading to decreased productivity and poor resource optimization.

### 1.2 Solution Overview

An AI-powered project management platform that provides a simplified, mobile-first interface for daily task management while leveraging existing Google infrastructure (Drive, Calendar, Meet) for comprehensive project documentation and resource tracking.

---

## 2. Backend Architecture

### 2.1 Technology Stack

#### Backend

- **Framework:** Node.js with Express.js
- **Database:** PostgreSQL with Prisma ORM
- **Authentication:** Google OAuth 2.0
- **API:** RESTful APIs with OpenAPI documentation
- **Real-time:** WebSocket for live updates
- **Caching:** Redis for session management
- **File Storage:** Google Drive API integration

#### Infrastructure

- **Hosting:** Google Cloud Platform
- **Containerization:** Docker
- **CI/CD:** GitHub Actions
- **Monitoring:** Google Cloud Monitoring
- **Database:** Google Cloud SQL (PostgreSQL)
- **CDN:** Google Cloud CDN

### 2.2 System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Mobile SDK    │    │   Web App       │    │   Admin Panel   │
│   (React Native)│    │   (React)       │    │   (React)       │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────┴─────────────┐
                    │      API Gateway          │
                    │      (Express.js)         │
                    └─────────────┬─────────────┘
                                 │
                    ┌─────────────┴─────────────┐
                    │      Business Logic       │
                    │      (Node.js Services)   │
                    └─────────────┬─────────────┘
                                 │
                    ┌─────────────┴─────────────┐
                    │      Database Layer       │
                    │      (PostgreSQL)         │
                    └─────────────┬─────────────┘
                                 │
                    ┌─────────────┴─────────────┐
                    │   Google APIs Integration │
                    │   (Drive, Calendar, Meet) │
                    └───────────────────────────┘
```

---

## 3. API Endpoints

### 3.1 Authentication Endpoints

```
POST /api/auth/google          # Google OAuth login
GET  /api/auth/me             # Get current user
POST /api/auth/logout         # Logout
POST /api/auth/refresh        # Refresh token
```

### 3.2 User Management Endpoints

```
GET    /api/users                          # Get all users
GET    /api/users/:id                      # Get user details
PUT    /api/users/:id                      # Update user
GET    /api/users/:id/availability         # Get user availability
GET    /api/users/:id/tasks                # Get user tasks
GET    /api/users/:id/time-entries         # Get user time entries
```

### 3.3 Daily Task Management (Core Feature)

```
GET    /api/daily-tasks                    # Get user's daily tasks (1-3 max)
GET    /api/daily-tasks/:date             # Get tasks for specific date
POST   /api/daily-tasks/generate          # Generate daily tasks for user
PUT    /api/daily-tasks/:id/status        # Update task status
POST   /api/daily-tasks/:id/complete      # Mark task as complete
POST   /api/daily-tasks/:id/skip          # Skip task
POST   /api/daily-tasks/:id/timer         # Start/stop timer
```

### 3.4 Task Management

```
GET    /api/tasks                         # Get all tasks
POST   /api/tasks                         # Create new task
GET    /api/tasks/:id                     # Get task details
PUT    /api/tasks/:id                     # Update task
DELETE /api/tasks/:id                     # Delete task
POST   /api/tasks/:id/assign              # Assign task to user
POST   /api/tasks/:id/complete            # Mark task as complete
POST   /api/tasks/:id/reallocate          # Reallocate task
```

### 3.5 Project Management

```
GET    /api/projects                      # Get all projects
POST   /api/projects                      # Create new project
GET    /api/projects/:id                  # Get project details
PUT    /api/projects/:id                  # Update project
DELETE /api/projects/:id                  # Delete project
GET    /api/projects/:id/tasks            # Get project tasks
GET    /api/projects/:id/gantt            # Get Gantt chart data
GET    /api/projects/:id/resources        # Get project resources
GET    /api/projects/:id/timeline         # Get project timeline
GET    /api/projects/:id/analytics        # Get project analytics
POST   /api/projects/:id/allocate-resource # Allocate resource to project
```

### 3.6 Resource Management

```
GET    /api/resources/availability        # Get resource availability
GET    /api/resources/overallocation      # Check for resource conflicts
POST   /api/resources/allocate            # Allocate resource to project
PUT    /api/resources/:id                 # Update allocation
DELETE /api/resources/:id                 # Remove allocation
```

### 3.7 Reallocation Management

```
GET    /api/reallocation-requests         # Get reallocation requests
POST   /api/reallocation-requests         # Create reallocation request
PUT    /api/reallocation-requests/:id     # Approve/reject request
```

### 3.8 Google Integration

```
GET    /api/google/drive/folders          # Get Google Drive folders
POST   /api/google/drive/sync             # Sync with Google Drive
GET    /api/google/calendar/availability  # Get calendar availability
POST   /api/google/calendar/sync          # Sync with Google Calendar
GET    /api/google/meet/links             # Get Google Meet links
GET    /api/google/chat/messages          # Get chat messages
```

### 3.9 Analytics & Reporting

```
GET    /api/analytics/project-progress    # Project progress analytics
GET    /api/analytics/resource-utilization # Resource utilization
GET    /api/analytics/profitability       # Project profitability
GET    /api/analytics/daily-summary       # Daily work summary
GET    /api/analytics/timeline-deviations # Timeline deviation analytics
GET    /api/analytics/team-performance    # Team performance metrics
```

### 3.10 Time Tracking Endpoints

```
GET    /api/time-entries                  # Get time entries
POST   /api/time-entries                  # Create time entry
PUT    /api/time-entries/:id              # Update time entry
DELETE /api/time-entries/:id              # Delete time entry
GET    /api/time-entries/summary          # Get time summary
GET    /api/time-entries/export           # Export time data
```

### 3.11 Notification Endpoints

```
GET    /api/notifications                 # Get notifications
PUT    /api/notifications/:id/read        # Mark notification as read
PUT    /api/notifications/mark-all-read   # Mark all notifications as read
POST   /api/notifications/send            # Send notification
```

---

## 4. Core Features & Workflows

### 4.1 Daily Task Generation

1. **Algorithm:** AI-powered task selection based on:
   - User availability
   - Task priority
   - Project deadlines
   - Resource allocation
2. **Limitation:** Maximum 3 tasks per day
3. **Dynamic Updates:** Real-time task updates based on progress

### 4.2 Resource Optimization

1. **Conflict Detection:** Prevent double/triple allocation
2. **Availability Checking:** Real-time availability from Google Calendar
3. **Dynamic Reallocation:** Automatic adjustments based on delays
4. **Project Characterization:** Everything is a project (internal R&D, client work)

### 4.3 Time Tracking (Simplified)

1. **Percentage-based:** Track percentage of day spent on tasks
2. **Timer Functionality:** Start/stop timer for active tasks
3. **Daily Summary:** End-of-day work summary
4. **Project Profitability:** Track "people's days spent" for cost analysis

### 4.4 Notification System

1. **Delay Alerts:** Automatic notifications for project delays
2. **Reallocation Requests:** Notify project managers of task changes
3. **Resource Conflicts:** Alert for allocation conflicts
4. **Project Updates:** Real-time project status updates

---

## 5. Security and Compliance

### 5.1 Authentication & Authorization

- **Google OAuth 2.0:** Secure authentication via Google accounts
- **Role-Based Access:** Granular permissions based on user roles
- **Session Management:** Secure session handling with automatic timeout
- **Multi-Factor Authentication:** Optional 2FA for enhanced security

### 5.2 Data Protection

- **Data Encryption:** End-to-end encryption for sensitive data
- **GDPR Compliance:** Full compliance with data protection regulations
- **Audit Logging:** Comprehensive audit trail for all actions
- **Data Retention:** Configurable data retention policies

### 5.3 API Security

- **Rate Limiting:** Prevent API abuse with rate limiting
- **Input Validation:** Comprehensive input validation and sanitization
- **CORS Configuration:** Proper cross-origin resource sharing setup
- **API Key Management:** Secure API key rotation and management

---

## 6. Performance Requirements

### 6.1 Response Times

- **API Response:** < 200ms for 95% of requests
- **Page Load:** < 2 seconds for initial page load
- **Mobile App:** < 1 second for task operations
- **Database Queries:** < 100ms for 90% of queries

### 6.2 Scalability

- **Concurrent Users:** Support 100+ concurrent users
- **Data Volume:** Handle 10,000+ projects and 100,000+ tasks
- **Storage:** Efficient storage for time tracking and analytics data
- **API Throughput:** 1000+ requests per minute

### 6.3 Availability

- **Uptime:** 99.9% availability target
- **Backup:** Daily automated backups with point-in-time recovery
- **Monitoring:** Real-time monitoring and alerting
- **Disaster Recovery:** 4-hour RTO, 1-hour RPO

---

## 7. Google Ecosystem Integration

### 7.1 Google Drive Integration

- **Folder Linking:** Each project links to a Google Drive folder
- **Document Access:** Direct access to project documents
- **Authentication:** Seamless Google OAuth integration
- **File Browser:** Embedded Google Drive browser in app

### 7.2 Google Calendar Integration

- **Availability Sync:** Real-time availability from Google Calendar
- **Meeting Integration:** Automatic meeting link generation
- **Time Blocking:** Visual representation of busy/free time
- **Conflict Detection:** Alert for scheduling conflicts

### 7.3 Google Chat Integration

- **Project Chats:** Access to project-specific chat channels
- **Direct Messaging:** Contact project team members
- **Notification Integration:** Chat notifications in app

---

**Document Status:** Backend Focus  
**Next Review:** After API implementation  
**Approval Required:** Pravin Luthada, Technical Lead
