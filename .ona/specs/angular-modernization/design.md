# Design Document

## Overview

This design document outlines the technical approach for modernizing the Angular 4 Recipe & Shopping List application to Angular 17+ with standalone components, signals-based state management, and modern best practices. The modernization will maintain all existing functionality while introducing routing, improved architecture, and enhanced developer experience.

The application will be transformed from a module-based architecture with EventEmitter communication to a standalone component architecture using Angular Signals for reactive state management and proper routing for navigation.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Application Layer"
        Main[main.ts<br/>Bootstrap]
        AppComp[App Component<br/>Standalone]
        Router[Angular Router]
    end
    
    subgraph "Feature: Recipes"
        RecipeList[Recipe List<br/>Component]
        RecipeDetail[Recipe Detail<br/>Component]
        RecipeItem[Recipe Item<br/>Component]
        RecipeStore[Recipe Store<br/>Service with Signals]
    end
    
    subgraph "Feature: Shopping List"
        ShopList[Shopping List<br/>Component]
        ShopEdit[Shopping Edit<br/>Component]
        ShopStore[Shopping List Store<br/>Service with Signals]
    end
    
    subgraph "Shared Layer"
        Models[Models/Interfaces]
        Directives[Directives]
        Utils[Utilities]
    end
    
    Main --> AppComp
    AppComp --> Router
    Router --> RecipeList
    Router --> ShopList
    RecipeList --> RecipeItem
    RecipeList --> RecipeStore
    RecipeDetail --> RecipeStore
    RecipeItem --> RecipeStore
    ShopList --> ShopEdit
    ShopList --> ShopStore
    ShopEdit --> ShopStore
    RecipeStore --> ShopStore
    RecipeStore --> Models
    ShopStore --> Models
```

### Directory Structure

```
src/
├── app/
│   ├── app.component.ts           # Root standalone component
│   ├── app.config.ts              # Application configuration
│   ├── app.routes.ts              # Route definitions
│   │
│   ├── core/                      # Core services and guards
│   │   └── header/
│   │       ├── header.component.ts
│   │       └── header.component.html
│   │
│   ├── features/
│   │   ├── recipes/
│   │   │   ├── components/
│   │   │   │   ├── recipe-list/
│   │   │   │   │   ├── recipe-list.component.ts
│   │   │   │   │   └── recipe-list.component.html
│   │   │   │   ├── recipe-detail/
│   │   │   │   │   ├── recipe-detail.component.ts
│   │   │   │   │   └── recipe-detail.component.html
│   │   │   │   └── recipe-item/
│   │   │   │       ├── recipe-item.component.ts
│   │   │   │       └── recipe-item.component.html
│   │   │   ├── services/
│   │   │   │   └── recipe.store.ts
│   │   │   ├── models/
│   │   │   │   └── recipe.model.ts
│   │   │   └── recipes.routes.ts
│   │   │
│   │   └── shopping-list/
│   │       ├── components/
│   │       │   ├── shopping-list/
│   │       │   │   ├── shopping-list.component.ts
│   │       │   │   └── shopping-list.component.html
│   │       │   └── shopping-edit/
│   │       │       ├── shopping-edit.component.ts
│   │       │       └── shopping-edit.component.html
│   │       ├── services/
│   │       │   └── shopping-list.store.ts
│   │       └── shopping-list.routes.ts
│   │
│   └── shared/
│       ├── models/
│       │   └── ingredient.model.ts
│       ├── directives/
│       │   └── dropdown.directive.ts
│       └── utils/
│
├── main.ts                        # Application entry point
├── styles.css                     # Global styles
└── index.html                     # HTML entry point
```

## Components and Interfaces

### 1. Application Bootstrap

**main.ts**
- Uses `bootstrapApplication()` for standalone component bootstrapping
- Provides application-wide services via `provideRouter()`, `provideHttpClient()`
- Configures routing with lazy loading support

**app.config.ts**
- Centralizes application configuration
- Exports `ApplicationConfig` with all providers
- Includes router configuration, HTTP client setup

**app.component.ts**
- Root standalone component
- Contains `<router-outlet>` for navigation
- Minimal logic, delegates to routed components

### 2. Routing Architecture

**Route Structure:**
```typescript
routes: Routes = [
  { path: '', redirectTo: '/recipes', pathMatch: 'full' },
  {
    path: 'recipes',
    loadComponent: () => import('./features/recipes/components/recipe-list/recipe-list.component'),
    children: [
      {
        path: ':id',
        loadComponent: () => import('./features/recipes/components/recipe-detail/recipe-detail.component')
      }
    ]
  },
  {
    path: 'shopping-list',
    loadComponent: () => import('./features/shopping-list/components/shopping-list/shopping-list.component')
  },
  { path: '**', redirectTo: '/recipes' }
]
```

**Navigation Flow:**
- `/recipes` - Displays recipe list
- `/recipes/:id` - Displays recipe detail with ingredients
- `/shopping-list` - Displays shopping list with edit form
- Header component uses `routerLink` for navigation

### 3. Recipe Feature Components

**RecipeListComponent**
- Standalone component with signal-based state
- Displays list of recipes from RecipeStore
- Uses `@for` control flow for rendering recipe items
- Handles recipe selection via router navigation

**RecipeDetailComponent**
- Receives recipe ID from route params using `input()`
- Displays recipe details (name, description, image, ingredients)
- Button to add ingredients to shopping list
- Uses computed signals for derived data

**RecipeItemComponent**
- Receives recipe via signal input: `recipe = input.required<Recipe>()`
- Emits selection via signal output: `selected = output<number>()`
- Displays recipe preview (name, image)
- Click handler navigates to detail route

### 4. Shopping List Feature Components

**ShoppingListComponent**
- Displays list of ingredients from ShoppingListStore
- Uses signal-based reactive state
- Integrates ShoppingEditComponent for adding/editing
- Uses `@for` control flow for ingredient list

**ShoppingEditComponent**
- Reactive form for ingredient input
- Uses `FormBuilder` with validation
- Signal-based form state management
- Emits ingredient additions to parent via store

### 5. Core Components

**HeaderComponent**
- Navigation bar with links to recipes and shopping list
- Uses `routerLink` and `routerLinkActive` directives
- Standalone component with RouterModule imports
- Responsive design with Bootstrap 5

## Data Models

### Recipe Model

```typescript
export interface Recipe {
  id: number;
  name: string;
  description: string;
  imagePath: string;
  ingredients: Ingredient[];
}
```

### Ingredient Model

```typescript
export interface Ingredient {
  name: string;
  amount: number;
}
```

### Store State Interfaces

```typescript
export interface RecipeState {
  recipes: Recipe[];
  selectedRecipeId: number | null;
  loading: boolean;
  error: string | null;
}

