# New Feature Implementation Guide

## Philosophy: Contracts-First Development

This guide establishes the pattern for implementing new features in SC-Pro. The core principle is **Dependency Inversion through Formal Contracts**: every interaction with services, APIs, and data is defined by explicit interfaces and types.

### Why This Matters

- **Type Safety**: Catch errors at compile time, not runtime
- **Testability**: Mock implementations through interface contracts
- **Maintainability**: Self-documenting code through strong typing and clear naming
- **Scalability**: New developers understand contracts without reading implementation
- **Quality**: Architecture resists decay through enforced contracts

---

## Implementation Flow

All new features follow this four-phase approach:

```
1. CONTRACTS    → Define all interfaces and type contracts
2. VALIDATION   → Zod schemas for runtime validation
3. INTEGRATION  → React hooks, state management, caching
4. UI           → Components with SRP, modularity, composition
```

---

## Factory Pattern: Stateless Services

### Why Factories?

**Traditional approach (BAD):**
```typescript
export const coachService = new CoachService()  // Global singleton
```

**Problems:**
- Global state (singleton is essentially global)
- Hard to test (need to mock global)
- Tight coupling to specific implementations
- Services need to store dependencies as instance variables

**Factory approach (GOOD):**
```typescript
// Factory creates services with injected dependencies
export const createCoachService = (apiClient: ApiClient): ICoachService => {
  // Pure functions - no state, no instance variables
  return {
    list: (page, pageSize) => { /* uses apiClient */ },
    getById: (id) => { /* uses apiClient */ }
  }
}
```

**Benefits:**
- ✅ Completely stateless services
- ✅ No global singletons
- ✅ Dependencies injected at creation time
- ✅ Easy to test (pass mock dependencies)
- ✅ Services composed from other services
- ✅ No need for classes or `new` keyword

### Factory Pattern Structure

```typescript
// 1. Define contract (interface)
interface ICoachService {
  list(page: number, pageSize: number): Promise<CoachListResult>
  getById(id: number): Promise<Coach>
}

// 2. Define dependencies contract
interface ServiceDependencies {
  apiClient: ApiClient
  logger?: Logger
}

// 3. Factory creates service implementation
export const createCoachService = (deps: ServiceDependencies): ICoachService => {
  const { apiClient, logger } = deps

  return {
    async list(page, pageSize) {
      logger?.debug(`Fetching coaches: page=${page}`)
      const data = await apiClient.get('/api/coaches', { page, pageSize })
      return transformCoachList(data)
    },

    async getById(id) {
      const data = await apiClient.get(`/api/coaches/${id}`)
      return transformCoach(data)
    }
  }
}

// 4. Usage
const apiClient = createApiClient()
const coachService = createCoachService({ apiClient })
const coaches = await coachService.list(1, 20)

// 5. Testing
const mockClient = createMockApiClient()
const testService = createCoachService({ apiClient: mockClient })
```

---

## Phase 1: Define Contracts

### What Are Contracts?

Contracts are **formal interfaces** that define:
1. API response shapes (what backend returns)
2. Database row shapes (if applicable)
3. Service method signatures (what operations are available)
4. Service return types (what components receive)
5. Error specifications (what failures look like)

### Example 1: Coach Service Contracts

#### 1.1 API Response Shapes

```typescript
// types/contracts/api/coach.ts

/**
 * Raw response from GET /api/coaches/:id
 * Matches backend serializer exactly
 */
export interface ApiCoachResponse {
  id: number
  email: string
  full_name: string
  created_at: string
  last_login: string | null
  is_active: boolean
  managed_courses: number[]
  total_students: number
}

/**
 * Raw response from GET /api/coaches
 */
export interface ApiCoachListResponse {
  coaches: ApiCoachResponse[]
  total: number
  page: number
  page_size: number
}

/**
 * Request payload for POST /api/coaches
 */
export interface ApiCreateCoachRequest {
  email: string
  full_name: string
  password: string
  initial_courses?: number[]
}

/**
 * Request payload for PUT /api/coaches/:id
 */
export interface ApiUpdateCoachRequest {
  email?: string
  full_name?: string
  is_active?: boolean
  managed_courses?: number[]
}
```

#### 1.2 Domain Types (Service Layer)

```typescript
// types/contracts/domain/coach.ts

/**
 * Coach entity as used in application domain
 * Transformed from API response for UI consumption
 */
export interface Coach {
  id: number
  email: string
  fullName: string // camelCase for frontend
  createdAt: Date  // Converted from string
  lastLogin: Date | null
  isActive: boolean
  managedCourseIds: number[]
  totalStudents: number
}

/**
 * Form data for creating a new coach
 */
export interface CoachFormData {
  email: string
  fullName: string
  password: string
  confirmPassword: string
  initialCourses?: number[]
}

/**
 * Partial update data
 */
export interface CoachUpdateData {
  email?: string
  fullName?: string
  isActive?: boolean
  managedCourseIds?: number[]
}
```

#### 1.3 Service Interface (The Contract)

```typescript
// services/contracts/ICoachService.ts
import type { Coach, CoachFormData, CoachUpdateData } from '@/types/contracts/domain/coach'

/**
 * Formal contract for coach operations
 * All coach-related business logic must implement this interface
 */
export interface ICoachService {
  /**
   * Retrieve all coaches with pagination
   * @param page - Page number (1-indexed)
   * @param pageSize - Items per page
   * @returns Paginated list of coaches
   * @throws {ApiError} if request fails
   */
  list(page?: number, pageSize?: number): Promise<{
    coaches: Coach[]
    total: number
    page: number
    pageSize: number
  }>

  /**
   * Retrieve single coach by ID
   * @param id - Coach ID
   * @returns Coach entity
   * @throws {NotFoundError} if coach doesn't exist
   * @throws {ApiError} if request fails
   */
  getById(id: number): Promise<Coach>

  /**
   * Create a new coach
   * @param data - Coach creation data
   * @returns Created coach entity
   * @throws {ValidationError} if data is invalid
   * @throws {ConflictError} if email already exists
   * @throws {ApiError} if request fails
   */
  create(data: CoachFormData): Promise<Coach>

  /**
   * Update existing coach
   * @param id - Coach ID
   * @param data - Partial update data
   * @returns Updated coach entity
   * @throws {NotFoundError} if coach doesn't exist
   * @throws {ValidationError} if data is invalid
   * @throws {ApiError} if request fails
   */
  update(id: number, data: CoachUpdateData): Promise<Coach>

  /**
   * Soft delete (deactivate) a coach
   * @param id - Coach ID
   * @throws {NotFoundError} if coach doesn't exist
   * @throws {ApiError} if request fails
   */
  delete(id: number): Promise<void>

  /**
   * Business logic: Check if coach can be assigned to course
   * @param coachId - Coach ID
   * @param courseId - Course ID
   * @returns true if assignment is valid
   */
  canAssignToCourse(coachId: number, courseId: number): Promise<boolean>

  /**
   * Business logic: Get coach's workload (number of active students)
   * @param id - Coach ID
   * @returns Total active students across all managed courses
   */
  getWorkload(id: number): Promise<number>
}
```

#### 1.4 Error Contracts

