# 🏗️ JOB PLATFORM MICROSERVICES DOCUMENTATION
## FastAPI + PostgreSQL | 4-Service Architecture

---

## 👥 Team Module Assignments

**Project Members:** Reine and Sylvano

1. **Identity & Profiles Service + Jobs & Applications Service**: Mbiangoupii Ngoba Reine
2. **Search & Discovery Service + Real-Time Chat Service**: Sylvano

---

## 📦 SERVICE 1: IDENTITY & PROFILES SERVICE
**Port:** `8001` | **Database:** `identity_db`

### Dependencies
```txt
# requirements.txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
psycopg2-binary==2.9.9
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.6
pydantic==2.5.0
pydantic-settings==2.1.0
email-validator==2.1.0
python-dateutil==2.8.2
redis==5.0.1  # for blacklisted tokens
```

### Database Schema
```sql
-- users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL CHECK (role IN ('job_seeker', 'employer', 'admin')),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- profiles (job seekers only)
CREATE TABLE profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    full_name VARCHAR(255) NOT NULL,
    headline VARCHAR(255),
    bio TEXT,
    location VARCHAR(255),
    skills TEXT[],  -- array of skills
    experience_years INTEGER DEFAULT 0,
    education JSONB[],  -- [{degree, institution, year}]
    experience JSONB[], -- [{title, company, start_date, end_date, description}]
    cv_url TEXT,
    cv_filename VARCHAR(255),
    profile_picture_url TEXT,
    is_public BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- companies (employers only)
CREATE TABLE companies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    company_name VARCHAR(255) NOT NULL,
    description TEXT,
    website VARCHAR(255),
    logo_url TEXT,
    industry VARCHAR(100),
    company_size VARCHAR(50),
    location VARCHAR(255),
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- blacklisted_tokens (for logout)
CREATE TABLE blacklisted_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    token TEXT UNIQUE NOT NULL,
    expires_at TIMESTAMP NOT NULL
);
```

### Environment Variables
```env
# .env
DATABASE_URL=postgresql://user:pass@localhost:5432/identity_db
SECRET_KEY=your-super-secret-key-change-this
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
REDIS_URL=redis://localhost:6379/0
```

### Endpoints

---

#### 🔐 AUTH ENDPOINTS

**1. Register Job Seeker**
```http
POST /auth/register/seeker
```

**Payload:**
```json
{
    "email": "john@example.com",
    "password": "SecurePass123!",
    "full_name": "John Doe",
    "headline": "Senior Python Developer",
    "skills": ["Python", "FastAPI", "PostgreSQL"],
    "experience_years": 5,
    "location": "New York, NY"
}
```

**Response:** `201 Created`
```json
{
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "john@example.com",
    "role": "job_seeker",
    "access_token": "eyJhbGc...",
    "refresh_token": "eyJhbGc...",
    "token_type": "bearer"
}
```

**Responsibilities:**
- Hash password with bcrypt
- Create user record with role='job_seeker'
- Create profile record
- Generate JWT tokens
- Return tokens

---

**2. Register Employer**
```http
POST /auth/register/employer
```

**Payload:**
```json
{
    "email": "hr@techcorp.com",
    "password": "SecurePass123!",
    "company_name": "TechCorp Inc.",
    "industry": "Software Development",
    "company_size": "50-200",
    "website": "https://techcorp.com",
    "description": "Leading software company"
}
```

**Response:** `201 Created`
```json
{
    "user_id": "550e8400-e29b-41d4-a716-446655440001",
    "email": "hr@techcorp.com",
    "role": "employer",
    "company_id": "660e8400-e29b-41d4-a716-446655440001",
    "access_token": "eyJhbGc...",
    "refresh_token": "eyJhbGc...",
    "token_type": "bearer"
}
```

**Responsibilities:**
- Create user record with role='employer'
- Create company record
- Generate and return tokens

---

**3. Login**
```http
POST /auth/login
```

**Payload:**
```json
{
    "email": "john@example.com",
    "password": "SecurePass123!"
}
```

**Response:** `200 OK`
```json
{
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "john@example.com",
    "role": "job_seeker",
    "access_token": "eyJhbGc...",
    "refresh_token": "eyJhbGc...",
    "token_type": "bearer"
}
```

**Responsibilities:**
- Verify credentials
- Check if user is active
- Generate new token pair
- Return user info + tokens

---

**4. Refresh Token**
```http
POST /auth/refresh
```

**Payload:**
```json
{
    "refresh_token": "eyJhbGc..."
}
```

**Response:** `200 OK`
```json
{
    "access_token": "eyJhbGc...",
    "token_type": "bearer"
}
```

**Responsibilities:**
- Validate refresh token
- Generate new access token
- Blacklist old refresh token (optional)

---

**5. Logout**
```http
POST /auth/logout
```
**Headers:** `Authorization: Bearer <access_token>`

**Payload:** None

**Response:** `200 OK`
```json
{
    "message": "Successfully logged out"
}
```

