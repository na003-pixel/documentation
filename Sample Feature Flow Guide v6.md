# Sample Feature Flow Guide v3

This guide describes one approach to structuring feature implementation in SC-Pro using contracts, validation, service classes, React hooks, and UI components.

---

## Overview

Features can be organized into these phases:

```
1. CONTRACTS    → Define interfaces and type contracts
2. VALIDATION   → Zod schemas for runtime validation
3. SERVICES     → Service classes implementing contracts
4. INTEGRATION  → React hooks for data/state handling
5. UI           → Components with clear responsibilities
```

---

## Phase 1: Contracts

Contracts are TypeScript interfaces that define data shapes and behavior across layers.

### 1.1 API Contracts

```typescript
// types/contracts/api/coach.ts

/**
 * Raw response from GET /api/coaches/:id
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

### 1.2 Domain Contracts

```typescript
// types/contracts/domain/coach.ts

/**
 * Coach entity as used in application domain
 */
export interface Coach {
  id: number
  email: string
  fullName: string
  createdAt: Date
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

### 1.3 Service Contract

```typescript
// services/contracts/ICoachService.ts
import type { Coach, CoachFormData, CoachUpdateData } from '@/types/contracts/domain/coach'

/**
 * Contract for coach-related operations
 */
export interface ICoachService {
  list(page?: number, pageSize?: number): Promise<{
    coaches: Coach[]
    total: number
    page: number
    pageSize: number
  }>

  getById(id: number): Promise<Coach>

  create(data: CoachFormData): Promise<Coach>

  update(id: number, data: CoachUpdateData): Promise<Coach>

  delete(id: number): Promise<void>

  canAssignToCourse(coachId: number, courseId: number): Promise<boolean>

  getWorkload(id: number): Promise<number>
}
```

### 1.4 Error Contracts

```typescript
// types/contracts/errors.ts

export interface ServiceError {
  name: string
  message: string
  statusCode?: number
}

export interface ValidationError extends ServiceError {
  name: 'ValidationError'
  field?: string
  errors?: Record<string, string[]>
}

export interface ApiError extends ServiceError {
  name: 'ApiError'
  statusCode: number
  endpoint?: string
  method?: string
}

export interface NotFoundError extends ServiceError {
  name: 'NotFoundError'
  statusCode: 404
  resourceType: string
  resourceId: string | number
}

export interface ConflictError extends ServiceError {
  name: 'ConflictError'
  statusCode: 409
  conflictingField: string
}

export interface AuthError extends ServiceError {
  name: 'AuthError'
  statusCode: 401
}
```

---

## Phase 2: Validation

Zod schemas provide runtime validation at boundaries.

```typescript
// types/schemas/coach.schema.ts
import { z } from 'zod'

export const apiCoachResponseSchema = z.object({
  id: z.number().int().positive(),
  email: z.string().email(),
  full_name: z.string().min(1),
  created_at: z.string().datetime(),
  last_login: z.string().datetime().nullable(),
  is_active: z.boolean(),
  managed_courses: z.array(z.number().int()),
  total_students: z.number().int().nonnegative(),
})

export const apiCoachListResponseSchema = z.object({
  coaches: z.array(apiCoachResponseSchema),
  total: z.number().int().nonnegative(),
  page: z.number().int().positive(),
  page_size: z.number().int().positive(),
})

export const coachFormSchema = z
  .object({
    email: z.string().email('Invalid email address'),
    fullName: z
      .string()
      .min(2, 'Name must be at least 2 characters')
      .max(100, 'Name too long'),
    password: z
      .string()
      .min(8, 'Password must be at least 8 characters')
      .regex(/[A-Z]/, 'Password must contain uppercase letter')
      .regex(/[a-z]/, 'Password must contain lowercase letter')
      .regex(/[0-9]/, 'Password must contain number'),
    confirmPassword: z.string(),
    initialCourses: z.array(z.number().int().positive()).optional(),
  })
  .refine((data) => data.password === data.confirmPassword, {
    message: "Passwords don't match",
    path: ['confirmPassword'],
  })

export const coachUpdateSchema = z
  .object({
    email: z.string().email().optional(),
    fullName: z.string().min(2).max(100).optional(),
    isActive: z.boolean().optional(),
    managedCourseIds: z.array(z.number().int().positive()).optional(),
  })
  .refine((data) => Object.keys(data).length > 0, {
    message: 'At least one field must be provided for update',
  })

export type CoachFormInput = z.infer<typeof coachFormSchema>
export type CoachUpdateInput = z.infer<typeof coachUpdateSchema>
```

---

## Phase 3: Services

### 3.1 Error Classes

```typescript
// lib/errors.ts
import type {
  ServiceError,
  ValidationError as ValidationErrorContract,
  ApiError as ApiErrorContract,
  NotFoundError as NotFoundErrorContract,
  ConflictError as ConflictErrorContract,
  AuthError as AuthErrorContract,
} from '@/types/contracts/errors'

export class ValidationError extends Error implements ValidationErrorContract {
  name = 'ValidationError' as const
  field?: string
  errors?: Record<string, string[]>

  constructor(message: string, field?: string, errors?: Record<string, string[]>) {
    super(message)
    this.field = field
    this.errors = errors
  }
}

export class ApiError extends Error implements ApiErrorContract {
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

export class NotFoundError extends Error implements NotFoundErrorContract {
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

export class ConflictError extends Error implements ConflictErrorContract {
  name = 'ConflictError' as const
  statusCode = 409 as const
  conflictingField: string

  constructor(message: string, conflictingField: string) {
    super(message)
    this.conflictingField = conflictingField
  }
}

export class AuthError extends Error implements AuthErrorContract {
  name = 'AuthError' as const
  statusCode = 401 as const

  constructor(message: string = 'Authentication required') {
    super(message)
  }
}

export function isValidationError(error: unknown): error is ValidationError {
  return error instanceof ValidationError
}

export function isApiError(error: unknown): error is ApiError {
  return error instanceof ApiError
}

export function isNotFoundError(error: unknown): error is NotFoundError {
  return error instanceof NotFoundError
}

export function isConflictError(error: unknown): error is ConflictError {
  return error instanceof ConflictError
}
```

### 3.2 ApiClient

```typescript
// lib/api.ts
import { ApiError } from '@/lib/errors'

export type HttpMethod = 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE'

export interface RequestOptions {
  headers?: Record<string, string>
  body?: unknown
  params?: Record<string, string>
}

export interface ApiClient {
  get<T = unknown>(endpoint: string, options?: RequestOptions): Promise<T>
  post<T = unknown>(endpoint: string, body: unknown, options?: RequestOptions): Promise<T>
  put<T = unknown>(endpoint: string, body: unknown, options?: RequestOptions): Promise<T>
  patch<T = unknown>(endpoint: string, body: unknown, options?: RequestOptions): Promise<T>
  delete<T = unknown>(endpoint: string, options?: RequestOptions): Promise<T>
}

function resolveBaseURL(baseURLOverride?: string): string {
  if (baseURLOverride) {
    return baseURLOverride
  }
  if (typeof process !== 'undefined' && process.env?.NEXT_PUBLIC_BACKEND_URL) {
    return process.env.NEXT_PUBLIC_BACKEND_URL
  }
  return ''
}

async function performRequest<T>(
  method: HttpMethod,
  endpoint: string,
  options: RequestOptions = {},
  baseURLOverride?: string
): Promise<T> {
  const baseURL = resolveBaseURL(baseURLOverride)
  const url = `${baseURL}${endpoint}`

  const authHeaders: Record<string, string> = {}
  const accessToken =
    typeof window !== 'undefined' ? localStorage.getItem('access_token') : null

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

  return response.json() as Promise<T>
}

export class DefaultApiClient implements ApiClient {
  async get<T = unknown>(endpoint: string, options?: RequestOptions): Promise<T> {
    return performRequest<T>('GET', endpoint, options)
  }

  async post<T = unknown>(
    endpoint: string,
    body: unknown,
    options?: RequestOptions
  ): Promise<T> {
    return performRequest<T>('POST', endpoint, { ...options, body })
  }

  async put<T = unknown>(
    endpoint: string,
    body: unknown,
    options?: RequestOptions
  ): Promise<T> {
    return performRequest<T>('PUT', endpoint, { ...options, body })
  }

  async patch<T = unknown>(
    endpoint: string,
    body: unknown,
    options?: RequestOptions
  ): Promise<T> {
    return performRequest<T>('PATCH', endpoint, { ...options, body })
  }

  async delete<T = unknown>(endpoint: string, options?: RequestOptions): Promise<T> {
    return performRequest<T>('DELETE', endpoint, options)
  }
}

export function createApiClient(): ApiClient {
  return new DefaultApiClient()
}
```

### 3.3 CoachService

```typescript
// services/coachService.ts
import type { ICoachService } from './contracts/ICoachService'
import type {
  Coach,
  CoachFormData,
  CoachUpdateData,
} from '@/types/contracts/domain/coach'
import type {
  ApiCoachResponse,
  ApiCoachListResponse,
  ApiCreateCoachRequest,
  ApiUpdateCoachRequest,
} from '@/types/contracts/api/coach'
import {
  apiCoachResponseSchema,
  apiCoachListResponseSchema,
  coachFormSchema,
  coachUpdateSchema,
} from '@/types/schemas/coach.schema'
import {
  ValidationError,
  NotFoundError,
  ConflictError,
  isApiError,
} from '@/lib/errors'
import { z } from 'zod'
import type { ApiClient } from '@/lib/api'
import { createApiClient } from '@/lib/api'

function transformToDomain(apiCoach: ApiCoachResponse): Coach {
  return {
    id: apiCoach.id,
    email: apiCoach.email,
    fullName: apiCoach.full_name,
    createdAt: new Date(apiCoach.created_at),
    lastLogin: apiCoach.last_login ? new Date(apiCoach.last_login) : null,
    isActive: apiCoach.is_active,
    managedCourseIds: apiCoach.managed_courses,
    totalStudents: apiCoach.total_students,
  }
}

function transformFormToApi(data: CoachFormData): ApiCreateCoachRequest {
  return {
    email: data.email,
    full_name: data.fullName,
    password: data.password,
    initial_courses: data.initialCourses,
  }
}

function transformUpdateToApi(data: CoachUpdateData): ApiUpdateCoachRequest {
  return {
    email: data.email,
    full_name: data.fullName,
    is_active: data.isActive,
    managed_courses: data.managedCourseIds,
  }
}

export class CoachService implements ICoachService {
  async list(
    page: number = 1,
    pageSize: number = 20
  ): Promise<{ coaches: Coach[]; total: number; page: number; pageSize: number }> {
    const apiClient: ApiClient = createApiClient()

    try {
      const response = await apiClient.get<ApiCoachListResponse>(
        `/api/coaches?page=${page}&page_size=${pageSize}`
      )

      const validated = apiCoachListResponseSchema.parse(response)

      return {
        coaches: validated.coaches.map(transformToDomain),
        total: validated.total,
        page: validated.page,
        pageSize: validated.page_size,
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
  }

  async getById(id: number): Promise<Coach> {
    const apiClient: ApiClient = createApiClient()

    try {
      const response = await apiClient.get<ApiCoachResponse>(`/api/coaches/${id}`)
      const validated = apiCoachResponseSchema.parse(response)
      return transformToDomain(validated)
    } catch (error) {
      if (isApiError(error) && error.statusCode === 404) {
        throw new NotFoundError('Coach', id)
      }
      throw error
    }
  }

  async create(data: CoachFormData): Promise<Coach> {
    const apiClient: ApiClient = createApiClient()
    const validated = coachFormSchema.parse(data)

    try {
      const requestBody = transformFormToApi(validated)
      const response = await apiClient.post<ApiCoachResponse>('/api/coaches', requestBody)

      const validatedResponse = apiCoachResponseSchema.parse(response)
      return transformToDomain(validatedResponse)
    } catch (error) {
      if (isApiError(error) && error.statusCode === 409) {
        throw new ConflictError('A coach with this email already exists', 'email')
      }
      throw error
    }
  }

  async update(id: number, data: CoachUpdateData): Promise<Coach> {
    const apiClient: ApiClient = createApiClient()
    const validated = coachUpdateSchema.parse(data)

    try {
      const requestBody = transformUpdateToApi(validated)
      const response = await apiClient.put<ApiCoachResponse>(
        `/api/coaches/${id}`,
        requestBody
      )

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
  }

  async delete(id: number): Promise<void> {
    const apiClient: ApiClient = createApiClient()

    try {
      await apiClient.delete(`/api/coaches/${id}`)
    } catch (error) {
      if (isApiError(error) && error.statusCode === 404) {
        throw new NotFoundError('Coach', id)
      }
      throw error
    }
  }

  async canAssignToCourse(coachId: number, courseId: number): Promise<boolean> {
    try {
      const coach = await this.getById(coachId)
      return coach.isActive
    } catch {
      return false
    }
  }

  async getWorkload(id: number): Promise<number> {
    const coach = await this.getById(id)
    return coach.totalStudents
  }
}

export function createCoachService(): ICoachService {
  return new CoachService()
}
```

---

## Phase 4: React Integration

### 4.1 useCoach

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

export function useCoach(id: number | null): UseCoachResult {
  const [coach, setCoach] = useState<Coach | null>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const fetchCoach = useCallback(async () => {
    if (!id) return

    setLoading(true)
    setError(null)

    try {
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

### 4.2 useCoachList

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
    refetch: fetchCoaches,
  }
}
```

### 4.3 useCoachMutations

```typescript
// hooks/useCoachMutations.ts
import { useState } from 'react'
import { createCoachService } from '@/services/coachService'
import type {
  Coach,
  CoachFormData,
  CoachUpdateData,
} from '@/types/contracts/domain/coach'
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

export function useCoachMutations(): UseCoachMutationsResult {
  const [createState, setCreateState] = useState<MutationState<Coach>>({
    data: null,
    loading: false,
    error: null,
  })

  const [updateState, setUpdateState] = useState<MutationState<Coach>>({
    data: null,
    loading: false,
    error: null,
  })

  const [deleteState, setDeleteState] = useState<MutationState<void>>({
    data: null,
    loading: false,
    error: null,
  })

  const createCoach = async (data: CoachFormData): Promise<Coach | null> => {
    setCreateState({ data: null, loading: true, error: null })

    try {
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

  const updateCoach = async (
    id: number,
    data: CoachUpdateData
  ): Promise<Coach | null> => {
    setUpdateState({ data: null, loading: true, error: null })

    try {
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
    deleteState,
  }
}
```

### 4.4 TanStack Query Integration (Optional)

```typescript
// hooks/queries/useCoachQuery.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { createCoachService } from '@/services/coachService'
import type {
  Coach,
  CoachFormData,
  CoachUpdateData,
} from '@/types/contracts/domain/coach'

export const coachKeys = {
  all: ['coaches'] as const,
  lists: () => [...coachKeys.all, 'list'] as const,
  list: (page: number, pageSize: number) =>
    [...coachKeys.lists(), { page, pageSize }] as const,
  details: () => [...coachKeys.all, 'detail'] as const,
  detail: (id: number) => [...coachKeys.details(), id] as const,
}

export function useCoachQuery(id: number | null) {
  return useQuery({
    queryKey: id ? coachKeys.detail(id) : [],
    queryFn: () => {
      const coachService = createCoachService()
      return coachService.getById(id!)
    },
    enabled: id !== null,
    staleTime: 5 * 60 * 1000,
  })
}

export function useCoachListQuery(page: number = 1, pageSize: number = 20) {
  return useQuery({
    queryKey: coachKeys.list(page, pageSize),
    queryFn: () => {
      const coachService = createCoachService()
      return coachService.list(page, pageSize)
    },
    staleTime: 5 * 60 * 1000,
  })
}

export function useCreateCoachMutation() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (data: CoachFormData) => {
      const coachService = createCoachService()
      return coachService.create(data)
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: coachKeys.lists() })
    },
  })
}

export function useUpdateCoachMutation() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: ({ id, data }: { id: number; data: CoachUpdateData }) => {
      const coachService = createCoachService()
      return coachService.update(id, data)
    },
    onSuccess: (updatedCoach: Coach) => {
      queryClient.setQueryData(coachKeys.detail(updatedCoach.id), updatedCoach)
      queryClient.invalidateQueries({ queryKey: coachKeys.lists() })
    },
  })
}
```

---

## Phase 5: UI Components

### 5.1 Principles

- **Single Responsibility**: Each component has one clear purpose
- **Strong Typing**: All props and data explicitly typed
- **Modularity**: Small, composable components
- **Clear Naming**: Descriptive names for components, props, and handlers

**Naming Conventions:**
- Components: `CoachList`, `CreateCoachModal`
- Hooks: `useCoach`, `useCoachMutations`
- Handlers: `handleSubmit`, `handleDelete`
- Booleans: `isLoading`, `hasError`, `shouldShow`
- Callbacks: `onSuccess`, `onError`, `onClose`

### 5.2 CoachList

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

export function CoachList({
  onCoachSelect,
  onCoachEdit,
  onCoachDelete,
}: CoachListProps) {
  const {
    coaches,
    total,
    currentPage,
    pageSize,
    loading,
    error,
    goToPage,
    refetch,
  } = useCoachList()

  if (loading && coaches.length === 0) {
    return (
      <div className="flex justify-center items-center h-64">
        <LoadingSpinner size="large" />
      </div>
    )
  }

  if (error) {
    return (
      <ErrorDisplay
        message={error}
        onRetry={refetch}
        title="Failed to load coaches"
      />
    )
  }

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
    <div className="space-y-4 relative">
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

      {totalPages > 1 && (
        <Pagination
          currentPage={currentPage}
          totalPages={totalPages}
          onPageChange={goToPage}
        />
      )}

      {loading && coaches.length > 0 && (
        <div className="absolute inset-0 bg-white/50 flex items-center justify-center">
          <LoadingSpinner />
        </div>
      )}
    </div>
  )
}
```

