# Database PRD - AI-Powered Project Management Platform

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

## 2. Database Architecture

### 2.1 Technology Stack

- **Database:** PostgreSQL
- **ORM:** Prisma ORM
- **Hosting:** Google Cloud SQL (PostgreSQL)
- **Backup:** Automated daily backups with 30-day retention
- **High Availability:** Multi-zone deployment for fault tolerance
- **Read Replicas:** Multiple read replicas for performance

### 2.2 Database Design Principles

- **Single Source of Truth:** PostgreSQL as the primary data store
- **ACID Compliance:** Full transaction support
- **Scalability:** Designed for 10,000+ projects and 100,000+ tasks
- **Performance:** Optimized indexes for common queries
- **Data Integrity:** Foreign key constraints and validation rules

---

## 3. Database Schema

### 3.1 Core Tables

#### Users Table

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    google_id VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    role ENUM('employee', 'project_manager', 'admin') NOT NULL,
    avatar_url TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Projects Table

```sql
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    status ENUM('planning', 'active', 'on_hold', 'completed', 'cancelled') NOT NULL,
    priority ENUM('low', 'medium', 'high', 'critical') NOT NULL,
    start_date DATE,
    end_date DATE,
    estimated_days INTEGER,
    actual_days INTEGER,
    budget DECIMAL(12,2),
    actual_cost DECIMAL(12,2),
    project_manager_id UUID REFERENCES users(id),
    google_drive_folder_id VARCHAR(255) NOT NULL,
    google_calendar_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Tasks Table

```sql
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    assigned_to UUID REFERENCES users(id),
    title VARCHAR(255) NOT NULL,
    description TEXT,
    status ENUM('todo', 'in_progress', 'completed', 'blocked') NOT NULL,
    priority ENUM('low', 'medium', 'high', 'critical') NOT NULL,
    estimated_days DECIMAL(3,1),
    actual_days DECIMAL(3,1),
    due_date DATE,
    completed_at TIMESTAMP,
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Daily Tasks Table (Core Feature)

```sql
CREATE TABLE daily_tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    task_id UUID REFERENCES tasks(id),
    date DATE NOT NULL,
    status ENUM('pending', 'in_progress', 'completed', 'skipped') NOT NULL,
    time_spent_percentage DECIMAL(5,2) DEFAULT 0,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, task_id, date)
);
```

#### Resource Allocation Table

```sql
CREATE TABLE resource_allocations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id),
    allocation_percentage INTEGER NOT NULL CHECK (allocation_percentage >= 0 AND allocation_percentage <= 100),
    start_date DATE NOT NULL,
    end_date DATE,
    role VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Time Tracking Table (Simplified)

```sql
CREATE TABLE time_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    task_id UUID REFERENCES tasks(id),
    project_id UUID REFERENCES projects(id),
    date DATE NOT NULL,
    time_spent_percentage DECIMAL(5,2) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Reallocation Requests Table