**Responsibilities:**
- Blacklist access token until expiration
- Blacklist refresh token

---

**6. Change Password**
```http
POST /auth/change-password
```
**Headers:** `Authorization: Bearer <access_token>`

**Payload:**
```json
{
    "current_password": "OldPass123!",
    "new_password": "NewPass456!"
}
```

**Response:** `200 OK`
```json
{
    "message": "Password changed successfully"
}
```

**Responsibilities:**
- Verify current password
- Hash and save new password

---

**7. Forgot Password (Request Reset)**
```http
POST /auth/forgot-password
```

**Payload:**
```json
{
    "email": "john@example.com"
}
```

**Response:** `200 OK`
```json
{
    "message": "If email exists, reset link sent"
}
```

**Responsibilities:**
- Generate reset token (store in Redis, 1hr expiry)
- Publish event to notification worker
- Return generic message (security)

---

**8. Reset Password**
```http
POST /auth/reset-password
```

**Payload:**
```json
{
    "reset_token": "abc123xyz",
    "new_password": "NewPass456!"
}
```

**Response:** `200 OK`
```json
{
    "message": "Password reset successful"
}
```

**Responsibilities:**
- Validate reset token from Redis
- Hash and save new password
- Invalidate all user sessions (blacklist tokens)

---

#### 👤 PROFILE ENDPOINTS

**9. Get My Profile**
```http
GET /profile/me
```
**Headers:** `Authorization: Bearer <access_token>`

**Response:** `200 OK`
```json
{
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "john@example.com",
    "role": "job_seeker",
    "profile": {
        "full_name": "John Doe",
        "headline": "Senior Python Developer",
        "bio": "Experienced developer...",
        "location": "New York, NY",
        "skills": ["Python", "FastAPI", "PostgreSQL"],
        "experience_years": 5,
        "education": [
            {
                "degree": "BSc Computer Science",
                "institution": "MIT",
                "year": 2018
            }
        ],
        "experience": [
            {
                "title": "Backend Developer",
                "company": "TechCorp",
                "start_date": "2020-01-01",
                "end_date": "2023-12-31",
                "description": "Built APIs..."
            }
        ],
        "cv_url": "https://s3.amazonaws.com/bucket/cv.pdf",
        "profile_picture_url": "https://s3.amazonaws.com/bucket/photo.jpg",
        "is_public": true
    }
}
```

**Responsibilities:**
- Extract user_id from JWT
- Return profile if job_seeker, else return company

---

**10. Update My Profile**
```http
PUT /profile/me
```
**Headers:** `Authorization: Bearer <access_token>`

**Payload:** (Partial update supported)
```json
{
    "full_name": "Johnathan Doe",
    "headline": "Lead Python Developer",
    "bio": "Updated bio...",
    "skills": ["Python", "FastAPI", "PostgreSQL", "Docker"],
    "experience_years": 6,
    "location": "San Francisco, CA",
    "is_public": true
}
```

**Response:** `200 OK`
```json
{
    "message": "Profile updated successfully",
    "profile": { ... }
}
```

**Responsibilities:**
- Update only provided fields
- Publish `profile.updated` event to Redis (for Search service)
- Return updated profile

---

**11. Upload CV**
```http
POST /profile/me/cv
```
**Headers:** `Authorization: Bearer <access_token>`  
**Content-Type:** `multipart/form-data`

**Payload:**
```
file: (binary) PDF or DOCX file (max 5MB)
```

**Response:** `200 OK`
```json
{
    "message": "CV uploaded successfully",
    "cv_url": "https://s3.amazonaws.com/bucket/cv_550e8400.pdf",
    "cv_filename": "john_doe_resume.pdf"
}
```

**Responsibilities:**
- Validate file type (PDF/DOC/DOCX)
- Validate file size (<5MB)
- Upload to S3/R2/cloud storage
- Update profile with URL
- Publish `profile.updated` event

---

**12. Delete CV**
```http
DELETE /profile/me/cv
```
**Headers:** `Authorization: Bearer <access_token>`

**Response:** `200 OK`
```json
{
    "message": "CV deleted successfully"
}
```

**Responsibilities:**
- Delete file from cloud storage
- Nullify cv_url in profile

---

**13. Get Public Profile (View Other User)**
```http
GET /profile/{user_id}
```
**Headers:** `Authorization: Bearer <access_token>` (optional)

**Response:** `200 OK`
```json
{
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "full_name": "John Doe",
    "headline": "Senior Python Developer",
    "skills": ["Python", "FastAPI"],
    "experience_years": 5,
    "location": "New York, NY",
    "profile_picture_url": "https://...",
    "is_public": true
}
```

**Responsibilities:**
- Check if profile is public
- If employer with active conversation, show full profile
- Redact private info (email, phone) if no relationship

---

**14. Get My Company (Employer only)**
```http
GET /profile/company
```
**Headers:** `Authorization: Bearer <access_token>` (employer only)