```typescript
// types/contracts/errors.ts

/**
 * Base error contract
 */
export interface ServiceError {
  name: string
  message: string
  statusCode?: number
}

/**
 * Validation error with field-specific details
 */
export interface ValidationError extends ServiceError {
  name: 'ValidationError'
  field?: string
  errors?: Record<string, string[]>
}

/**
 * API error from backend
 */
export interface ApiError extends ServiceError {
  name: 'ApiError'
  statusCode: number
  endpoint?: string
  method?: string
}

/**
 * Resource not found error
 */
export interface NotFoundError extends ServiceError {
  name: 'NotFoundError'
  statusCode: 404
  resourceType: string
  resourceId: string | number
}

/**
 * Conflict error (duplicate email, etc.)
 */
export interface ConflictError extends ServiceError {
  name: 'ConflictError'
  statusCode: 409
  conflictingField: string
}

/**
 * Authentication error
 */
export interface AuthError extends ServiceError {
  name: 'AuthError'
  statusCode: 401
}
```

### Example 2: Student Service Contracts

#### 2.1 API Response Shapes

```typescript
// types/contracts/api/student.ts

export interface ApiStudentResponse {
  id: number
  email: string
  full_name: string
  student_id: string
  enrollment_date: string
  is_active: boolean
  enrolled_courses: number[]
  total_points: number
  completed_tasks: number
  pending_tasks: number
}

export interface ApiStudentDetailResponse extends ApiStudentResponse {
  course_progress: Array<{
    course_id: number
    course_name: string
    progress_percentage: number
    completed_modules: number
    total_modules: number
    points_earned: number
  }>
  recent_activity: Array<{
    task_id: number
    task_title: string
    completed_at: string
    points_earned: number
  }>
}

export interface ApiCreateStudentRequest {
  email: string
  full_name: string
  student_id: string
  initial_courses?: number[]
}

export interface ApiEnrollStudentRequest {
  student_id: number
  course_id: number
}
```

#### 2.2 Domain Types

```typescript
// types/contracts/domain/student.ts

export interface Student {
  id: number
  email: string
  fullName: string
  studentId: string
  enrollmentDate: Date
  isActive: boolean
  enrolledCourseIds: number[]
  totalPoints: number
  completedTasks: number
  pendingTasks: number
}

export interface StudentDetail extends Student {
  courseProgress: CourseProgress[]
  recentActivity: TaskActivity[]
}

export interface CourseProgress {
  courseId: number
  courseName: string
  progressPercentage: number
  completedModules: number
  totalModules: number
  pointsEarned: number
}

export interface TaskActivity {
  taskId: number
  taskTitle: string
  completedAt: Date
  pointsEarned: number
}

export interface StudentFormData {
  email: string
  fullName: string
  studentId: string
  initialCourses?: number[]
}

export interface EnrollmentData {
  studentId: number
  courseId: number
}
```

#### 2.3 Service Interface

```typescript
// services/contracts/IStudentService.ts
import type {
  Student,
  StudentDetail,
  StudentFormData,
  EnrollmentData,
  CourseProgress
} from '@/types/contracts/domain/student'

export interface IStudentService {
  /**
   * List all students with optional filtering
   * @param filters - Optional filters (courseId, status, etc.)
   * @returns Array of students
   */
  list(filters?: {
    courseId?: number
    isActive?: boolean
    search?: string
  }): Promise<Student[]>

  /**
   * Get detailed student information
   * @param id - Student ID
   * @returns Detailed student entity with progress
   */
  getById(id: number): Promise<StudentDetail>

  /**
   * Create new student
   * @param data - Student creation data
   * @returns Created student entity
   */
  create(data: StudentFormData): Promise<Student>

  /**
   * Enroll student in course
   * @param data - Enrollment data
   * @throws {ConflictError} if already enrolled
   */
  enroll(data: EnrollmentData): Promise<void>

  /**
   * Unenroll student from course
   * @param studentId - Student ID
   * @param courseId - Course ID
   */
  unenroll(studentId: number, courseId: number): Promise<void>

  /**
   * Business logic: Calculate student's rank in course
   * @param studentId - Student ID
   * @param courseId - Course ID
   * @returns Rank (1 = top performer)
   */
  getRankInCourse(studentId: number, courseId: number): Promise<number>

  /**
   * Business logic: Check if student is at risk
   * @param id - Student ID
   * @returns true if student has low completion rate
   */
  isAtRisk(id: number): Promise<boolean>

  /**
   * Business logic: Get progress for specific course
   * @param studentId - Student ID
   * @param courseId - Course ID
   */
  getCourseProgress(studentId: number, courseId: number): Promise<CourseProgress>
}
```

---

## Phase 2: Zod Schemas for Validation

Zod schemas provide **runtime validation** and integrate with our contracts.

### Coach Schemas

```typescript
// types/schemas/coach.schema.ts
import { z } from 'zod'

/**
 * Schema for API response validation
 * Ensures backend data matches expected shape
 */
export const apiCoachResponseSchema = z.object({
  id: z.number().int().positive(),
  email: z.string().email(),
  full_name: z.string().min(1),
  created_at: z.string().datetime(),
  last_login: z.string().datetime().nullable(),
  is_active: z.boolean(),
  managed_courses: z.array(z.number().int()),
  total_students: z.number().int().nonnegative()
})

export const apiCoachListResponseSchema = z.object({
  coaches: z.array(apiCoachResponseSchema),
  total: z.number().int().nonnegative(),
  page: z.number().int().positive(),
  page_size: z.number().int().positive()
})

/**
 * Schema for coach form validation
 * Enforces business rules (password strength, etc.)
 */
export const coachFormSchema = z.object({
  email: z.string().email('Invalid email address'),
  fullName: z.string()
    .min(2, 'Name must be at least 2 characters')
    .max(100, 'Name too long'),
  password: z.string()
    .min(8, 'Password must be at least 8 characters')
    .regex(/[A-Z]/, 'Password must contain uppercase letter')
    .regex(/[a-z]/, 'Password must contain lowercase letter')
    .regex(/[0-9]/, 'Password must contain number'),
  confirmPassword: z.string(),
  initialCourses: z.array(z.number().int().positive()).optional()
}).refine((data) => data.password === data.confirmPassword, {
  message: "Passwords don't match",
  path: ["confirmPassword"]
})

export const coachUpdateSchema = z.object({
  email: z.string().email().optional(),
  fullName: z.string().min(2).max(100).optional(),
  isActive: z.boolean().optional(),
  managedCourseIds: z.array(z.number().int().positive()).optional()
}).refine((data) => Object.keys(data).length > 0, {
  message: "At least one field must be provided for update"
})

// Type inference from schemas
export type CoachFormInput = z.infer<typeof coachFormSchema>
export type CoachUpdateInput = z.infer<typeof coachUpdateSchema>
```

### Student Schemas

```typescript
// types/schemas/student.schema.ts
import { z } from 'zod'

export const apiStudentResponseSchema = z.object({
  id: z.number().int().positive(),
  email: z.string().email(),
  full_name: z.string().min(1),
  student_id: z.string().min(1),
  enrollment_date: z.string().datetime(),
  is_active: z.boolean(),
  enrolled_courses: z.array(z.number().int()),
  total_points: z.number().int().nonnegative(),
  completed_tasks: z.number().int().nonnegative(),
  pending_tasks: z.number().int().nonnegative()
})

export const courseProgressSchema = z.object({
  course_id: z.number().int().positive(),
  course_name: z.string(),
  progress_percentage: z.number().min(0).max(100),
  completed_modules: z.number().int().nonnegative(),
  total_modules: z.number().int().positive(),
  points_earned: z.number().int().nonnegative()
})

export const apiStudentDetailResponseSchema = apiStudentResponseSchema.extend({
  course_progress: z.array(courseProgressSchema),
  recent_activity: z.array(z.object({
    task_id: z.number().int().positive(),
    task_title: z.string(),
    completed_at: z.string().datetime(),
    points_earned: z.number().int().nonnegative()
  }))
})

export const studentFormSchema = z.object({
  email: z.string().email('Invalid email address'),
  fullName: z.string().min(2).max(100),
  studentId: z.string()
    .min(3, 'Student ID must be at least 3 characters')
    .regex(/^[A-Z0-9-]+$/, 'Student ID must be uppercase alphanumeric'),
  initialCourses: z.array(z.number().int().positive()).optional()
})

export const enrollmentSchema = z.object({
  studentId: z.number().int().positive(),
  courseId: z.number().int().positive()
})
```