```sql
CREATE TABLE reallocation_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    current_task_id UUID REFERENCES tasks(id),
    requested_project_id UUID REFERENCES projects(id),
    reason TEXT,
    status ENUM('pending', 'approved', 'rejected') DEFAULT 'pending',
    project_manager_id UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Project Resources Table

```sql
CREATE TABLE project_resources (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id),
    allocation_percentage INTEGER NOT NULL CHECK (allocation_percentage >= 0 AND allocation_percentage <= 100),
    start_date DATE NOT NULL,
    end_date DATE,
    role VARCHAR(100),
    hourly_rate DECIMAL(8,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Notifications Table

```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    type ENUM('task_assigned', 'task_due', 'project_delay', 'resource_reallocation') NOT NULL,
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    is_read BOOLEAN DEFAULT false,
    related_entity_type VARCHAR(50),
    related_entity_id UUID,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3.2 Indexes for Performance

```sql
-- Core performance indexes
CREATE INDEX idx_daily_tasks_user_date ON daily_tasks(user_id, date);
CREATE INDEX idx_tasks_assigned_to ON tasks(assigned_to);
CREATE INDEX idx_tasks_project_id ON tasks(project_id);
CREATE INDEX idx_resource_allocations_user ON resource_allocations(user_id);
CREATE INDEX idx_time_entries_user_date ON time_entries(user_id, date);
CREATE INDEX idx_notifications_user_unread ON notifications(user_id, is_read);
CREATE INDEX idx_project_resources_user ON project_resources(user_id);
CREATE INDEX idx_project_resources_project ON project_resources(project_id);
CREATE INDEX idx_projects_status ON projects(status);
CREATE INDEX idx_projects_priority ON projects(priority);
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_tasks_priority ON tasks(priority);
CREATE INDEX idx_tasks_due_date ON tasks(due_date);
```

### 3.3 Database Constraints

#### Foreign Key Constraints

```sql
-- Users table constraints
ALTER TABLE projects ADD CONSTRAINT fk_projects_manager
    FOREIGN KEY (project_manager_id) REFERENCES users(id);

-- Tasks table constraints
ALTER TABLE tasks ADD CONSTRAINT fk_tasks_project
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;
ALTER TABLE tasks ADD CONSTRAINT fk_tasks_assigned
    FOREIGN KEY (assigned_to) REFERENCES users(id);
ALTER TABLE tasks ADD CONSTRAINT fk_tasks_created
    FOREIGN KEY (created_by) REFERENCES users(id);

-- Daily tasks constraints
ALTER TABLE daily_tasks ADD CONSTRAINT fk_daily_tasks_user
    FOREIGN KEY (user_id) REFERENCES users(id);
ALTER TABLE daily_tasks ADD CONSTRAINT fk_daily_tasks_task
    FOREIGN KEY (task_id) REFERENCES tasks(id);

-- Resource allocation constraints
ALTER TABLE resource_allocations ADD CONSTRAINT fk_resource_allocations_project
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;
ALTER TABLE resource_allocations ADD CONSTRAINT fk_resource_allocations_user
    FOREIGN KEY (user_id) REFERENCES users(id);

-- Time entries constraints
ALTER TABLE time_entries ADD CONSTRAINT fk_time_entries_user
    FOREIGN KEY (user_id) REFERENCES users(id);
ALTER TABLE time_entries ADD CONSTRAINT fk_time_entries_task
    FOREIGN KEY (task_id) REFERENCES tasks(id);
ALTER TABLE time_entries ADD CONSTRAINT fk_time_entries_project
    FOREIGN KEY (project_id) REFERENCES projects(id);

-- Reallocation requests constraints
ALTER TABLE reallocation_requests ADD CONSTRAINT fk_reallocation_requests_user
    FOREIGN KEY (user_id) REFERENCES users(id);
ALTER TABLE reallocation_requests ADD CONSTRAINT fk_reallocation_requests_current_task
    FOREIGN KEY (current_task_id) REFERENCES tasks(id);
ALTER TABLE reallocation_requests ADD CONSTRAINT fk_reallocation_requests_requested_project
    FOREIGN KEY (requested_project_id) REFERENCES projects(id);
ALTER TABLE reallocation_requests ADD CONSTRAINT fk_reallocation_requests_manager
    FOREIGN KEY (project_manager_id) REFERENCES users(id);

-- Project resources constraints
ALTER TABLE project_resources ADD CONSTRAINT fk_project_resources_project
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;
ALTER TABLE project_resources ADD CONSTRAINT fk_project_resources_user
    FOREIGN KEY (user_id) REFERENCES users(id);

-- Notifications constraints
ALTER TABLE notifications ADD CONSTRAINT fk_notifications_user
    FOREIGN KEY (user_id) REFERENCES users(id);
```

#### Check Constraints

```sql
-- Resource allocation percentage validation
ALTER TABLE resource_allocations ADD CONSTRAINT chk_allocation_percentage
    CHECK (allocation_percentage >= 0 AND allocation_percentage <= 100);

-- Project resources percentage validation
ALTER TABLE project_resources ADD CONSTRAINT chk_project_resources_percentage
    CHECK (allocation_percentage >= 0 AND allocation_percentage <= 100);

-- Time spent percentage validation
ALTER TABLE daily_tasks ADD CONSTRAINT chk_time_spent_percentage
    CHECK (time_spent_percentage >= 0 AND time_spent_percentage <= 100);

ALTER TABLE time_entries ADD CONSTRAINT chk_time_entries_percentage
    CHECK (time_spent_percentage >= 0 AND time_spent_percentage <= 100);

-- Date validations
ALTER TABLE projects ADD CONSTRAINT chk_project_dates
    CHECK (end_date IS NULL OR end_date >= start_date);

ALTER TABLE resource_allocations ADD CONSTRAINT chk_allocation_dates
    CHECK (end_date IS NULL OR end_date >= start_date);

ALTER TABLE project_resources ADD CONSTRAINT chk_project_resources_dates
    CHECK (end_date IS NULL OR end_date >= start_date);
```

---

## 4. Data Relationships

### 4.1 Entity Relationship Diagram

```
Users (1) ──→ (M) Projects (project_manager_id)
Users (1) ──→ (M) Tasks (assigned_to)
Users (1) ──→ (M) Tasks (created_by)
Users (1) ──→ (M) Daily Tasks
Users (1) ──→ (M) Time Entries
Users (1) ──→ (M) Resource Allocations
Users (1) ──→ (M) Project Resources
Users (1) ──→ (M) Reallocation Requests
Users (1) ──→ (M) Notifications

Projects (1) ──→ (M) Tasks
Projects (1) ──→ (M) Resource Allocations
Projects (1) ──→ (M) Project Resources
Projects (1) ──→ (M) Time Entries

Tasks (1) ──→ (M) Daily Tasks
Tasks (1) ──→ (M) Time Entries
Tasks (1) ──→ (M) Reallocation Requests
```

### 4.2 Key Relationships

- **One-to-Many:** Users can manage multiple projects
- **One-to-Many:** Projects can have multiple tasks
- **One-to-Many:** Users can be assigned multiple tasks
- **One-to-Many:** Tasks can have multiple daily task entries
- **Many-to-Many:** Users can be allocated to multiple projects (via resource_allocations)
- **One-to-Many:** Users can have multiple time entries
- **One-to-Many:** Users can have multiple notifications

---

## 5. Data Migration Strategy

### 5.1 Migration from Odoo

1. **User Data Migration**

   - Export user data from Odoo
   - Map Odoo roles to new role system
   - Import users with Google OAuth integration

2. **Project Data Migration**

   - Export project information
   - Map project statuses and priorities
   - Create Google Drive folder links

3. **Task Data Migration**
   - Export task assignments and details
   - Map task statuses and priorities
   - Preserve task relationships

### 5.2 Data Validation

- **Data Integrity Checks:** Validate all foreign key relationships
- **Data Quality Checks:** Ensure required fields are populated
- **Business Rule Validation:** Verify allocation percentages and date ranges
- **Duplicate Detection:** Identify and resolve duplicate records

---

## 6. Database Performance Optimization

### 6.1 Query Optimization

- **Index Strategy:** Optimize indexes for common query patterns
- **Query Analysis:** Monitor slow queries and optimize
- **Connection Pooling:** Implement connection pooling for better performance
- **Query Caching:** Cache frequently accessed data

### 6.2 Scalability Considerations

- **Partitioning:** Consider table partitioning for large datasets
- **Read Replicas:** Use read replicas for reporting queries
- **Connection Limits:** Configure appropriate connection limits
- **Memory Management:** Optimize memory usage for large datasets

---

## 7. Backup and Recovery

### 7.1 Backup Strategy

- **Daily Backups:** Automated daily backups with 30-day retention
- **Point-in-Time Recovery:** Support for point-in-time recovery
- **Cross-Region Backups:** Backup data in multiple regions
- **Backup Testing:** Regular backup restoration testing

### 7.2 Disaster Recovery

- **RTO (Recovery Time Objective):** 4 hours
- **RPO (Recovery Point Objective):** 1 hour
- **Failover Procedures:** Automated failover to standby database
- **Data Replication:** Real-time data replication to standby

---

## 8. Security and Compliance

### 8.1 Data Security

- **Encryption at Rest:** Encrypt all data at rest
- **Encryption in Transit:** Use SSL/TLS for all connections
- **Access Control:** Role-based access control
- **Audit Logging:** Comprehensive audit trail for all data changes

### 8.2 Compliance

- **GDPR Compliance:** Full compliance with data protection regulations
- **Data Retention:** Configurable data retention policies
- **Right to be Forgotten:** Support for data deletion requests
- **Data Portability:** Export user data in standard formats

---

**Document Status:** Database Focus  
**Next Review:** After schema implementation  
**Approval Required:** Pravin Luthada, Technical Lead