**Response:** `200 OK`
```json
{
    "company_id": "660e8400-e29b-41d4-a716-446655440001",
    "company_name": "TechCorp Inc.",
    "description": "Leading software company",
    "website": "https://techcorp.com",
    "logo_url": "https://...",
    "industry": "Software Development",
    "company_size": "50-200",
    "location": "San Francisco, CA",
    "is_verified": true
}
```

---

**15. Update My Company**
```http
PUT /profile/company
```
**Headers:** `Authorization: Bearer <access_token>` (employer only)

**Payload:**
```json
{
    "description": "Updated company description",
    "logo_url": "https://new-logo.com/logo.png",
    "company_size": "200-500"
}
```

**Response:** `200 OK`
```json
{
    "message": "Company updated successfully",
    "company": { ... }
}
```

---

## 📦 SERVICE 2: JOBS & APPLICATIONS SERVICE
**Port:** `8002` | **Database:** `jobs_db`

### Dependencies
```txt
# requirements.txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
psycopg2-binary==2.9.9
pydantic==2.5.0
redis==5.0.1
httpx==0.25.1  # for calling other services
python-dateutil==2.8.2
```

### Database Schema
```sql
-- jobs table
CREATE TABLE jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID NOT NULL,  -- from Identity Service
    title VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    requirements TEXT[],
    salary_min INTEGER,
    salary_max INTEGER,
    salary_currency VARCHAR(3) DEFAULT 'USD',
    location VARCHAR(255),
    location_type VARCHAR(50) CHECK (location_type IN ('remote', 'hybrid', 'onsite')),
    employment_type VARCHAR(50) CHECK (employment_type IN ('full_time', 'part_time', 'contract', 'internship')),
    experience_level VARCHAR(50) CHECK (experience_level IN ('entry', 'mid', 'senior', 'lead')),
    skills_required TEXT[],
    status VARCHAR(50) DEFAULT 'open' CHECK (status IN ('open', 'closed', 'draft')),
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- applications table
CREATE TABLE applications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id UUID REFERENCES jobs(id) ON DELETE CASCADE,
    seeker_id UUID NOT NULL,  -- from Identity Service
    cover_letter TEXT,
    status VARCHAR(50) DEFAULT 'pending' CHECK (status IN ('pending', 'reviewed', 'shortlisted', 'accepted', 'rejected')),
    employer_notes TEXT,
    applied_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(job_id, seeker_id)  -- prevent duplicate applications
);

-- saved_jobs (for job seekers)
CREATE TABLE saved_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    seeker_id UUID NOT NULL,
    job_id UUID REFERENCES jobs(id) ON DELETE CASCADE,
    saved_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(seeker_id, job_id)
);

-- indexes for performance
CREATE INDEX idx_jobs_company ON jobs(company_id);
CREATE INDEX idx_jobs_status ON jobs(status);
CREATE INDEX idx_jobs_created ON jobs(created_at DESC);
CREATE INDEX idx_applications_job ON applications(job_id);
CREATE INDEX idx_applications_seeker ON applications(seeker_id);
CREATE INDEX idx_applications_status ON applications(status);
```

### Environment Variables
```env
# .env
DATABASE_URL=postgresql://user:pass@localhost:5432/jobs_db
IDENTITY_SERVICE_URL=http://localhost:8001
REDIS_URL=redis://localhost:6379/0
```

### Endpoints

---

#### 📋 JOB ENDPOINTS

**16. Create Job Posting (Employer)**
```http
POST /jobs
```
**Headers:** `Authorization: Bearer <access_token>` (employer only)

**Payload:**
```json
{
    "title": "Senior Backend Engineer",
    "description": "We are looking for...",
    "requirements": ["5+ years Python", "Experience with FastAPI", "PostgreSQL proficiency"],
    "salary_min": 120000,
    "salary_max": 160000,
    "salary_currency": "USD",
    "location": "San Francisco, CA",
    "location_type": "hybrid",
    "employment_type": "full_time",
    "experience_level": "senior",
    "skills_required": ["Python", "FastAPI", "PostgreSQL", "Docker"],
    "expires_at": "2024-12-31T23:59:59Z"
}
```

**Response:** `201 Created`
```json
{
    "job_id": "770e8400-e29b-41d4-a716-446655440002",
    "company_id": "660e8400-e29b-41d4-a716-446655440001",
    "title": "Senior Backend Engineer",
    "status": "open",
    "created_at": "2024-01-15T10:00:00Z"
}
```

**Responsibilities:**
- Verify user is employer via Identity Service call
- Get company_id from token/Identity Service
- Create job record
- Publish `job.created` event to Redis (for Search service)
- Return job ID

---

**17. Update Job Posting**
```http
PUT /jobs/{job_id}
```
**Headers:** `Authorization: Bearer <access_token>` (employer owner only)

**Payload:** (Partial update)
```json
{
    "title": "Lead Backend Engineer",
    "salary_max": 180000,
    "status": "closed"
}
```

