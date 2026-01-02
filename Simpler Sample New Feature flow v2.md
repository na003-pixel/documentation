# New Feature Implementation Guide v2

## Philosophy: Factory Pattern & Pure Functions

This guide establishes the pattern for implementing new features in SC-Pro. The core principle is **Factory Pattern with Pure Functions**: we never pass objects around. Instead, we create fresh instances when needed using pure-ish factory functions.

### What is the Factory Pattern?

The factory pattern means:
- **Never pass objects as dependencies**
- **Create objects when you need them** using factory functions
- **Factory functions are pure-ish** - they create and return fresh instances
- **Keep everything stateless** - no shared instances, no globals

```typescript
// ✅ CORRECT: Factory creates fresh instance
const apiClient = createApiClient()

// ❌ WRONG: Passing objects around
function useCoach(service: ICoachService) { }  // Don't do this
```

### Why This Matters

- **Purity**: Each factory call creates a fresh instance
- **Statelessness**: No shared state between calls
- **Simplicity**: No dependency injection complexity
- **Testability**: Easy to mock by replacing factory functions
- **Predictability**: Function calls are reproducible

---

## Implementation Flow

All new features follow this four-phase approach:

```
1. CONTRACTS    → Define all interfaces and type contracts
2. VALIDATION   → Zod schemas for runtime validation
3. SERVICES     → Pure factory functions that create service instances
4. INTEGRATION  → React hooks that create their own service instances
5. UI           → Components with SRP, modularity, composition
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

---

## Phase 3: Service Implementation (Factory Pattern)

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

### ApiClient Factory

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
 */
export interface ApiClient {
  get<T = unknown>(endpoint: string, options?: RequestOptions): Promise<T>
  post<T = unknown>(endpoint: string, body: unknown, options?: RequestOptions): Promise<T>
  put<T = unknown>(endpoint: string, body: unknown, options?: RequestOptions): Promise<T>
  patch<T = unknown>(endpoint: string, body: unknown, options?: RequestOptions): Promise<T>
  delete<T = unknown>(endpoint: string, options?: RequestOptions): Promise<T>
}

/**
 * FACTORY: Creates a fresh ApiClient instance
 * Pure function - no dependencies passed in
 * Creates everything it needs internally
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
- Factory function takes NO parameters
- Creates fresh ApiClient instance each time
- Pure-ish function - same inputs (none) produce consistent behavior
- No dependency injection needed

---

### Coach Service Factory Implementation

```typescript
// services/coachService.ts
import type { ICoachService } from './contracts/ICoachService'
import type { Coach, CoachFormData, CoachUpdateData } from '@/types/contracts/domain/coach'
import type { ApiCoachResponse, ApiCoachListResponse } from '@/types/contracts/api/coach'
import { createApiClient } from '@/lib/api'
import {
  apiCoachResponseSchema,
  apiCoachListResponseSchema,
  coachFormSchema,
  coachUpdateSchema
} from '@/types/schemas/coach.schema'
import { ValidationError, NotFoundError, ConflictError, isApiError } from '@/lib/errors'
import { z } from 'zod'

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
 * FACTORY: Creates a fresh CoachService instance
 * Pure-ish function - no dependencies passed in
 * Creates its own ApiClient using factory
 */