### Integration: Schema + Contract

```typescript
// Example: Validating API response matches contract
import { apiCoachResponseSchema } from '@/types/schemas/coach.schema'
import type { ApiCoachResponse } from '@/types/contracts/api/coach'

function validateCoachResponse(data: unknown): ApiCoachResponse {
  // Runtime validation ensures data matches contract
  return apiCoachResponseSchema.parse(data)
}
```

---

## Phase 3: Service Implementation

### ApiClient Contract

Before implementing services, define the ApiClient interface:

```typescript
// lib/api.ts

/**
 * HTTP method types
 */
type HttpMethod = 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE'

/**
 * Request options
 */
interface RequestOptions {
  headers?: Record<string, string>
  body?: unknown
  params?: Record<string, string>
}

/**
 * ApiClient contract
 * This is the abstraction that all services depend on
 */
export interface ApiClient {
  get<T = unknown>(endpoint: string, options?: RequestOptions): Promise<T>
  post<T = unknown>(endpoint: string, body: unknown, options?: RequestOptions): Promise<T>
  put<T = unknown>(endpoint: string, body: unknown, options?: RequestOptions): Promise<T>
  patch<T = unknown>(endpoint: string, body: unknown, options?: RequestOptions): Promise<T>
  delete<T = unknown>(endpoint: string, options?: RequestOptions): Promise<T>
}

/**
 * Factory creates ApiClient implementation
 */
export const createApiClient = (): ApiClient => {
  const baseURL = process.env.NEXT_PUBLIC_BACKEND_URL || ''

  const request = async <T>(
    method: HttpMethod,
    endpoint: string,
    options: RequestOptions = {}
  ): Promise<T> => {
    const url = `${baseURL}${endpoint}`

    // Get auth headers
    const authHeaders: Record<string, string> = {}
    const accessToken = localStorage.getItem('access_token')
    if (accessToken) {
      authHeaders['Authorization'] = `Bearer ${accessToken}`
    }

    const response = await fetch(url, {
      method,
      headers: {
        'Content-Type': 'application/json',
        ...authHeaders,
        ...options.headers,
      },
      body: options.body ? JSON.stringify(options.body) : undefined,
    })

    if (!response.ok) {
      throw new ApiError(
        `HTTP ${response.status}: ${response.statusText}`,
        response.status,
        endpoint,
        method
      )
    }

    return response.json()
  }

  return {
    get: <T>(endpoint: string, options?: RequestOptions) =>
      request<T>('GET', endpoint, options),

    post: <T>(endpoint: string, body: unknown, options?: RequestOptions) =>
      request<T>('POST', endpoint, { ...options, body }),

    put: <T>(endpoint: string, body: unknown, options?: RequestOptions) =>
      request<T>('PUT', endpoint, { ...options, body }),

    patch: <T>(endpoint: string, body: unknown, options?: RequestOptions) =>
      request<T>('PATCH', endpoint, { ...options, body }),

    delete: <T>(endpoint: string, options?: RequestOptions) =>
      request<T>('DELETE', endpoint, options),
  }
}
```

**Why this matters:**
- Services depend on `ApiClient` interface, not on `fetch` directly
- Easy to mock for testing (create mock ApiClient)
- Can swap implementations (add caching, retry logic, etc.) without changing services
- This IS the Dependency Inversion principle in action

---

### Error Classes

First, implement the error contracts:

```typescript
// lib/errors.ts

export class ValidationError extends Error implements ServiceError {
  name = 'ValidationError' as const
  field?: string
  errors?: Record<string, string[]>

  constructor(message: string, field?: string, errors?: Record<string, string[]>) {
    super(message)
    this.field = field
    this.errors = errors
  }
}

export class ApiError extends Error implements ServiceError {
  name = 'ApiError' as const
  statusCode: number
  endpoint?: string
  method?: string

  constructor(message: string, statusCode: number, endpoint?: string, method?: string) {
    super(message)
    this.statusCode = statusCode
    this.endpoint = endpoint
    this.method = method
  }
}

export class NotFoundError extends Error implements ServiceError {
  name = 'NotFoundError' as const
  statusCode = 404 as const
  resourceType: string
  resourceId: string | number

  constructor(resourceType: string, resourceId: string | number) {
    super(`${resourceType} with ID ${resourceId} not found`)
    this.resourceType = resourceType
    this.resourceId = resourceId
  }
}

export class ConflictError extends Error implements ServiceError {
  name = 'ConflictError' as const
  statusCode = 409 as const
  conflictingField: string

  constructor(message: string, conflictingField: string) {
    super(message)
    this.conflictingField = conflictingField
  }
}

export class AuthError extends Error implements ServiceError {
  name = 'AuthError' as const
  statusCode = 401 as const

  constructor(message: string = 'Authentication required') {
    super(message)
  }
}

// Type guards
export function isValidationError(error: unknown): error is ValidationError {
  return error instanceof ValidationError
}

export function isApiError(error: unknown): error is ApiError {
  return error instanceof ApiError
}

export function isNotFoundError(error: unknown): error is NotFoundError {
  return error instanceof NotFoundError
}
```

### Coach Service Factory Implementation