**Response:** `200 OK`
```json
{
    "message": "Job updated successfully",
    "job": { ... }
}
```

**Responsibilities:**
- Verify user owns this job
- Update only provided fields
- Publish `job.updated` event

---

**18. Delete Job Posting**
```http
DELETE /jobs/{job_id}
```
**Headers:** `Authorization: Bearer <access_token>` (employer owner only)

**Response:** `200 OK`
```json
{
    "message": "Job deleted successfully"
}
```

**Responsibilities:**
- Soft delete or hard delete
- Also delete associated applications
- Publish `job.deleted` event

---

**19. Get Job Details**
```http
GET /jobs/{job_id}
```
**Headers:** `Authorization: Bearer <access_token>` (optional)

**Response:** `200 OK`
```json
{
    "id": "770e8400-e29b-41d4-a716-446655440002",
    "company_id": "660e8400-e29b-41d4-a716-446655440001",
    "company_name": "TechCorp Inc.",  // fetched from Identity Service
    "company_logo": "https://...",
    "title": "Senior Backend Engineer",
    "description": "We are looking for...",
    "requirements": ["5+ years Python", "Experience with FastAPI"],
    "salary_min": 120000,
    "salary_max": 160000,
    "salary_currency": "USD",
    "location": "San Francisco, CA",
    "location_type": "hybrid",
    "employment_type": "full_time",
    "experience_level": "senior",
    "skills_required": ["Python", "FastAPI"],
    "status": "open",
    "expires_at": "2024-12-31T23:59:59Z",
    "created_at": "2024-01-15T10:00:00Z",
    "application_count": 47  // count of applications
}
```

**Responsibilities:**
- Fetch job from DB
- Fetch company details from Identity Service
- Count applications
- Return enriched job

---

**20. Get My Jobs (Employer)**
```http
GET /jobs/my/list
```
**Headers:** `Authorization: Bearer <access_token>` (employer only)

**Query Params:**
- `status` - filter by open/closed/draft
- `page` - default 1
- `limit` - default 20

**Response:** `200 OK`
```json
{
    "total": 15,
    "page": 1,
    "limit": 20,
    "jobs": [
        {
            "id": "770e8400...",
            "title": "Senior Backend Engineer",
            "status": "open",
            "application_count": 47,
            "created_at": "2024-01-15T10:00:00Z"
        }
    ]
}
```

---

#### 📝 APPLICATION ENDPOINTS

**21. Apply to Job**
```http
POST /applications
```
**Headers:** `Authorization: Bearer <access_token>` (job seeker only)

**Payload:**
```json
{
    "job_id": "770e8400-e29b-41d4-a716-446655440002",
    "cover_letter": "Dear hiring team, I am very interested..."
}
```

**Response:** `201 Created`
```json
{
    "application_id": "880e8400-e29b-41d4-a716-446655440003",
    "status": "pending",
    "applied_at": "2024-01-20T14:30:00Z"
}
```

**Responsibilities:**
- Check if job exists and is open
- Check for duplicate application
- Create application record
- Publish `application.created` event (for notifications)
- Return application ID

---

**22. Get My Applications (Job Seeker)**
```http
GET /applications/my
```
**Headers:** `Authorization: Bearer <access_token>`

**Query Params:**
- `status` - pending/reviewed/shortlisted/accepted/rejected
- `page` - default 1
- `limit` - default 20

**Response:** `200 OK`
```json
{
    "total": 8,
    "applications": [
        {
            "application_id": "880e8400...",
            "job_id": "770e8400...",
            "job_title": "Senior Backend Engineer",
            "company_name": "TechCorp Inc.",
            "status": "reviewed",
            "cover_letter": "Dear hiring team...",
            "applied_at": "2024-01-20T14:30:00Z",
            "updated_at": "2024-01-22T09:15:00Z"
        }
    ]
}
```

---

**23. Get Applications for My Job (Employer)**
```http
GET /applications/job/{job_id}
```
**Headers:** `Authorization: Bearer <access_token>` (employer owner only)

**Query Params:**
- `status` - filter by status
- `page`, `limit`

**Response:** `200 OK`
```json
{
    "total": 47,
    "applications": [
        {
            "application_id": "880e8400...",
            "seeker_id": "550e8400...",
            "seeker_name": "John Doe",
            "seeker_headline": "Senior Python Developer",
            "status": "shortlisted",
            "cover_letter": "Dear hiring team...",
            "applied_at": "2024-01-20T14:30:00Z",
            "cv_url": "https://s3.../cv.pdf"
        }
    ]
}
```

**Responsibilities:**
- Verify employer owns the job
- Fetch applications
- Enrich with seeker profiles from Identity Service

---

**24. Update Application Status**
```http
PATCH /applications/{application_id}/status
```
**Headers:** `Authorization: Bearer <access_token>` (employer owner only)

**Payload:**
```json
{
    "status": "shortlisted",
    "employer_notes": "Good experience, moving to interview"
}
```