export const createCoachService = (): ICoachService => {
  // Create fresh ApiClient instance - no dependency injection
  const apiClient = createApiClient()

  return {
    async list(page: number = 1, pageSize: number = 20) {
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

**Key Differences from v1:**
- ❌ NO dependency injection via parameters
- ✅ Factory creates its own ApiClient internally
- ✅ Pure-ish function - no parameters needed
- ✅ Each call creates fresh instances
- ✅ No shared state, no globals

---

## Phase 4: React Integration

### Custom Hooks with Factory Pattern

```typescript
// hooks/useCoach.ts
import { useState, useEffect, useCallback } from 'react'
import { createCoachService } from '@/services/coachService'
import type { Coach } from '@/types/contracts/domain/coach'

interface UseCoachResult {
  coach: Coach | null
  loading: boolean
  error: string | null
  refetch: () => Promise<void>
}

/**
 * Hook for fetching single coach
 * Creates its own service instance using factory
 *
 * @param id - Coach ID
 */
export function useCoach(id: number | null): UseCoachResult {
  const [coach, setCoach] = useState<Coach | null>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const fetchCoach = useCallback(async () => {
    if (!id) return

    setLoading(true)
    setError(null)

    try {
      // Create fresh service instance using factory
      const coachService = createCoachService()
      const data = await coachService.getById(id)
      setCoach(data)
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to fetch coach')
      setCoach(null)
    } finally {
      setLoading(false)
    }
  }, [id])

  useEffect(() => {
    fetchCoach()
  }, [fetchCoach])

  return { coach, loading, error, refetch: fetchCoach }
}
```

```typescript
// hooks/useCoachList.ts
import { useState, useEffect, useCallback } from 'react'
import { createCoachService } from '@/services/coachService'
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

/**
 * Hook for fetching paginated coach list
 * Creates its own service instance using factory
 */
export function useCoachList(
  initialPage: number = 1,
  initialPageSize: number = 20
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
      // Create fresh service instance using factory
      const coachService = createCoachService()
      const result = await coachService.list(currentPage, pageSize)
      setCoaches(result.coaches)
      setTotal(result.total)
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to fetch coaches')
      setCoaches([])
    } finally {
      setLoading(false)
    }
  }, [currentPage, pageSize])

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
import { createCoachService } from '@/services/coachService'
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
 * Creates its own service instance using factory for each operation
 */
export function useCoachMutations(): UseCoachMutationsResult {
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
      // Create fresh service instance using factory
      const coachService = createCoachService()
      const coach = await coachService.create(data)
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
      // Create fresh service instance using factory
      const coachService = createCoachService()
      const coach = await coachService.update(id, data)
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
      // Create fresh service instance using factory
      const coachService = createCoachService()
      await coachService.delete(id)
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

**Key Differences from v1:**
- ❌ NO service parameter injection
- ✅ Hooks create their own service instances using `createCoachService()`
- ✅ Each operation gets a fresh service instance
- ✅ Pure functional approach - create what you need when you need it

---

### TanStack Query Integration (Optional, for Advanced Caching)

```typescript
// hooks/queries/useCoachQuery.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { createCoachService } from '@/services/coachService'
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
 * Creates fresh service instance for each query
 */
export function useCoachQuery(id: number | null) {
  return useQuery({
    queryKey: id ? coachKeys.detail(id) : [],
    queryFn: () => {
      // Create fresh service instance using factory
      const coachService = createCoachService()
      return coachService.getById(id!)
    },
    enabled: id !== null,
    staleTime: 5 * 60 * 1000, // 5 minutes
  })
}

/**
 * Query for fetching coach list with caching
 */
export function useCoachListQuery(page: number = 1, pageSize: number = 20) {
  return useQuery({
    queryKey: coachKeys.list(page, pageSize),
    queryFn: () => {
      // Create fresh service instance using factory
      const coachService = createCoachService()
      return coachService.list(page, pageSize)
    },
    staleTime: 5 * 60 * 1000,
  })
}

/**
 * Mutation for creating coach with cache invalidation
 */
export function useCreateCoachMutation() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (data: CoachFormData) => {
      // Create fresh service instance using factory
      const coachService = createCoachService()
      return coachService.create(data)
    },
    onSuccess: () => {
      // Invalidate and refetch coach lists
      queryClient.invalidateQueries({ queryKey: coachKeys.lists() })
    },
  })
}

/**
 * Mutation for updating coach with cache invalidation
 */
export function useUpdateCoachMutation() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: ({ id, data }: { id: number; data: CoachUpdateData }) => {
      // Create fresh service instance using factory
      const coachService = createCoachService()
      return coachService.update(id, data)
    },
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

├── services/
│   ├── contracts/
│   │   ├── ICoachService.ts       # Service interface (contract)
│   │   └── IStudentService.ts
│   ├── coachService.ts            # Factory: createCoachService()
│   └── studentService.ts          # Factory: createStudentService()

├── lib/
│   ├── api.ts                     # Factory: createApiClient()
│   ├── errors.ts                  # Error classes
│   └── utils.ts                   # Utility functions

├── hooks/
│   ├── useCoach.ts                # Creates own service instance
│   ├── useCoachList.ts            # Creates own service instance
│   ├── useCoachMutations.ts       # Creates own service instance
│   ├── useStudent.ts
│   ├── useStudentList.ts
│   └── queries/                   # TanStack Query hooks (optional)
│       ├── useCoachQuery.ts
│       └── useStudentQuery.ts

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
- [ ] Create factory function `createXService()` (NO parameters)
- [ ] Factory creates its own dependencies using other factories
- [ ] Factory returns stateless service object implementing interface
- [ ] Service uses created dependencies (NOT injected ones)
- [ ] Validate responses with Zod schemas
- [ ] Transform API data to domain entities (pure functions)
- [ ] Throw typed errors (ValidationError, ApiError, etc.)
- [ ] Implement business logic as pure functions
- [ ] NO global singletons, NO shared instances