```typescript
// services/coachService.ts
import type { ICoachService } from './contracts/ICoachService'
import type { Coach, CoachFormData, CoachUpdateData } from '@/types/contracts/domain/coach'
import type { ApiCoachResponse, ApiCoachListResponse } from '@/types/contracts/api/coach'
import type { ApiClient } from '@/lib/api'
import {
  apiCoachResponseSchema,
  apiCoachListResponseSchema,
  coachFormSchema,
  coachUpdateSchema
} from '@/types/schemas/coach.schema'
import { ValidationError, NotFoundError, ConflictError, isApiError } from '@/lib/errors'
import { z } from 'zod'

/**
 * Dependencies for coach service
 */
interface CoachServiceDependencies {
  apiClient: ApiClient
  logger?: Logger
}

/**
 * Pure transformation functions (stateless)
 */
const transformToDomain = (apiCoach: ApiCoachResponse): Coach => ({
  id: apiCoach.id,
  email: apiCoach.email,
  fullName: apiCoach.full_name,
  createdAt: new Date(apiCoach.created_at),
  lastLogin: apiCoach.last_login ? new Date(apiCoach.last_login) : null,
  isActive: apiCoach.is_active,
  managedCourseIds: apiCoach.managed_courses,
  totalStudents: apiCoach.total_students
})

const transformFormToApi = (data: CoachFormData) => ({
  email: data.email,
  full_name: data.fullName,
  password: data.password,
  initial_courses: data.initialCourses
})

const transformUpdateToApi = (data: CoachUpdateData) => ({
  email: data.email,
  full_name: data.fullName,
  is_active: data.isActive,
  managed_courses: data.managedCourseIds
})

/**
 * Factory function creates coach service with injected dependencies
 * Returns stateless service implementation
 */
export const createCoachService = (deps: CoachServiceDependencies): ICoachService => {
  const { apiClient, logger } = deps

  return {
    async list(page: number = 1, pageSize: number = 20) {
      logger?.debug('Fetching coach list', { page, pageSize })

      try {
        const response = await apiClient.get(
          `/api/coaches?page=${page}&page_size=${pageSize}`
        )

        // Validate response matches contract
        const validated = apiCoachListResponseSchema.parse(response)

        return {
          coaches: validated.coaches.map(transformToDomain),
          total: validated.total,
          page: validated.page,
          pageSize: validated.page_size
        }
      } catch (error) {
        if (error instanceof z.ZodError) {
          throw new ValidationError(
            'Invalid API response format',
            undefined,
            error.flatten().fieldErrors
          )
        }
        throw error
      }
    },

    async getById(id: number): Promise<Coach> {
      logger?.debug('Fetching coach by ID', { id })

      try {
        const response = await apiClient.get(`/api/coaches/${id}`)
        const validated = apiCoachResponseSchema.parse(response)
        return transformToDomain(validated)
      } catch (error) {
        if (isApiError(error) && error.statusCode === 404) {
          throw new NotFoundError('Coach', id)
        }
        throw error
      }
    },

    async create(data: CoachFormData): Promise<Coach> {
      // Validate input
      const validated = coachFormSchema.parse(data)
      logger?.debug('Creating coach', { email: validated.email })

      try {
        const requestBody = transformFormToApi(validated)
        const response = await apiClient.post('/api/coaches', requestBody)

        const validatedResponse = apiCoachResponseSchema.parse(response)
        return transformToDomain(validatedResponse)
      } catch (error) {
        if (isApiError(error) && error.statusCode === 409) {
          throw new ConflictError('A coach with this email already exists', 'email')
        }
        throw error
      }
    },

    async update(id: number, data: CoachUpdateData): Promise<Coach> {
      // Validate input
      const validated = coachUpdateSchema.parse(data)
      logger?.debug('Updating coach', { id })

      try {
        const requestBody = transformUpdateToApi(validated)
        const response = await apiClient.put(`/api/coaches/${id}`, requestBody)

        const validatedResponse = apiCoachResponseSchema.parse(response)
        return transformToDomain(validatedResponse)
      } catch (error) {
        if (isApiError(error) && error.statusCode === 404) {
          throw new NotFoundError('Coach', id)
        }
        if (isApiError(error) && error.statusCode === 409) {
          throw new ConflictError('Email already in use', 'email')
        }
        throw error
      }
    },

    async delete(id: number): Promise<void> {
      logger?.debug('Deleting coach', { id })

      try {
        await apiClient.delete(`/api/coaches/${id}`)
      } catch (error) {
        if (isApiError(error) && error.statusCode === 404) {
          throw new NotFoundError('Coach', id)
        }
        throw error
      }
    },

    async canAssignToCourse(coachId: number, courseId: number): Promise<boolean> {
      // Business logic: Check if coach exists and is active
      try {
        const coach = await this.getById(coachId)
        return coach.isActive
      } catch {
        return false
      }
    },

    async getWorkload(id: number): Promise<number> {
      const coach = await this.getById(id)
      return coach.totalStudents
    }
  }
}
```

**Usage:**

```typescript
// lib/serviceFactory.ts
import { createApiClient } from '@/lib/api'
import { createCoachService } from '@/services/coachService'
import { createStudentService } from '@/services/studentService'
import { createLogger } from '@/lib/logger'

/**
 * Central factory for creating all services
 * All services created here share the same dependencies
 */
export const createServices = () => {
  const apiClient = createApiClient()
  const logger = createLogger()

  return {
    coachService: createCoachService({ apiClient, logger }),
    studentService: createStudentService({ apiClient, logger }),
  }
}

// Create singleton instance of all services
export const services = createServices()
```

```typescript
// In hooks/useCoach.ts
import { services } from '@/lib/serviceFactory'

export function useCoach(id: number) {
  // Uses the service from factory
  const coach = await services.coachService.getById(id)
}

// For testing:
import { createCoachService } from '@/services/coachService'
import { createMockApiClient } from '@/test/mocks'

const mockApiClient = createMockApiClient()
const testService = createCoachService({ apiClient: mockApiClient })
```

### Student Service Implementation

```typescript
// services/studentService.ts
import { apiRequest } from '@/lib/api'
import type { IStudentService } from './contracts/IStudentService'
import type {
  Student,
  StudentDetail,
  StudentFormData,
  EnrollmentData,
  CourseProgress
} from '@/types/contracts/domain/student'
import type { ApiStudentResponse, ApiStudentDetailResponse } from '@/types/contracts/api/student'
import {
  apiStudentResponseSchema,
  apiStudentDetailResponseSchema,
  studentFormSchema,
  enrollmentSchema
} from '@/types/schemas/student.schema'
import { ValidationError, NotFoundError, ConflictError, ApiError } from '@/lib/errors'

export class StudentService implements IStudentService {
  private transformToDomain(apiStudent: ApiStudentResponse): Student {
    return {
      id: apiStudent.id,
      email: apiStudent.email,
      fullName: apiStudent.full_name,
      studentId: apiStudent.student_id,
      enrollmentDate: new Date(apiStudent.enrollment_date),
      isActive: apiStudent.is_active,
      enrolledCourseIds: apiStudent.enrolled_courses,
      totalPoints: apiStudent.total_points,
      completedTasks: apiStudent.completed_tasks,
      pendingTasks: apiStudent.pending_tasks
    }
  }

  private transformDetailToDomain(apiStudent: ApiStudentDetailResponse): StudentDetail {
    return {
      ...this.transformToDomain(apiStudent),
      courseProgress: apiStudent.course_progress.map(cp => ({
        courseId: cp.course_id,
        courseName: cp.course_name,
        progressPercentage: cp.progress_percentage,
        completedModules: cp.completed_modules,
        totalModules: cp.total_modules,
        pointsEarned: cp.points_earned
      })),
      recentActivity: apiStudent.recent_activity.map(activity => ({
        taskId: activity.task_id,
        taskTitle: activity.task_title,
        completedAt: new Date(activity.completed_at),
        pointsEarned: activity.points_earned
      }))
    }
  }

  async list(filters?: {
    courseId?: number
    isActive?: boolean
    search?: string
  }): Promise<Student[]> {
    const params = new URLSearchParams()
    if (filters?.courseId) params.append('course_id', filters.courseId.toString())
    if (filters?.isActive !== undefined) params.append('is_active', filters.isActive.toString())
    if (filters?.search) params.append('search', filters.search)

    const response = await apiRequest(`/api/students?${params.toString()}`)
    const validated = z.array(apiStudentResponseSchema).parse(response)

    return validated.map(this.transformToDomain)
  }

  async getById(id: number): Promise<StudentDetail> {
    try {
      const response = await apiRequest(`/api/students/${id}`)
      const validated = apiStudentDetailResponseSchema.parse(response)
      return this.transformDetailToDomain(validated)
    } catch (error) {
      if (isApiError(error) && error.statusCode === 404) {
        throw new NotFoundError('Student', id)
      }
      throw error
    }
  }

  async create(data: StudentFormData): Promise<Student> {
    const validated = studentFormSchema.parse(data)

    try {
      const response = await apiRequest('/api/students', {
        method: 'POST',
        body: JSON.stringify({
          email: validated.email,
          full_name: validated.fullName,
          student_id: validated.studentId,
          initial_courses: validated.initialCourses
        })
      })

      const validatedResponse = apiStudentResponseSchema.parse(response)
      return this.transformToDomain(validatedResponse)
    } catch (error) {
      if (isApiError(error) && error.statusCode === 409) {
        throw new ConflictError('Student with this email or ID already exists', 'email')
      }
      throw error
    }
  }

  async enroll(data: EnrollmentData): Promise<void> {
    const validated = enrollmentSchema.parse(data)

    try {
      await apiRequest('/api/enrollments', {
        method: 'POST',
        body: JSON.stringify({
          student_id: validated.studentId,
          course_id: validated.courseId
        })
      })
    } catch (error) {
      if (isApiError(error) && error.statusCode === 409) {
        throw new ConflictError('Student already enrolled in this course', 'courseId')
      }
      throw error
    }
  }

  async unenroll(studentId: number, courseId: number): Promise<void> {
    await apiRequest(`/api/enrollments/${studentId}/${courseId}`, {
      method: 'DELETE'
    })
  }

  async getRankInCourse(studentId: number, courseId: number): Promise<number> {
    const response = await apiRequest(
      `/api/students/${studentId}/rank?course_id=${courseId}`
    )
    return z.number().int().positive().parse(response.rank)
  }

  async isAtRisk(id: number): Promise<boolean> {
    const student = await this.getById(id)

    // Business logic: Student is at risk if completion rate < 50%
    const completionRate = student.completedTasks / (student.completedTasks + student.pendingTasks)
    return completionRate < 0.5
  }

  async getCourseProgress(studentId: number, courseId: number): Promise<CourseProgress> {
    const student = await this.getById(studentId)
    const progress = student.courseProgress.find(cp => cp.courseId === courseId)

    if (!progress) {
      throw new NotFoundError('CourseProgress', `${studentId}/${courseId}`)
    }

    return progress
  }
}

export const studentService: IStudentService = new StudentService()
```