**Response:** `200 OK`
```json
{
    "message": "Application status updated",
    "status": "shortlisted"
}
```

**Responsibilities:**
- Verify employer owns the job
- Update status
- Publish `application.status_changed` event (for notifications)
- If status = 'accepted', maybe trigger chat creation

---

**25. Withdraw Application (Job Seeker)**
```http
DELETE /applications/{application_id}
```
**Headers:** `Authorization: Bearer <access_token>`

**Response:** `200 OK`
```json
{
    "message": "Application withdrawn successfully"
}
```

**Responsibilities:**
- Verify application belongs to seeker
- Delete or mark as 'withdrawn'

---

**26. Save Job for Later**
```http
POST /jobs/save
```
**Headers:** `Authorization: Bearer <access_token>` (job seeker only)

**Payload:**
```json
{
    "job_id": "770e8400-e29b-41d4-a716-446655440002"
}
```

**Response:** `201 Created`
```json
{
    "message": "Job saved successfully"
}
```

---

**27. Get Saved Jobs**
```http
GET /jobs/saved
```
**Headers:** `Authorization: Bearer <access_token>`

**Response:** `200 OK`
```json
{
    "saved_jobs": [
        {
            "job_id": "770e8400...",
            "title": "Senior Backend Engineer",
            "company_name": "TechCorp Inc.",
            "saved_at": "2024-01-25T10:00:00Z"
        }
    ]
}
```

---

## 📦 SERVICE 3: SEARCH & DISCOVERY SERVICE
**Port:** `8003` | **Search Engine:** Meilisearch / Elasticsearch

### Dependencies
```txt
# requirements.txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
redis==5.0.1
meilisearch==0.28.0  # or elasticsearch==8.11.0
httpx==0.25.1
pydantic==2.5.0
```

### Meilisearch Setup
```bash
# Run Meilisearch locally
docker run -p 7700:7700 getmeili/meilisearch
```

### Environment Variables
```env
# .env
MEILISEARCH_URL=http://localhost:7700
MEILISEARCH_API_KEY=masterKey
REDIS_URL=redis://localhost:6379/0
IDENTITY_SERVICE_URL=http://localhost:8001
JOBS_SERVICE_URL=http://localhost:8002
```

### Event Consumers (Background Tasks)
The Search Service doesn't expose write endpoints. It **listens** to Redis events:

```python
# event_consumer.py
# Listens to Redis pub/sub channels:
# - profile.updated → reindex profile in 'candidates' index
# - job.created → index job in 'jobs' index
# - job.updated → update job in 'jobs' index
# - job.deleted → remove from index
```

### Search Index Schemas

**Jobs Index:**
```json
{
    "id": "uuid",
    "title": "Senior Backend Engineer",
    "description": "We are looking for...",
    "requirements": ["5+ years Python", "FastAPI"],
    "skills_required": ["Python", "FastAPI", "PostgreSQL"],
    "location": "San Francisco, CA",
    "location_type": "hybrid",
    "employment_type": "full_time",
    "experience_level": "senior",
    "salary_min": 120000,
    "salary_max": 160000,
    "company_id": "uuid",
    "company_name": "TechCorp Inc.",
    "company_logo": "https://...",
    "created_at": "2024-01-15T10:00:00Z"
}
```

**Candidates Index (Job Seekers):**
```json
{
    "id": "uuid",
    "user_id": "uuid",
    "full_name": "John Doe",
    "headline": "Senior Python Developer",
    "skills": ["Python", "FastAPI", "PostgreSQL"],
    "experience_years": 5,
    "location": "New York, NY",
    "current_role": "Backend Developer",
    "education": [...],
    "is_public": true,
    "updated_at": "2024-01-20T10:00:00Z"
}
```

### Endpoints

---

**28. Search Jobs**
```http
POST /search/jobs
```
**Headers:** `Authorization: Bearer <access_token>` (optional - for personalized results)

**Payload:**
```json
{
    "query": "python developer",
    "filters": {
        "location": "San Francisco",
        "location_type": ["remote", "hybrid"],
        "employment_type": "full_time",
        "experience_level": ["mid", "senior"],
        "salary_min": 100000,
        "skills_required": ["Python", "FastAPI"],
        "company_ids": ["uuid1", "uuid2"]
    },
    "sort": "created_at:desc",
    "page": 1,
    "limit": 20
}
```

**Response:** `200 OK`
```json
{
    "total": 156,
    "page": 1,
    "limit": 20,
    "hits": [
        {
            "id": "770e8400...",
            "title": "Senior Backend Engineer",
            "company_name": "TechCorp Inc.",
            "location": "San Francisco, CA",
            "salary_min": 120000,
            "salary_max": 160000,
            "relevance_score": 0.95
        }
    ]
}
```

**Responsibilities:**
- Apply filters to Meilisearch index
- Return paginated results
- Optionally boost results based on user's profile

---

