# Design Document

## Overview

The Habit Tracker app is built as an offline-first React Native application targeting iOS 16+ devices. The architecture follows modern React Native patterns with TypeScript, leveraging React Navigation for screen management, React Native Reanimated v3 for animations, React Native Skia for GPU-accelerated graphics, and SQLite for local data persistence. The app implements a three-tab interface (My Library, Catalog, Settings) with comprehensive theming, internationalization, and accessibility support.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
├─────────────────────────────────────────────────────────────┤
│  Splash Screen  │  Onboarding  │  Main App (Tab Navigator)  │
│                 │              │  ├─ My Library             │
│                 │              │  ├─ Catalog                │
│                 │              │  └─ Settings               │
├─────────────────────────────────────────────────────────────┤
│                     Business Logic Layer                     │
├─────────────────────────────────────────────────────────────┤
│  Theme Context  │  i18n Context  │  Goal Manager  │  Storage │
├─────────────────────────────────────────────────────────────┤
│                      Data Layer                             │
├─────────────────────────────────────────────────────────────┤
│  SQLite Database  │  AsyncStorage  │  Firebase (Optional)   │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack

- **Framework**: React Native 0.81.4 with TypeScript
- **Navigation**: React Navigation v6 (Stack + Bottom Tab navigators)
- **Animations**: React Native Reanimated v3 + React Native Skia
- **Local Storage**: SQLite (react-native-sqlite-storage) + AsyncStorage
- **Cloud Sync**: Firebase (optional, offline-first design)
- **Internationalization**: react-i18next
- **Error Monitoring**: Sentry React Native SDK
- **State Management**: React Context + useReducer for complex state

## Components and Interfaces

### Core Components

#### 1. App Root Component

```typescript
interface AppProps {}

interface AppState {
  isLoading: boolean;
  isFirstLaunch: boolean;
  hasCompletedOnboarding: boolean;
}
```

#### 2. Theme Provider

```typescript
interface ThemeContextType {
  theme: 'light' | 'dark' | 'solar' | 'mono' | 'system';
  colors: ColorPalette;
  setTheme: (theme: string) => void;
}

interface ColorPalette {
  background: string;
  surface: string;
  primary: string;
  secondary: string;
  text: string;
  textSecondary: string;
  accent: string;
  success: string;
  error: string;
}
```

#### 3. Goal Management

```typescript
interface Goal {
  id: string;
  name: string;
  category: GoalCategory;
  iconName: string;
  description?: string;
}

interface UserGoal {
  goalId: string;
  isSelected: boolean;
  isCompleted: boolean;
  completedAt?: Date;
}

interface GoalCategory {
  id: string;
  name: string;
  order: number;
}
```

#### 4. User Preferences

```typescript
interface UserPreferences {
  avatarId: string;
  theme: string;
  language: string;
  soundEnabled: boolean;
  hapticsEnabled: boolean;
  hasCompletedOnboarding: boolean;
}
```

### Screen Components

#### 1. Splash Screen

- **Purpose**: Animated app introduction with logo and title animations
- **Animations**: Skia-based physics animation for logo, Reanimated text rotation
- **Duration**: 2-3 seconds or until data loading completes
- **Navigation**: Auto-navigates to Onboarding or Main App

#### 2. Onboarding Flow

- **Step 1 - Goal Selection**: Grid of categorized goals with tap-to-select
- **Step 2 - Avatar Selection**: Gallery of avatar options
- **Navigation**: Skip/Back buttons, progress indicator
- **Animations**: Scale/bounce feedback on selections

#### 3. Main App (Tab Navigator)

- **My Library Tab**: Grid of user's selected goals with completion toggle
- **Catalog Tab**: Categorized list of all available goals with add/remove
- **Settings Tab**: Theme, sound, haptics, and language preferences

### Animation Components

#### 1. Goal Card Animation

```typescript
interface GoalCardProps {
  goal: Goal;
  userGoal: UserGoal;
  avatarId: string;
  onToggleComplete: (goalId: string) => void;
}
```

- Uses Reanimated shared values for completion state
- Skia ColorMatrix for grayscale/color transitions
- Spring animations for tap feedback

#### 2. Splash Animation

```typescript
interface SplashAnimationProps {
  onComplete: () => void;
}
```

- Skia canvas for logo physics simulation
- Reanimated for text rotation and scaling
- Coordinated timing for seamless transitions

## Data Models

### Database Schema (SQLite)

#### Goals Table