---

## Phase 4: React Integration

### Custom Hooks with Factory Pattern

```typescript
// hooks/useCoach.ts
import { useState, useEffect, useCallback } from 'react'
import type { ICoachService } from '@/services/contracts/ICoachService'
import { services } from '@/lib/serviceFactory'
import type { Coach } from '@/types/contracts/domain/coach'

interface UseCoachResult {
  coach: Coach | null
  loading: boolean
  error: string | null
  refetch: () => Promise<void>
}

/**
 * Hook for fetching single coach
 * @param id - Coach ID
 * @param service - Injected service (defaults to factory-created service, mockable for tests)
 */
export function useCoach(
  id: number | null,
  service: ICoachService = services.coachService  // From factory
): UseCoachResult {
  const [coach, setCoach] = useState<Coach | null>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const fetchCoach = useCallback(async () => {
    if (!id) return

    setLoading(true)
    setError(null)

    try {
      const data = await service.getById(id)
      setCoach(data)
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to fetch coach')
      setCoach(null)
    } finally {
      setLoading(false)
    }
  }, [id, service])

  useEffect(() => {
    fetchCoach()
  }, [fetchCoach])

  return { coach, loading, error, refetch: fetchCoach }
}
```

```typescript
// hooks/useCoachList.ts
import { useState, useEffect, useCallback } from 'react'
import type { ICoachService } from '@/services/contracts/ICoachService'
import { coachService } from '@/services/coachService'
import type { Coach } from '@/types/contracts/domain/coach'

interface UseCoachListResult {
  coaches: Coach[]
  total: number
  currentPage: number
  pageSize: number
  loading: boolean
  error: string | null
  goToPage: (page: number) => void
  refetch: () => Promise<void>
}

export function useCoachList(
  initialPage: number = 1,
  initialPageSize: number = 20,
  service: ICoachService = coachService
): UseCoachListResult {
  const [coaches, setCoaches] = useState<Coach[]>([])
  const [total, setTotal] = useState(0)
  const [currentPage, setCurrentPage] = useState(initialPage)
  const [pageSize] = useState(initialPageSize)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const fetchCoaches = useCallback(async () => {
    setLoading(true)
    setError(null)

    try {
      const result = await service.list(currentPage, pageSize)
      setCoaches(result.coaches)
      setTotal(result.total)
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to fetch coaches')
      setCoaches([])
    } finally {
      setLoading(false)
    }
  }, [currentPage, pageSize, service])

  useEffect(() => {
    fetchCoaches()
  }, [fetchCoaches])

  const goToPage = useCallback((page: number) => {
    setCurrentPage(page)
  }, [])

  return {
    coaches,
    total,
    currentPage,
    pageSize,
    loading,
    error,
    goToPage,
    refetch: fetchCoaches
  }
}
```

```typescript
// hooks/useCoachMutations.ts
import { useState } from 'react'
import type { ICoachService } from '@/services/contracts/ICoachService'
import { coachService } from '@/services/coachService'
import type { Coach, CoachFormData, CoachUpdateData } from '@/types/contracts/domain/coach'
import { isValidationError, isConflictError } from '@/lib/errors'

interface MutationState<T> {
  data: T | null
  loading: boolean
  error: string | null
}

interface UseCoachMutationsResult {
  createCoach: (data: CoachFormData) => Promise<Coach | null>
  updateCoach: (id: number, data: CoachUpdateData) => Promise<Coach | null>
  deleteCoach: (id: number) => Promise<boolean>
  createState: MutationState<Coach>
  updateState: MutationState<Coach>
  deleteState: MutationState<void>
}

/**
 * Hook for coach mutations (create, update, delete)
 */
export function useCoachMutations(
  service: ICoachService = coachService
): UseCoachMutationsResult {
  const [createState, setCreateState] = useState<MutationState<Coach>>({
    data: null,
    loading: false,
    error: null
  })

  const [updateState, setUpdateState] = useState<MutationState<Coach>>({
    data: null,
    loading: false,
    error: null
  })

  const [deleteState, setDeleteState] = useState<MutationState<void>>({
    data: null,
    loading: false,
    error: null
  })

  const createCoach = async (data: CoachFormData): Promise<Coach | null> => {
    setCreateState({ data: null, loading: true, error: null })

    try {
      const coach = await service.create(data)
      setCreateState({ data: coach, loading: false, error: null })
      return coach
    } catch (err) {
      let errorMessage = 'Failed to create coach'

      if (isValidationError(err)) {
        errorMessage = err.message
      } else if (isConflictError(err)) {
        errorMessage = 'A coach with this email already exists'
      }

      setCreateState({ data: null, loading: false, error: errorMessage })
      return null
    }
  }

  const updateCoach = async (id: number, data: CoachUpdateData): Promise<Coach | null> => {
    setUpdateState({ data: null, loading: true, error: null })

    try {
      const coach = await service.update(id, data)
      setUpdateState({ data: coach, loading: false, error: null })
      return coach
    } catch (err) {
      const errorMessage = err instanceof Error ? err.message : 'Failed to update coach'
      setUpdateState({ data: null, loading: false, error: errorMessage })
      return null
    }
  }

  const deleteCoach = async (id: number): Promise<boolean> => {
    setDeleteState({ data: null, loading: true, error: null })

    try {
      await service.delete(id)
      setDeleteState({ data: null, loading: false, error: null })
      return true
    } catch (err) {
      const errorMessage = err instanceof Error ? err.message : 'Failed to delete coach'
      setDeleteState({ data: null, loading: false, error: errorMessage })
      return false
    }
  }

  return {
    createCoach,
    updateCoach,
    deleteCoach,
    createState,
    updateState,
    deleteState
  }
}
```