**29. Search Candidates (Employer only)**
```http
POST /search/candidates
```
**Headers:** `Authorization: Bearer <access_token>` (employer only)

**Payload:**
```json
{
    "query": "senior python",
    "filters": {
        "skills": ["Python", "FastAPI", "PostgreSQL"],
        "experience_years": {"min": 3, "max": 10},
        "location": "New York",
        "is_public": true
    },
    "sort": "experience_years:desc",
    "page": 1,
    "limit": 20
}
```

**Response:** `200 OK`
```json
{
    "total": 42,
    "candidates": [
        {
            "user_id": "550e8400...",
            "full_name": "John Doe",
            "headline": "Senior Python Developer",
            "skills": ["Python", "FastAPI", "PostgreSQL"],
            "experience_years": 5,
            "location": "New York, NY",
            "relevance_score": 0.92
        }
    ]
}
```

**Responsibilities:**
- Search candidates index
- Respect privacy (only public profiles unless relationship exists)
- Return anonymized results

---

**30. Autocomplete / Typeahead**
```http
GET /search/autocomplete?q=python&type=jobs
```
**Headers:** `Authorization: Bearer <access_token>` (optional)

**Response:** `200 OK`
```json
{
    "suggestions": [
        "Python Developer",
        "Senior Python Engineer",
        "Python Backend Developer"
    ]
}
```

---

## 📦 SERVICE 4: REAL-TIME CHAT SERVICE
**Port:** `8004` | **Database:** `chat_db`

### Dependencies
```txt
# requirements.txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
psycopg2-binary==2.9.9
redis==5.0.1
python-socketio==5.10.0
aiofiles==23.2.1
pydantic==2.5.0
httpx==0.25.1
```

### Database Schema
```sql
-- conversations table
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    seeker_id UUID NOT NULL,
    employer_id UUID NOT NULL,
    job_id UUID,  -- optional, if chat is about a specific job
    last_message TEXT,
    last_message_at TIMESTAMP DEFAULT NOW(),
    created_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(seeker_id, employer_id, job_id)
);

-- messages table
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID REFERENCES conversations(id) ON DELETE CASCADE,
    sender_id UUID NOT NULL,
    receiver_id UUID NOT NULL,
    message TEXT NOT NULL,
    attachment_url TEXT,
    attachment_type VARCHAR(50),  -- 'image', 'pdf', 'document'
    is_read BOOLEAN DEFAULT FALSE,
    read_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

-- indexes
CREATE INDEX idx_conversations_seeker ON conversations(seeker_id);
CREATE INDEX idx_conversations_employer ON conversations(employer_id);
CREATE INDEX idx_messages_conversation ON messages(conversation_id);
CREATE INDEX idx_messages_sender ON messages(sender_id);
CREATE INDEX idx_messages_created ON messages(created_at DESC);
```

### Environment Variables
```env
# .env
DATABASE_URL=postgresql://user:pass@localhost:5432/chat_db
REDIS_URL=redis://localhost:6379/0
IDENTITY_SERVICE_URL=http://localhost:8001
JOBS_SERVICE_URL=http://localhost:8002
```

### WebSocket Setup
```python
# main.py - Socket.IO server
import socketio

sio = socketio.AsyncServer(
    cors_allowed_origins='*',
    async_mode='asgi'
)

# Store user -> sid mappings in Redis for horizontal scaling
```

### Endpoints & WebSocket Events

---

**31. Get or Create Conversation**
```http
POST /chat/conversations
```
**Headers:** `Authorization: Bearer <access_token>`

**Payload:**
```json
{
    "employer_id": "660e8400-e29b-41d4-a716-446655440001",
    "job_id": "770e8400-e29b-41d4-a716-446655440002"  // optional
}
```

**Response:** `200 OK`
```json
{
    "conversation_id": "990e8400-e29b-41d4-a716-446655440004",
    "seeker_id": "550e8400...",
    "employer_id": "660e8400...",
    "job_id": "770e8400...",
    "created_at": "2024-01-25T10:00:00Z"
}
```

**Responsibilities:**
- Check if conversation exists
- Create if not
- Return conversation ID

---

**32. Get My Conversations**
```http
GET /chat/conversations
```
**Headers:** `Authorization: Bearer <access_token>`

**Response:** `200 OK`
```json
{
    "conversations": [
        {
            "conversation_id": "990e8400...",
            "other_party": {
                "user_id": "660e8400...",
                "name": "TechCorp Inc.",
                "role": "employer",
                "avatar_url": "https://..."
            },
            "last_message": "Looking forward to the interview",
            "last_message_at": "2024-01-25T14:30:00Z",
            "unread_count": 2
        }
    ]
}
```

---

**33. Get Conversation Messages**
```http
GET /chat/conversations/{conversation_id}/messages
```
**Headers:** `Authorization: Bearer <access_token>`

**Query Params:**
- `limit` - default 50
- `before` - message ID for pagination