### Phase 4: React Integration ✅
- [ ] Create custom hooks (`hooks/use*.ts`)
- [ ] Hooks create their own service instances using factories
- [ ] NO service parameters passed to hooks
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

### ❌ BAD: Dependency injection via parameters

```typescript
// DON'T DO THIS - Passing dependencies
export const createCoachService = (deps: { apiClient: ApiClient }): ICoachService => {
  const { apiClient } = deps  // Dependency injected via parameter

  return {
    async getById(id: number) {
      return apiClient.get(`/api/coaches/${id}`)
    }
  }
}

// DON'T DO THIS - Passing service to hook
export function useCoach(id: number, service: ICoachService) {
  // ...
}
```

### ✅ GOOD: Factory creates everything it needs

```typescript
// DO THIS - Factory creates its own dependencies
export const createCoachService = (): ICoachService => {
  // Create fresh ApiClient using factory - no dependency injection
  const apiClient = createApiClient()

  return {
    async getById(id: number) {
      return apiClient.get(`/api/coaches/${id}`)
    }
  }
}

// DO THIS - Hook creates its own service
export function useCoach(id: number) {
  const fetchCoach = async () => {
    const coachService = createCoachService()  // Create fresh instance
    return coachService.getById(id)
  }
}
```

---

### ❌ BAD: Global singleton service

```typescript
// DON'T DO THIS - Global singleton
export class CoachService {
  private apiClient: ApiClient

  constructor() {
    this.apiClient = createApiClient()
  }

  async getById(id: number) {
    return this.apiClient.get(`/api/coaches/${id}`)
  }
}

export const coachService = new CoachService()  // Global instance
```

### ✅ GOOD: Factory function creates fresh instances

```typescript
// DO THIS - Factory pattern
export const createCoachService = (): ICoachService => {
  const apiClient = createApiClient()  // Fresh instance

  return {
    async getById(id: number) {
      return apiClient.get(`/api/coaches/${id}`)
    }
  }
}

// Usage: create when needed
const coachService = createCoachService()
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

## Summary

This guide establishes a **pure factory pattern, type-safe** approach to building features:

1. **Contracts Define Everything** - Formal interfaces and types are the source of truth
2. **Validation Enforces Contracts** - Zod ensures runtime safety at boundaries
3. **Factories Create Fresh Instances** - No dependency injection, no parameters
4. **Services Are Stateless** - Each factory call creates fresh instances
5. **Hooks Create Their Own Services** - No service parameters passed to hooks
6. **UI Composes Components** - Small, focused, self-documenting components

**Every new feature follows this pattern. No exceptions.**

### Key Architectural Principles

**Factory Pattern:**
```typescript
// ❌ NEVER do this
export const createCoachService = (deps: { apiClient: ApiClient }) => { }

// ✅ ALWAYS do this
export const createCoachService = (): ICoachService => {
  const apiClient = createApiClient()  // Create what you need
  return { /* implementation */ }
}
```

**Hooks Create Services:**
```typescript
// ❌ NEVER do this
export function useCoach(id: number, service: ICoachService) { }

// ✅ ALWAYS do this
export function useCoach(id: number) {
  const coachService = createCoachService()  // Create fresh instance
}
```

**Pure-ish Functions:**
- Factory functions take NO parameters (or only configuration, not objects)
- Create everything you need internally
- Return fresh instances each time
- No shared state, no globals

**Benefits:**
- ✅ Type safety from API to UI
- ✅ Zero dependency injection complexity
- ✅ Completely stateless services
- ✅ Each factory call creates fresh instances
- ✅ Easy to test (replace factory functions in tests)
- ✅ Easy to compose (factories call other factories)
- ✅ Self-documenting code (contracts tell the story)
- ✅ Maintainable codebase (clear separation of concerns)
- ✅ Pure functional approach

### The Flow

```
1. Define contract (interface) → What operations are available
2. Create factory function → Takes NO parameters
3. Factory creates dependencies → Calls other factories internally
4. Factory returns service → Fresh stateless instance
5. Hooks create services → Call factory when needed
6. Components use hooks → Clean interface
```

**This is the Factory Pattern done right. This is functional programming in TypeScript.**