export interface ShoppingListState {
  ingredients: Ingredient[];
  loading: boolean;
  error: string | null;
}
```

## State Management with Signals

### RecipeStore Service

**Responsibilities:**
- Manage recipe collection state
- Handle recipe selection
- Provide computed values (recipe count, selected recipe)
- Coordinate with ShoppingListStore for ingredient additions

**Signal Architecture:**
```typescript
@Injectable({ providedIn: 'root' })
export class RecipeStore {
  // Private writable signals
  private recipesSignal = signal<Recipe[]>([]);
  private selectedRecipeIdSignal = signal<number | null>(null);
  private loadingSignal = signal(false);
  private errorSignal = signal<string | null>(null);
  
  // Public readonly signals
  recipes = this.recipesSignal.asReadonly();
  selectedRecipeId = this.selectedRecipeIdSignal.asReadonly();
  loading = this.loadingSignal.asReadonly();
  error = this.errorSignal.asReadonly();
  
  // Computed signals
  selectedRecipe = computed(() => {
    const id = this.selectedRecipeId();
    return this.recipes().find(r => r.id === id) ?? null;
  });
  
  recipeCount = computed(() => this.recipes().length);
  
  // Actions
  selectRecipe(id: number): void
  addRecipe(recipe: Recipe): void
  updateRecipe(id: number, recipe: Recipe): void
  deleteRecipe(id: number): void
  addIngredientsToShoppingList(ingredients: Ingredient[]): void
}
```

### ShoppingListStore Service

**Responsibilities:**
- Manage shopping list ingredient state
- Handle ingredient additions and removals
- Provide computed values (ingredient count, total items)

**Signal Architecture:**
```typescript
@Injectable({ providedIn: 'root' })
export class ShoppingListStore {
  // Private writable signals
  private ingredientsSignal = signal<Ingredient[]>([]);
  private loadingSignal = signal(false);
  private errorSignal = signal<string | null>(null);
  
  // Public readonly signals
  ingredients = this.ingredientsSignal.asReadonly();
  loading = this.loadingSignal.asReadonly();
  error = this.errorSignal.asReadonly();
  