### TanStack Query Integration (Optional, for Advanced Caching)

```typescript
// hooks/queries/useCoachQuery.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import type { ICoachService } from '@/services/contracts/ICoachService'
import { coachService } from '@/services/coachService'
import type { Coach, CoachFormData, CoachUpdateData } from '@/types/contracts/domain/coach'

// Query keys for cache management
export const coachKeys = {
  all: ['coaches'] as const,
  lists: () => [...coachKeys.all, 'list'] as const,
  list: (page: number, pageSize: number) =>
    [...coachKeys.lists(), { page, pageSize }] as const,
  details: () => [...coachKeys.all, 'detail'] as const,
  detail: (id: number) => [...coachKeys.details(), id] as const,
}

/**
 * Query for fetching single coach with caching
 */
export function useCoachQuery(id: number | null, service: ICoachService = coachService) {
  return useQuery({
    queryKey: id ? coachKeys.detail(id) : [],
    queryFn: () => service.getById(id!),
    enabled: id !== null,
    staleTime: 5 * 60 * 1000, // 5 minutes
  })
}

/**
 * Query for fetching coach list with caching
 */
export function useCoachListQuery(
  page: number = 1,
  pageSize: number = 20,
  service: ICoachService = coachService
) {
  return useQuery({
    queryKey: coachKeys.list(page, pageSize),
    queryFn: () => service.list(page, pageSize),
    staleTime: 5 * 60 * 1000,
  })
}

/**
 * Mutation for creating coach with cache invalidation
 */
export function useCreateCoachMutation(service: ICoachService = coachService) {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (data: CoachFormData) => service.create(data),
    onSuccess: () => {
      // Invalidate and refetch coach lists
      queryClient.invalidateQueries({ queryKey: coachKeys.lists() })
    },
  })
}

/**
 * Mutation for updating coach with cache invalidation
 */
export function useUpdateCoachMutation(service: ICoachService = coachService) {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: ({ id, data }: { id: number; data: CoachUpdateData }) =>
      service.update(id, data),
    onSuccess: (updatedCoach) => {
      // Update cache for this specific coach
      queryClient.setQueryData(coachKeys.detail(updatedCoach.id), updatedCoach)
      // Invalidate lists
      queryClient.invalidateQueries({ queryKey: coachKeys.lists() })
    },
  })
}
```

---

## Phase 5: UI Components

### Principles for UI Components

1. **Single Responsibility Principle (SRP)**
   - Each component does ONE thing
   - Large components are split into smaller, focused components
   - Business logic lives in hooks/services, not components

2. **Modularity & Composition**
   - Build small, reusable components
   - Compose complex UIs from simple pieces
   - Props for configuration, not internal state

3. **Self-Documenting Code**
   - Clear, descriptive variable names
   - TypeScript types document intent
   - Comments only for "why", not "what"

4. **Strong Typing**
   - All props typed with interfaces
   - No `any` types
   - Type inference where possible

5. **Naming Conventions**
   - Components: PascalCase (`CoachList`, `CreateCoachModal`)
   - Hooks: camelCase with `use` prefix (`useCoach`, `useCoachMutations`)
   - Handlers: `handle` prefix (`handleSubmit`, `handleDelete`)
   - Boolean props: `is/has/should` prefix (`isLoading`, `hasError`, `shouldShow`)
   - Event callbacks: `on` prefix (`onSuccess`, `onError`, `onClose`)

### Example: Coach List Component

```typescript
// components/coaches/CoachList.tsx
import { useCoachList } from '@/hooks/useCoachList'
import type { Coach } from '@/types/contracts/domain/coach'
import { CoachListItem } from './CoachListItem'
import { LoadingSpinner } from '@/components/ui/LoadingSpinner'
import { ErrorDisplay } from '@/components/ui/ErrorDisplay'
import { Pagination } from '@/components/ui/Pagination'

interface CoachListProps {
  onCoachSelect?: (coach: Coach) => void
  onCoachEdit?: (coachId: number) => void
  onCoachDelete?: (coachId: number) => void
}

/**
 * Displays paginated list of coaches
 * Handles loading states and error display
 *
 * Single Responsibility: Orchestrate coach list display and pagination
 */
export function CoachList({
  onCoachSelect,
  onCoachEdit,
  onCoachDelete
}: CoachListProps) {
  const {
    coaches,
    total,
    currentPage,
    pageSize,
    loading,
    error,
    goToPage,
    refetch
  } = useCoachList()

  // Loading state
  if (loading && coaches.length === 0) {
    return (
      <div className="flex justify-center items-center h-64">
        <LoadingSpinner size="large" />
      </div>
    )
  }

  // Error state
  if (error) {
    return (
      <ErrorDisplay
        message={error}
        onRetry={refetch}
        title="Failed to load coaches"
      />
    )
  }

  // Empty state
  if (coaches.length === 0) {
    return (
      <div className="text-center py-12">
        <p className="text-gray-500 text-lg">No coaches found</p>
        <p className="text-gray-400 text-sm mt-2">
          Create your first coach to get started
        </p>
      </div>
    )
  }

  const totalPages = Math.ceil(total / pageSize)

  return (
    <div className="space-y-4">
      {/* Coach list */}
      <div className="space-y-2">
        {coaches.map((coach) => (
          <CoachListItem
            key={coach.id}
            coach={coach}
            onSelect={() => onCoachSelect?.(coach)}
            onEdit={() => onCoachEdit?.(coach.id)}
            onDelete={() => onCoachDelete?.(coach.id)}
          />
        ))}
      </div>

      {/* Pagination */}
      {totalPages > 1 && (
        <Pagination
          currentPage={currentPage}
          totalPages={totalPages}
          onPageChange={goToPage}
        />
      )}

      {/* Loading overlay during pagination */}
      {loading && coaches.length > 0 && (
        <div className="absolute inset-0 bg-white/50 flex items-center justify-center">
          <LoadingSpinner />
        </div>
      )}
    </div>
  )
}
```

### Example: Coach List Item (Composition)