### 5.3 CreateCoachModal

```typescript
// components/coaches/CreateCoachModal.tsx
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

export function CreateCoachModal({
  isOpen,
  onClose,
  onSuccess,
}: CreateCoachModalProps) {
  const { createCoach, createState } = useCoachMutations()
  const { toast } = useToast()

  const handleSubmit = async (data: CoachFormData) => {
    const coach = await createCoach(data)

    if (coach) {
      toast({
        title: 'Success',
        description: `Coach ${coach.fullName} created successfully`,
        variant: 'success',
      })
      onSuccess?.()
      onClose()
    } else {
      toast({
        title: 'Error',
        description: createState.error || 'Failed to create coach',
        variant: 'destructive',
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

## File Structure

```
SC-Pro/
├── types/
│   ├── contracts/
│   │   ├── api/
│   │   │   ├── coach.ts
│   │   │   └── student.ts
│   │   ├── domain/
│   │   │   ├── coach.ts
│   │   │   └── student.ts
│   │   └── errors.ts
│   └── schemas/
│       ├── coach.schema.ts
│       └── student.schema.ts
│
├── services/
│   ├── contracts/
│   │   ├── ICoachService.ts
│   │   └── IStudentService.ts
│   ├── coachService.ts
│   └── studentService.ts
│
├── lib/
│   ├── api.ts
│   ├── errors.ts
│   └── utils.ts
│
├── hooks/
│   ├── useCoach.ts
│   ├── useCoachList.ts
│   ├── useCoachMutations.ts
│   ├── useStudent.ts
│   ├── useStudentList.ts
│   └── queries/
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

## Implementation Checklist

### Phase 1: Contracts
- [ ] API request/response types in `types/contracts/api/*.ts`
- [ ] Domain entities in `types/contracts/domain/*.ts`
- [ ] Service interfaces in `services/contracts/I*.ts`
- [ ] Error contracts in `types/contracts/errors.ts`

### Phase 2: Validation
- [ ] Zod schemas for API responses in `types/schemas/*.schema.ts`
- [ ] Zod schemas for form data
- [ ] Type inference from schemas

### Phase 3: Services
- [ ] Error classes implementing error contracts
- [ ] ApiClient class implementing ApiClient interface
- [ ] Service classes implementing service interfaces
- [ ] Transformation functions for API ↔ domain conversion
- [ ] Error handling with typed exceptions

### Phase 4: React Integration
- [ ] Custom hooks for data fetching
- [ ] Custom hooks for mutations
- [ ] Loading and error state management
- [ ] Optional TanStack Query integration

### Phase 5: UI Components
- [ ] Component props fully typed
- [ ] Loading, error, and empty states handled
- [ ] Components under 200 lines each
- [ ] Clear naming conventions followed
- [ ] Accessibility attributes included