  // Computed signals
  ingredientCount = computed(() => this.ingredients().length);
  totalAmount = computed(() => 
    this.ingredients().reduce((sum, ing) => sum + ing.amount, 0)
  );
  
  // Actions
  addIngredient(ingredient: Ingredient): void
  addIngredients(ingredients: Ingredient[]): void
  updateIngredient(index: number, ingredient: Ingredient): void
  deleteIngredient(index: number): void
  clearList(): void
}
```

### Signal vs RxJS Decision Matrix

**Use Signals for:**
- Component-local UI state (selected items, form states)
- Synchronous state updates
- Derived/computed values
- Simple state management without complex transformations

**Use RxJS for:**
- HTTP requests (already returns Observables)
- Complex async operations with operators (debounce, throttle, switchMap)
- Event streams requiring transformation
- Integration with existing Observable-based APIs

**Interop Pattern:**
```typescript
// Convert Observable to Signal for component consumption
private http = inject(HttpClient);
recipesResource = rxResource({
  loader: () => this.http.get<Recipe[]>('/api/recipes')
});

// Convert Signal to Observable when needed
selectedRecipe$ = toObservable(this.selectedRecipeSignal);
```

## Component Communication Patterns

### Parent-Child Communication

**Input (Parent to Child):**
```typescript
// Parent
<app-recipe-item [recipe]="recipe()" />

// Child
export class RecipeItemComponent {
  recipe = input.required<Recipe>();
}
```

**Output (Child to Parent):**
```typescript
// Child
export class RecipeItemComponent {
  recipeSelected = output<number>();
  
  onSelect() {
    this.recipeSelected.emit(this.recipe().id);
  }
}

// Parent
<app-recipe-item (recipeSelected)="onRecipeSelected($event)" />
```

### Cross-Component Communication

**Via Shared Store:**
```typescript
// Component A
export class RecipeDetailComponent {
  private recipeStore = inject(RecipeStore);
  private shoppingStore = inject(ShoppingListStore);
  
  addToShoppingList() {
    const recipe = this.recipeStore.selectedRecipe();
    if (recipe) {
      this.shoppingStore.addIngredients(recipe.ingredients);
    }
  }
}

// Component B (automatically updates)
export class ShoppingListComponent {
  private shoppingStore = inject(ShoppingListStore);
  ingredients = this.shoppingStore.ingredients;
}
```

## Forms Architecture

### Reactive Forms for Shopping Edit

**Form Structure:**
```typescript
export class ShoppingEditComponent {
  private fb = inject(FormBuilder);
  private shoppingStore = inject(ShoppingListStore);
  
  ingredientForm = this.fb.group({
    name: ['', [Validators.required, Validators.minLength(2)]],
    amount: [1, [Validators.required, Validators.min(1)]]
  });
  
  onSubmit() {
    if (this.ingredientForm.valid) {
      const ingredient = this.ingredientForm.value as Ingredient;
      this.shoppingStore.addIngredient(ingredient);
      this.ingredientForm.reset({ amount: 1 });
    }
  }
  
  get nameControl() {
    return this.ingredientForm.get('name');
  }
  
  get amountControl() {
    return this.ingredientForm.get('amount');
  }
}
```

**Template with Validation:**
```html
<form [formGroup]="ingredientForm" (ngSubmit)="onSubmit()">
  <div class="form-group">
    <label for="name">Name</label>
    <input 
      id="name"
      type="text" 
      formControlName="name"
      class="form-control"
      [class.is-invalid]="nameControl?.invalid && nameControl?.touched">
    @if (nameControl?.invalid && nameControl?.touched) {
      <div class="invalid-feedback">
        @if (nameControl?.errors?.['required']) {
          Name is required
        }
        @if (nameControl?.errors?.['minlength']) {
          Name must be at least 2 characters
        }
      </div>
    }
  </div>
  
  <button 
    type="submit" 
    class="btn btn-primary"
    [disabled]="!ingredientForm.valid">
    Add Ingredient
  </button>
</form>
```

## Styling Architecture

### Bootstrap 5 Integration

**Installation:**
```bash
npm install bootstrap@5
```

**Configuration (angular.json):**
```json
{
  "styles": [
    "node_modules/bootstrap/dist/css/bootstrap.min.css",
    "src/styles.css"
  ]
}
```

**Component Styles:**
- Use Bootstrap 5 utility classes for layout and spacing
- Component-specific styles in scoped CSS files
- CSS custom properties for theming

**Responsive Design:**
- Mobile-first approach with Bootstrap grid system
- Responsive navigation with collapse functionality
- Touch-friendly UI elements

### Dropdown Directive Migration

**Updated Directive:**
```typescript
@Directive({
  selector: '[appDropdown]',
  standalone: true,
  host: {
    '(click)': 'toggleOpen()',
    '[class.show]': 'isOpen'
  }
})
export class DropdownDirective {
  isOpen = signal(false);
  