```typescript
// components/coaches/CoachListItem.tsx
import type { Coach } from '@/types/contracts/domain/coach'
import { formatDate } from '@/lib/utils'
import { Badge } from '@/components/ui/Badge'
import { Button } from '@/components/ui/Button'
import { MoreVertical, Edit, Trash2 } from 'lucide-react'
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/DropdownMenu'

interface CoachListItemProps {
  coach: Coach
  onSelect?: () => void
  onEdit?: () => void
  onDelete?: () => void
}

/**
 * Single coach list item with actions
 *
 * Single Responsibility: Display coach info and action menu
 * Composition: Uses Badge, Button, DropdownMenu components
 */
export function CoachListItem({
  coach,
  onSelect,
  onEdit,
  onDelete
}: CoachListItemProps) {
  const lastLoginText = coach.lastLogin
    ? formatDate(coach.lastLogin)
    : 'Never'

  return (
    <div
      className="flex items-center justify-between p-4 border rounded-lg hover:bg-gray-50 transition-colors"
      onClick={onSelect}
      role="button"
      tabIndex={0}
    >
      {/* Coach info */}
      <div className="flex-1 space-y-1">
        <div className="flex items-center gap-2">
          <h3 className="font-medium text-gray-900">
            {coach.fullName}
          </h3>
          <Badge variant={coach.isActive ? 'success' : 'default'}>
            {coach.isActive ? 'Active' : 'Inactive'}
          </Badge>
        </div>

        <p className="text-sm text-gray-600">
          {coach.email}
        </p>

        <div className="flex gap-4 text-xs text-gray-500">
          <span>{coach.totalStudents} students</span>
          <span>{coach.managedCourseIds.length} courses</span>
          <span>Last login: {lastLoginText}</span>
        </div>
      </div>

      {/* Actions menu */}
      <DropdownMenu>
        <DropdownMenuTrigger asChild>
          <Button
            variant="ghost"
            size="icon"
            onClick={(e) => e.stopPropagation()}
          >
            <MoreVertical className="h-4 w-4" />
          </Button>
        </DropdownMenuTrigger>

        <DropdownMenuContent align="end">
          <DropdownMenuItem onClick={(e) => {
            e.stopPropagation()
            onEdit?.()
          }}>
            <Edit className="mr-2 h-4 w-4" />
            Edit
          </DropdownMenuItem>

          <DropdownMenuItem
            onClick={(e) => {
              e.stopPropagation()
              onDelete?.()
            }}
            className="text-red-600"
          >
            <Trash2 className="mr-2 h-4 w-4" />
            Delete
          </DropdownMenuItem>
        </DropdownMenuContent>
      </DropdownMenu>
    </div>
  )
}
```

### Example: Create Coach Modal

```typescript
// components/coaches/CreateCoachModal.tsx
import { useState } from 'react'
import { useCoachMutations } from '@/hooks/useCoachMutations'
import type { CoachFormData } from '@/types/contracts/domain/coach'
import { CoachForm } from './CoachForm'
import { Modal } from '@/components/ui/Modal'
import { useToast } from '@/hooks/useToast'

interface CreateCoachModalProps {
  isOpen: boolean
  onClose: () => void
  onSuccess?: () => void
}

/**
 * Modal for creating new coach
 *
 * Single Responsibility: Handle create coach flow
 * Composition: Uses CoachForm and Modal components
 */
export function CreateCoachModal({
  isOpen,
  onClose,
  onSuccess
}: CreateCoachModalProps) {
  const { createCoach, createState } = useCoachMutations()
  const { toast } = useToast()

  const handleSubmit = async (data: CoachFormData) => {
    const coach = await createCoach(data)

    if (coach) {
      toast({
        title: 'Success',
        description: `Coach ${coach.fullName} created successfully`,
        variant: 'success'
      })
      onSuccess?.()
      onClose()
    } else {
      toast({
        title: 'Error',
        description: createState.error || 'Failed to create coach',
        variant: 'destructive'
      })
    }
  }

  return (
    <Modal
      isOpen={isOpen}
      onClose={onClose}
      title="Create New Coach"
    >
      <CoachForm
        onSubmit={handleSubmit}
        onCancel={onClose}
        isSubmitting={createState.loading}
        submitLabel="Create Coach"
      />
    </Modal>
  )
}
```

### Example: Reusable Coach Form

```typescript
// components/coaches/CoachForm.tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { coachFormSchema } from '@/types/schemas/coach.schema'
import type { CoachFormData } from '@/types/contracts/domain/coach'
import { Input } from '@/components/ui/Input'
import { Button } from '@/components/ui/Button'
import { FormField } from '@/components/ui/FormField'

interface CoachFormProps {
  initialData?: Partial<CoachFormData>
  onSubmit: (data: CoachFormData) => void | Promise<void>
  onCancel: () => void
  isSubmitting?: boolean
  submitLabel?: string
}

/**
 * Reusable form for coach data entry
 * Used in both Create and Edit modals
 *
 * Single Responsibility: Handle form state and validation
 * Self-documenting: Form fields match CoachFormData contract
 */
export function CoachForm({
  initialData,
  onSubmit,
  onCancel,
  isSubmitting = false,
  submitLabel = 'Submit'
}: CoachFormProps) {
  const {
    register,
    handleSubmit,
    formState: { errors }
  } = useForm<CoachFormData>({
    resolver: zodResolver(coachFormSchema),
    defaultValues: initialData
  })

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      {/* Full Name */}
      <FormField
        label="Full Name"
        error={errors.fullName?.message}
        required
      >
        <Input
          {...register('fullName')}
          placeholder="John Doe"
          disabled={isSubmitting}
        />
      </FormField>

      {/* Email */}
      <FormField
        label="Email"
        error={errors.email?.message}
        required
      >
        <Input
          {...register('email')}
          type="email"
          placeholder="john@example.com"
          disabled={isSubmitting}
        />
      </FormField>

      {/* Password */}
      <FormField
        label="Password"
        error={errors.password?.message}
        required
        hint="At least 8 characters with uppercase, lowercase, and number"
      >
        <Input
          {...register('password')}
          type="password"
          disabled={isSubmitting}
        />
      </FormField>

      {/* Confirm Password */}
      <FormField
        label="Confirm Password"
        error={errors.confirmPassword?.message}
        required
      >
        <Input
          {...register('confirmPassword')}
          type="password"
          disabled={isSubmitting}
        />
      </FormField>

      {/* Actions */}
      <div className="flex justify-end gap-2 pt-4">
        <Button
          type="button"
          variant="outline"
          onClick={onCancel}
          disabled={isSubmitting}
        >
          Cancel
        </Button>
        <Button
          type="submit"
          disabled={isSubmitting}
          loading={isSubmitting}
        >
          {submitLabel}
        </Button>
      </div>
    </form>
  )
}
```

---

## Complete File Structure

```
SC-Pro/
├── types/
│   ├── contracts/
│   │   ├── api/
│   │   │   ├── coach.ts           # API response/request shapes
│   │   │   └── student.ts
│   │   ├── domain/
│   │   │   ├── coach.ts           # Domain entities
│   │   │   └── student.ts
│   │   └── errors.ts              # Error interfaces
│   └── schemas/
│       ├── coach.schema.ts        # Zod schemas
│       └── student.schema.ts
│
├── services/
│   ├── contracts/
│   │   ├── ICoachService.ts       # Service interface (contract)
│   │   └── IStudentService.ts
│   ├── coachService.ts            # Factory: createCoachService
│   └── studentService.ts          # Factory: createStudentService
│
├── lib/
│   ├── api.ts                     # ApiClient interface + createApiClient factory
│   ├── serviceFactory.ts          # Central factory: createServices()
│   ├── errors.ts                  # Error classes
│   ├── logger.ts                  # Logger interface + createLogger factory
│   └── utils.ts                   # Utility functions
│
├── hooks/
│   ├── useCoach.ts                # Basic coach hook
│   ├── useCoachList.ts
│   ├── useCoachMutations.ts
│   ├── useStudent.ts
│   ├── useStudentList.ts
│   └── queries/                   # TanStack Query hooks (optional)
│       ├── useCoachQuery.ts
│       └── useStudentQuery.ts
│
└── components/
    ├── coaches/
    │   ├── CoachList.tsx
    │   ├── CoachListItem.tsx
    │   ├── CreateCoachModal.tsx
    │   ├── EditCoachModal.tsx
    │   ├── CoachForm.tsx
    │   └── CoachDetails.tsx
    └── students/
        ├── StudentList.tsx
        ├── StudentListItem.tsx
        └── ...
```