**Response:** `200 OK`
```json
{
    "conversation_id": "990e8400...",
    "messages": [
        {
            "id": "aa0e8400...",
            "sender_id": "550e8400...",
            "message": "Hello, I'm interested in the position",
            "attachment_url": null,
            "is_read": true,
            "created_at": "2024-01-25T10:00:00Z"
        }
    ]
}
```

---

**34. Mark Messages as Read**
```http
POST /chat/conversations/{conversation_id}/read
```
**Headers:** `Authorization: Bearer <access_token>`

**Payload:**
```json
{
    "message_ids": ["aa0e8400...", "bb0e8400..."]
}
```

**Response:** `200 OK`
```json
{
    "message": "Messages marked as read"
}
```

---

### WebSocket Events (Real-time)

**Connect to Chat:**
```javascript
// Client connects with auth token
const socket = io('http://localhost:8004', {
    auth: { token: 'eyJhbGc...' }
});
```

**Server-Side Events:**

| Event Name | Direction | Payload | Description |
|------------|-----------|---------|-------------|
| `chat:join` | Client → Server | `{"conversation_id": "..."}` | Join a conversation room |
| `chat:leave` | Client → Server | `{"conversation_id": "..."}` | Leave room |
| `chat:message` | Client → Server | `{"conversation_id": "...", "message": "Hello!"}` | Send message |
| `chat:message` | Server → Client | `{"id": "...", "sender_id": "...", "message": "...", "created_at": "..."}` | New message broadcast |
| `chat:typing` | Client → Server | `{"conversation_id": "...", "is_typing": true}` | Typing indicator |
| `chat:typing` | Server → Client | `{"user_id": "...", "is_typing": true}` | Broadcast typing status |
| `chat:read` | Server → Client | `{"conversation_id": "...", "read_by": "...", "timestamp": "..."}` | Message read receipt |

**Example Flow:**
```python
# Server-side handler
@sio.event
async def chat_message(sid, data):
    conversation_id = data['conversation_id']
    message_text = data['message']
    user_id = await get_user_id_from_sid(sid)
    
    # Save to database
    message = await save_message(conversation_id, user_id, message_text)
    
    # Get conversation participants
    participants = await get_conversation_users(conversation_id)
    
    # Broadcast to all participants except sender
    for participant in participants:
        if participant != user_id:
            await sio.emit('chat:message', {
                'id': message.id,
                'sender_id': user_id,
                'message': message_text,
                'created_at': message.created_at.isoformat()
            }, room=f'user_{participant}')
    
    # Update conversation last_message
    await update_conversation_last_message(conversation_id, message_text)
    
    # Publish notification event
    await redis.publish('notify:new_message', {
        'receiver_id': receiver_id,
        'conversation_id': conversation_id,
        'sender_name': sender_name
    })
```

---

## 🔧 SHARED UTILITIES (Across All Services)

### Common Authentication Middleware
```python
# shared/auth.py
from fastapi import Depends, HTTPException, status
from jose import JWTError, jwt
import httpx

async def get_current_user(token: str = Depends(oauth2_scheme)):
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id = payload.get("sub")
        role = payload.get("role")
        if user_id is None:
            raise HTTPException(status_code=401)
        return {"user_id": user_id, "role": role}
    except JWTError:
        raise HTTPException(status_code=401)

async def require_employer(current_user = Depends(get_current_user)):
    if current_user["role"] != "employer":
        raise HTTPException(status_code=403, detail="Employer access required")
    return current_user

async def require_job_seeker(current_user = Depends(get_current_user)):
    if current_user["role"] != "job_seeker":
        raise HTTPException(status_code=403, detail="Job seeker access required")
    return current_user
```

### Redis Event Publisher
```python
# shared/events.py
import redis
import json

redis_client = redis.Redis(host='localhost', port=6379, decode_responses=True)

def publish_event(event_type: str, data: dict):
    """Publish event to Redis for other services to consume"""
    redis_client.publish(event_type, json.dumps(data))
    
# Usage:
# publish_event('profile.updated', {'user_id': user_id, 'profile': profile_data})
# publish_event('job.created', {'job_id': job_id, 'job': job_data})
# publish_event('application.created', {'application_id': app_id, 'seeker_id': seeker_id, 'employer_id': employer_id})
```

### Service-to-Service Client
```python
# shared/service_client.py
import httpx
from typing import Optional

class ServiceClient:
    def __init__(self, base_url: str, timeout: int = 10):
        self.base_url = base_url
        self.timeout = timeout
    
    async def get(self, path: str, token: Optional[str] = None):
        async with httpx.AsyncClient(timeout=self.timeout) as client:
            headers = {}
            if token:
                headers['Authorization'] = f'Bearer {token}'
            response = await client.get(f"{self.base_url}{path}", headers=headers)
            return response.json()
    
    async def post(self, path: str, data: dict, token: Optional[str] = None):
        async with httpx.AsyncClient(timeout=self.timeout) as client:
            headers = {'Content-Type': 'application/json'}
            if token:
                headers['Authorization'] = f'Bearer {token}'
            response = await client.post(f"{self.base_url}{path}", json=data, headers=headers)
            return response.json()

# Usage:
identity_client = ServiceClient("http://localhost:8001")
# profile = await identity_client.get(f"/profile/{user_id}", token=token)
```