  toggleOpen() {
    this.isOpen.update(open => !open);
  }
}
```

## Error Handling

### Service-Level Error Handling

**Store Error State:**
```typescript
private handleError(error: any, context: string) {
  console.error(`Error in ${context}:`, error);
  this.errorSignal.set(
    error.message || 'An unexpected error occurred'
  );
  this.loadingSignal.set(false);
}
```

**HTTP Error Handling:**
```typescript
async loadRecipes() {
  this.loadingSignal.set(true);
  this.errorSignal.set(null);
  
  try {
    const recipes = await firstValueFrom(
      this.http.get<Recipe[]>('/api/recipes')
    );
    this.recipesSignal.set(recipes);
  } catch (error) {
    this.handleError(error, 'loadRecipes');
  } finally {
    this.loadingSignal.set(false);
  }
}
```

### Component-Level Error Display

**Error Template:**
```html
@if (store.error()) {
  <div class="alert alert-danger" role="alert">
    {{ store.error() }}
    <button 
      type="button" 
      class="btn-close" 
      (click)="dismissError()">
    </button>
  </div>
}

@if (store.loading()) {
  <div class="spinner-border" role="status">
    <span class="visually-hidden">Loading...</span>
  </div>
}
```

### Form Validation Errors

**Validation Strategy:**
- Display errors only after field is touched
- Show specific error messages for each validation rule
- Disable submit button when form is invalid
- Clear errors on successful submission

## Testing Strategy

### Unit Testing Components

**Component Test Structure:**
```typescript
describe('RecipeListComponent', () => {
  let component: RecipeListComponent;
  let fixture: ComponentFixture<RecipeListComponent>;
  let mockRecipeStore: jasmine.SpyObj<RecipeStore>;
  
  beforeEach(async () => {
    mockRecipeStore = jasmine.createSpyObj('RecipeStore', 
      ['selectRecipe'], 
      { recipes: signal([mockRecipe]) }
    );
    
    await TestBed.configureTestingModule({
      imports: [RecipeListComponent],
      providers: [
        { provide: RecipeStore, useValue: mockRecipeStore }
      ]
    }).compileComponents();
    
    fixture = TestBed.createComponent(RecipeListComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });
  
  it('should display recipes from store', () => {
    const compiled = fixture.nativeElement;
    expect(compiled.querySelectorAll('.recipe-item').length).toBe(1);
  });
});
```

### Testing Services with Signals

**Store Test Structure:**
```typescript
describe('RecipeStore', () => {
  let store: RecipeStore;
  let httpMock: HttpTestingController;
  
  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        RecipeStore,
        provideHttpClient(),
        provideHttpClientTesting()
      ]
    });
    
    store = TestBed.inject(RecipeStore);
    httpMock = TestBed.inject(HttpTestingController);
  });
  
  it('should update recipes signal when loaded', fakeAsync(() => {
    const mockRecipes = [{ id: 1, name: 'Test' }];
    
    store.loadRecipes();
    
    const req = httpMock.expectOne('/api/recipes');
    req.flush(mockRecipes);
    tick();
    
    expect(store.recipes()).toEqual(mockRecipes);
  }));
});
```

### Testing Reactive Forms

**Form Test Structure:**
```typescript
describe('ShoppingEditComponent', () => {
  it('should validate required fields', () => {
    component.ingredientForm.patchValue({ name: '', amount: 1 });
    expect(component.ingredientForm.valid).toBeFalse();
    
    component.ingredientForm.patchValue({ name: 'Apple', amount: 1 });
    expect(component.ingredientForm.valid).toBeTrue();
  });
  
  it('should add ingredient on valid submit', () => {
    spyOn(mockStore, 'addIngredient');
    
    component.ingredientForm.patchValue({ name: 'Apple', amount: 5 });
    component.onSubmit();
    
    expect(mockStore.addIngredient).toHaveBeenCalledWith({
      name: 'Apple',
      amount: 5
    });
  });
});
```

### E2E Testing Strategy

**Test Scenarios:**
1. Navigate to recipes and view list
2. Select a recipe and view details
3. Add recipe ingredients to shopping list
4. Navigate to shopping list and verify ingredients
5. Add new ingredient via form
6. Validate form error handling

**Testing Tool:**
- Use Playwright (recommended) or Cypress for modern e2e testing
- Protractor is deprecated and should not be used

## Build and Deployment Configuration

### Angular.json Configuration

**Modern Build Setup:**
```json
{
  "projects": {
    "recipe-app": {
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:application",
          "options": {
            "outputPath": "dist/recipe-app",
            "index": "src/index.html",
            "browser": "src/main.ts",
            "polyfills": ["zone.js"],
            "tsConfig": "tsconfig.app.json",
            "assets": ["src/favicon.ico", "src/assets"],
            "styles": [
              "node_modules/bootstrap/dist/css/bootstrap.min.css",
              "src/styles.css"
            ],
            "scripts": [],
            "budgets": [
              {
                "type": "initial",
                "maximumWarning": "500kb",
                "maximumError": "1mb"
              }
            ]
          }
        }
      }
    }
  }
}
```

### TypeScript Configuration

**tsconfig.json:**
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "lib": ["ES2022", "dom"],
    "strict": true,
    "strictNullChecks": true,
    "noImplicitAny": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "experimentalDecorators": true,
    "paths": {
      "@app/*": ["src/app/*"],
      "@shared/*": ["src/app/shared/*"]
    }
  }
}
```