---

## Checklist for New Features

### Phase 1: Contracts ✅
- [ ] Define API response/request types (`types/contracts/api/*.ts`)
- [ ] Define domain entities (`types/contracts/domain/*.ts`)
- [ ] Define service interface (`services/contracts/I*.ts`)
- [ ] Define error specifications (`types/contracts/errors.ts`)
- [ ] All types exported and documented with JSDoc

### Phase 2: Validation ✅
- [ ] Create Zod schemas for API responses (`types/schemas/*.schema.ts`)
- [ ] Create Zod schemas for form data
- [ ] Infer TypeScript types from schemas
- [ ] Test schemas with sample data

### Phase 3: Service Implementation ✅
- [ ] Define service dependencies interface (`ServiceDependencies`)
- [ ] Create factory function `createXService(deps)` (NOT a class)
- [ ] Factory returns stateless service object implementing interface
- [ ] Use injected `apiClient` for all API calls (NOT direct fetch)
- [ ] Validate responses with Zod schemas
- [ ] Transform API data to domain entities (pure functions)
- [ ] Throw typed errors (ValidationError, ApiError, etc.)
- [ ] Implement business logic as pure functions
- [ ] NO instance variables, NO `this.`, NO `new Service()`
- [ ] Add service to central `createServices()` factory

### Phase 4: React Integration ✅
- [ ] Create custom hooks (`hooks/use*.ts`)
- [ ] Hooks accept service as parameter (dependency injection)
- [ ] Handle loading/error states
- [ ] Implement optimistic updates where appropriate
- [ ] Add TanStack Query integration if needed

### Phase 5: UI Components ✅
- [ ] Each component <200 lines (SRP)
- [ ] Props interface defined with clear types
- [ ] No `any` types in component code
- [ ] Clear naming: handlers (`handle*`), booleans (`is*`, `has*`, `should*`), callbacks (`on*`)
- [ ] Loading/error/empty states handled
- [ ] Compose small components into larger ones
- [ ] Extract reusable components
- [ ] Add accessibility attributes (ARIA labels, keyboard navigation)

### Code Quality ✅
- [ ] TypeScript strict mode passes with zero errors
- [ ] No `any` types anywhere
- [ ] All functions have explicit return types
- [ ] JSDoc comments on all exported functions/interfaces
- [ ] Consistent naming conventions followed
- [ ] Self-documenting variable names (minimal comments needed)

---

## Anti-Patterns to Avoid

### ❌ BAD: Global singleton service
```typescript
// DON'T DO THIS - Global singleton
export class CoachService {
  private apiClient: ApiClient

  constructor() {
    this.apiClient = createApiClient()  // Stored in instance variable
  }

  async getById(id: number) {
    return this.apiClient.get(`/api/coaches/${id}`)
  }
}

export const coachService = new CoachService()  // Global instance
```

### ✅ GOOD: Factory with injected dependencies
```typescript
// DO THIS - Factory pattern
export const createCoachService = (deps: { apiClient: ApiClient }): ICoachService => {
  const { apiClient } = deps  // Dependency injected via closure

  return {
    async getById(id: number) {
      return apiClient.get(`/api/coaches/${id}`)  // Stateless, uses closure
    }
  }
}

// In serviceFactory.ts
export const services = createServices()  // Created once with proper deps
```

---

### ❌ BAD: Direct API calls in components
```typescript
// DON'T DO THIS
function CoachList() {
  const fetchCoaches = async () => {
    const response = await fetch('/api/coaches')
    const data = await response.json()
    setCoaches(data)
  }
}
```

### ✅ GOOD: Service layer with contract
```typescript
// DO THIS
function CoachList() {
  const { coaches, loading, error } = useCoachList()
}
```

---

### ❌ BAD: Using `any` type
```typescript
// DON'T DO THIS
const transformData = (data: any) => {
  return data.coaches.map((c: any) => c.name)
}
```

### ✅ GOOD: Explicit types
```typescript
// DO THIS
const transformData = (data: ApiCoachListResponse): string[] => {
  return data.coaches.map((coach) => coach.full_name)
}
```

---

### ❌ BAD: Business logic in component
```typescript
// DON'T DO THIS
function CoachCard({ coach }) {
  const isOverworked = coach.totalStudents > 100
  const needsHelp = coach.managedCourseIds.length > 5 && isOverworked

  // 50 more lines of logic...
}
```

### ✅ GOOD: Business logic in service
```typescript
// DO THIS
// In service:
isOverworked(coachId: number): Promise<boolean> {
  const workload = await this.getWorkload(coachId)
  return workload > 100
}

// In component:
function CoachCard({ coach }) {
  const { data: isOverworked } = useQuery({
    queryFn: () => coachService.isOverworked(coach.id)
  })
}
```

---

### ❌ BAD: Large monolithic component
```typescript
// DON'T DO THIS - 987 lines in one file
function CoachManagement() {
  // State for list
  // State for create modal
  // State for edit modal
  // State for delete confirmation
  // All the handlers
  // All the UI
  // Everything in one component
}
```

### ✅ GOOD: Composed from smaller components
```typescript
// DO THIS
function CoachManagement() {
  return (
    <div>
      <CoachList />
      <CreateCoachModal />
      <EditCoachModal />
      <DeleteConfirmation />
    </div>
  )
}
```

---

## Summary

This guide establishes a **contracts-first, factory-based, type-safe** approach to building features:

1. **Contracts Define Everything** - Formal interfaces and types are the source of truth
2. **Validation Enforces Contracts** - Zod ensures runtime safety at boundaries
3. **Factories Create Services** - No global singletons, no manual `new Service()`
4. **Services Are Stateless** - Dependencies injected via factory, no instance variables
5. **React Integrates Services** - Hooks consume factory-created services
6. **UI Composes Components** - Small, focused, self-documenting components

**Every new feature follows this pattern. No exceptions.**

### Key Architectural Principles

**Factory Pattern:**
```typescript
// ❌ NEVER do this
export const coachService = new CoachService()

// ✅ ALWAYS do this
export const createCoachService = (deps: ServiceDependencies): ICoachService => {
  return { /* stateless implementation */ }
}
```

**Dependency Inversion:**
- Services depend on `ApiClient` interface, not on `fetch`
- Components depend on `ICoachService` interface, not on concrete implementation
- Everything depends on abstractions (contracts), not concretions

**Stateless Services:**
- No instance variables, no `this.apiClient`
- Dependencies passed via factory closure
- Pure functions for transformations
- Easy to test, easy to compose

**Benefits:**
- ✅ Type safety from API to UI
- ✅ Zero global state (no singletons)
- ✅ Completely stateless services
- ✅ Easy to test (inject mock dependencies via factory)
- ✅ Easy to compose (services can depend on other services)
- ✅ Self-documenting code (contracts tell the story)
- ✅ Maintainable codebase (clear separation of concerns)
- ✅ Developer velocity (clear patterns to follow)

### The Flow

```
1. Define contract (interface) → What operations are available
2. Define dependencies contract → What services need to work
3. Create factory → Injects dependencies, returns stateless service
4. Use in hooks → Factory-created service consumed by React
5. Use in components → Hooks provide clean interface
```

**This is Dependency Inversion done right. This is how professional TypeScript applications are built.**