### Database Base Model
```python
# shared/database.py
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
import os

DATABASE_URL = os.getenv("DATABASE_URL")

engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

---

## 🚀 DEPLOYMENT (Docker Compose)

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Databases
  identity-db:
    image: postgres:15
    environment:
      POSTGRES_DB: identity_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - identity-data:/var/lib/postgresql/data

  jobs-db:
    image: postgres:15
    environment:
      POSTGRES_DB: jobs_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - jobs-data:/var/lib/postgresql/data

  chat-db:
    image: postgres:15
    environment:
      POSTGRES_DB: chat_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - chat-data:/var/lib/postgresql/data

  # Redis (for events & caching)
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  # Meilisearch (search engine)
  meilisearch:
    image: getmeili/meilisearch:v1.5
    environment:
      MEILI_MASTER_KEY: masterKey
    ports:
      - "7700:7700"
    volumes:
      - meili-data:/meili_data

  # Services
  identity-service:
    build: ./services/identity
    ports:
      - "8001:8001"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@identity-db:5432/identity_db
      REDIS_URL: redis://redis:6379/0
      SECRET_KEY: your-secret-key
    depends_on:
      - identity-db
      - redis

  jobs-service:
    build: ./services/jobs
    ports:
      - "8002:8002"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@jobs-db:5432/jobs_db
      REDIS_URL: redis://redis:6379/0
      IDENTITY_SERVICE_URL: http://identity-service:8001
    depends_on:
      - jobs-db
      - redis
      - identity-service

  search-service:
    build: ./services/search
    ports:
      - "8003:8003"
    environment:
      MEILISEARCH_URL: http://meilisearch:7700
      MEILISEARCH_API_KEY: masterKey
      REDIS_URL: redis://redis:6379/0
      IDENTITY_SERVICE_URL: http://identity-service:8001
      JOBS_SERVICE_URL: http://jobs-service:8002
    depends_on:
      - meilisearch
      - redis
      - identity-service
      - jobs-service

  chat-service:
    build: ./services/chat
    ports:
      - "8004:8004"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@chat-db:5432/chat_db
      REDIS_URL: redis://redis:6379/0
      IDENTITY_SERVICE_URL: http://identity-service:8001
    depends_on:
      - chat-db
      - redis
      - identity-service

  # API Gateway (using Nginx or built with FastAPI)
  gateway:
    build: ./gateway
    ports:
      - "80:8000"
    depends_on:
      - identity-service
      - jobs-service
      - search-service
      - chat-service

volumes:
  identity-data:
  jobs-data:
  chat-data:
  meili-data:
```

---

## 📊 ENDPOINT SUMMARY TABLE

| Service | Method | Endpoint | Auth | Description |
|---------|--------|----------|------|-------------|
| **Identity** | POST | `/auth/register/seeker` | No | Register job seeker |
| | POST | `/auth/register/employer` | No | Register employer |
| | POST | `/auth/login` | No | Login |
| | POST | `/auth/logout` | Yes | Logout |
| | POST | `/auth/refresh` | No | Refresh token |
| | POST | `/auth/change-password` | Yes | Change password |
| | GET | `/profile/me` | Yes | Get my profile |
| | PUT | `/profile/me` | Yes | Update profile |
| | POST | `/profile/me/cv` | Yes | Upload CV |
| | DELETE | `/profile/me/cv` | Yes | Delete CV |
| | GET | `/profile/{user_id}` | Optional | View public profile |
| **Jobs** | POST | `/jobs` | Employer | Create job |
| | PUT | `/jobs/{job_id}` | Employer | Update job |
| | DELETE | `/jobs/{job_id}` | Employer | Delete job |
| | GET | `/jobs/{job_id}` | No | Get job details |
| | GET | `/jobs/my/list` | Employer | My jobs |
| | POST | `/applications` | Seeker | Apply to job |
| | GET | `/applications/my` | Seeker | My applications |
| | GET | `/applications/job/{job_id}` | Employer | Job applications |
| | PATCH | `/applications/{id}/status` | Employer | Update status |
| | DELETE | `/applications/{id}` | Seeker | Withdraw |
| **Search** | POST | `/search/jobs` | No | Search jobs |
| | POST | `/search/candidates` | Employer | Search candidates |
| | GET | `/search/autocomplete` | No | Autocomplete |
| **Chat** | POST | `/chat/conversations` | Yes | Get/create conversation |
| | GET | `/chat/conversations` | Yes | My conversations |
| | GET | `/chat/conversations/{id}/messages` | Yes | Get messages |
| | WebSocket | `/socket.io/` | Yes | Real-time chat |