```sql
CREATE TABLE goals (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  category_id TEXT NOT NULL,
  icon_name TEXT NOT NULL,
  description TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

#### Categories Table

```sql
CREATE TABLE categories (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  display_order INTEGER NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

#### User Goals Table

```sql
CREATE TABLE user_goals (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  goal_id TEXT NOT NULL,
  is_selected BOOLEAN DEFAULT 1,
  is_completed BOOLEAN DEFAULT 0,
  completed_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (goal_id) REFERENCES goals(id)
);
```

#### Database Migrations

```sql
CREATE TABLE schema_migrations (
  version INTEGER PRIMARY KEY,
  applied_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### AsyncStorage Keys

```typescript
const STORAGE_KEYS = {
  USER_PREFERENCES: '@HabitTracker:userPreferences',
  FIRST_LAUNCH: '@HabitTracker:firstLaunch',
  THEME_PREFERENCE: '@HabitTracker:theme',
  LANGUAGE_PREFERENCE: '@HabitTracker:language',
} as const;
```

### Firebase Schema (Optional Cloud Sync)

```typescript
// Firestore Collections
interface FirebaseUserData {
  userId: string;
  preferences: UserPreferences;
  goals: UserGoal[];
  lastSyncAt: Timestamp;
}
```

## Error Handling

### Error Boundaries

```typescript
interface ErrorBoundaryState {
  hasError: boolean;
  error?: Error;
}

class AppErrorBoundary extends Component<Props, ErrorBoundaryState> {
  // Catches JavaScript errors in component tree
  // Shows fallback UI and reports to Sentry
}
```

### Database Error Handling

- Transaction rollback for failed multi-step operations
- Retry logic for temporary failures
- Graceful degradation when database is unavailable
- Data validation before persistence

### Network Error Handling

- Offline-first design eliminates most network dependencies
- Firebase sync failures are logged but don't affect core functionality
- Connection status monitoring for optional features

### Animation Error Handling

- Fallback to simple transitions if Skia/Reanimated fail
- Performance monitoring to detect animation frame drops
- Graceful degradation on older devices

## Testing Strategy

### Unit Testing

- **Goal Management Logic**: CRUD operations, validation, state management
- **Theme System**: Color palette generation, theme switching
- **Data Persistence**: SQLite operations, AsyncStorage utilities
- **Internationalization**: Translation loading, locale switching

### Integration Testing

- **Navigation Flow**: Screen transitions, deep linking
- **Database Integration**: Schema migrations, data consistency
- **Animation Integration**: Reanimated + Skia coordination
- **Theme Integration**: Context propagation across components

### End-to-End Testing

- **Onboarding Flow**: Complete user journey from splash to main app
- **Goal Management**: Add, remove, complete goals across screens
- **Settings Changes**: Theme switching, language changes, preference persistence
- **Offline Functionality**: App behavior without network connectivity

### Performance Testing

- **Animation Performance**: 60fps maintenance during complex animations
- **Database Performance**: Query optimization, large dataset handling
- **Memory Usage**: Component mounting/unmounting, image caching
- **Startup Performance**: App launch time, initial data loading

### Accessibility Testing

- **Screen Reader Support**: VoiceOver compatibility
- **Touch Target Sizes**: Minimum 44x44pt compliance
- **Color Contrast**: WCAG AA compliance across all themes
- **Dynamic Type**: Text scaling support

## Implementation Phases

### Phase 1: Core Infrastructure

1. Project setup with TypeScript and required dependencies
2. Database schema and migration system
3. Basic navigation structure (Stack + Tab navigators)
4. Theme system with Context provider
5. Basic error boundaries and Sentry integration

### Phase 2: Data Layer

1. SQLite database setup and CRUD operations
2. Goal and category data models
3. User preferences management with AsyncStorage
4. Database seeding with initial goals and categories
5. Data validation and error handling

### Phase 3: Basic UI Components

1. Theme-aware base components (Button, Card, Text)
2. Goal card component with basic styling
3. Category list component
4. Settings form components
5. Loading and error state components

### Phase 4: Screen Implementation

1. Splash screen with basic animation
2. Onboarding screens (goal selection, avatar selection)
3. My Library screen with goal grid
4. Catalog screen with categorized goals
5. Settings screen with preferences

### Phase 5: Advanced Animations

1. Skia integration for complex graphics
2. Reanimated integration for smooth transitions
3. Goal completion animations with color transitions
4. Splash screen physics-based animations
5. Gesture-driven interactions

### Phase 6: Internationalization & Polish

1. i18n setup with react-i18next
2. Translation files for 10 supported languages
3. Locale-aware formatting (dates, numbers)
4. Accessibility improvements
5. Performance optimizations

### Phase 7: Optional Features

1. Firebase integration for cloud sync
2. Advanced analytics and crash reporting
3. In-app purchase infrastructure
4. Additional themes and customization options
5. Advanced goal tracking features

## Security Considerations

### Data Privacy

- All user data stored locally by default
- Optional cloud sync requires explicit user consent
- No personal data collection without permission
- Sentry configured to exclude sensitive information

### Data Integrity

- SQLite transactions for atomic operations
- Data validation at input boundaries
- Backup and restore mechanisms
- Schema versioning for safe migrations

### App Security

- Code obfuscation for production builds
- Secure storage for sensitive preferences
- Certificate pinning for Firebase connections
- Regular dependency updates for security patches

## Performance Considerations

### Animation Performance

- Skia operations run on UI thread for 60fps
- Reanimated worklets minimize bridge communication
- Lazy loading of complex animations
- Performance monitoring and fallbacks

### Memory Management

- Image caching with size limits
- Component unmounting cleanup
- Database connection pooling
- Garbage collection optimization

### Storage Performance

- Database indexing for common queries
- Batch operations for bulk updates
- Lazy loading of large datasets
- Cache invalidation strategies

### Startup Performance

- Splash screen while loading critical data
- Progressive data loading
- Code splitting for non-critical features
- Bundle size optimization