### ESLint Configuration

**Replace TSLint with ESLint:**
```bash
ng add @angular-eslint/schematics
```

**.eslintrc.json:**
```json
{
  "root": true,
  "overrides": [
    {
      "files": ["*.ts"],
      "extends": [
        "eslint:recommended",
        "plugin:@typescript-eslint/recommended",
        "plugin:@angular-eslint/recommended"
      ],
      "rules": {
        "@angular-eslint/directive-selector": [
          "error",
          { "type": "attribute", "prefix": "app", "style": "camelCase" }
        ],
        "@angular-eslint/component-selector": [
          "error",
          { "type": "element", "prefix": "app", "style": "kebab-case" }
        ]
      }
    }
  ]
}
```

## Migration Strategy

### Phase 1: Setup and Dependencies
1. Create new Angular 17+ project
2. Install dependencies (Bootstrap 5, etc.)
3. Configure build tools and linting
4. Set up project structure

### Phase 2: Core Infrastructure
1. Create standalone app component
2. Configure routing
3. Set up application config
4. Migrate header component

### Phase 3: Shared Layer
1. Migrate models to interfaces
2. Update dropdown directive with signals
3. Create utility functions

### Phase 4: Recipe Feature
1. Create RecipeStore with signals
2. Migrate recipe components to standalone
3. Implement routing for recipe detail
4. Update templates with new control flow

### Phase 5: Shopping List Feature
1. Create ShoppingListStore with signals
2. Migrate shopping list components
3. Implement reactive forms
4. Connect with recipe store

### Phase 6: Testing and Polish
1. Write unit tests for all components
2. Write tests for stores
3. Add e2e tests
4. Performance optimization
5. Accessibility audit

## Performance Considerations

**Optimization Strategies:**
1. Lazy load feature routes
2. Use OnPush change detection where applicable (automatic with signals)
3. Implement virtual scrolling for large lists (if needed)
4. Optimize bundle size with tree-shaking
5. Use trackBy functions in @for loops
6. Preload critical routes

**Bundle Size Targets:**
- Initial bundle: < 500KB
- Lazy-loaded chunks: < 200KB each
- Total app size: < 1MB

## Accessibility Considerations

**WCAG 2.1 AA Compliance:**
1. Semantic HTML elements
2. ARIA labels for interactive elements
3. Keyboard navigation support
4. Focus management for modals/dropdowns
5. Color contrast ratios
6. Screen reader announcements for dynamic content

**Implementation:**
```html
<button 
  type="button"
  class="btn btn-primary"
  aria-label="Add ingredients to shopping list"
  [attr.aria-disabled]="!canAddIngredients()">
  Add to Shopping List
</button>
```

## Security Considerations

**Best Practices:**
1. Sanitize user inputs (Angular does this by default)
2. Use HttpClient with CSRF protection
3. Implement proper authentication/authorization (if backend added)
4. Validate all form inputs
5. Use Content Security Policy headers
6. Keep dependencies updated

## Future Enhancements

**Potential Features:**
1. Backend API integration for data persistence
2. User authentication and authorization
3. Recipe search and filtering
4. Recipe categories and tags
5. Image upload for recipes
6. Print shopping list functionality
7. Recipe sharing capabilities
8. Offline support with service workers
